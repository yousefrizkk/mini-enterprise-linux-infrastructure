# IPA01 identity configuration reference

## Environment
- Host: `ipa01.corp.test`
- Address: `192.168.20.10`
- DNS domain: `corp.test`
- Kerberos realm: `CORP.TEST`
- FreeIPA integrated DNS and CA enabled.

## Groups and users

| Group | User |
|---|---|
| `it` | `ahmed` |
| `hr` | `sara` |
| `finance` | `ali` |

The users were created centrally in FreeIPA and assigned to their department groups.

## Useful administration commands

```bash
sudo ipactl status
kinit admin
klist
ipa ping
ipa user-find
ipa group-find
ipa dnsrecord-show corp.test web01
```

Do not store the FreeIPA admin password, `/root/cacert.p12`, private keys, or keytabs in this repository.
