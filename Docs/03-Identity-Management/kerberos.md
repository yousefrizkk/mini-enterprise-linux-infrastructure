# Kerberos

The lab realm is `CORP.TEST`. Kerberos provides ticket-based authentication for the FreeIPA domain.

On IPA01, test the administrator principal:

```bash
kinit admin
klist
```

A successful `kinit` obtains a ticket-granting ticket. `klist` displays the cached ticket and its validity. Never publish ticket caches or keytabs.
