# Phase 2: Install Node Exporter on Raspberry Pi OS Lite (Local Access Only)

This guide covers installing Node Exporter on a headless Raspberry Pi to collect system metrics. Metrics will be available locally on port 9100 for Prometheus scraping. No public exposure is configured at this phase.

## Download and Install Node Exporter

<details>
<summary>Expand Installation Steps</summary>

Create a working directory:

```bash
mkdir -p ~/tools
cd ~/tools
```

Download the latest Node Exporter release for ARM architecture:

```bash
wget https://github.com/prometheus/node_exporter/releases/download/v1.8.1/node_exporter-1.8.1.linux-arm64.tar.gz
```

Extract the archive:

```bash
tar -xvzf node_exporter-1.8.1.linux-arm64.tar.gz
```

Move the binary into a proper system path:

```bash
sudo mv node_exporter-1.8.1.linux-arm64/node_exporter /usr/local/bin/
```

Clean up:

```bash
rm -rf node_exporter-1.8.1.linux-arm64*
```

</details>

## Create Node Exporter System User

<details>
<summary>Expand User Creation</summary>

Create a dedicated user to run Node Exporter:

```bash
sudo useradd --no-create-home --shell /bin/false node_exporter
```

Set ownership on the binary:

```bash
sudo chown node_exporter:node_exporter /usr/local/bin/node_exporter
```

</details>

## Set Up Node Exporter as a systemd Service

<details>
<summary>Expand Service Configuration</summary>

Create a new systemd service unit file:

```bash
sudo vi /etc/systemd/system/node_exporter.service
```

Paste the following contents:

```ini
[Unit]
Description=Node Exporter
Wants=network-online.target
After=network-online.target

[Service]
User=node_exporter
Group=node_exporter
Type=simple
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=multi-user.target
```

Save and exit.

Reload systemd:

```bash
sudo systemctl daemon-reload
```

Enable and start Node Exporter:

```bash
sudo systemctl enable node_exporter
sudo systemctl start node_exporter
```

Verify Node Exporter is active:

```bash
sudo systemctl status node_exporter
```

</details>

## Verify Node Exporter Metrics Locally

<details>
<summary>Expand Verification Steps</summary>

On the Pi, check if port 9100 is listening:

```bash
ss -tuln | grep 9100
```

You should see something like:

```
LISTEN 0 4096 *:9100 *:*
```

From your laptop (on the same network), open a browser:

```
http://<raspberry-pi-ip>:9100/metrics
```

You should see plain text system metrics output.

✅ Node Exporter is working locally.

</details>

## Defer Public Exposure Preparation

<details>
<summary>Expand Deferred Actions</summary>

The following actions are deferred until the full stack is installed and hardened:

- NGINX reverse proxy setup for Node Exporter
- SSL/TLS certificate for secure metrics access
- Router port forwarding
- Public authentication hardening

Node Exporter remains accessible only on the local network at this stage.

</details>

## Summary Checklist

<details>
<summary>Expand Phase 2 Checklist</summary>

- [x] Downloaded and installed Node Exporter
- [x] Created dedicated system user
- [x] Configured systemd service
- [x] Verified local metrics access at `localhost:9100`
- [x] Deferred public exposure setup

</details>
