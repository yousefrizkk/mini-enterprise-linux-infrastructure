# SSSD Client Integration

FILE01 and WEB01 were enrolled as FreeIPA clients. The client setup used the IPA server and domain, enabled home-directory creation, and fixed the primary group behavior.

General command pattern:

```bash
sudo ipa-client-install \
  --server=ipa01.corp.test \
  --domain=corp.test \
  --mkhomedir \
  --fixed-primary
```

Run interactively and provide the appropriate enrollment credentials. Do not place credentials in scripts or repository files.

Verify on each client:

```bash
systemctl status sssd
getent passwd ahmed
getent passwd sara
getent passwd ali
id ahmed
id sara
id ali
```

Test a user login only with the user's own authorized credentials. The lab confirmed that the central users could log in on both clients.
