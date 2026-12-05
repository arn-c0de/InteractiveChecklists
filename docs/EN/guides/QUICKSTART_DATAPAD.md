<div align="center">
	<a href="../../../README.md">Home</a> | <a href="../docnavigation.md">Documentation Navigation</a>
</div>

# Quick Start: DataPad Server and App Setup

This guide connects DCS World to the Android app for live telemetry and tactical data.
The **Windows GUI installer** is the recommended and easiest way.
For Linux/macOS or a command-line start, see [Command-line start](#command-line-start-linuxmacos--advanced).

**Contents**

1. [Install the DCS export script](#1-install-the-dcs-export-script)
2. [Python requirement](#2-python-requirement)
3. [Initial setup (GUI installer)](#3-initial-setup-gui-installer)
4. [Server setup (GUI)](#4-server-setup-gui)
5. [QR code pairing](#5-qr-code-pairing)
6. [Android app setup](#6-android-app-setup)
7. [Finish and start the server](#7-finish-and-start-the-server)
8. [Data status and indicators](#8-data-status-and-indicators)
- [Troubleshooting QR registration](#troubleshooting-qr-registration)
- [Unblocking files in DCS World](#unblocking-files-in-dcs-world)
- [Security summary](#security-summary)
- [Command-line start (Linux/macOS / advanced)](#command-line-start-linuxmacos--advanced)

---

## 1. Install the DCS export script

The **GUI installer** automatically installs `Export.lua` to your DCS Scripts folder during the setup wizard:

- **Auto-detection** of the DCS Saved Games folder
- **Version detection**: shows the current and the new version
- **Backup creation**: backs up an existing `Export.lua`
- **Version comparison**: asks before overwriting an existing `Export.lua`
- **Optional skip**: you can skip this step and install manually

**Manual installation (alternative)**

1. Copy `Export.lua` from `scripts/DCS-SCRIPTS-FOLDER-Experimental`
2. Paste it into your DCS Scripts folder: `%USERPROFILE%\Saved Games\DCS\Scripts\`

The script lets DCS write **entity batches** and **player telemetry files** into a subfolder that the Python forwarder reads.

After installing (automatically or manually), start or reload your mission, **or** restart DCS, to activate the export script.

---

## 2. Python requirement

The Python forwarder (**DataPad Server**) requires a **local Python installation**.

- On Windows, installing Python via the **Microsoft Store** (Python 3.12+) is recommended.
- The GUI installer (`run_installer.bat`) automatically:
  - creates a **virtual environment (venv)** if not present,
  - installs all required Python packages into it,
  - detects your DCS installation and Saved Games folder,
  - configures network settings and firewall rules (optional).

To update packages, re-run `run_installer.bat`. To remove everything, delete the created `venv` folder.

---

## 3. Initial setup (GUI installer)

1. Open the folder `scripts/DCS-SCRIPTS-FOLDER-Experimental`.
2. **Start the GUI installer** by double-clicking `run_installer.bat`.
   The installer installs dependencies and opens its window *(the first run takes 1–2 minutes)*.

<p align="center">
	<img src="../../../images/datapadserver_gui_wizard.png" alt="Server First Installation Wizard" width="360" /><br/>
	<em>Server first installation wizard</em>
</p>

3. The **first-time setup wizard** guides you through:
   - **DCS installation detection**
   - **Export.lua installation** with version detection
   - **Dependency installation**
   - **Server configuration** (bind IP, ports, etc.)
   - **Firewall setup** (optional) for the server ports

4. After setup, the main window opens with these tabs:
   - **Dashboard**: server status and control (Start/Stop)
   - **Device Management**: authorized devices and QR codes
   - **Server Configuration**: network and security settings
   - **Installation Settings**: DCS paths and file locations
   - **Health Checks**: system diagnostics and firewall configuration
   - **Logs**: real-time server log

<p align="center">
	<img src="../../../images/datapadserver_gui_healthcheck.png" alt="Server health-checks" width="360" /><br/>
	<em>Server health window</em>
</p>

---

## 4. Server setup (GUI)

### Configure server settings

<p align="center">
	<img src="../../../images/datapadserver_gui_settings.png" alt="Server settings page" width="360" /><br/>
	<em>Server settings window</em>
</p>

1. Open the **Server Configuration** tab.
2. Configure:
   - **Bind IP**: IP address of the PC where DCS is running *(example: `192.168.1.100`)*
   - **Target IP**: Android devices in your Wi-Fi network *(example: `192.168.1.255` for broadcast, or `192.168.1.*` for all devices in the subnet)*
   - **Data Port**: UDP port for telemetry *(default: `5010`)*
   - **Handshake Port**: UDP port for device handshakes *(default: `5011`)*
   - **Update Interval**: how often data is sent *(default: `100 ms`)*
   - **Enable Proof-of-Work (PoW)**: recommended for security *(default: disabled)*
   - **PoW Difficulty** *(default: `16 bits`)*
3. Click **"Save Configuration"**.

For target IPs you can enter specific IPs, use broadcast (`192.168.1.255`), or use a wildcard pattern (`192.168.1.*`).

### Start the server

1. Go to the **Dashboard** tab.
2. Click **"Start Server"**.
3. The status shows **"● Server Running"** (green) when active.
4. The **Logs** tab shows real-time server output.

**Tip:** You can minimize the GUI to the system tray; the server keeps running in the background.

---

## 5. QR code pairing

<p align="center">
	<img src="../../../images/datapadserver_gui_devicelist.png" alt="Datapad device list and qr registration" width="360" /><br/>
	<em>DataPad device list and QR code registration</em>
</p>

1. **Start the server** from the Dashboard tab *(if not already running)*.
2. Go to the **Device Management** tab.
3. Click **"Generate Token"**.
   - If the server is not running, you are asked to start it.
   - The token is valid for 10 minutes.
4. A dialog shows:
   - **QR code**: scan it with the Android app (see [Android app setup](#6-android-app-setup))
   - **Token details**: server IP, port, expiration time
   - **Registration status**: shows when a device registers successfully

<p align="center">
	<img src="../../../images/datapadserver_gui_qrcode.png" alt="Datapad QR-Code Registration" width="360" /><br/>
	<em>DataPad QR code registration</em>
</p>

5. The GUI **detects the registration automatically**: the device is added to the authorized list in real time, **no server restart needed**.
6. *(Optional)* Add devices manually with **"Add Device"** (device name, device ID, public key in Base64).

More details: [QR registration](../features/qr_registration.md) · [QR registration quick start (CLI)](../features/qr_registration_quickstart.md)

---

## 6. Android app setup

<p align="center">
	<img src="../../../images/setup_datapad_settings_activate.png" alt="APP DataPad Activate Toggle" width="360" /><br/>
	<em>Activate the in-app DataPad functions</em>
</p>

1. Open the Android app.
2. Go to **Settings → DataPad**.
3. Turn **DataPad ON**.

<p align="center">
	<img src="../../../images/setup_datapad_settings.png" alt="APP DataPad Settings button" width="360" /><br/>
	<em>DataPad settings menu</em>
</p>

4. Open the **DataPad popup** with the **FAB button**.
5. Tap **Settings** in the DataPad popup.

<p align="center">
	<img src="../../../images/setup_datapad_setup_devicename.png" alt="APP DataPad Device Name" width="360" /><br/>
	<em>Enter your device name</em>
</p>

6. Enter a device name.

<p align="center">
	<img src="../../../images/setup_datapad_setup_ip-server.png" alt="APP DataPad Setup Ip and QR-code" width="360" /><br/>
	<em>Enter your server IP and scan the QR code</em>
</p>

7. Scroll down, set your **Server IP** (recommended), then go to **QR code setup**.
   For manual setup, copy the device name, ID and public key into a new entry in `authorized_devices.json`.
8. Tap **Scan QR Code**.
9. Scan the QR code shown on your PC *(first time only; registers your device securely)*.
10. Enable the **toggle** in the DataPad popup.
    If the correct server is selected, a **heartbeat is sent every 30 seconds**.

---

## 7. Finish and start the server

<p align="center">
	<img src="../../../images/datapadserver_gui_main.png" alt="Server main window" width="360" /><br/>
	<em>Server main window</em>
</p>

1. After successful registration, open **Device Management → Devices**.
   Your device appears in the list as **Authorized / Connected**.
2. Go back to the **Dashboard** tab.
3. Click **"Start Server"** to run the server with the registered device active.

✅ **Done!** The app now receives **live telemetry and tactical data** from DCS.

---

## 8. Data status and indicators

When a **DCS mission is running** and you are **seated in an aircraft**, the DataPad Server sends live data to the app.
The status is shown in the **top info bar**:

- 🔴 **Red**: no incoming data / no mission running
- 🟡 **Yellow**: mission running, but not in an aircraft / no active live data
- 🟢 **Green**: in an aircraft and receiving **telemetry and/or tactical unit live data**

---

## Troubleshooting QR registration

- **Android network permissions**: the app needs the `INTERNET` permission and network access (no restrictive work profile).
- **Android firewall / antivirus / VPN**: some devices block UDP; allow the app temporarily and retry.
- **Same Wi-Fi**: phone/tablet and PC must be in the same local network (same subnet). Mobile data or another Wi-Fi will not reach a local server.
- **Server IP**: the IP in the QR code must match the server bind IP, and the server must run on that interface.
- **Handshake port**: the port in the QR payload (e.g. `5011`) must match the server handshake port; firewall rules must allow incoming UDP on it.
- **Server listening**: the server log should show "Listening for handshakes on" with the expected IP:port.
- **Token validity**: tokens are time-limited and single-use; generate a new one if expired or used.
- **Specific errors**: `sendto failed: EPERM` on Android usually means the app is blocked from sending packets (firewall, VPN or missing permissions).

Still stuck? Ask in [GitHub Discussions](https://github.com/arn-c0de/InteractiveChecklists/discussions) with app logs (`adb logcat`) and server logs, or open an issue with the **"QR Registration problem"** template.

---

## Unblocking files in DCS World

Some DCS files may be blocked by **Group Policy** or **antivirus software**, which can prevent correct operation.

**Using PowerShell (recommended)**: open **Windows PowerShell** as Administrator and run:

```powershell
# single file
Unblock-File "C:\Program Files\Eagle Dynamics\DCS World\bin\lua-dxgui.dll"

# all DLL files at once
Get-ChildItem "C:\Program Files\Eagle Dynamics\DCS World\bin\*.dll" | Unblock-File
```

**Alternative: repair DCS**: open the **DCS Launcher** → **Settings** (gear icon) → **Repair**, and wait for it to finish. This restores and unblocks all affected files.

---

## Security summary

- The connection is encrypted (AES-256 + ECDH handshake).
- Only registered devices can connect (QR code or manual list).
- The first connection is remembered (Trust on First Use), which protects against fake servers later.
- Optional Proof-of-Work (anti-spam) can be enabled in the **Server Configuration** tab.

For most users the **QR code method** is secure enough and very simple.
Details: [ECDH usage guide](../technical/ECDH_USAGE_GUIDE.md) · [AES-GCM encryption](../technical/AES_GCM_ENCRYPTION.md) · [Security policy](../../../SECURITY.md)

---

## Command-line start (Linux/macOS / advanced)

The GUI installer is **Windows-only**. For Linux/macOS or command-line control:

```bash
cd scripts/DCS-SCRIPTS-FOLDER-Experimental
python -m venv venv
source venv/bin/activate          # Linux/macOS
# or on Windows: venv\Scripts\activate
pip install -r requirements.txt
python forward_parsed_udp.py --authorized-devices authorized_devices.json --host YOUR_PC_IP --port 5010 --skip-qr-prompt
```

Use `--skip-qr-prompt` to disable the interactive QR prompt; the GUI generates tokens separately.

The Windows TUI (`install.bat`/`run.bat`) was replaced by the GUI installer in version 1.0.25+. For the legacy TUI, use branch `1.0.24`.

**Tactical units (entity contacts):** enable **Entity Tracking** and run the forwarder with entity tracking enabled to receive live markers. See [Entity Tracking](../technical/README_ENTITY_TRACKING.md) and [Tactical Units Tracking](../features/TACTICAL_UNITS_TRACKING.md).

For full DataPad usage and configuration, see [DataPad Feature](../features/DATAPAD_FEATURE.md).
DataPad is in **Phase 1 (experimental)**; next up is 2-way communication to send data back to DCS.
