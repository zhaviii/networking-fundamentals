# Network Troubleshooting Methodology

## The OSI Model Approach (Bottom-Up)

Always troubleshoot from Layer 1 upward:

| Layer | What to Check | Tools |
|-------|---------------|-------|
| 1 - Physical | Cable, NIC, lights | Visual inspection |
| 2 - Data Link | MAC, ARP, switch port | arp -a, switch logs |
| 3 - Network | IP, routing, ping | ping, traceroute, route |
| 4 - Transport | Ports, firewall | netstat, ss, nmap |
| 5-7 - Application | DNS, HTTP, service | dig, curl, browser |

## Step-by-Step Process

1. **Define the problem** — What exactly is not working?
2. **Gather information** — When did it start? What changed?
3. **Consider possible causes** — Layer by layer
4. **Create action plan** — Most likely cause first
5. **Implement fix** — One change at a time
6. **Test result** — Did it fix it?
7. **Document** — Record what worked and why
