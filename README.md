<div align="center">

# ***<u>Linux Systems & Security Troubleshooting Runbook</u>***

**OS:** Debian ***|*** Parrot OS **|** **Focus:** *Systems & Security* **|** **Maintainer:** KUBiRedruM

</div>

> ***"<u>Never run sudo blindly</u>—understand what it changes and how to undo it."*** — *KUBiRedruM*

<u>A practical, copy-pasteable troubleshooting and hardening reference covering</u>**:** *DEB822 APT repository repair, USB/kernel diagnostics (`usbmuxd`, `USBGuard`), `systemd.link` networking, firewall configuration, and SSH hardening.*

---

## **Repository Structure**

```text
linux-systems-runbook/
├── README.md
├── configs/
│   ├── systemd/
│   │   └── 10-usb-tether.link
│   └── ssh/
│       └── 99-hardening.conf
└── scripts/
    └── nm-dispatcher-usb.sh
```

---

<div align="center">

## ***<u>1. Package Management & DEB822 APT Repair</u>***

</div>

### Inspect Active APT Configuration & Sources
```bash
# Check effective APT configuration and active mirror/proxy settings
apt-config dump | grep -E "Acquire::http|Dir::Etc"

# List all legacy (.list) and modern DEB822 (.sources) repository files
ls -la /etc/apt/sources.list /etc/apt/sources.list.d/
```

### Valid DEB822 Format (`/etc/apt/sources.list.d/parrot.sources`)
```yaml
Types: deb
URIs: https://deb.parrot.sh/parrot
Suites: lory lory-security lory-backports
Components: main contrib non-free non-free-firmware
Signed-By: /usr/share/keyrings/parrot-archive-keyring.gpg
```

### Fix Mirror Redirects & `tmpfs` Log Persistence
```bash
# Disable HTTP pipelining if a mirror drops connections during large updates
echo 'Acquire::http::Pipeline-Depth "0";' | sudo tee /etc/apt/apt.conf.d/99no-pipelining

# Recreate missing APT log directory when /var/log is mounted on volatile tmpfs
sudo mkdir -p /var/log/apt && sudo chmod 755 /var/log/apt
```

---

<div align="center">

## ***<u>2. Kernel, USB Hardware & USBGuard Diagnostics</u>***

</div>

### Live Kernel & USB Bus Inspection
```bash
# Watch live kernel hardware and driver events with human-readable timestamps
sudo dmesg -wH

# Display USB device hierarchy and bound kernel drivers (e.g., ipheth, cdc_ether)
lsusb -t
```

### Debug `usbmuxd` (iOS USB Multiplexing)
```bash
# Stop background daemon and run in foreground with verbose output
sudo systemctl stop usbmuxd
sudo usbmuxd -f -v
```

### Authorize Blocked Devices in USBGuard
```bash
# List connected USB devices and identify blocked device IDs
sudo usbguard list-devices

# Temporarily allow a device for the current session
sudo usbguard allow-device <DEVICE_ID>

# Permanently append device rule to policy
sudo usbguard allow-device <DEVICE_ID> -p
```

---

<div align="center">

## ***<u>3. Network Automation & `systemd` Plumbing</u>***

</div>

### Prevent MAC Address Overrides on USB Tethering (`systemd.link`)
Create `/etc/systemd/network/10-usb-tether.link` so `systemd-udevd` preserves the hardware MAC address on `ipheth` interfaces:
```ini
[Match]
Driver=ipheth

[Link]
MACAddressPolicy=none
```
Apply the rule cleanly:
```bash
sudo udevadm control --reload-rules
sudo udevadm trigger --subsystem-match=net
```

### NetworkManager Dispatcher Hook
Create `/etc/NetworkManager/dispatcher.d/99-usb-tether.sh` (must be owned by `root` and executable):
```bash
#!/bin/sh
INTERFACE="$1"
STATUS="$2"

if [ "$INTERFACE" = "usb0" ] && [ "$STATUS" = "up" ]; then
    logger -t nm-dispatcher "USB tethering interface $INTERFACE is up"
fi
```
Set required permissions:
```bash
sudo chown root:root /etc/NetworkManager/dispatcher.d/99-usb-tether.sh
sudo chmod 755 /etc/NetworkManager/dispatcher.d/99-usb-tether.sh
```

---

<div align="center">

## ***<u>4. Firewall Rules (UFW & `nftables`)</u>***

</div>

### UFW Baseline Policy
```bash
# Set strict default-deny incoming and default-allow outgoing policies
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Allow SSH with brute-force rate limiting (max 6 connections per 30s)
sudo ufw limit ssh

# Enable firewall and verify active rules
sudo ufw enable
sudo ufw status verbose
```

### Inspect Low-Level `nftables` Ruleset
```bash
# View the live kernel packet-filtering tables directly
sudo nft list ruleset
```

---

<div align="center">

## ***<u>5. SSH Hardening</u>***

</div>

### Drop-In Hardening Config (`/etc/ssh/sshd_config.d/99-hardening.conf`)
```text
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
PermitEmptyPasswords no
X11Forwarding no
MaxAuthTries 3
```

### Validate & Reload Safely
```bash
# Never restart sshd without validating syntax first!!!
sudo sshd -t && sudo systemctl reload sshd
```

---

<div align="center">

## ***<u>6. Operational Risk Awareness & Root Hygiene</u>***

</div>

* ***<u>Backup Before Modifying</u>:*** Always copy critical config files (`sudo cp file.conf file.conf.bak`) before editing.
* ***<u>Test Configs First</u>:*** Validate syntax (`sshd -t`, `nft -c -f`, `systemd-analyze verify`) prior to restarting core daemons.
* ***<u>Inspect Service Failures</u>:*** Use `journalctl -u <service> -b -p err` to isolate boot and service errors instead of guessing.
* ***<u>Avoid Blind Rebuilds</u>:*** Do not run `update-initramfs -u` or `grub-mkconfig` unless kernel modules, disk encryption, or early-boot parameters actually changed.
