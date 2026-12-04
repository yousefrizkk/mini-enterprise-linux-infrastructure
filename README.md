# Mini Enterprise Linux Infrastructure

A three-server Linux enterprise lab built with VMware Workstation and a dedicated NAT network. The project demonstrates centralized identity, internal DNS, shared departmental storage, NFS, and an HTTP web server.

## 1. Project Overview

The environment uses FreeIPA as the central identity and DNS platform. Ubuntu FILE01 provides departmental storage and exports it over NFS. Rocky Linux WEB01 mounts the shared directories and serves a simple website through Nginx.

### Main objectives

- Build a small multi-server Linux environment.
- Configure static addressing, hostnames, DNS, and time synchronization.
- Centralize users and groups with FreeIPA, Kerberos, LDAP, and SSSD.
- Provide departmental storage with LVM, ext4, Linux permissions, and ACLs.
- Share departmental directories from FILE01 to WEB01 using NFSv4.
- Publish a basic HTTP page using Nginx.
- Apply selected SSH and firewall hardening.
- Verify the services with command-line tests.

## 2. Architecture

| System | OS | Hostname | IP | Main roles |
|---|---|---|---|---|
| IPA01 | Rocky Linux 9 Minimal | `ipa01.corp.test` | `192.168.20.10` | FreeIPA, LDAP, Kerberos, DNS, CA, Chrony |
| FILE01 | Ubuntu Server | `file01.corp.test` | `192.168.20.20` | LVM, ext4, ACL, NFS server, SSSD |
| WEB01 | Rocky Linux 9 Minimal | `web01.corp.test` | `192.168.20.30` | SSSD, NFS client, Nginx HTTP server |

**Network:** VMware VMnet9 NAT, `192.168.20.0/24`  
**Gateway:** `192.168.20.2`  
**Windows host VMnet9 adapter:** `192.168.20.1`  
**DNS domain:** `corp.test`  
**Kerberos realm:** `CORP.TEST`

The Windows host is used as an administration and testing machine. It is not one of the three Linux VMs.

See [Architecture](Docs/01-Architecture/architecture.md), [Server Inventory](Docs/01-Architecture/server-inventory.md), and [Network Design](Docs/01-Architecture/network-design.md).

## 3. Repository Guide

| Directory | Purpose |
|---|---|
| `Configs/IPA/` | IPA01 configuration references and commands |
| `Configs/File-Server/` | FILE01 storage, NFS export, and ACL references |
| `Configs/Web-Server/Nginx/` | Nginx configuration and website source |
| `Configs/Web-Server/NFS-Client/` | WEB01 NFS mount configuration |
| `Docs/` | Step-by-step implementation and verification guide |
| `Assets/Screenshots/` | Evidence screenshots from the lab |

Configuration files in this repository are **sanitized reference copies**. Review paths, IPs, package versions, and environment-specific values before reusing them. Files ending in `.example` are templates and are not intended to be copied blindly over a live system configuration.

## 4. Implementation Guide

Follow the stages in order.

### Stage 1: Prepare the network and servers

1. Create the VMnet9 NAT network with subnet `192.168.20.0/24`.
2. Create the three Linux VMs and assign the static addresses shown above.
3. Set the hostnames and configure DNS resolver settings.
4. Configure Chrony so FILE01 and WEB01 use IPA01 as their time source.
5. Verify name resolution, connectivity, and time synchronization.

Guide: [Infrastructure Foundation](Docs/02-Infrastructure/network-configuration.md)

### Stage 2: Install and configure FreeIPA on IPA01

1. Set the IPA01 hostname and DNS resolver.
2. Install FreeIPA server with integrated DNS.
3. Configure domain `corp.test` and realm `CORP.TEST`.
4. Verify FreeIPA services, Kerberos authentication, and DNS records.
5. Create the `it`, `hr`, and `finance` groups.
6. Create the `ahmed`, `sara`, and `ali` users and assign department membership.

Guides:
- [FreeIPA Installation](Docs/03-Identity-Management/freeipa-installation.md)
- [DNS](Docs/03-Identity-Management/dns-configuration.md)
- [Users and Groups](Docs/03-Identity-Management/users-and-groups.md)

### Stage 3: Join FILE01 and WEB01 to the identity domain

1. Install the FreeIPA client packages.
2. Enroll each machine in `corp.test`.
3. Configure SSSD and home-directory creation.
4. Verify central identities using `getent`, `id`, and test logins.

Guide: [SSSD Integration](Docs/03-Identity-Management/sssd-integration.md)

### Stage 4: Build departmental storage on FILE01

