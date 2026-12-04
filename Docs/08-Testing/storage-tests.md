# Storage Tests

On FILE01:

```bash
lsblk
pvs
vgs
lvs
findmnt /data
df -hT /data
sudo findmnt --verify --verbose
getfacl /data/departments/it
getfacl /data/departments/hr
getfacl /data/departments/finance
```

Confirm the data logical volume is mounted at `/data`, the mount persists, and each department directory has the expected ownership, SGID bit, and default ACL.
