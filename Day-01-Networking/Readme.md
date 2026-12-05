# Cyber Forensics Labs

Hands-on learning labs in network analysis, email forensics and IP tracing. All tests were run on my own system and accounts.

## Progress

| Day | Lab | Status |
|---|---|---|
| 1 | Wireshark traffic analysis | Done |
| 1 | Email header analysis | Done |
| 1 | WHOIS and ASN lookup | Done |
| 1 | VPN, DNS leak and Tor exit list checks | Done |

## Lab 1: Wireshark Traffic Analysis (4 Dec 2026)

**Tools:** Kali Linux (VirtualBox), Wireshark, dig, curl

| Filter | Finding |
|---|---|
| `arp` | Identified the gateway MAC address (masked) |
| `dns` | Client queried the local DNS server on UDP port 53. Answers: google.com → 142.250.182.110, example.com → 172.66.147.243 |
| `tcp.flags.syn == 1` | SYN and SYN-ACK between client and 172.66.147.243 on port 80. The final ACK is hidden by this filter because it has no SYN flag |
| `http` | `Host: example.com`, `User-Agent: curl/8.20.0` |

**Learning:** HTTP is readable in a capture. HTTPS encrypts content, but metadata such as IP, port and time stays visible.

## Lab 2: Email Header Analysis (4 Dec 2026)

Sample: a LinkedIn notification email.

| Field | Value |
|---|---|
| From | updates-noreply@linkedin.com |
| Return-Path domain | bounce.linkedin.com |
| Sending server | maile-ge.linkedin.com |
| Sending IP | 108.174.0.197 |
| Time | 4 Dec 2026, 06:37:56 PST (20:07:56 IST) |
| SPF / DKIM / DMARC | PASS / PASS (d=linkedin.com) / PASS |

**Conclusion:** Genuine. Authentication passed, domains match and the sending IP belongs to LinkedIn.
**Learning:** PASS alone does not mean safe. A look-alike domain can also pass all three checks.

## Lab 3: WHOIS and ASN Lookup (4 Dec 2026)

```bash
whois 108.174.0.197
whois -h whois.cymru.com " -v 108.174.0.197"
```

Result: LinkedIn Corporation, AS14413, announced prefix 108.174.0.0/24 (allocation 108.174.0.0/20).

## Lab 4: VPN, DNS Leak and Tor (5 Dec 2026)

| Check | Without VPN | With VPN |
|---|---|---|
| Public IP | 49.34.xxx.xxx | 185.185.50.92 |
| ASN | AS55836, Reliance Jio | AS49981, WorldStream |
| Location (IP geolocation) | Ahmedabad, India | Naaldwijk, Netherlands |

**DNS leak:** None observed. The resolvers shown (185.185.50.93, .97, .106, .120) were all on the WorldStream network, with no Jio resolver.

**Tor:** Downloaded the public exit node list with `curl -s https://check.torproject.org/torbulkexitlist` (1283 lines at the time of testing).

**Investigation path:** platform logs (VPN IP and time) → VPN provider (account and source IP, if logged) → ISP (subscriber details using IP, port and time), through proper legal process.
