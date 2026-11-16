# FAQ

## Is this a kernel extension?

No. It is a userspace Rust program using libusb, BPF and macOS `feth`. No kext, no DriverKit extension, no SIP change.

## Why does it work with VPN clients?

It creates a real wired-Ethernet network service, not a `utun` tunnel. VPN clients that ignore `utun` interfaces therefore treat it like any physical adapter.

## Does it support every Android phone?

Detection is class-based, not model-based. Phones exposing RNDIS, CDC-NCM or CDC-ECM can be handled, subject to the phone’s descriptors and macOS native-driver ownership.

## Why IPv4 only?

The bridge carries IPv4 and ARP only. IPv6 is intentionally excluded so an IPv4-only VPN cannot be bypassed by IPv6 traffic.

## What happens when I unplug the phone?

The daemon waits, re-probes on replug and reconnects. Stale interfaces are cleaned up by the crash guard.

## What happens when the Mac sleeps?

The daemon wakes with macOS. If the phone disconnected during sleep, it reconnects when the phone is back.

## How do I uninstall completely?

```sh
sudo usb-android-tethering uninstall --purge
```

Or with the one-liner:

```sh
curl -fsSL https://raw.githubusercontent.com/frosty-universe/usb-android-tethering/main/install.sh | sh -s -- --uninstall
```

## Is it safe to run as root?

Only the parts that need root run as root: creating `feth`, opening BPF, editing the network service, installing launchd. USB parsing is bounds-checked, device strings are never passed to a shell, and `adb` runs as the console user.

## Does it change my DNS or firewall?

macOS installs DNS and routes via its own DHCP client, the same as for any Ethernet adapter. No firewall rules are changed.

## Why does it ask for my password?

Root is needed to create the network interface, open BPF and install the background service.

## Do I need USB debugging or adb?

No. Optional: if USB debugging is on and a trusted `adb` is installed, the tool can switch tethering on automatically. Otherwise, enable it manually on the phone.

## Where are the logs?

- Foreground: stderr.
- Background: `/var/log/usb-android-tethering.log`.
