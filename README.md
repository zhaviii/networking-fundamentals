# 🌐 Networking Fundamentals

> Hands-on networking labs, configuration examples, and study notes covering DNS, DHCP, routing, firewalls, and troubleshooting.

![Networking](https://img.shields.io/badge/Networking-005C84?style=flat)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat&logo=wireshark&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)

---

## 📌 Purpose

Real-world networking knowledge documented from:
- University lab sessions (Wireshark, nmap, ping, traceroute)
- Professional experience configuring routers and firewalls
- Self-study and home lab practice

---

## 📁 Folder Structure

```
networking-fundamentals/
├── ip-addressing/          # IP classes, subnetting, CIDR
├── dns/                    # DNS theory, records, dig/nslookup commands
├── dhcp/                   # DHCP configuration and troubleshooting
├── routing/                # Static and dynamic routing concepts
├── switching/              # VLANs, STP, trunking
├── firewall/               # Firewall rules, policies, Kerio Control notes
├── vpn/                    # VPN types, tunnel setup concepts
├── troubleshooting/        # Methodology + common tools
├── wireshark-labs/         # Packet capture analysis exercises
└── cheatsheets/            # Quick reference cards
```

---

## 🧰 Tools Used

| Tool | Purpose |
|------|---------|
| Wireshark | Packet capture and analysis |
| nmap | Network scanning |
| ping / traceroute | Connectivity testing |
| dig / nslookup | DNS querying |
| netstat / ss | Connection monitoring |
| iperf3 | Bandwidth testing |

---

## 📚 Quick Reference

### Essential Troubleshooting Commands

```bash
# Test connectivity
ping 8.8.8.8
ping -c 4 google.com

# Trace network path
traceroute google.com          # Linux
tracert google.com             # Windows

# DNS lookup
nslookup google.com
dig google.com
dig google.com MX              # Mail records
dig @8.8.8.8 google.com        # Query specific DNS server

# Port scanning
nmap -sV 192.168.1.1           # Service version scan
nmap -p 22,80,443 192.168.1.0/24  # Scan specific ports

# View connections
ss -tulnp                      # Linux: listening ports
netstat -ano                   # Windows: all connections
```

### Subnetting Quick Reference

| CIDR | Subnet Mask | Hosts |
|------|-------------|-------|
| /24 | 255.255.255.0 | 254 |
| /25 | 255.255.255.128 | 126 |
| /26 | 255.255.255.192 | 62 |
| /27 | 255.255.255.224 | 30 |
| /28 | 255.255.255.240 | 14 |
| /30 | 255.255.255.252 | 2 |

### Common DNS Record Types

| Record | Purpose | Example |
|--------|---------|---------|
| A | IPv4 address | example.com → 93.184.216.34 |
| AAAA | IPv6 address | example.com → 2606:... |
| CNAME | Alias | www → example.com |
| MX | Mail server | example.com mail.example.com |
| TXT | Text/SPF/DKIM | Verification records |
| NS | Name servers | example.com ns1.host.com |
| PTR | Reverse DNS | IP → hostname |

---

## ✅ Lab Checklist

- [x] Configure DNS records for a live domain
- [x] Analyze packets with Wireshark
- [x] Perform network scans with nmap
- [x] Configure router firewall rules
- [x] Troubleshoot with ping/traceroute
- [ ] Set up a DHCP server on Linux
- [ ] Configure VLANs on a managed switch
- [ ] Build a site-to-site VPN

---

## 🔮 Future Plans

- Add GNS3 / Packet Tracer lab files
- Document VLAN configuration
- Add VPN tunnel setup guides
- Create subnetting practice exercises with solutions
