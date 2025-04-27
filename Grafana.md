# Phase 4: Install Grafana on Raspberry Pi OS Lite (Local Access Only)

This guide covers installing Grafana OSS on a headless Raspberry Pi, configured for local access only. Public exposure, reverse proxying, and authentication are deferred to a later phase.

## Add the Grafana APT Repository

<details>
<summary>Expand Repository Setup</summary>

Install dependencies:

```bash
sudo apt install -y apt-transport-https software-properties-common wget
```

Add Grafana's GPG key:

```bash
wget -q -O - https://packages.grafana.com/gpg.key | sudo gpg --dearmor -o /usr/share/keyrings/grafana.gpg
```

Add the Grafana repository:

```bash
echo "deb [signed-by=/usr/share/keyrings/grafana.gpg] https://packages.grafana.com/oss/deb stable main" | sudo tee /etc/apt/sources.list.d/grafana.list
```

Update package lists:

```bash
sudo apt update
```

</details>

## Install Grafana OSS

<details>
<summary>Expand Installation Steps</summary>

Install Grafana:

```bash
sudo apt install -y grafana
```

Enable and start Grafana:

```bash
sudo systemctl enable grafana-server
sudo systemctl start grafana-server
```

Verify Grafana service:

```bash
sudo systemctl status grafana-server
```

Grafana will listen on `http://localhost:3000/`.

</details>

## Verify Grafana Locally

<details>
<summary>Expand Verification Steps</summary>

On the Pi, check if port 3000 is listening:

```bash
ss -tuln | grep 3000
```

You should see:

```
LISTEN 0 4096 *:3000 *:*
```

From your laptop (on the same network), open:

```
http://<raspberry-pi-ip>:3000
```

Default login:

- **Username:** admin
- **Password:** admin

You will be prompted to set a new password on first login.

✅ Grafana UI should be accessible locally.

</details>

## Connect Grafana to Prometheus (Local Data Source)

<details>
<summary>Expand Prometheus Data Source Setup</summary>

After logging into Grafana:

- Go to **Settings ➔ Data Sources ➔ Add data source**
- Select **Prometheus**
- Set URL to:

```
http://localhost:9090
```

- Save and Test connection.

✅ Grafana can now read metrics from Prometheus.

</details>

## Defer Public Exposure Preparation

<details>
<summary>Expand Deferred Actions</summary>

The following actions are intentionally deferred until the full stack is installed and hardened:

- NGINX reverse proxy setup for Grafana
- SSL/TLS certificates for HTTPS access
- Public port forwarding
- Remote user authentication hardening

Grafana remains accessible only on the local network at this stage.

</details>

## Summary Checklist

<details>
<summary>Expand Phase 4 Checklist</summary>

- [x] Added Grafana APT repository
- [x] Installed Grafana OSS
- [x] Configured Grafana systemd service
- [x] Verified local access to Grafana UI
- [x] Connected Grafana to Prometheus as a data source
- [x] Deferred public exposure setup

</details>
