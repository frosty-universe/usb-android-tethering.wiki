# Architecture

`usb-android-tethering` is a userspace USB network driver. It speaks the phone’s tethering protocol and presents the result to macOS as a real Ethernet interface.

## Data path

```
Phone ──USB──> libusb (async bulk) ──> RNDIS / CDC-NCM / CDC-ECM framing
                                                  │
                                                  ▼
                                          feth pair + BPF
                                                  │
                                                  ▼
                                       macOS network stack
```

- **USB side**: libusb asynchronous bulk transfers. RNDIS control and packet messages; CDC-NCM NTB16 framing; CDC-ECM raw Ethernet.
- **Interface side**: a `feth` pair (fake Ethernet) connected to BPF. Frames are read from and written to `/dev/bpf*`.
- **Network service**: a persistent SystemConfiguration entry named `USB Android Tethering`, so macOS runs its own DHCP client, DNS resolver and routing.

## Protocols

| Protocol | Status |
| --- | --- |
| RNDIS | Verified end to end on a Samsung phone. |
| CDC-NCM | Unit-tested. macOS native driver is preferred when it claims the interface. |
| CDC-ECM | Unit-tested. Same native-driver preference. |

Detection is by USB interface class, not a phone model list.

## VPN compatibility

The tool creates a wired-Ethernet interface, not a `utun` tunnel. VPN clients that ignore `utun` interfaces therefore treat it like any other physical adapter.

Only IPv4 and ARP are bridged. IPv6 is not carried, so an IPv6-capable VPN cannot leak IPv6 traffic over the tether.

## Lifecycle

- `launchd` starts the daemon at boot.
- A crash guard watches for daemon exit and removes stale `feth` interfaces.
- On unplug/replug, the daemon waits, re-probes and reconnects.

## Security

The daemon runs as root only for what needs root:

- Creating `feth` interfaces.
- Opening `/dev/bpf*`.
- Editing the SystemConfiguration preferences store.
- Installing the launchd daemon.

USB parsing is bounds-checked. Device-controlled strings are never passed to a shell. The optional `adb` helper runs as the logged-in console user, never as root.

For the full security model, see [SECURITY.md](https://github.com/frosty-universe/usb-android-tethering/blob/main/SECURITY.md).

## Performance

The data path avoids per-packet allocation and per-packet logging. RX transfers requeue on timeout, so an idle phone does not starve the ring. See [PERFORMANCE.md](https://github.com/frosty-universe/usb-android-tethering/blob/main/docs/PERFORMANCE.md) for measurements and methodology.
