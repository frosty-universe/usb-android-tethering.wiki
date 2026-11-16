# usb-android-tethering

Android USB tethering for macOS, presented as a real Ethernet adapter.

No kernel extension. No SIP change. VPN-friendly by design.

## Start here

1. [Install and connect](Getting-Started)
2. [Operate the daemon](Operations)
3. [Troubleshoot](Troubleshooting)
4. [Read the architecture](Architecture)

## What it supports

| Area | Support |
| --- | --- |
| macOS | 11 Big Sur and newer |
| CPU | Apple silicon and Intel |
| USB protocols | RNDIS, CDC-NCM, CDC-ECM |
| Network | IPv4 and ARP; IPv6 intentionally excluded |
| VPNs | Real wired-Ethernet service, not `utun` |
| License | MIT OR Apache-2.0 |

Detection is interface-class based, not model based. A phone does not need to be on a maintained model list; it needs a supported USB network interface.

## Why this project

macOS does not provide an RNDIS driver. HoRNDIS solves that with a kernel extension, which is a poor fit for current macOS and Apple silicon. This project keeps the driver in userspace:

- `libusb` handles USB control and bulk transfers.
- `feth` and BPF carry Ethernet frames on macOS.
- SystemConfiguration provides a persistent `USB Android Tethering` network service.
- `launchd` starts the daemon and reconnects after unplug/replug.

## Project links

- [Source code](https://github.com/frosty-universe/usb-android-tethering)
- [Releases](https://github.com/frosty-universe/usb-android-tethering/releases)
- [Website](https://frosty-universe.github.io/usb-android-tethering/)
- [Homebrew tap](https://github.com/frosty-universe/homebrew-usb-android-tethering)
- [Security policy](https://github.com/frosty-universe/usb-android-tethering/blob/main/SECURITY.md)

Not affiliated with Apple, Google or any phone manufacturer.
