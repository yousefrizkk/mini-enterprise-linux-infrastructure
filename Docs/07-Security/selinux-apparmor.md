# SELinux and AppArmor Review

Rocky Linux uses SELinux. Ubuntu commonly uses AppArmor.

## Rocky Linux: IPA01 and WEB01

```bash
getenforce
sestatus
```

The goal for this project was to verify SELinux status and avoid unnecessary policy changes. If a service fails, investigate AVC denials and file contexts before changing policy.

Optional diagnostic commands:

```bash
sudo ausearch -m AVC -ts recent
ls -Z /usr/share/nginx/html
```

## Ubuntu: FILE01

```bash
sudo aa-status
```

If `aa-status` is unavailable, check whether AppArmor tools/package are installed before drawing conclusions.

This project did not include a deep SELinux policy customization or AppArmor profile development phase.
