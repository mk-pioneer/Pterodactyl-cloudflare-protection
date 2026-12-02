# 🛡️ Pterodactyl Panel Behind Cloudflare

<p align="center">
  <img src="https://images.ctfassets.net/slt3lc6tev37/2KfOnCxEoRIFcSZjL5r6BY/768f898d3af1bb682823bc10e521a8a7/Cloudflare-logo.png" alt="Cloudflare" height="80">
  &nbsp;&nbsp;<b>×</b>&nbsp;&nbsp;
  <img src="https://avatars.githubusercontent.com/u/16179146?s=280&v=4" alt="Pterodactyl" height="80">
</p>

A step-by-step guide to hiding your Pterodactyl Panel's origin server behind Cloudflare's proxy, using a Full (Strict) SSL setup, an Origin Certificate, and Authenticated Origin Pulls.

![Platform](https://img.shields.io/badge/platform-Linux-blue)
![Web Server](https://img.shields.io/badge/web%20server-nginx-009639)
![PHP](https://img.shields.io/badge/PHP-8.3-777bb4)
![Cloudflare](https://img.shields.io/badge/Cloudflare-proxied-f38020)

---

## 📖 Overview

By default, anyone can find the real IP of your panel and attack it directly. This guide walks you through:

- Routing panel traffic through Cloudflare's orange-cloud proxy
- Encrypting the Cloudflare → origin connection with a Cloudflare Origin Certificate (Full Strict)
- Making nginx accept only connections that Cloudflare itself has authenticated

> **Scope:** this protects the **web panel only**. Wings (the node daemon) and game server ports are not covered. See [Limitations](#️-limitations).

## ✅ Requirements

- A working Pterodactyl Panel install
- A domain managed on Cloudflare (a free account works)
- Root or sudo access to the panel server
- nginx and PHP-FPM

### Supported operating systems (Panel & Wings)

| Operating System | Version | Supported          | PHP Version |
| ---------------- | ------- | ------------------ | ----------- |
| Ubuntu           | 14.04   | :red_circle:       |             |
|                  | 16.04   | :red_circle: \*    |             |
|                  | 18.04   | :red_circle: \*    |             |
|                  | 20.04   | :white_check_mark: | 8.3         |
|                  | 22.04   | :white_check_mark: | 8.3         |
|                  | 24.04   | :white_check_mark: | 8.3         |
| Debian           | 8       | :red_circle: \*    |             |
|                  | 9       | :red_circle: \*    |             |
|                  | 10      | :white_check_mark: | 8.3         |
|                  | 11      | :white_check_mark: | 8.3         |
|                  | 12      | :white_check_mark: | 8.3         |
| CentOS           | 6       | :red_circle:       |             |
|                  | 7       | :red_circle: \*    |             |
|                  | 8       | :red_circle: \*    |             |
| Rocky Linux      | 8       | :white_check_mark: | 8.3         |
|                  | 9       | :white_check_mark: | 8.3         |
| AlmaLinux        | 8       | :white_check_mark: | 8.3         |
|                  | 9       | :white_check_mark: | 8.3         |

_\* Marks a release that was supported in earlier versions but has since been dropped._

---

## 🚀 Setup

Replace `panel.example.com` with your own panel domain throughout.

### 1. Enable the proxy for your panel record

1. Sign in at the [Cloudflare dashboard](https://dash.cloudflare.com/).
2. Open **DNS → Records**.
3. Switch the panel subdomain's record to **Proxied** (orange cloud).

### 2. Set SSL/TLS mode to Full (Strict)

1. Open **SSL/TLS → Overview**.
2. Change the encryption mode from *Flexible* to **Full (strict)**.

Cloudflare will now connect to your server over HTTPS on port 443 instead of plain HTTP on port 80.

### 3. Generate an Origin Certificate

1. Open **SSL/TLS → Origin Server → Create Certificate**.
2. Add `panel.example.com` as the hostname and choose a 15-year validity.
3. Save the two outputs on your server:

```bash
sudo nano /etc/ssl/cloudflare-origin.pem      # paste the Origin Certificate
sudo nano /etc/ssl/cloudflare-origin.key      # paste the Private Key
sudo chmod 600 /etc/ssl/cloudflare-origin.key
```

### 4. Turn on Authenticated Origin Pulls

1. Open **SSL/TLS → Origin Server**.
2. Enable **Authenticated Origin Pulls**.
3. Download Cloudflare's origin-pull CA so nginx can verify requests:

```bash
sudo curl -o /etc/ssl/cloudflare-origin-pull-ca.pem \
  https://developers.cloudflare.com/ssl/static/authenticated_origin_pull_ca.pem
```

### 5. Update the nginx configuration

Back up your current file, then replace `/etc/nginx/sites-enabled/pterodactyl.conf`:

```bash
sudo cp /etc/nginx/sites-enabled/pterodactyl.conf /root/pterodactyl.conf.bak
sudo nano /etc/nginx/sites-enabled/pterodactyl.conf
```

```nginx
server_tokens off;

# Redirect plain HTTP to HTTPS
server {
    listen 80;
    server_name panel.example.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name panel.example.com;

    root /var/www/pterodactyl/public;
    index index.php;

    access_log /var/log/nginx/pterodactyl.app-access.log;
    error_log  /var/log/nginx/pterodactyl.app-error.log error;

    # Upload size and timeout limits
    client_max_body_size 100m;
    client_body_timeout 120s;
    sendfile off;

    # TLS: Cloudflare Origin Certificate
    ssl_certificate     /etc/ssl/cloudflare-origin.pem;
    ssl_certificate_key /etc/ssl/cloudflare-origin.key;
    ssl_session_cache   shared:SSL:10m;
    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_ciphers "ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384";
    ssl_prefer_server_ciphers on;

    # Only accept requests authenticated by Cloudflare
    ssl_client_certificate /etc/ssl/cloudflare-origin-pull-ca.pem;
    ssl_verify_client on;

    # Security headers
    # add_header Strict-Transport-Security "max-age=15768000; preload;";  # read https://hstspreload.org/ first
    add_header X-Content-Type-Options nosniff;
    add_header X-Robots-Tag none;
    add_header Content-Security-Policy "frame-ancestors 'self'";
    add_header X-Frame-Options DENY;
    add_header Referrer-Policy same-origin;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_pass unix:/run/php/php8.3-fpm.sock;   # match your installed PHP version
        fastcgi_index index.php;
        include /etc/nginx/fastcgi_params;
        fastcgi_param PHP_VALUE "upload_max_filesize = 100M \n post_max_size=100M";
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param HTTP_PROXY "";
        fastcgi_intercept_errors off;
        fastcgi_buffer_size 16k;
        fastcgi_buffers 4 16k;
        fastcgi_connect_timeout 300;
        fastcgi_send_timeout 300;
        fastcgi_read_timeout 300;
    }

    location ~ /\.ht {
        deny all;
    }
}
```

### 6. Test and reload nginx

```bash
sudo nginx -t
sudo systemctl restart nginx
```

Open `https://panel.example.com`. The panel should load normally through Cloudflare.

---

## 🔍 Verifying It Works

- Browsing to the panel through your domain should work as usual.
- Requesting the server's raw IP over HTTPS should be rejected (no valid client certificate).
- In the Cloudflare dashboard, SSL/TLS mode should read **Full (strict)**.

## 🧰 Troubleshooting

| Problem | Likely cause |
| --- | --- |
| Error 525 / 526 | Wrong certificate paths, or the origin cert doesn't cover your hostname |
| Error 502 | PHP-FPM socket path doesn't match your PHP version |
| Error 400 (no required SSL certificate) | Authenticated Origin Pulls is off in Cloudflare, or you're hitting the server directly |
| Redirect loop | SSL mode still set to *Flexible* |

## ⚠️ Limitations

- **Wings and game traffic are not protected.** Players and the panel connect to your node directly, so the node's IP stays exposed. Cloudflare's free proxy only handles web traffic.
- For extra hardening, also restrict ports 80/443 on your firewall to [Cloudflare's IP ranges](https://www.cloudflare.com/ips/) and keep SSH locked down.

## 🙌 Credits

- Based on the original guide by [coderypro](https://github.com/coderypro/Pterodactyl-cloudflare-protection).
- Rewritten, corrected, and maintained by **[mkdev](https://github.com/mk-pioneer)** ✨

## 📄 License

Released under the [MIT License](LICENSE). *(Check the original repo's license before publishing and use a compatible one.)*

---

<p align="center">Made with ☕ by <a href="https://github.com/mk-pioneer">mkdev</a></p>
