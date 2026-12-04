# Connectivity and DNS Tests

From each Linux server:

```bash
ip -br address
ip route
ping -c 3 192.168.20.10
ping -c 3 192.168.20.20
ping -c 3 192.168.20.30
getent hosts ipa01.corp.test
getent hosts file01.corp.test
getent hosts web01.corp.test
```

From Windows, query the lab DNS server explicitly:

```powershell
nslookup web01.corp.test 192.168.20.10
```

Expected address for WEB01: `192.168.20.30`.
