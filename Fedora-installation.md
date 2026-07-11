## <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/41/Fedora_icon_(2021).svg/960px-Fedora_icon_(2021).svg.png" height="28" alt="Fedora"> Fedora

## Index

- [Method 1: Copr Recommended](#method-1-copr-recommended)
- [Method 2: Download RPM](#method-2-download-rpm)
- [Method 3: Manual Install](#method-3-manual-install)

## Method 1: Copr Recommended

Monitorize uses RPM Fusion's `x264enc` encoder and `avdec_h264` decoder. Enable
RPM Fusion first:

```bash
sudo dnf install \
  https://download1.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm
```

Then install Monitorize:

```bash
sudo dnf install dnf-plugins-core
sudo dnf copr enable vinnavannewton/monitorize
sudo dnf install monitorize
```

The RPM installs all application dependencies, grants the active desktop
session access to touch/stylus input, and configures firewalld for Monitorize.
No group or port commands are needed.

## Method 2: Download RPM

Enable RPM Fusion using the command above. Download the latest desktop
`x86_64.rpm` from the GitHub Releases page, then install it:

```bash
sudo dnf install ./monitorize-*.x86_64.rpm
```

The downloaded RPM provides the same automatic dependencies, input permission,
and firewall setup as the Copr package.

## Method 3: Manual Install

### Step 1 — Enable RPM Fusion:

```bash
sudo dnf install -y \
  https://download1.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm
```

### Step 2 — Install Core Dependencies:

```bash
sudo dnf install -y --skip-unavailable \
  gstreamer1 \
  gstreamer1-plugins-base \
  gstreamer1-plugins-bad-free \
  gstreamer1-plugins-ugly \
  gstreamer1-plugin-libav \
  pipewire \
  pipewire-gstreamer \
  gcc \
  pkgconf-pkg-config \
  wayland-devel \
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
sudo firewall-cmd --permanent --add-port=7117/udp
sudo firewall-cmd --reload
```

If you use an additional display, also allow its video port:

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
