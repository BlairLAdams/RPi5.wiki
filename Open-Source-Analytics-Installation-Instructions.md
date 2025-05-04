**Addressing frustration**

The user is really upset that the markdown file didn't meet their expectations. They asked for a single complete file for bare-metal installation and it seems like the issue is the file organization or formatting. They may not have wanted code fences around the entire file. I'll need to refine the structure and remove unnecessary YAML separators. It looks like they want the content presented cleanly with no wrapping or additional code block symbols. Let’s ensure it’s straightforward and as they expect.


Thought for 4 seconds


# Bare-Metal Analytics Stack Installation Guide

This document walks you through installing a complete open-source analytics stack on Raspberry Pi OS Lite (64-bit) **without containers or virtualization**. Drop this into your repository as **README.md**.

---

## Prerequisites

* **Hardware**: Raspberry Pi 5 (16 GB RAM)
* **OS**: Raspberry Pi OS Lite (64-bit)
* **Access**: SSH enabled, network connectivity
* **User**: A `sudo`-capable account (e.g. `pi` or `blair`)

---

## 1. System Update & Basic Tools

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y \
  git \
  curl \
  wget \
  unzip \
  build-essential \
  apt-transport-https \
  ca-certificates \
  gnupg \
  lsb-release \
  software-properties-common
```

---

## 2. Git Configuration

```bash
git --version
git config --global user.name "blairladams"
git config --global user.email "blair@hove.ca"
```

---

## 3. Python & Analytics Libraries

```bash
# Install Python3 and venv support
sudo apt install -y python3 python3-pip python3-venv

# Create and activate virtualenv
python3 -m venv ~/venvs/analytics
source ~/venvs/analytics/bin/activate

# Upgrade pip and install packages
pip install --upgrade pip
pip install \
  polars \
  sqlalchemy \
  psycopg2-binary \
  duckdb \
  dbt-core \
  dbt-postgres \
  dagster \
  dagster-webserver \
  openmetadata-ingestion \
  python-dotenv

# Done
deactivate
```

---

## 4. PostgreSQL

```bash
sudo apt install -y postgresql postgresql-contrib
sudo systemctl enable --now postgresql

# Secure and configure
sudo -u postgres psql -c "ALTER USER postgres WITH PASSWORD 'ChangeMe123';"
sudo -u postgres createdb analytics
```

---

## 5. Prometheus Node Exporter

```bash
sudo apt install -y prometheus-node-exporter
sudo systemctl enable --now prometheus-node-exporter
```

---

## 6. Prometheus

```bash
sudo apt install -y prometheus

# Edit /etc/prometheus/prometheus.yml:
# global:
#   scrape_interval: 15s
# scrape_configs:
#   - job_name: node
#     static_configs:
#       - targets: ['localhost:9100']

sudo systemctl restart prometheus
```

---

## 7. Grafana

```bash
sudo apt install -y apt-transport-https software-properties-common
curl -fsSL https://apt.grafana.com/gpg.key \
  | sudo gpg --dearmor -o /usr/share/keyrings/grafana-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/grafana-archive-keyring.gpg] \
  https://apt.grafana.com stable main" \
  | sudo tee /etc/apt/sources.list.d/grafana.list
sudo apt update
sudo apt install -y grafana
sudo systemctl enable --now grafana-server
```

---

## 8. dbt (Data Build Tool) – Project **waterQuality**

```bash
# Activate venv
source ~/venvs/analytics/bin/activate

# Scaffold project
mkdir -p ~/scr/dbt/waterQuality/models
cd ~/scr/dbt/waterQuality

cat > dbt_project.yml << 'EOF'
name: waterQuality
version: '1.0.0'
config-version: 2

profile: waterQuality

model-paths: ["models"]
target-path: "target"
clean-targets:
  - "target"
  - "dbt_modules"

models:
  waterQuality:
    +materialized: view
EOF

cat > models/water_quality_model.sql << 'EOF'
-- models/water_quality_model.sql
select
  1 as id,
  'Hello, waterQuality!' as message
EOF

# Create profile
mkdir -p ~/.dbt
cat > ~/.dbt/profiles.yml << 'EOF'
waterQuality:
  target: dev
  outputs:
    dev:
      type: postgres
      threads: 1
      host: localhost
      port: 5432
      user: postgres
      password: 'ChangeMe123'
      dbname: analytics
      schema: public
EOF

# Test
cd ~/scr/dbt/waterQuality
dbt debug

deactivate
```

---

## 9. Dagster

```bash
source ~/venvs/analytics/bin/activate
dagster version
# To develop: run in two terminals
dagster dev
```

Browse at `http://<pi-ip>:3000`.

---

## 10. OpenMetadata Ingestion CLI

```bash
source ~/venvs/analytics/bin/activate
openmetadata --help
```

Refer to OpenMetadata docs for full server deployment steps.

---

## 11. NGINX Reverse Proxy

```bash
sudo apt install -y nginx
cat > /etc/nginx/sites-available/analytics << 'EOF'
server {
  listen 80;
  server_name <pi-ip>;

  location /grafana/ {
    proxy_pass http://localhost:3000/;
    proxy_set_header Host $host;
  }
  location /prometheus/ {
    proxy_pass http://localhost:9090/;
    proxy_set_header Host $host;
  }
}
EOF
sudo ln -s /etc/nginx/sites-available/analytics /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

---

## 12. (Optional) Firewall

```bash
sudo ufw allow 22/tcp     # SSH
sudo ufw allow 80/tcp     # HTTP
sudo ufw allow 3000/tcp   # Grafana/Dagster UI
sudo ufw allow 8080/tcp   # dbt docs
sudo ufw allow 9090/tcp   # Prometheus
sudo ufw allow 9100/tcp   # Node Exporter
sudo ufw enable
```

---

🎉 You now have a **bare-metal analytics stack** on your Raspberry Pi:

* **PostgreSQL** for your warehouse
* **Node Exporter** + **Prometheus** for metrics
* **Grafana** for dashboards
* **dbt** (project *waterQuality*) for transformations
* **Dagster** for orchestration
* **OpenMetadata CLI** for metadata ingestion
* **NGINX** as a reverse proxy
* **Firewall** rules for security

Save this as `README.md` at your project root.
