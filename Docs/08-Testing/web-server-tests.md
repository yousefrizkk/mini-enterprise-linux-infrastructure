# Web Server Tests

On WEB01:

```bash
sudo systemctl is-active nginx
sudo nginx -t
sudo ss -tlnp | grep ':80'
curl http://localhost/
curl http://192.168.20.30/
```

From the Windows host connected to VMnet9:

```bash
curl -v --connect-timeout 5 http://192.168.20.30/
```

Expected response includes:
- `Company Web Server`
- `WEB01`
- `192.168.20.30`
- `Nginx`
- `HTTP`

If the first Windows test times out, inspect the WEB01 firewalld rule and confirm the Windows host is using the VMnet9 network (`192.168.20.1`).
