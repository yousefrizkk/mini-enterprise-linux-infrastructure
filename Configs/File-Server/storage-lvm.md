# FILE01 storage reference

The lab used a separate data disk. The OS disk was `/dev/sda`; the data disk was `/dev/sdb`.

```bash
lsblk
sudo wipefs -n /dev/sdb
sudo parted /dev/sdb --script mklabel gpt
sudo parted /dev/sdb --script mkpart primary 1MiB 100%
sudo pvcreate /dev/sdb1
sudo vgcreate vg_data /dev/sdb1
sudo lvcreate -n lv_data -l 100%FREE vg_data
sudo mkfs.ext4 /dev/vg_data/lv_data
sudo mkdir -p /data
sudo blkid /dev/vg_data/lv_data
```

Add the returned filesystem UUID to `/etc/fstab`, then verify:

```bash
sudo mount -a
findmnt /data
df -hT /data
```

**Safety:** Never assume the data disk is `/dev/sdb` on another machine. Identify the disk with `lsblk` and verify its contents before partitioning.
