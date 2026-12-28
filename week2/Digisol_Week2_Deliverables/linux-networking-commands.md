# Linux Networking Command Reference

| Command | Purpose | Example |
|---|---|---|
| `ip a` | Show interfaces and IP addresses | `ip a` |
| `ip route` | Show routes and default gateway | `ip route` |
| `ping` | Test reachability | `ping -c 4 1.1.1.1` |
| `traceroute` | Trace the route to a destination | `traceroute example.com` |
| `dig` | Query DNS | `dig example.com` |
| `curl` | Make an HTTP(S) request | `curl -I https://example.com` |
| `ss` | Show sockets and listening ports | `ss -tuln` |
| `tcpdump` | Capture packets | `sudo tcpdump -i any` |

Run network tests only against systems and networks you own or are authorised to examine.
