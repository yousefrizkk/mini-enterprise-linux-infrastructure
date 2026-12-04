# LVM Configuration on FILE01

The data disk was configured as:

- Partition: `/dev/sdb1`
- Physical volume: `/dev/sdb1`
- Volume group: `vg_data`
- Logical volume: `lv_data`
- Filesystem: ext4
- Mount point: `/data`

Command sequence used in the lab:

```bash
sudo pvcreate /dev/sdb1
sudo vgcreate vg_data /dev/sdb1
sudo lvcreate -n lv_data -l 100%FREE vg_data
sudo mkfs.ext4 /dev/vg_data/lv_data
sudo mkdir -p /data
sudo blkid /dev/vg_data/lv_data
```

Use the actual UUID from `blkid` in `/etc/fstab`. Verify with `mount -a`, `findmnt /data`, and `df -hT /data`.
