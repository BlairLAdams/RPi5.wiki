# Phase 1: Install PostgreSQL on Raspberry Pi OS Lite (Local Access Only)

This guide covers installing and verifying PostgreSQL on a headless Raspberry Pi, configured to listen only on localhost for internal use. Public exposure via NGINX and router port forwarding is deferred to a later phase.

## Install PostgreSQL

<details>
<summary>Expand Installation Steps</summary>

Update package lists and install PostgreSQL:

```bash
sudo apt update
sudo apt install -y postgresql postgresql-contrib
```

Verify PostgreSQL service is running:

```bash
sudo systemctl status postgresql
```

You should see `Active: active (exited)` or `running`.

If needed, start and enable PostgreSQL:

```bash
sudo systemctl enable postgresql
sudo systemctl start postgresql
```

</details>

## Verify Local PostgreSQL Access

<details>
<summary>Expand Local Access Test</summary>

Switch to the `postgres` system user:

```bash
sudo -i -u postgres
```

Launch the PostgreSQL prompt:

```bash
psql
```

At the `postgres=#` prompt, test basic commands:

```sql
\l    -- List databases
\q    -- Quit psql
```

Exit back to your normal user:

```bash
exit
```

</details>

## Configure PostgreSQL to Listen Only on Localhost

<details>
<summary>Expand PostgreSQL Configuration</summary>

Edit the PostgreSQL configuration file:

```bash
sudo vi /etc/postgresql/*/main/postgresql.conf
```

Find the line:

```text
#listen_addresses = 'localhost'
```

Uncomment it and ensure it reads:

```text
listen_addresses = 'localhost'
```

This ensures PostgreSQL only listens on the Pi's local interface.

Edit the host-based authentication file:

```bash
sudo vi /etc/postgresql/*/main/pg_hba.conf
```

Confirm that local connections use peer authentication:

```text
# "local" is for Unix domain socket connections only
local   all             all                                     peer
```

Restart PostgreSQL to apply configuration changes:

```bash
sudo systemctl restart postgresql
```

</details>

## Defer Public Access Preparation

<details>
<summary>Expand Deferred Actions</summary>

The following tasks are intentionally deferred to later phases after the core stack is fully installed and tested:

- NGINX reverse proxy setup
- SSL/TLS termination
- Public port forwarding through router
- External authentication hardening

PostgreSQL will remain accessible only from localhost until these actions are revisited.

</details>

## Summary Checklist

<details>
<summary>Expand Phase 1 Checklist</summary>

- [x] Installed PostgreSQL server locally
- [x] Verified `psql` local access
- [x] Configured `listen_addresses = 'localhost'`
- [x] Set local authentication method to peer
- [x] Deferred public exposure setup

</details>
