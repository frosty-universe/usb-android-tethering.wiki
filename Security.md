# Security

## What runs as root

| Action | Why root is needed |
| --- | --- |
| Creating `feth` interfaces and opening `/dev/bpf*` | Kernel network configuration |
| Editing the network service (`scutil --prefs`) | System network preferences |
| Installing the launchd daemon and binary | System locations |

The daemon opens no network sockets and listens on nothing. It exchanges frames only with the phone (USB) and the local kernel (BPF).

## Trust boundaries

| Input | Trust | Handling |
| --- | --- | --- |
| USB data from the phone | Untrusted | Bounds-checked parsing, no panics on malformed input |
| Frames from macOS on the virtual NIC | Trusted (local kernel) | Filtered to IPv4 and ARP |
| Command-line arguments | Local user | Parsed by clap; system-changing commands require root |
| Values pasted into `scutil` scripts | Semi-trusted (system configuration) | Validated against a fixed character set, refused if unexpected |
| `adb` binary | User-writable location | Never executed as root; runs as the console user |

## Installer

`install.sh` downloads the release archive and `SHA256SUMS` from the same GitHub release, verifies the archive’s SHA-256, extracts only the binary, runs it once with `--version`, and only then calls `sudo install`. Any failed step aborts before anything is installed.

The archive is not signed by Apple; the checksum protects against a corrupted or mismatched download, not against a compromised release.

## Files

| Path | Owner / mode |
| --- | --- |
| `/usr/local/bin/usb-android-tethering` | root:wheel 0755 |
| `/Library/LaunchDaemons/com.usb-android-tethering.plist` | root, 0644 |
| `/var/run/usb-android-tethering.json` | root, 0644 (status only, no secrets) |
| `/var/log/usb-android-tethering.log` | root, 0644 (no traffic contents) |

## Network exposure

- Only IPv4 and ARP cross the bridge, so IPv6 cannot bypass an IPv4 VPN.
- The phone routes your traffic, like any hotspot. Treat the phone and carrier as you would any network operator.

## Reporting a vulnerability

Please do not open a public issue for security problems. Use [GitHub private vulnerability reporting](https://github.com/frosty-universe/usb-android-tethering/security/advisories/new).

You can expect an acknowledgement within 5 days and a first assessment within 14 days.

For the full policy, see [SECURITY.md](https://github.com/frosty-universe/usb-android-tethering/blob/main/SECURITY.md).
