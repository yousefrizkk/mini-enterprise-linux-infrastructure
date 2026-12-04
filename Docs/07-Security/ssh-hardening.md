# SSH Hardening

## Goal

Prevent direct SSH login as root while preserving key-based administration through the normal admin account.

The lab set the effective SSH option to:

```sshconfig
PermitRootLogin no
```

On Rocky Linux, the setting was managed in an SSH drop-in file under `/etc/ssh/sshd_config.d/`. On FILE01, a local drop-in file was created at `/etc/ssh/sshd_config.d/00-local-hardening.conf`.

## Validate before reload

```bash
sudo sshd -t
sudo sshd -T | grep permitrootlogin
```

Expected effective value:

```text
permitrootlogin no
```

Reload the correct service for the distribution:

```bash
# Rocky Linux
sudo systemctl reload sshd

# Ubuntu
sudo systemctl reload ssh
```

The lab tested that direct root SSH login was denied and that the regular admin account could still connect using its SSH key.

Do not disable password authentication until key-based access has been tested from a separate client session. Never upload private keys.
