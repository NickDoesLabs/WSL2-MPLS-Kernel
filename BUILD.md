# Build instructions

This guide documents the procedure used for the initial x86-64 Nick Does Labs MPLS kernel. It is based on the [upstream build instructions at the pinned commit](https://github.com/microsoft/WSL2-Linux-Kernel/blob/a989171929bed4ea681be8d77333845ce1c1732a/README.md).

## Build information

- Source commit: `a989171929bed4ea681be8d77333845ce1c1732a`
- Original kernel release: `6.18.58.1-nickdoeslabs-WSL2+`
- GCC: Ubuntu GCC 15.2.0 (15.2.0-16ubuntu1)
- GNU ld: 2.46
- Tested WSL: 3.0.5.0
- Exact configuration: `kernel.config` in the release assets

See `BUILD-INFO.txt` for additional tool versions. Different tools, timestamps and Git metadata can affect build output; this procedure does not promise bit-for-bit identical binaries.

## 1. Install dependencies

On Ubuntu, in a native Linux filesystem with adequate disk space and memory:

```bash
sudo apt update
sudo apt install -y build-essential git flex bison dwarves \
  libssl-dev libelf-dev libncurses-dev cpio qemu-utils \
  rsync bc e2fsprogs
```

## 2. Obtain the source

Use the `kernel-source.tar.gz` release asset or check out the exact upstream commit:

```bash
cd ~
git clone --no-checkout --depth=1 https://github.com/microsoft/WSL2-Linux-Kernel.git
cd WSL2-Linux-Kernel
git fetch --depth=1 origin a989171929bed4ea681be8d77333845ce1c1732a
git checkout --detach a989171929bed4ea681be8d77333845ce1c1732a
```

If using the release archive instead, extract it into a fresh Linux directory and enter `WSL2-Linux-Kernel/`. The Git checkout is preferred when reproducing release naming.

## 3. Configure

Copy the downloaded `kernel.config` into the root of the source tree as `.config`. Replace the example download path with the actual location of the file:

```bash
cp /mnt/c/WSL/MPLS/kernel.config .config
make olddefconfig
grep -E '^CONFIG_(MPLS|MPLS_ROUTING|MPLS_IPTUNNEL|NET_MPLS_GSO|LWTUNNEL)=' .config
make -s kernelrelease
```

All five options should be `y`. The release configuration was derived from Microsoft's WSL configuration and modified using `scripts/config`; the local version suffix is `-nickdoeslabs-WSL2`.

The trailing `+` in the original build release can depend on Git metadata. If your release differs, you can still build a matching kernel and modules for your new release name. Do not mix modules from different builds. To reproduce the original naming if the only difference is a missing `+`, verify whether setting `LOCALVERSION=+` produces the desired string and use the same setting consistently throughout configuration, compilation, module installation and packaging.

## 4. Compile and stage artifacts

The following commands assume the source directory is your current working directory. Keep the same configuration and release settings throughout the procedure.

```bash
make -j$(nproc)
make INSTALL_MOD_PATH="$PWD/modules" modules_install
make headers_install INSTALL_HDR_PATH="$PWD/headers"
make -C tools/perf NO_JEVENTS=1 NO_JVMTI=1 \
  NO_LIBTRACEEVENT=1 install DESTDIR="$PWD/perf" prefix=/
```

Reduce the number of parallel jobs if memory is limited. The headers exported here are UAPI headers, not a full external module development tree.

## 5. Package the WSL artifacts

```bash
release=$(make -s kernelrelease)
./Microsoft/scripts/gen_artifacts_vhdx.sh \
  "$PWD/modules" "$PWD/headers" "$PWD/perf" \
  "$release" modules.vhdx
```

This upstream script creates the WSL artifacts disk containing modules, exported headers and perf tooling. It will refuse to overwrite an existing output file.

The two runtime artifacts are `arch/x86/boot/bzImage` and `modules.vhdx`. Install them together following [README.md](README.md).

## 6. Verify

```bash
file arch/x86/boot/bzImage
qemu-img info modules.vhdx
./scripts/extract-ikconfig arch/x86/boot/bzImage > built-kernel.config
```

Check the extracted configuration and boot-test the resulting kernel with its matching VHDX. Confirm MPLS forwarding with actual labeled packets and verify dynamic module loading.

## Source and license

The release archive contains the tracked upstream source at the pinned commit, including the original build scripts and license notices. The matching `kernel.config` and this build guide accompany the binaries. Preserve the applicable upstream licenses and copyright notices if redistributing the kernel or bundled tooling. Do not distribute generated private signing keys or other private build material.