1. Identify the separate data disk. In this lab it was `/dev/sdb`; `/dev/sda` was the OS disk.
2. Create a GPT partition on the data disk.
3. Create the LVM physical volume, volume group `vg_data`, and logical volume `lv_data`.
4. Format the logical volume as ext4 and mount it at `/data`.
5. Add the filesystem UUID to `/etc/fstab`.
6. Create `/data/departments/{it,hr,finance}`.
7. Apply department ownership, SGID permissions, and default ACLs.

**Important:** Device names can differ between machines. Never copy the `/dev/sdb` commands without checking `lsblk` first. Never modify the OS disk.

Guide: [Storage and LVM](Docs/04-Storage/lvm-configuration.md)

### Stage 5: Configure NFS sharing

1. Export `/data/departments` from FILE01 to WEB01.
2. Use `root_squash` and restrict the export to `192.168.20.30`.
3. Install NFS client utilities on WEB01.
4. Mount the export at `/mnt/departments`.
5. Configure an automount entry in `/etc/fstab`.
6. Test access as `ahmed`, `sara`, and `ali`, including denied cross-department access.

Guides:
- [NFS Server](Docs/05-File-Sharing/nfs-server.md)
- [NFS Client](Docs/05-File-Sharing/nfs-client.md)
- [Access Control](Docs/05-File-Sharing/access-control.md)

### Stage 6: Configure the web server on WEB01

1. Install Nginx.
2. Enable and start the Nginx service.
3. Place the website at the configured document root.
4. Validate the configuration with `nginx -t`.
5. Test locally with `curl http://localhost/`.
6. Allow HTTP from the lab subnet through firewalld.
7. Test from the Windows host using `curl http://192.168.20.30/`.

This project uses **HTTP only**. HTTPS was intentionally not configured.

Guide: [Nginx Web Server](Docs/06-Web-Server/nginx-installation.md)  
Website source: [index.html](Configs/Web-Server/Nginx/index.html)

### Stage 7: Apply selected security improvements

1. Set `PermitRootLogin no` on all three Linux servers.
2. Validate SSH configuration before reloading the service.
3. Keep SSH key access for the administration account.
4. Configure host firewalls without removing service rules required by FreeIPA or NFS.
5. Review SELinux status on Rocky Linux and AppArmor status on Ubuntu.

Guides:
- [SSH Hardening](Docs/07-Security/ssh-hardening.md)
- [Firewall Configuration](Docs/07-Security/firewall-configuration.md)
- [SELinux and AppArmor](Docs/07-Security/selinux-apparmor.md)

## 5. Verification

Use the test guides to confirm each layer independently:

- [Connectivity and DNS](Docs/08-Testing/connectivity-tests.md)
- [Identity](Docs/08-Testing/identity-tests.md)
- [Storage](Docs/08-Testing/storage-tests.md)
- [NFS](Docs/08-Testing/nfs-tests.md)
- [Web Server](Docs/08-Testing/web-server-tests.md)

Expected website URL from the lab network: `http://192.168.20.30/`

The DNS record `web01.corp.test` exists in FreeIPA. A client must use IPA01 (`192.168.20.10`) as its DNS resolver to resolve that name automatically. The Windows host was able to query the record explicitly with `nslookup web01.corp.test 192.168.20.10`; its default DNS configuration was not changed.

## 6. Screenshots and Evidence

Place screenshots in the matching folders under `Assets/Screenshots/`. Suggested evidence:

- Network: IP address, hostname, DNS resolution, and Chrony synchronization.
- IPA: service status, DNS records, groups, and users.
- File Server: `lsblk`, LVM layout, `/data` mount, directory ownership, and ACL output.
- Web Server: Nginx status, `nginx -t`, website from WEB01, and website from Windows.
- Security: effective SSH settings, firewall rules, and SELinux/AppArmor status.

Use descriptive filenames, for example `freeipa-services-running.png` or `nfs-cross-department-denied.png`. Do not include passwords, private SSH keys, Kerberos keytabs, CA private keys, or other secrets.

## 7. Important Notes

- This is a lab implementation, not a production-ready deployment.
- The project uses three VMs and a Windows host for administration/testing.
- Samba, Ansible, Docker, Kubernetes, HTTPS, and a monitoring stack were not implemented.
- The website is a basic HTTP test page. It does not authenticate website visitors.
- Do not upload `/root/cacert.p12`, private keys, passwords, keytabs, or secret files.
- Some configuration files are examples reconstructed from the documented lab settings. Compare them with the live server before applying.

## 8. Future Improvements

Possible extensions, not part of the completed implementation:
- Add HTTPS using certificates issued by the FreeIPA CA.
- Add a controlled backup and restore workflow.
- Add monitoring and centralized log collection.
- Automate repeatable tasks with Bash or configuration management.
