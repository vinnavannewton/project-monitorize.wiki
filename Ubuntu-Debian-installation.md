## <img src="https://upload.wikimedia.org/wikipedia/commons/4/4a/Debian-OpenLogo.svg" height="28" alt="Debian"> Ubuntu / Debian (APT)

### Step 1 — Enable non-free repos (Debian only, skip on Ubuntu):

```bash
sudo apt install -y software-properties-common
sudo apt-add-repository non-free
sudo apt update
```

### Step 2 — Install Core Dependencies:

```bash
sudo apt install -y \
  build-essential \
  cmake \
  pkg-config \
  git \
  libssl-dev \
  libopus-dev \
  libpipewire-0.3-dev \
  libglib2.0-dev \
  libwayland-dev \
  wayland-protocols \
  libgbm-dev \
  libdrm-dev \
  libva-dev \
  libvdpau-dev \
  libpulse-dev \
  libcap-dev \
  libevdev-dev \
  libcurl4-openssl-dev \
  libminiupnpc-dev \
  libboost-all-dev \
  libnuma-dev \
  glslang-tools \
  libx11-dev \
  libxfixes-dev \
  libxrandr-dev \
  libxtst-dev \
  libxi-dev \
  python3-jinja2 \
  gstreamer1.0-tools \
  gstreamer1.0-plugins-base \
  gstreamer1.0-plugins-good \
  gstreamer1.0-plugins-bad \
  gstreamer1.0-plugins-ugly \
  gstreamer1.0-pipewire \
  gstreamer1.0-vaapi \
  intel-media-va-driver \
  mesa-va-drivers \
  pipewire \
  wireplumber \
  python3-dbus \
  python3-gi \
  python3-dev \
  adb \
  python3-pip \
  python3-venv \
  python3-pyqt6 \
  python3-cryptography \
  libqt6svg6 \
  libqt6waylandclient6 \
  qml6-module-qtquick \
  qml6-module-qtquick-controls \
  qml6-module-qtquick-layouts \
  qml6-module-qtquick-window \
  qml6-module-qtquick-templates \
  qt6-base-dev \
  qt6-wayland \
  libxkbcommon0 \
  psmisc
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

If UFW is enabled, allow Monitorize so Android can discover and connect to the desktop:

```bash
# Local Network mDNS Discovery (Avahi / Moonlight)
sudo ufw allow 5353/udp

# Sunshine Backend — Primary Display (Instance 1)
sudo ufw allow 47984/tcp
sudo ufw allow 47989/tcp
sudo ufw allow 47990/tcp
sudo ufw allow 48010/tcp
sudo ufw allow 47998:48010/udp

# Sunshine Backend — Secondary Display (Instance 2)
sudo ufw allow 49084/tcp
sudo ufw allow 49089/tcp
sudo ufw allow 49090/tcp
sudo ufw allow 49110/tcp
sudo ufw allow 49098:49110/udp
```

### Step 5 — Desktop-Specific (Debian / Ubuntu)

### ~~KDE Plasma~~:

KDE support requires Plasma 6.7+ which isn't available on debian/ubuntu yet

```bash
sudo apt install -y kscreen
```

---

### ~~GNOME~~:

GNOME support requires GNOME 50+ which isn't available in debian/ubuntu yet.

No extra packages needed. However, you **must** disable Mutter hardware cursor rendering so the cursor is visible on the virtual monitor stream.

Open `/etc/environment` and add this line at the bottom:

```bash
MUTTER_DEBUG_DISABLE_HW_CURSORS=1
```

Log out and back in for the change to take effect.

---

### Hyprland:

```bash
sudo apt install -y \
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
