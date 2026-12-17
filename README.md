# Home Network Readiness for HD and 4K Live Streaming: Quick-Reference Spec Sheet

A live stream is only as steady as the weakest link between the router and the screen. This sheet lists the numbers worth knowing, the router settings that matter, and a short diagnostic order to follow when playback drops. It is written for live TV over IPTV, where a pause is more noticeable than in on-demand video because there is no large buffer to hide it.

## 1. Bandwidth per stream

| Picture quality | Typical sustained bitrate | Recommended headroom per stream |
|---|---|---|
| SD | 2–4 Mbps | 5 Mbps |
| HD (720p) | 4–6 Mbps | 8 Mbps |
| Full HD (1080p) | 6–10 Mbps | 16 Mbps |
| 4K / UHD | 15–25 Mbps | 25–35 Mbps |

Headroom matters because household traffic (video calls, cloud backups, game updates) shares the same line. For two 4K screens at once, plan for roughly double the 4K figure.

Reference figures used by device guides, for example the network notes in the [Android TV setup documentation on flixato.com](https://flixato.com/iptv-on-android-tv/), put Full HD around 16 Mbps and 4K around 25 Mbps measured at the device.

## 2. Connection type

| Connection | Stability | Latency / jitter | Notes |
|---|---|---|---|
| Ethernet cable | Highest | Lowest | Best choice for a main TV or streaming box |
| 5 GHz Wi-Fi | High when close to the router | Low–medium | Good for nearby rooms; weaker through thick walls |
| 6 GHz Wi-Fi (Wi-Fi 6E/7) | High, less crowded | Low | Only if both router and device support it |
| 2.4 GHz Wi-Fi | Medium | Medium–high | Long range but congested; fine for SD/HD, weak for 4K |
| Powerline adapters | Varies with wiring | Medium | Useful fallback where cabling is impossible |
| Mobile hotspot | Variable | Variable | Depends on signal and data limits |

Many streaming sticks and smart TVs have 100 Mbps Ethernet ports. That is far above 4K bitrates, so it is not a bottleneck for streaming.

## 3. Router and settings checklist

| Check | Target | Where to look (typical) |
|---|---|---|
| Firmware | Up to date | Router app or admin page → Firmware / Update |
| Band steering / separate SSIDs | TV on 5 GHz | Wireless settings → band names |
| Channel congestion on 5 GHz | Auto, or a DFS-free channel if dropouts occur | Wireless settings → Channel |
| QoS / traffic prioritisation | Optional: prioritise the streaming device | QoS / Traffic Manager |
| DNS resolver | A resolver that responds quickly and reliably | Internet / WAN → DNS |
| IPv6 | Either on or off is fine; test if streams fail only on some channels | Internet / WAN → IPv6 |
| Guest network | Streaming devices on the main network | Guest network settings |
| Router uptime | Restart if uptime is months long and issues are frequent | Status page |

## 4. Device-side checks

- [ ] Speed test run **on the TV or streaming device**, not only on a phone
- [ ] Device software updated
- [ ] At least 1 GB free storage for the channel list, guide database and cache
- [ ] Date, time and time zone set automatically
- [ ] VPN off while diagnosing, so the route is simple
- [ ] Only one device using the same login at a time, unless the plan allows more screens

## 5. HDMI and audio chain

| Item | Recommendation |
|---|---|
| HDMI cable for 4K HDR | Premium High Speed / Ultra High Speed certified cable |
| TV HDMI input mode | Enhanced / deep colour enabled for the port used by a streaming box |
| Audio output | PCM for TV speakers; passthrough (Bitstream) for a soundbar or AV receiver that decodes Dolby Digital / E-AC-3 |
| Lip-sync issues | Check audio delay on both the player and the soundbar |
| ARC / eARC | Use the TV's ARC/eARC port for the soundbar; enable eARC for higher-quality formats |

## 6. Diagnostic order when playback drops

1. Note the time, channel and device.
2. Test the same channel on a second device on the same network.
3. If only one device fails, check its connection type and switch it to Ethernet or 5 GHz.
4. If all devices fail at the same time, test the line speed at the router and pause other heavy traffic.
5. If all devices fail only at peak hours, collect timestamps and contact support.

## 7. Related device references

- [Setup guides for every device](https://flixato.com/iptv-setup/)
- [MAG box portal setup](https://flixato.com/mag-box-iptv-setup/)

## Licence

Text released under CC BY 4.0.


























































