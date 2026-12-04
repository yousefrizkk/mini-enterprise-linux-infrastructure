# Data Disk Partitioning

FILE01 used a separate data disk. In the lab, `/dev/sda` held the OS and `/dev/sdb` was the additional data disk.

Before any disk operation:

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
sudo wipefs -n /dev/<candidate-disk>
```

The lab created a GPT partition on the data disk. Device names can change; identify the correct disk before running destructive commands. Never partition the OS disk.
