# Troubleshooting

## No phone found

Run `usb-android-tethering devices`. If the list is empty:

- Use a USB **data** cable, not a charge-only cable.
- Turn on USB tethering on the phone.
- Try another USB port.

## Access denied when claiming the interface

Another driver owns the phone’s USB interface. Common causes:

- An old HoRNDIS install.
- A leftover DroidTether daemon.
- macOS’s own CDC-NCM/ECM driver claimed it first (this tool respects that and does not detach it).

Remove the old driver, unplug the phone, reconnect it and retry.

## Online, but no internet

Check `usb-android-tethering status --json`:

- Is `running` true?
- Is the address link-local (`169.254.x.x`)? If so, DHCP failed; the tool retries automatically.
- Does the phone have mobile data?

## VPN ignores the tether

Make sure the connection is presented as the persistent `USB Android Tethering` network service, not a temporary `ipconfig` service. The tool creates the service via `scutil --prefs`; VPN clients should see it as wired Ethernet.

If the VPN still does not route traffic, check its own configuration for the default route.

## Leftover interfaces after a crash

```sh
sudo usb-android-tethering cleanup
```

The daemon’s crash guard also removes stale `feth7070`/`feth7071` interfaces on the next start.

## macOS compatibility

- macOS 11 or later.
- Apple silicon (M1 through M6, plus the A18 Pro MacBook Neo).
- Intel Macs that support macOS 26 Tahoe: MacBook Pro 16-inch (2019), MacBook Pro 13-inch (2020, four Thunderbolt ports), iMac (2020), Mac Pro (2019).

Version numbers are verified against [Apple’s security releases page](https://support.apple.com/en-us/100100).

## Still stuck?

Open an issue on [GitHub](https://github.com/frosty-universe/usb-android-tethering/issues) with the output of:

```sh
usb-android-tethering devices --json
usb-android-tethering status --json
```

and the last 50 lines of `/var/log/usb-android-tethering.log`.
