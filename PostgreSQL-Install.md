# Phase 1: Install PostgreSQL on Raspberry Pi OS Lite

This guide covers installing PostgreSQL on a headless Raspberry Pi, preparing for future public access via NGINX and router port forwarding. Initial setup is localhost-only, securing the database internally while allowing later external exposure.

## Install PostgreSQL

<details>
<summary>Expand Installation Steps</summary>

Update and install PostgreSQL:

```bash
sudo apt update
sudo apt install -y postgresql postgresql-contrib
```

Verify PostgreSQL service is running:

```bash
sudo systemctl status postgresql
```

You should see `Active: active (exited)` or `running`.

Start and enable PostgreSQL if not already active:

```bash
sudo systemctl enable postgresql
sudo systemctl start postgresql
```

</details>

## Verify Local Connection

<details>
<summary>Expand Local Connection Test</summary>

Switch to the `postgres` system user:

```bash
sudo -i -u postgres
```

Access PostgreSQL prompt:

```bash
psql
```

At the `postgres=#` prompt, test simple commands:

```sql
\l
\q
```

Exit the `postgres` shell.

Return to your normal user:

```bash
exit
```

</details>

## Configure PostgreSQL for Future External Access

<details>
<summary>Expand Configuration Prep</summary>

Edit PostgreSQL configuration:

```bash
sudo vi /etc/postgresql/*/main/postgresql.conf
```

Find the line:

```text
#listen_addresses = 'localhost'
```

Change it to:

```text
listen_addresses = 'localhost'
```

(For now, restrict listening to `localhost` only. Later for NGINX proxying, we can change it to `*` if needed.)

Edit the host-based authentication file:

```bash
sudo vi /etc/postgresql/*/main/pg_hba.conf
```

Ensure local connections use peer authentication for now:

```text
# "local" is for Unix domain socket connections only
local   all             all                                     peer
```

Save and exit.

Restart PostgreSQL to apply changes:

```bash
sudo systemctl restart postgresql
```

</details>

## Prepare NGINX Reverse Proxy Configuration (Placeholder Only)

<details>
<summary>Expand NGINX Preparation</summary>

Install NGINX if not already installed:

```bash
sudo apt install -y nginx
```

Create a placeholder reverse proxy config:

```bash
sudo vi /etc/nginx/sites-available/postgres-proxy
```

Template contents (do not enable yet):

```nginx
server {
    listen 443 ssl;
    server_name your-domain.com;

    ssl_certificate /etc/ssl/certs/your-cert.pem;
    ssl_certificate_key /etc/ssl/private/your-key.pem;

    location /db/ {
        proxy_pass http://localhost:5432/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

Create a symbolic link if you plan to enable it later:

```bash
sudo ln -s /etc/nginx/sites-available/postgres-proxy /etc/nginx/sites-enabled/
```

Reload NGINX:

```bash
sudo systemctl reload nginx
```

**Note:** We will not actually expose the PostgreSQL proxy publicly yet. This is just placeholder preparation.

</details>

## Router Port Forwarding (Later Step)

<details>
<summary>Expand Router Notes</summary>

Later when ready:

- Forward external port (e.g., 443) on your Eero router to your Raspberry Pi's IP.
- Never forward raw PostgreSQL port 5432 directly to the public internet.
- Always use SSL-protected NGINX proxy access when exposing public traffic.

</details>

## Summary Checklist

<details>
<summary>Expand Phase 1 Checklist</summary>

- [x] Installed PostgreSQL server
- [x] Confirmed local psql access
- [x] Configured PostgreSQL to listen only on localhost
- [x] Installed NGINX
- [x] Created a placeholder NGINX reverse proxy config
- [x] Deferred router port forwarding until stack is hardened

</details>
