# Nuestro Estilo – Infra README

This doc captures the key bits of our setup and a **copy-paste playbook** for changing domains safely.

---

## 🧱 Stack (Docker)

- **ne_db** – `mariadb:10.11`
- **ne_wp** – `wordpress:6.8.3-php8.2-apache`
- **ne_nginx** – `nginxproxy/nginx-proxy:1.6` (auto-virtualhosts via env vars)
- **ne_letsencrypt** – `nginxproxy/acme-companion:2.4` (Let’s Encrypt certs)
- **Network:** `reverse-proxy` (external)
- **Volumes:**
  - `db_data` → MariaDB data
  - `wp_data` → `/var/www/html`
  - `/srv/projects/reverse-proxy/certs` → `/etc/nginx/certs`
  - `/srv/projects/reverse-proxy/vhost.d` → `/etc/nginx/vhost.d`
  - `/srv/projects/reverse-proxy/html` → `/usr/share/nginx/html`


## 🔁 Step-by-Step: Changing Domain

Example: **from** `test.nuestroestilo.lazydev.click` → **to** `nuestroestilo.lazydev.click`

### 1) DNS
- Create/adjust the **A record**:
  - `nuestroestilo.lazydev.click → <server-ip>` (DNS-only).
- Remove/ignore the old `test.*` record if not needed.

---

### 2) Update domain via `.env` file

Since the compose file uses variables, **you don’t edit the compose itself** — you just update the `.env` file.

Open `.env` and change:

```bash
DOMAIN=nuestroestilo.lazydev.click
```

Then re-apply your stack:

```bash
docker compose up -d
```

This will:
- Regenerate nginx vhost for the new domain.  
- Trigger the **acme-companion** to issue a new Let’s Encrypt certificate.  
- Automatically inject the right `WP_HOME` and `WP_SITEURL` inside WordPress using your envs:
  ```php
  define('WP_HOME', 'https://${DOMAIN}');
  define('WP_SITEURL', 'https://${DOMAIN}');
  define('FORCE_SSL_ADMIN', true);
  if (isset($_SERVER['HTTP_X_FORWARDED_PROTO']) && $_SERVER['HTTP_X_FORWARDED_PROTO'] === 'https') {
    $_SERVER['HTTPS'] = 'on';
  }
  ```

---

### 3) Wait for ACME / Proxy

Check logs:

#### letsencrypt

```bash
docker logs -f ne_letsencrypt
```
Look up for certificates like

```bash
Certificate successfully received.
Reloading nginx
```

#### nginx

```bash
docker logs -f ne_letsencrypt
```
Look up for certificates like

```bash
"GET /.well-known/acme-challenge/..." 200
"GET / HTTP/1.1" 200
```

#### Verify vhost:

```bash
docker exec -it ne_nginx sh -c "grep server_name /etc/nginx/conf.d/default.conf | grep nuestroestilo"
```
Look up for something like
```bash
server_name nuestroestilo.lazydev.click;
```

---

### 4) Update URLs inside WordPress

#### Install WP-CLI (only once)
```bash
docker exec -it ne_wp bash -lc '
  apt-get update && apt-get install -y wget mariadb-client less &&
  wget https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar &&
  chmod +x wp-cli.phar && mv wp-cli.phar /usr/local/bin/wp &&
  wp --info --allow-root
'
```

#### Increase memory (if needed)
Temporary (for session):
```bash
export WP_CLI_PHP_ARGS='-d memory_limit=512M'
```

#### Run search-replace
```bash
wp search-replace \
  'https://test.nuestroestilo.lazydev.click' \
  'https://nuestroestilo.lazydev.click' \
  --all-tables --precise --recurse-objects --skip-columns=guid --allow-root
```

#### Verify
```bash
wp option get siteurl --allow-root
wp option get home --allow-root
```

---

### 5) Clear Cache / Validate

```bash
curl -vk https://<server-ip> -H "Host: nuestroestilo.lazydev.click"
```

Open in browser:  
`https://nuestroestilo.lazydev.click`
