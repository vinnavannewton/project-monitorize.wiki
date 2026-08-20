## openSUSE Tumbleweed

This is an experimental source-installation guide for openSUSE Tumbleweed.
Tumbleweed is a rolling distribution, so first update it fully and ensure the
desktop meets the Monitorize requirement: KDE Plasma 6.7+, GNOME 50+, or a
Hyprland release that has passed the Monitorize smoke test. A successful
installation alone does not make an older desktop version supported.

### Step 1 — Update Tumbleweed

```bash
sudo zypper refresh
sudo zypper dup
```

Reboot if the update installed a new kernel, Mesa stack, or desktop session.

### Step 2 — Install Core Dependencies

```bash
sudo zypper --non-interactive install \
  git \
  cmake \
  gcc \
  gcc-c++ \
  nodejs \
  npm \
  pkgconf-pkg-config \
  libopenssl-devel \
  libopus-devel \
  pipewire-devel \
  glib2-devel \
  wayland-devel \
  wayland-protocols-devel \
  libgbm-devel \
  libdrm-devel \
  libva-devel \
  libvdpau-devel \
  libpulse-devel \
  libcap-devel \
  libevdev-devel \
  libcurl-devel \
  libminiupnpc-devel \
  boost-devel \
  libnuma-devel \
  glslang-devel \
  vulkan-devel \
  libX11-devel \
  libxcb-devel \
  libXfixes-devel \
  libXrandr-devel \
  libXtst-devel \
  libXi-devel \
  python3 \
  python3-Jinja2 \
  python3-dbus-python \
  python3-gobject \
  python3-cairo \
  python3-pip \
  python3-PyQt6 \
  qt6-declarative-imports \
  libQt6QuickControls2-6 \
  libQt6Svg6 \
  qt6-wayland \
  avahi \
  firewalld
```

### Step 3 — Input Permission

```bash
sudo groupadd -f monitorize-input
sudo usermod -aG monitorize-input "$USER"
echo 'KERNEL=="uinput", MODE="0660", GROUP="monitorize-input"' | sudo tee /etc/udev/rules.d/99-monitorize-uinput.rules
sudo udevadm control --reload-rules && sudo udevadm trigger
sudo modprobe uinput
echo uinput | sudo tee /etc/modules-load.d/uinput.conf
```

Log out and back in, or reboot. Then verify that Sunshine can create input
devices:

```bash
test -r /dev/uinput && test -w /dev/uinput && echo "uinput ready"
```

### Step 4 — Allow Sunshine Through firewalld

```bash
# Local-network discovery
sudo firewall-cmd --permanent --add-service=mdns

# Sunshine primary display
sudo firewall-cmd --permanent --add-port=47984/tcp
sudo firewall-cmd --permanent --add-port=47989/tcp
sudo firewall-cmd --permanent --add-port=47990/tcp
sudo firewall-cmd --permanent --add-port=48010/tcp
sudo firewall-cmd --permanent --add-port=47998-48010/udp

# Optional second display
sudo firewall-cmd --permanent --add-port=49084/tcp
sudo firewall-cmd --permanent --add-port=49089/tcp
sudo firewall-cmd --permanent --add-port=49090/tcp
sudo firewall-cmd --permanent --add-port=49110/tcp
sudo firewall-cmd --permanent --add-port=49098-49110/udp

sudo firewall-cmd --reload
```

### Step 5 — Desktop-Specific Packages

#### KDE Plasma 6.7+

```bash
sudo zypper --non-interactive install kscreen6
```

#### GNOME 50+

No extra package is required. Disable Mutter hardware cursor rendering so the
cursor remains visible in the virtual-monitor stream:

```bash
echo 'MUTTER_DEBUG_DISABLE_HW_CURSORS=1' | sudo tee -a /etc/environment
```

Log out and back in afterwards.

#### Hyprland

```bash
sudo zypper --non-interactive install \
  xdg-desktop-portal \
  xdg-desktop-portal-hyprland \
  xdg-desktop-portal-gtk
```

## Installation

Clone the `main` branch and its bundled Sunshine backend:

```bash
git clone --recurse-submodules https://github.com/vinnavannewton/project-monitorize.git
cd project-monitorize
git submodule update --init --recursive
cd linux/scripts
chmod +x install.sh
./install.sh
```

> **Keep the clone:** the launcher and bundled Sunshine files use this folder.
> Moving or deleting `project-monitorize` breaks the installed application. Run
> `linux/scripts/install.sh remove` before deleting it.

### Update an Existing Installation

```bash
cd project-monitorize
git pull --ff-only --recurse-submodules
git submodule update --init --recursive
cd linux/scripts
./install.sh
```

### Encoder Drivers

AMD and Intel normally use Mesa/VA-API drivers. NVIDIA requires the matching
proprietary driver for NVENC. Sunshine can use its software encoder when no
hardware encoder is available, although performance will be lower.
