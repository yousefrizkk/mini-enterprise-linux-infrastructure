# Department directory permissions

```bash
sudo mkdir -p /data/departments/{it,hr,finance}
sudo chown root:it /data/departments/it
sudo chown root:hr /data/departments/hr
sudo chown root:finance /data/departments/finance
sudo chmod 2770 /data/departments/{it,hr,finance}
```

Set default ACLs so new files inherit group write access and no access for others:

```bash
sudo setfacl -d -m u::rwx,g::rwx,o::--- /data/departments/it
sudo setfacl -d -m u::rwx,g::rwx,o::--- /data/departments/hr
sudo setfacl -d -m u::rwx,g::rwx,o::--- /data/departments/finance
```

Inspect:

```bash
getfacl /data/departments/it
ls -ld /data/departments/*
```

Default ACLs affect newly created files and directories; they do not retroactively change existing files.
