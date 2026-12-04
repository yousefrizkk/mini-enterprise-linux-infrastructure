# Infrastructure Foundation

## 1. Set hostnames

Examples:

```bash
sudo hostnamectl set-hostname ipa01.corp.test
sudo hostnamectl set-hostname file01.corp.test
sudo hostnamectl set-hostname web01.corp.test
hostnamectl
```

Run the appropriate command on its matching server.

## 2. Configure static addresses

Use the network manager appropriate to the distribution. The intended addresses are:

- IPA01: `192.168.20.10/24`
- FILE01: `192.168.20.20/24`
- WEB01: `192.168.20.30/24`

Gateway: `192.168.20.2`. DNS for clients: `192.168.20.10`.

Check interface names first:

```bash
ip -br address
ip route
```

Interface names in this lab: `ens160` on IPA01/WEB01 and `ens33` on FILE01.

## 3. Verify connectivity

```bash
ping -c 3 192.168.20.10
ping -c 3 192.168.20.20
ping -c 3 192.168.20.30
```

## 4. Configure time synchronization

IPA01 uses an external Chrony source and allows the lab subnet:

```conf
allow 192.168.20.0/24
```

FILE01 and WEB01 use IPA01 as their NTP source. Verify:

```bash
chronyc sources -v
chronyc tracking
```

A `^*` source indicates the selected synchronization source.
