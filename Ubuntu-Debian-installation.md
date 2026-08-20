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
  gcc-14 \
  g++-14 \
  cmake \
  nodejs \
  npm \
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
  libvulkan-dev \
  libx11-dev \
  libxcb1-dev \
  libxcb-shm0-dev \
  libxcb-xfixes0-dev \
  libxfixes-dev \
  libxrandr-dev \
  libxtst-dev \
  libxi-dev \
  python3-jinja2 \
  intel-media-va-driver \
  mesa-va-drivers \
  pipewire \
  wireplumber \
  python3-dbus \
  python3-gi \
  python3-dev \
  python3-pip \
  python3-venv \
  python3-pyqt6 \
  python3-pyqt6.qtquick \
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
  psmisc \
  avahi-daemon
```

### Step 3 — Input Permission:

```bash
sudo groupadd -f monitorize-input
sudo usermod -aG monitorize-input "$USER"
echo 'KERNEL=="uinput", MODE="0660", GROUP="monitorize-input"' | sudo tee /etc/udev/rules.d/99-monitorize-uinput.rules
sudo udevadm control --reload-rules && sudo udevadm trigger
sudo modprobe uinput
echo uinput | sudo tee /etc/modules-load.d/uinput.conf
```
Log out and back in or reboot for group change to take effect.

After logging back in, verify access:

```bash
test -r /dev/uinput && test -w /dev/uinput && echo "uinput ready"
```

### Step 4 — Prevent Firewall Blocking Sunshine:

If UFW is enabled, allow Sunshine so Moonlight clients can discover and connect to the desktop:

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

### KDE Plasma:

Monitorize supports **KDE Plasma 6.7+**. Stock Kubuntu 26.04 ships Plasma 6.6,
so it is not supported yet. A future Ubuntu or Kubuntu release that ships
Plasma 6.7 or newer is supported by this requirement.

```bash
sudo apt install -y kscreen
```

---

### GNOME:

Monitorize supports **Ubuntu 26.04+ with GNOME 50+**. Ubuntu 24.04 ships an
older GNOME version, and Debian 13's default GNOME is also below this
requirement.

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
  xdg-desktop-portal-gtk
```

---

## 🚀 Installation:

Monitorize supports KDE Plasma 6.7+, GNOME 50+, and Hyprland. **Ubuntu 26.04+
with GNOME 50+ is supported.** KDE support applies to any Ubuntu/Kubuntu
release that provides Plasma 6.7+. Ubuntu 24.04, stock Kubuntu 26.04, and
Debian 13's default GNOME/Plasma versions are below these desktop requirements;
the dependency installation can succeed without making an unsupported desktop
capable of virtual-display streaming.

Clone the `main` branch and its bundled Sunshine backend:

```bash
git clone --recurse-submodules https://github.com/vinnavannewton/project-monitorize.git
cd project-monitorize
git submodule update --init --recursive
cd linux/scripts
chmod +x install.sh
./install.sh
```

> **Keep the clone:** the launcher and virtual environment point into this folder. Moving or deleting `project-monitorize` breaks the installed app. Run `linux/scripts/install.sh remove` before deleting it.

### Update an existing installation

```bash
cd project-monitorize
git pull --ff-only --recurse-submodules
git submodule update --init --recursive
cd linux/scripts
./install.sh
```

### Encoder drivers

AMD uses Mesa VA-API, Intel uses `intel-media-va-driver`, and NVIDIA requires its proprietary driver for NVENC. Monitorize can use Sunshine's software encoder when hardware encoding is unavailable.
