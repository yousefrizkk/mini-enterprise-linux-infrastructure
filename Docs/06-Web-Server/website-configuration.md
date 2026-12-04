# Website Configuration

The static website displays:

- Online status
- Hostname: `WEB01`
- IP address: `192.168.20.30`
- Web server: Nginx
- Protocol: HTTP

The HTML source is stored in `Configs/Web-Server/Nginx/index.html`. It uses responsive CSS and supports the browser's light/dark preference.

After copying the file to the web root, validate Nginx and request the page:

```bash
sudo nginx -t
curl http://localhost/
```
