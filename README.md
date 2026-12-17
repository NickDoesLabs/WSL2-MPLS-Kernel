# WSL2 MPLS Kernel

An unofficial build of Microsoft's WSL2 Linux kernel with native MPLS forwarding and label encapsulation enabled, published by [Nick Does Labs](https://nickdoeslabs.com) for hands-on networking education.

## Overview

FRRouting implements the routing control plane, while the Linux kernel provides the packet forwarding data plane. This build enables MPLS functionality that was disabled in the stock WSL kernel configuration used for this project, allowing MPLS labs to run in containerlab on Windows.

### Build details

| Item | Value |
| --- | --- |
| Kernel release | `6.18.58.1-nickdoeslabs-WSL2+` |
| Architecture | x86-64 |
| Tested WSL version | `3.0.5.0` |
| Upstream commit | `a989171929bed4ea681be8d77333845ce1c1732a` |

Enabled configuration options:

```text
CONFIG_MPLS=y
CONFIG_MPLS_ROUTING=y
CONFIG_MPLS_IPTUNNEL=y
CONFIG_NET_MPLS_GSO=y
CONFIG_LWTUNNEL=y
```

## Download

Visit the [Releases](../../releases) page. Download both `bzImage` and `modules.vhdx` from the same release, along with `SHA256SUMS` for verification. The matching configuration, build information, source archive and build instructions are also provided.

## Installation

Use a recent x86-64 WSL2 installation. This release was tested on WSL 3.0.5.0; other versions and architectures have not been validated. Back up your current WSL configuration and save running workloads before proceeding.

1. Place `bzImage`, `modules.vhdx` and `SHA256SUMS` in `C:\WSL\MPLS`.
2. Verify the two binaries in PowerShell and compare the hashes with the corresponding lines in `SHA256SUMS`:

   ```powershell
   Get-FileHash C:\WSL\MPLS\bzImage -Algorithm SHA256
   Get-FileHash C:\WSL\MPLS\modules.vhdx -Algorithm SHA256
   ```

3. Open your Windows user profile's WSL configuration:

   ```powershell
   notepad "$env:USERPROFILE\.wslconfig"
   ```

   Create the file if necessary. Add the following entries under the existing `[wsl2]` section (or create the section if it does not exist). Preserve unrelated settings and ensure the file is not saved with a `.txt` extension.

   ```ini
   [wsl2]
   kernel=C:\\WSL\\MPLS\\bzImage
   kernelModules=C:\\WSL\\MPLS\\modules.vhdx
   ```

4. Shut down WSL and start it again. This stops all running WSL distributions and may interrupt Docker workloads.

   ```powershell
   wsl --shutdown
   wsl
   ```

5. Inside WSL, verify the running kernel and MPLS support:

   ```bash
   uname -r
   zcat /proc/config.gz | grep MPLS
   sysctl net.mpls.platform_labels
   ```

   The kernel release should be `6.18.58.1-nickdoeslabs-WSL2+`. A platform label count of zero is normal until it is configured.

## Using MPLS with FRRouting

Configure MPLS runtime settings inside each router's network namespace, using the actual core-facing interface names:

```bash
sysctl -w net.ipv4.ip_forward=1
sysctl -w net.mpls.platform_labels=100000
sysctl -w net.mpls.conf.eth1.input=1
sysctl -w net.mpls.conf.eth2.input=1
```

Run these with the necessary privileges. Apply the interface-specific settings after the interfaces exist. Start or restart FRR after saving its configuration if necessary. Configure an IGP and LDP, then verify the forwarding tables:

```bash
vtysh -c 'show mpls table'
ip -f mpls route show
ip route show | grep 'encap mpls'
tcpdump -ni eth1 mpls
```

Capture on an Ethernet interface carrying labeled traffic; penultimate hop popping may mean that other links carry ordinary IP instead.

## Testing

The initial build was boot-tested under WSL 3.0.5.0. MPLS forwarding was tested using a three-router containerlab topology running FRRouting, IS-IS and LDP. Dynamic module loading was checked using the `can` kernel module. These are lab tests, not comprehensive compatibility or security certification.

## Restore the default WSL kernel

Remove the `kernel` and `kernelModules` overrides from `.wslconfig` (or restore your previous settings), then run `wsl --shutdown` in PowerShell and reopen WSL.

## Build from source

See [BUILD.md](BUILD.md). The release includes the exact kernel configuration and corresponding upstream source archive.

## License and attribution

Based on [Microsoft's WSL2 Linux Kernel](https://github.com/microsoft/WSL2-Linux-Kernel/tree/a989171929bed4ea681be8d77333845ce1c1732a). The Linux kernel is distributed under GPL-2.0-only with the applicable Linux syscall exception; individual files and bundled tools retain their applicable upstream licenses. Copyright and license notices are included in the corresponding source archive (`COPYING`, `LICENSES/` and file-level notices). The upstream source code was not intentionally modified; the build configuration was customized to enable MPLS and set the local version suffix.

## Disclaimer

This is an experimental, independently published build for educational networking labs. It is not a Microsoft-supported kernel and is provided without warranty. Custom kernels are not automatically rebuilt with Microsoft's security updates. This release is not represented as the latest or as suitable for production or security-sensitive systems.
