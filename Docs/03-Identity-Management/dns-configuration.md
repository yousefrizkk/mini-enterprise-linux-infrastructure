# FreeIPA DNS

IPA01 hosts the `corp.test` DNS zone.

Expected A records:

| Name | Address |
|---|---|
| ipa01.corp.test | 192.168.20.10 |
| file01.corp.test | 192.168.20.20 |
| web01.corp.test | 192.168.20.30 |

Useful commands:

```bash
ipa dnsrecord-show corp.test ipa01
ipa dnsrecord-show corp.test file01
ipa dnsrecord-show corp.test web01
getent hosts file01.corp.test
getent hosts web01.corp.test
```

From a Windows client, query IPA01 explicitly:

```powershell
nslookup web01.corp.test 192.168.20.10
```

A client using a different DNS resolver will not automatically know the private `corp.test` zone.
