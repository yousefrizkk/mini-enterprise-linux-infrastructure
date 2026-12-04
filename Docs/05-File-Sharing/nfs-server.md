# NFS Server on FILE01

FILE01 exports the departmental directory to WEB01.

`/etc/exports` entry:

```exports
/data/departments 192.168.20.30(rw,sync,no_subtree_check,root_squash)
```

Apply and inspect:

```bash
sudo exportfs -ra
sudo exportfs -v
sudo systemctl status nfs-server
```

The lab used NFSv4.2. `root_squash` maps remote root requests to an unprivileged identity, reducing remote root privileges on the export.
