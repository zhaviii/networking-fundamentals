# DNS Commands Reference

## Query Commands

```bash
# Basic lookup
nslookup example.com

# Detailed lookup with dig
dig example.com

# Query specific record type
dig example.com A
dig example.com MX
dig example.com TXT
dig example.com NS

# Query specific DNS server
dig @8.8.8.8 example.com
dig @1.1.1.1 example.com

# Reverse lookup (IP to hostname)
dig -x 8.8.8.8

# Trace DNS delegation chain
dig +trace example.com
```

## Common DNS Issues

| Problem | Likely Cause | Fix |
|---------|-------------|-----|
| NXDOMAIN | Record doesn't exist | Check DNS record in registrar |
| Timeout | DNS server unreachable | Check /etc/resolv.conf |
| Wrong IP | Cached old record | Flush DNS cache |
| Slow resolution | Far DNS server | Change to 8.8.8.8 or 1.1.1.1 |
