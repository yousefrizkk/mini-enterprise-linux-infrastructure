# Filesystem and Persistent Mount

The logical volume was formatted as ext4 and mounted at `/data`.

Example `/etc/fstab` entry:

```fstab
UUID=<actual-filesystem-uuid> /data ext4 defaults 0 2
```

Verify the entry before reboot:

```bash
sudo findmnt --verify --verbose
sudo mount -a
findmnt /data
df -hT /data
```

A reboot test confirmed that `/data` mounted persistently and stored data remained available.
