# WEB01 NFS client

```bash
sudo dnf install nfs-utils -y
sudo mkdir -p /mnt/departments
sudo mount -t nfs4 file01.corp.test:/data/departments /mnt/departments
findmnt /mnt/departments
```

Persistent automount entry:

```fstab
file01.corp.test:/data/departments /mnt/departments nfs4 rw,_netdev,nofail,x-systemd.automount,x-systemd.mount-timeout=30 0 0
```

After editing `/etc/fstab`:

```bash
sudo systemctl daemon-reload
sudo umount /mnt/departments
sudo systemctl start mnt-departments.automount
ls /mnt/departments
findmnt /mnt/departments
```
