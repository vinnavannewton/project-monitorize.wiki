## <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/1/13/Arch_Linux_%22Crystal%22_icon.svg/330px-Arch_Linux_%22Crystal%22_icon.svg.png" height="28" alt="Arch Linux"> Arch Linux (Pacman)

### Step 1 — Install Core Dependencies:

```bash
sudo pacman -S --needed \
  base-devel \
  cmake \
  gcc \
  pkgconf \
  git \
  openssl \
  opus \
  pipewire \
  glib2 \
  wayland \
  wayland-protocols \
  mesa \
  libdrm \
  libva \
  libvdpau \
  libpulse \
  libcap \
  libevdev \
  curl \
  miniupnpc \
  boost \
  numactl \
  glslang \
  libx11 \
  libxfixes \
  libxrandr \
  libxtst \
  libxi \
  gstreamer \
  gst-plugins-base \
  gst-plugins-good \
  gst-plugins-bad \
  gst-plugins-ugly \
  gst-libav \
  gst-plugin-pipewire \
  wireplumber \
  python \
  python-jinja \
  python-cryptography \
  python-dbus \
  python-evdev \
  python-gobject \
  python-pip \
  python-virtualenv \
  python-pyqt6 \
  python-zeroconf \
  qt6-declarative \
  qt6-svg \
  qt6-wayland \
  x264 \
  android-tools
```

### Step 2 — Input Permission:

```bash
echo 'KERNEL=="uinput", MODE="0660", GROUP="input"' | sudo tee /etc/udev/rules.d/99-uinput.rules
sudo udevadm control --reload-rules && sudo udevadm trigger
sudo modprobe uinput
echo uinput | sudo tee /etc/modules-load.d/uinput.conf
sudo usermod -aG input $USER
```
Log out and back in or reboot for group change to take effect.

### Step 3 — Prevent Firewall Blocking Wi-Fi Mode:

Arch does not enable a firewall by default. If you use UFW, allow Monitorize so Android can discover and connect to the desktop:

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

# Enable and start Avahi for local network mDNS discovery
sudo systemctl enable --now avahi-daemon
```

### Step 4 — Desktop-Specific (Arch)

### KDE Plasma:

KDE support requires Plasma 6.7 and above

```bash
sudo pacman -S --needed kscreen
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
sudo pacman -S --needed \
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
