# NFS Tests

On FILE01:

```bash
sudo exportfs -v
```

On WEB01:

```bash
showmount -e file01.corp.test
findmnt /mnt/departments
df -hT /mnt/departments
ls /mnt/departments
```

Test as each central user:
- User can create/read a file in their own department.
- User cannot access another department's directory.

The lab confirmed successful NFSv4.2 mounting, automount after reboot, and department-level access restrictions.
