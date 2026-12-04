# Identity Tests

On FILE01 and WEB01:

```bash
systemctl is-active sssd
getent passwd ahmed
getent passwd sara
getent passwd ali
id ahmed
id sara
id ali
```

The expected supplementary department groups are:
- ahmed: `it`
- sara: `hr`
- ali: `finance`

The lab also tested interactive user login on both clients.
