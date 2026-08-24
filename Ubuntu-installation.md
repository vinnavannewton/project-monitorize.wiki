## Ubuntu (APT)

Monitorize supports **Ubuntu 26.04 AMD64** with KDE Plasma 6.7+, GNOME 50+, or
a supported Hyprland session.

## Index

- [Method 1: Install the DEB (Recommended)](#method-1-install-the-deb-recommended)

- [Method 2: Install from source (Advanced)](#method-2-install-from-source-advanced)

## Method 1: Install the DEB (Recommended)

### Step 1 — Download the DEB

Open the [latest Monitorize release](https://github.com/vinnavannewton/project-monitorize/releases/latest) and download the DEB built for **Ubuntu 26.04 AMD64**.

### Step 2 — Install Monitorize

```bash
cd ~/Downloads
sudo apt install ./monitorize_[0-9]*_amd64.deb
```

### Step 3 — Enable touch and input

The DEB creates the `monitorize-input` group, installs the `/dev/uinput` rule,
and configures the `uinput` module. Add your user to that group:

```bash
sudo usermod -aG monitorize-input "$USER"
```

### Step 4 — Allow Moonlight connections

If you use firewalld, enable the Monitorize service installed by the DEB:

```bash
sudo firewall-cmd --permanent --add-service=monitorize
sudo firewall-cmd --reload
```

If you use UFW instead, allow mDNS and both Sunshine instances:

```bash
sudo ufw allow 5353/udp
sudo ufw allow 47984/tcp
sudo ufw allow 47989/tcp
sudo ufw allow 47990/tcp
sudo ufw allow 48010/tcp
sudo ufw allow 47998:48010/udp
sudo ufw allow 49084/tcp
sudo ufw allow 49089/tcp
sudo ufw allow 49090/tcp
sudo ufw allow 49110/tcp
sudo ufw allow 49098:49110/udp
```

If you use another firewall, configure the equivalent rules.

## Encoder drivers

Make sure an encoder is available: AMD uses Mesa VA-API, Intel uses the Intel
media VA-API driver, and NVIDIA requires its proprietary driver for NVENC.
Software encoding is available as a slower fallback.

## Desktop-specific setup

### KDE Plasma 6.7+

```bash
sudo apt install -y kscreen
```

### GNOME 50+

Disable Mutter hardware cursor rendering so the cursor remains visible in the
virtual-monitor stream:

```bash
sudo sh -c 'touch /etc/environment &&
  sed -i "/^MUTTER_DEBUG_DISABLE_HW_CURSORS=/d" /etc/environment &&
  printf "%s\\n" "MUTTER_DEBUG_DISABLE_HW_CURSORS=1" >> /etc/environment'
```

### Hyprland

```bash
sudo apt install -y \
  xdg-desktop-portal \
  xdg-desktop-portal-hyprland \
  xdg-desktop-portal-gtk
```

### Finish the DEB installation

Restart to apply group membership, `uinput`, and desktop-environment changes:

```bash
reboot
```

After logging back in, verify input access:

```bash
test -r /dev/uinput && test -w /dev/uinput && echo "uinput ready"
```

Launch Monitorize from the application menu or run:

```bash
monitorize
```

## Method 2: Install from source (Advanced)

### Step 1 — Install Core Dependencies:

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

### Step 2 — Input Permission:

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

### Step 3 — Prevent Firewall Blocking Sunshine:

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

### Step 4 — Desktop-Specific (Ubuntu)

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
older GNOME version and does not meet this requirement.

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

### Step 5 — Clone and install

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
