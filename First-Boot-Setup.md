# First Boot Setup for Headless Raspberry Pi OS Lite

This guide provides a first boot checklist to update and configure a freshly flashed Raspberry Pi OS Lite after connecting via SSH or VS Code Remote-SSH.

## Update Operating System

<details>
<summary>Expand OS Update Instructions</summary>

After logging in to the Pi:

- Update package lists:
  ```
  sudo apt update
  ```
- Upgrade installed packages:
  ```
  sudo apt full-upgrade -y
  ```
- Remove any obsolete packages:
  ```
  sudo apt autoremove -y
  ```

Reboot after upgrading:
```
sudo reboot
```

</details>

## Configure Local Settings

<details>
<summary>Expand System Settings</summary>

After rebooting, re-login and configure basic settings:

- Set your timezone:
  ```
  sudo raspi-config
  ```
  Then navigate to:
  ```
  Localisation Options ➔ Change Timezone
  ```

- (Optional) Change hostname:
  ```
  sudo raspi-config
  ```
  Then navigate to:
  ```
  System Options ➔ Hostname
  ```

- (Optional) Set locale if needed:
  ```
  sudo raspi-config
  ```
  Navigate to:
  ```
  Localisation Options ➔ Change Locale
  ```

Exit `raspi-config` and reboot if prompted.

</details>

## Install Essential Tools

<details>
<summary>Expand Tool Installation</summary>

Install common utilities:

```
sudo apt install -y git curl wget vim htop unzip python3-pip
```

(Optional) Upgrade `pip`:

```
pip3 install --upgrade pip
```

You can now install any additional Python packages system-wide as needed using `sudo pip3 install packagename`.

</details>

## Set Up Basic Security

<details>
<summary>Expand Basic Security Hardening</summary>

- Change the default Pi password:
  ```
  passwd
  ```

- (Optional) Disable password authentication and allow only SSH key login (after confirming SSH key access works):

Edit the SSH daemon config:
```
sudo vi /etc/ssh/sshd_config
```

Update or add the following lines:
```
PasswordAuthentication no
PermitRootLogin no
```

Then reload SSH:
```
sudo systemctl reload ssh
```

</details>

## Optional: Enable Unattended Upgrades

<details>
<summary>Expand Automatic Security Updates</summary>

Install unattended-upgrades:

```
sudo apt install -y unattended-upgrades
```

Configure automatic updates:

```
sudo dpkg-reconfigure --priority=low unattended-upgrades
```

Enable daily updates if prompted.

</details>

## Optional: Install and Configure Firewall

<details>
<summary>Expand UFW Firewall Setup</summary>

Install and configure UFW:

```
sudo apt install -y ufw
```

Allow SSH traffic:

```
sudo ufw allow ssh
```

Enable the firewall:

```
sudo ufw enable
```

Check firewall status:

```
sudo ufw status verbose
```

</details>

## Summary Checklist

<details>
<summary>Expand First Boot Checklist</summary>

- Update and upgrade the system
- Configure timezone and locale
- Install Git, Python, and essential tools
- Change the default password
- Set up SSH key authentication
- (Optional) Harden SSH daemon settings
- (Optional) Enable unattended security updates
- (Optional) Install and configure firewall

</details>
