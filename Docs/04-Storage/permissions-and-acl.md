# Department Permissions and ACLs

Create directories:

```bash
sudo mkdir -p /data/departments/{it,hr,finance}
```

Assign group ownership and SGID permissions:

```bash
sudo chown root:it /data/departments/it
sudo chown root:hr /data/departments/hr
sudo chown root:finance /data/departments/finance
sudo chmod 2770 /data/departments/{it,hr,finance}
```

Set default ACLs:

```bash
sudo setfacl -d -m u::rwx,g::rwx,o::--- /data/departments/it
sudo setfacl -d -m u::rwx,g::rwx,o::--- /data/departments/hr
sudo setfacl -d -m u::rwx,g::rwx,o::--- /data/departments/finance
```

Inspect:

```bash
getfacl /data/departments/it
getfacl /data/departments/hr
getfacl /data/departments/finance
```

The lab verified that each department user could access their own directory and was denied access to the other departments.
