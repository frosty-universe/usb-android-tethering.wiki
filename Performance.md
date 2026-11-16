# Performance

## What limits throughput

For almost every user, the mobile network is the bottleneck, not this program. A USB 2.0 High-Speed link can carry roughly 35–40 MB/s of payload; the tests below ran at 1.5–3 MB/s because that is what the phone’s cellular connection delivered.

What the program controls is cost: CPU time per megabyte carried, and how often it wakes up when idle.

## Methodology

Run `scripts/bench.sh [label] [bytes]` against an online tether. It needs no root. It reads CPU time from `ps -o time=` and byte counters from `/var/run/usb-android-tethering.json`, sampled at the same instant.

The headline metric is CPU per MB carried. Background traffic (VPN keep-alives, other apps) is counted on both sides of the ratio, so it does not skew the result.

## Results

Environment: Apple silicon MacBook, macOS 26, Samsung phone (`04e8:6863`), a sing-box based VPN running over the tether.

| Metric | Result |
| --- | --- |
| CPU per MB carried | 37–42 ms (three runs) |
| CPU at 2.2 MB/s | 8.7–9.1 % of one core |
| CPU with background VPN traffic | 3.6–5.5 % |
| Memory (RSS) | ~7 MB |
| Round-trip time to phone | 2.9 ms average |
| Non-IPv4/ARP frames | Dropped in kernel (verified with `netstat -B`) |

## Design choices

- Async libusb bulk transfers with requeue on timeout.
- No per-packet allocation in the data path.
- No per-packet logging at info level or higher.
- Status file rewritten only when contents change.
- BPF kernel filter drops non-IPv4/ARP frames before they reach userspace.

## Running your own benchmark

```sh
scripts/bench.sh my-phone 30000000
```

Compare builds on the same machine, phone and traffic mix.
