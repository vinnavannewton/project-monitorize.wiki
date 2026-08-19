## <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/41/Fedora_icon_(2021).svg/960px-Fedora_icon_(2021).svg.png" height="28" alt="Fedora"> Fedora

## Index

- [Method 1: Manual Install Recommended](#method-1-manual-install-recommended)

## Method 1: Manual Install Recommended

### Step 1 — Enable RPM Fusion:

```bash
bash -c 'sudo dnf install -y https://download1.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm'
```

### Step 2 — Install Core Dependencies:

```bash
sudo dnf install -y --skip-unavailable \
  git \
  cmake \
  gcc \
  gcc-c++ \
  pkgconf-pkg-config \
  openssl-devel \
  opus-devel \
  pipewire-devel \
  glib2-devel \
  wayland-devel \
  wayland-utils \
  wayland-protocols-devel \
  mesa-libgbm-devel \
  libdrm-devel \
  libva-devel \
  libvdpau-devel \
  pulseaudio-libs-devel \
  libcap-devel \
  libevdev-devel \
  libcurl-devel \
  miniupnpc-devel \
  boost-devel \
  numactl-devel \
  glslang \
  libX11-devel \
  libXfixes-devel \
  libXrandr-devel \
  libXtst-devel \
  libXi-devel \
  gstreamer1 \
  gstreamer1-plugins-base \
  gstreamer1-plugins-good \
  gstreamer1-plugins-bad-free \
  gstreamer1-plugins-ugly-free \
  gstreamer1-plugin-openh264 \
  gstreamer1-plugin-libav \
  gstreamer1-vaapi \
  pipewire \
  pipewire-gstreamer \
  python3 \
  python3-jinja2 \
  python3-dbus \
  python3-gobject \
  python3-devel \
  python3-pip \
  python3-virtualenv \
  python3-pyqt6 \
  python3-cryptography \
  qt6-qtdeclarative \
  qt6-qtquickcontrols2 \
  qt6-qtsvg \
  qt6-qtwayland \
  android-tools
```

### Step 3 — Input Permission:

```bash
echo 'KERNEL=="uinput", MODE="0660", GROUP="input"' | sudo tee /etc/udev/rules.d/99-uinput.rules
sudo udevadm control --reload-rules && sudo udevadm trigger
sudo modprobe uinput
echo uinput | sudo tee /etc/modules-load.d/uinput.conf
sudo usermod -aG input $USER
```

Log out and back in or reboot for group change to take effect.

### Step 4 — Prevent Firewall Blocking Wi-Fi Mode:

Fedora commonly uses firewalld. Allow Monitorize so Android can discover and connect to the desktop, if you don't have firewallD you can skip this step:

```bash
# Local Network mDNS Discovery (Avahi / Moonlight)
sudo firewall-cmd --permanent --add-service=mdns

# Sunshine Backend — Primary Display (Instance 1)
sudo firewall-cmd --permanent --add-port=47984/tcp
sudo firewall-cmd --permanent --add-port=47989/tcp
sudo firewall-cmd --permanent --add-port=47990/tcp
sudo firewall-cmd --permanent --add-port=48010/tcp
sudo firewall-cmd --permanent --add-port=47998-48010/udp

# Sunshine Backend — Secondary Display (Instance 2)
sudo firewall-cmd --permanent --add-port=49084/tcp
sudo firewall-cmd --permanent --add-port=49089/tcp
sudo firewall-cmd --permanent --add-port=49090/tcp
sudo firewall-cmd --permanent --add-port=49110/tcp
sudo firewall-cmd --permanent --add-port=49098-49110/udp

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

GNOME support requires GNOME 50+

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

### Option A — From Pre-built Release Tarball (Recommended):

1. Download the latest `monitorize-*-linux-x86_64.tar.gz` from Releases.
2. Extract and run the installer:

```bash
tar -xzf monitorize-*-linux-x86_64.tar.gz
cd monitorize-*-linux-x86_64
chmod +x install.sh
./install.sh
```

### Option B — Build & Install from Source (Git):

```bash
git clone --recursive https://github.com/vinnavannewton/project-monitorize.git
cd project-monitorize/linux/scripts
chmod +x install.sh
./install.sh
```

Or run directly without desktop integration:

```bash
cd project-monitorize/linux
./venv/bin/python3 -m monitorize
```
