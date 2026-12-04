# Chrony Configuration

IPA01 acts as the lab time source. Its Chrony configuration includes:

```conf
allow 192.168.20.0/24
```

FILE01 and WEB01 use IPA01 as their server source. Example:

```conf
server 192.168.20.10 iburst
```

On WEB01 the hostname may also be used:

```conf
server ipa01.corp.test iburst
```

Check synchronization:

```bash
chronyc sources -v
chronyc tracking
```

The selected source should be marked with `^*`.
