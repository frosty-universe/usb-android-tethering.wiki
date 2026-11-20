# Operations

## Status

```sh
usb-android-tethering status
```

Shows the daemon state, primary interface, IP address and device details.

```sh
usb-android-tethering status --json
```

Machine-readable output for scripts. When no phone is connected, `running` is `null` and `tethering_devices` is empty.

## Devices

```sh
usb-android-tethering devices
usb-android-tethering devices --json
```

Lists attached phones with supported USB network interfaces. If tethering is off, the tool prints a hint rather than treating the phone as missing.

## Probe

Test the USB handshake and DHCP without changing persistent network settings:

```sh
sudo usb-android-tethering probe -vv
```

Probe does not write the status file, so a running daemon’s state is not overwritten.

## Logs

- Foreground (`run`, `probe`): stderr, with `-v` for debug and `-vv` for trace.
- Background daemon: `/var/log/usb-android-tethering.log`.
- Format: plain text lines, one per record, with timestamps and levels.
- Rotation: moved to `.log.1` at 5 MB.

No traffic contents are logged.

## Daemon lifecycle

| Command | Effect |
| --- | --- |
| `sudo usb-android-tethering install` | Install the root-owned daemon at `/Library/PrivilegedHelperTools`, write the launchd plist, and create the network service. |
| `sudo usb-android-tethering uninstall --purge` | Remove daemon, binary, plist and network service. |
| `sudo usb-android-tethering cleanup` | Remove leftover `feth` interfaces and service after a crash. |

## Performance

See [PERFORMANCE.md](https://github.com/frosty-universe/usb-android-tethering/blob/main/docs/PERFORMANCE.md) for methodology. Measured on a Samsung phone over USB 2.0: ~1.5–3 MB/s, bounded by the phone’s cellular link, not the driver.

## Homebrew upgrades

```sh
brew update && brew upgrade
```

The formula builds from the new tag’s source. Until a `TAP_TOKEN` secret is configured in the main repo, update the tap manually after each release (see [HOMEBREW.md](https://github.com/frosty-universe/usb-android-tethering/blob/main/docs/HOMEBREW.md)).
