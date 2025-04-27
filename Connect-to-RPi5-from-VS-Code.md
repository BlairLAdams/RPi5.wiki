# Connect to a Fresh Headless Raspberry Pi OS Lite Using VS Code

This guide explains how to connect to a freshly flashed, headless Raspberry Pi OS Lite using VS Code and SSH without a monitor or keyboard.

## Flash Raspberry Pi OS Lite with SSH Enabled

<details>
<summary>Expand Flashing Instructions</summary>

Use Raspberry Pi Imager:

- Select Raspberry Pi OS Lite (64-bit).
- Click the gear icon before writing to the SD card.
- Set the following options:
  - Enable SSH
  - Set a username and password
  - Configure Wi-Fi settings if applicable
  - Set a hostname (optional, such as `rpi5.local`)
- Write the image to the SD card.

If SSH was not enabled during flashing:

- Mount the `boot` partition of the SD card.
- Create an empty file named `ssh` (no extension) in the `boot` directory.

</details>

## Find the Raspberry Pi's IP Address

<details>
<summary>Expand Finding IP Address</summary>

After inserting the SD card and powering on the Pi, find its IP address:

- Check your router's device list or the Eero app.
- If a hostname was set, try:
  ```
  ping rpi5.local
  ```
- Record the IP address, for example `192.168.7.250`.

</details>

## Install the Remote - SSH Extension in VS Code

<details>
<summary>Expand VS Code Setup</summary>

- Open VS Code.
- Go to Extensions (Ctrl+Shift+X or ⌘+Shift+X).
- Search for "Remote - SSH".
- Install the extension published by Microsoft.

This extension allows remote development over SSH connections.

</details>

## Connect to the Pi from VS Code

<details>
<summary>Expand Connection Methods</summary>

### Option A: Quick Connect (One-Time)

- Open the VS Code Command Palette (Ctrl+Shift+P or ⌘+Shift+P).
- Select:
  ```
  Remote-SSH: Connect to Host...
  ```
- Enter the SSH connection string:
  ```
  pi@192.168.7.250
  ```
  Replace `pi` and the IP address as appropriate.

### Option B: Permanent SSH Config Entry

Create or edit the SSH configuration file:

```
~/.ssh/config
```

Add:

```
Host rpi5
    HostName 192.168.7.250
    User pi
    Port 22
```

After saving, you can connect through VS Code by selecting:
```
Remote-SSH: Connect to Host ➔ rpi5
```

</details>

## Optional: Configure SSH Key Authentication

<details>
<summary>Expand SSH Key Setup</summary>

To avoid entering your password each time:

- Generate an SSH key pair if you do not have one:
  ```
  ssh-keygen
  ```
- Copy the public key to the Pi:
  ```
  ssh-copy-id pi@192.168.7.250
  ```

This enables passwordless SSH authentication.

</details>

## Troubleshooting Common Issues

<details>
<summary>Expand Troubleshooting Tips</summary>

| Symptom | Likely Cause | Resolution |
|:--------|:-------------|:-----------|
| SSH connection times out | Incorrect IP address or boot failure | Verify Pi boot and network configuration |
| Password prompt repeats | Incorrect username or password | Confirm username and password match settings used during flashing |
| Host key verification warning | Reflashed SD card or changed device | Accept the new host key and proceed |

</details>

## Summary Checklist

<details>
<summary>Expand Summary</summary>

- Flash Pi OS Lite with SSH enabled
- Find the Pi’s IP address or hostname
- Install and configure the Remote - SSH extension
- Connect using IP address or hostname
- (Optional) Set up a permanent SSH configuration
- (Optional) Set up SSH key authentication

</details>
