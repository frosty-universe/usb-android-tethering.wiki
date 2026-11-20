# Compatibility

## macOS

| Release | Latest | Notes |
| --- | --- | --- |
| macOS 27 Golden Gate | 27.2.1 | Apple silicon only. Builds and tests verified on 27.2. |
| macOS 26 Tahoe | 26.7.3 | End-to-end verified with a Samsung phone. Last release for Intel Macs. |
| macOS 15 Sequoia | 15.8.3 | Supported. |
| macOS 14 Sonoma | 14.8.9 | Supported. |
| macOS 11 Big Sur to 13 Ventura | — | Expected to work; deployment target is macOS 11. |

## CPU

- **Apple silicon**: M1, M2, M3, M4, M5, M6 (and Pro/Max/Ultra variants), plus the A18 Pro MacBook Neo.
- **Intel**: the four models listed above for macOS 26.

Releases attach no executable. Homebrew and `install.sh` build natively for the current Mac.

## Phones and protocols

| Protocol | Handled by | Evidence |
| --- | --- | --- |
| Android RNDIS | This tool | Verified end to end on Samsung. |
| Android CDC-NCM | macOS native driver, or this tool | Native path works; userspace fallback is unit-tested. |
| CDC-ECM | macOS native driver, or this tool | Unit-tested. |
| iPhone / iPad | macOS Personal Hotspot | Not driven by this tool. |

Detection is by USB interface class, not model. A phone does not need to be listed to work.

## VPN behavior

The tool creates a real wired-Ethernet network service. VPN clients that ignore `utun` tunnels therefore work over it. Only IPv4 and ARP are bridged; IPv6 is intentionally excluded.

## Comparison with TetherKit

[TetherKit](https://github.com/XiaoMiku01/TetherKit) is the closest alternative: also a userspace RNDIS driver on `feth` + BPF with libusb, no kext. Differences:

| | TetherKit | usb-android-tethering |
| --- | --- | --- |
| Protocols | RNDIS only | RNDIS, CDC-NCM, CDC-ECM |
| Network service | Temporary `ipconfig set` service | Persistent SystemConfiguration service |
| Routing | Manual default-route change | macOS ranks it as a normal adapter |
| Lifecycle | App or helper must be started | launchd daemon starts at boot |
| Interface | GUI + CLI | CLI only |
| macOS floor | 14 (GUI), 13.3 (CLI) | 11 |
| Distribution | Source build; arm64 unsigned releases | Homebrew or source build; no executable asset |
| License | MIT | MIT or Apache-2.0 |

Neither project has published a head-to-head throughput test on the same phone and link. This project makes no claim about relative speed.

## Sources

- [Apple security releases](https://support.apple.com/en-us/100100)
- [macOS 27 compatibility](https://support.apple.com/en-us/127255)
- [TetherKit repository](https://github.com/XiaoMiku01/TetherKit)
