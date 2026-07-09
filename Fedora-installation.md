## <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/41/Fedora_icon_(2021).svg/960px-Fedora_icon_(2021).svg.png" height="28" alt="Fedora"> Fedora

## Index

- [Copr Recommended](#copr-recommended)
- [Download RPM](#download-rpm)
- [Manual Install](#manual-install)

## Copr Recommended

```bash
sudo dnf install dnf-plugins-core
sudo dnf copr enable vinnavannewton/monitorize
sudo dnf install monitorize
```

For touch/stylus input:

```bash
sudo usermod -aG monitorize "$USER"
```

If you use Wi-Fi mode, allow Monitorize through firewalld:

```bash
sudo firewall-cmd --permanent --add-service=mdns
sudo firewall-cmd --permanent --add-port=7110/tcp
sudo firewall-cmd --permanent --add-port=7113/udp
sudo firewall-cmd --permanent --add-port=7114/tcp
sudo firewall-cmd --reload
```

Then log out and log back in.

## Download RPM

Download the latest desktop `noarch.rpm` from the GitHub Releases page, then install it:

```bash
sudo dnf install ./monitorize-*.noarch.rpm
```

For touch/stylus input:

```bash
sudo usermod -aG monitorize "$USER"
```

Then log out and log back in.

### Wi-Fi Firewall

If you use Wi-Fi mode, allow Monitorize through firewalld:

```bash
sudo firewall-cmd --permanent --add-service=mdns
sudo firewall-cmd --permanent --add-port=7110/tcp
sudo firewall-cmd --permanent --add-port=7113/udp
sudo firewall-cmd --reload
```

If you use third display, also allow:

```bash
sudo firewall-cmd --permanent --add-port=7114/tcp
sudo firewall-cmd --reload
```

USB mode does not need firewall changes.

## Manual Install

### Step 1 — Enable RPM Fusion:

```bash
bash -c 'sudo dnf install -y https://download1.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm https://download1.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm'
```

### Step 2 — Install Core Dependencies:

```bash
sudo dnf install -y --skip-unavailable \
  gstreamer1 \
  gstreamer1-plugins-base \
  gstreamer1-plugins-bad-free \
  gstreamer1-plugins-bad-freeworld \
  gstreamer1-plugins-ugly \
  gstreamer1-plugin-libav \
  pipewire \
  pipewire-gstreamer \
  python3-dbus \
  python3-gobject \
  python3-devel \
  android-tools
```

### Step 3 — Input Permission:

```bash
echo 'KERNEL=="uinput", MODE="0660", GROUP="input"' | sudo tee /etc/udev/rules.d/99-uinput.rules
sudo udevadm control --reload-rules && sudo udevadm trigger
sudo usermod -aG input $USER
```

Log out and back in or reboot for group change to take effect.

### Step 4 — Prevent Firewall Blocking Wi-Fi Mode:

Fedora commonly uses firewalld. Allow Monitorize so Android can discover and connect to the desktop:

```bash
sudo firewall-cmd --permanent --add-service=mdns
sudo firewall-cmd --permanent --add-port=7110/tcp
sudo firewall-cmd --permanent --add-port=7113/udp
sudo firewall-cmd --reload
```

If you use third display, also allow:

```bash
sudo firewall-cmd --permanent --add-port=7114/tcp
sudo firewall-cmd --reload
```

### Step 5 — Desktop-Specific (Fedora):

### KDE Plasma:

KDE support requires Plasma 6.7+

```bash
sudo dnf install -y kscreen
```

---

### GNOME:

No extra packages needed. However, you **must** disable Mutter hardware cursor rendering so the cursor is visible on the virtual monitor stream.

Open `/etc/environment` and add this line at the bottom:

```bash
MUTTER_DEBUG_DISABLE_HW_CURSORS=1
```

Log out and back in for the change to take effect.

---

### Hyprland:

```bash
sudo dnf install -y \
  xdg-desktop-portal \
  xdg-desktop-portal-hyprland \
  xdg-desktop-portal-gtk \
  wlr-randr
```

---

## 🚀 Installation:

```bash
git clone https://github.com/vinnavannewton/project-monitorize.git
cd project-monitorize/linux
cd scripts
chmod +x install.sh
./install.sh
```

Or run manually:

```bash
./venv/bin/python3 -m monitorize
```
