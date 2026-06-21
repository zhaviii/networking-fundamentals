# Networking Quick Cheatsheet

## IP Ranges
- 10.0.0.0/8       — Private (Class A)
- 172.16.0.0/12    — Private (Class B)
- 192.168.0.0/16   — Private (Class C)
- 127.0.0.0/8      — Loopback
- 0.0.0.0/0        — Default route (all traffic)

## Common Ports
| Port | Protocol |
|------|---------|
| 22 | SSH |
| 23 | Telnet (insecure) |
| 25 | SMTP |
| 53 | DNS |
| 80 | HTTP |
| 443 | HTTPS |
| 3389 | RDP |
| 3306 | MySQL |
| 5432 | PostgreSQL |

## Firewall Rule Logic
```
DENY all by default
ALLOW only what is needed
LOG denied traffic
```
