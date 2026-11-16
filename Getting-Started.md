# Getting started

Connect an Android phone to a Mac over USB and get online as a wired Ethernet adapter.

## Requirements

- macOS 11 or later (Apple silicon or Intel).
- An Android phone with a USB data cable.
- USB tethering enabled on the phone.

## Install

```sh
curl -fsSL https://raw.githubusercontent.com/frosty-universe/usb-android-tethering/main/install.sh | sh
```

The installer downloads the universal release, verifies its SHA-256 checksum, and runs `sudo usb-android-tethering install`. Enter your password once. The daemon starts at boot and connects whenever the phone tethers.

### Homebrew

```sh
brew install frosty-universe/usb-android-tethering/usb-android-tethering
sudo usb-android-tethering install
```

The tap is live: [frosty-universe/homebrew-usb-android-tethering](https://github.com/frosty-universe/homebrew-usb-android-tethering). The formula builds from the tagged source.

## Connect

1. Plug in the phone with a USB **data** cable (charge-only cables will not work).
2. On the phone, turn on **USB tethering**:
   - Samsung: Settings → Connections → Mobile Hotspot and Tethering.
   - Pixel: Settings → Network & internet → Hotspot & tethering.
   - Other phones: search Settings for “USB tethering”.
3. Check the connection:

```sh
usb-android-tethering status
```

You should see the adapter `feth7070`, an address from the phone’s DHCP server, and the primary network switching to it.

## Verify

```sh
usb-android-tethering devices
usb-android-tethering status --json
```

## Uninstall

```sh
sudo usb-android-tethering uninstall --purge
```

Or, if you installed with the one-liner:

```sh
curl -fsSL https://raw.githubusercontent.com/frosty-universe/usb-android-tethering/main/install.sh | sh -s -- --uninstall
```

Both remove the daemon, the network service and the `feth` interfaces.

## What to read next

- [Operations](Operations) — status, logs, probe and cleanup.
- [Troubleshooting](Troubleshooting) — common problems and fixes.
- [Architecture](Architecture) — how the driver works.
- [Compatibility](Compatibility) — protocols, macOS versions and VPN behavior.
