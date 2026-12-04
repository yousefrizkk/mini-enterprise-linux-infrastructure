# NFS Client on WEB01

Install client utilities and create the mount point:

```bash
sudo dnf install nfs-utils -y
sudo mkdir -p /mnt/departments
```

Test a manual mount:

```bash
sudo mount -t nfs4 file01.corp.test:/data/departments /mnt/departments
findmnt /mnt/departments
```

Persistent automount entry in `/etc/fstab`:

```fstab
file01.corp.test:/data/departments /mnt/departments nfs4 rw,_netdev,nofail,x-systemd.automount,x-systemd.mount-timeout=30 0 0
```

Reload systemd and activate the automount:

```bash
sudo systemctl daemon-reload
sudo umount /mnt/departments
sudo systemctl start mnt-departments.automount
ls /mnt/departments
findmnt /mnt/departments
```

The lab verified that the automount survived a WEB01 reboot.
