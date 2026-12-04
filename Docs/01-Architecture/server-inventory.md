# Server Inventory

| Host | OS | Address | Services |
|---|---|---|---|
| IPA01 | Rocky Linux 9 Minimal | 192.168.20.10/24 | FreeIPA, DNS, LDAP, Kerberos, CA, Chrony |
| FILE01 | Ubuntu Server | 192.168.20.20/24 | SSSD, LVM, ext4, ACL, NFS server |
| WEB01 | Rocky Linux 9 Minimal | 192.168.20.30/24 | SSSD, NFS client, Nginx |

## Shared settings

- Domain: `corp.test`
- Kerberos realm: `CORP.TEST`
- Gateway: `192.168.20.2`
- DNS server: `192.168.20.10`
- Time source for FILE01 and WEB01: IPA01
- Department groups: `it`, `hr`, `finance`
