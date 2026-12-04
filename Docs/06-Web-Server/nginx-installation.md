# Nginx Web Server on WEB01

## Purpose

Nginx serves the project's static company landing page over HTTP.

## Install and enable

On Rocky Linux 9:

```bash
sudo dnf install nginx -y
sudo systemctl enable --now nginx
sudo systemctl status nginx --no-pager
```

## Website document root

The lab placed the custom page in:

```text
/usr/share/nginx/html/index.html
```

The repository copy is `Configs/Web-Server/Nginx/index.html`.

Copy it to WEB01 (from the repository checkout):

```bash
sudo cp index.html /usr/share/nginx/html/index.html
```

## Validate and test

```bash
sudo nginx -t
sudo ss -tlnp | grep ':80'
curl http://localhost/
curl http://192.168.20.30/
```

Expected page title: `Company Web Server`.

## Protocol

HTTP only. HTTPS and port 443 were intentionally left out of this project.
