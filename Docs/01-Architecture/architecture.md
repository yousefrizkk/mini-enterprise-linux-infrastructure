# Architecture

## Overview

The lab is a three-node Linux environment on VMware VMnet9. IPA01 is the identity and DNS authority. FILE01 stores department data and exports it over NFS. WEB01 mounts that export and hosts the Nginx website.

```text
                    Windows Host
                 Admin / Test Client
                    192.168.20.1
                          |
                 VMware VMnet9 NAT
                  192.168.20.0/24
                          |
       +------------------+------------------+
       |                  |                  |
   IPA01                FILE01              WEB01
   .20.10               .20.20              .20.30
   FreeIPA              NFS Server          NFS Client
   DNS / Kerberos       LVM / ext4          Nginx / HTTP
   LDAP / CA            Department Data    SSSD
       |                  |                  |
       +------ Identity / DNS / Time --------+
                          |
                  NFS: /data/departments
                    FILE01 -> WEB01
```

## Service relationships

- FILE01 and WEB01 use IPA01 for DNS and centralized identity.
- FILE01 and WEB01 synchronize time from IPA01.
- WEB01 mounts `/data/departments` from FILE01 over NFSv4.
- Nginx on WEB01 serves the website over HTTP on TCP/80.
- Windows host accesses the lab through its VMnet9 adapter.
