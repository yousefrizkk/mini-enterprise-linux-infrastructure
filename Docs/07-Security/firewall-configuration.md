# Firewall Configuration

Firewall policy differs by distribution and role. Do not apply a generic reset to these servers.

## IPA01 and WEB01: firewalld

Inspect before changing:

```bash
sudo firewall-cmd --state
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --list-all
```

IPA01 requires FreeIPA-related services, including DNS, LDAP/LDAPS, replication, HTTP/HTTPS endpoints used by FreeIPA, NTP, and SSH. Preserve the existing FreeIPA rules.

WEB01 already had SSH in its active zone. The project added HTTP from the lab subnet:

```bash
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.20.0/24" service name="http" accept'
sudo firewall-cmd --reload
```

## FILE01: UFW

The lab enabled UFW with default deny incoming and allow outgoing. Allowed inbound traffic:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.20.1 to any port 22 proto tcp
sudo ufw allow from 192.168.20.30 to any port 2049 proto tcp
sudo ufw enable
sudo ufw status verbose
```

- TCP/22: SSH from the Windows host VMnet9 adapter.
- TCP/2049: NFSv4 from WEB01.

NFSv4.2 access was tested after enabling the firewall.

**Caution:** Verify the actual management source address and required service ports before enabling a firewall on a remote server. Keep an existing administrative session open while testing a new policy.
