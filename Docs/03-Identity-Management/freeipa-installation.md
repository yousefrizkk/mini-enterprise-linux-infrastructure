# FreeIPA Installation on IPA01

## Purpose

FreeIPA centralizes Linux identities and provides LDAP, Kerberos, integrated DNS, and a certificate authority.

## Lab values

- Server: `ipa01.corp.test`
- Domain: `corp.test`
- Realm: `CORP.TEST`
- Address: `192.168.20.10`

## Installation outline

1. Confirm hostname, static IP, resolver, and time.
2. Install FreeIPA server packages.
3. Run the interactive installer with integrated DNS.
4. Set DNS forwarder to `8.8.8.8` and forwarding policy to `only`.
5. Confirm all services are running.

The lab used the integrated DNS setup (`ipa-server-install --setup-dns`). The installer is interactive and asks for domain, realm, NetBIOS name, DNS forwarder, and administrator credentials.

## Verification

```bash
sudo ipactl status
kinit admin
klist
ipa ping
```

Do not put the administrator password or generated CA private material in Git.
