# Phase 3: Install Prometheus on Raspberry Pi OS Lite (Local Access Only)

This guide covers installing Prometheus on a headless Raspberry Pi, configured to scrape Node Exporter metrics. Public exposure, reverse proxying, and authentication are deferred until a later phase.

## Download and Install Prometheus

<details>
<summary>Expand Installation Steps</summary>

Create a working directory:

```bash
mkdir -p ~/tools
cd ~/tools
```

Download the latest Prometheus release for ARM architecture:

```bash
wget https://github.com/prometheus/prometheus/releases/download/v2.52.0/prometheus-2.52.0.linux-arm64.tar.gz
```

Extract the archive:

```bash
tar -xvzf prometheus-2.52.0.linux-arm64.tar.gz
```

Move the Prometheus binaries into place:

```bash
sudo mv prometheus-2.52.0.linux-arm64/prometheus /usr/local/bin/
sudo mv prometheus-2.52.0.linux-arm64/promtool /usr/local/bin/
```

Move configuration files and create working directories:

```bash
sudo mkdir -p /etc/prometheus
sudo mkdir -p /var/lib/prometheus
sudo cp -r prometheus-2.52.0.linux-arm64/consoles /etc/prometheus
sudo cp -r prometheus-2.52.0.linux-arm64/console_libraries /etc/prometheus
```

Clean up:

```bash
rm -rf prometheus-2.52.0.linux-arm64*
```

</details>

## Create Prometheus System User

<details>
<summary>Expand User Creation</summary>

Create a dedicated system user:

```bash
sudo useradd --no-create-home --shell /bin/false prometheus
```

Set ownership on directories:

```bash
sudo chown prometheus:prometheus /usr/local/bin/prometheus
sudo chown prometheus:prometheus /usr/local/bin/promtool
sudo chown -R prometheus:prometheus /etc/prometheus
sudo chown -R prometheus:prometheus /var/lib/prometheus
```

</details>

## Configure Prometheus to Scrape Node Exporter

<details>
<summary>Expand Prometheus Configuration</summary>

Create a new Prometheus config file:

```bash
sudo vi /etc/prometheus/prometheus.yml
```

Paste the following minimal config:

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'node_exporter'
    static_configs:
      - targets: ['localhost:9100']
```

Save and exit.

</details>

## Set Up Prometheus as a systemd Service

<details>
<summary>Expand Service Configuration</summary>

Create a systemd unit file:

```bash
sudo vi /etc/systemd/system/prometheus.service
```

Paste the following contents:

```ini
[Unit]
Description=Prometheus
Wants=network-online.target
After=network-online.target

[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/local/bin/prometheus \
    --config.file=/etc/prometheus/prometheus.yml \
    --storage.tsdb.path=/var/lib/prometheus/ \
    --web.console.templates=/etc/prometheus/consoles \
    --web.console.libraries=/etc/prometheus/console_libraries

[Install]
WantedBy=multi-user.target
```

Reload systemd:

```bash
sudo systemctl daemon-reload
```

Enable and start Prometheus:

```bash
sudo systemctl enable prometheus
sudo systemctl start prometheus
```

Verify Prometheus is active:

```bash
sudo systemctl status prometheus
```

</details>

## Verify Prometheus Locally

<details>
<summary>Expand Verification Steps</summary>

On the Pi, check if port 9090 is listening:

```bash
ss -tuln | grep 9090
```

You should see something like:

```
LISTEN 0 4096 *:9090 *:*
```

From your laptop (on the same network), open:

```
http://<raspberry-pi-ip>:9090
```

You should see the Prometheus UI.

Go to **Status ➔ Targets** and confirm:

- `node_exporter` shows **UP** at `localhost:9100`

✅ Prometheus is scraping Node Exporter correctly.

</details>

## Defer Public Exposure Preparation

<details>
<summary>Expand Deferred Actions</summary>

The following actions are intentionally deferred until the full stack is installed and hardened:

- NGINX
