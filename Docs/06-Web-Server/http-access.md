# HTTP Access and Firewall

WEB01 uses firewalld. The project allows HTTP from the lab subnet only.

```bash
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.20.0/24" service name="http" accept'
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

Test from the Windows host connected to VMnet9:

```bash
curl http://192.168.20.30/
```

The Windows host's VMnet9 adapter address in this lab was `192.168.20.1`.

The `web01.corp.test` DNS record resolves when querying IPA01:

```powershell
nslookup web01.corp.test 192.168.20.10
```

The Windows host's default DNS resolver was not changed, so the hostname did not resolve automatically through its default DNS configuration. Direct IP access was verified successfully.
