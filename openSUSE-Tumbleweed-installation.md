## <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/49/OpenSUSE_Tumbleweed_green_logo.svg/330px-OpenSUSE_Tumbleweed_green_logo.svg.png" height="28" alt="openSUSE Tumbleweed"> openSUSE Tumbleweed

## Index

- [Method 1: Install the RPM (Recommended)](#method-1-install-the-rpm-recommended)

- [Method 2: Install from source (Advanced)](#method-2-install-from-source-advanced)

## Method 1: Install the RPM (Recommended)

### Step 1 — Download the RPM

Open the [latest Monitorize release](https://github.com/vinnavannewton/project-monitorize/releases/latest) and download the RPM built for **openSUSE Tumbleweed x86_64**.

### Step 2 — Install Monitorize

```bash
cd ~/Downloads
sudo zypper install --allow-unsigned-rpm ./monitorize-[0-9]*.tw.x86_64.rpm
```

### Step 3 — Enable touch and input

The RPM creates the `monitorize-input` group, installs the `/dev/uinput` rule,
and configures the `uinput` module. Add your user to that group:

```bash
sudo usermod -aG monitorize-input "$USER"
```

### Step 4 — Allow Moonlight connections

```bash
sudo firewall-cmd --permanent --add-service=monitorize
sudo firewall-cmd --reload
```

If you do not use firewalld, configure the equivalent rules in your firewall.

## Encoder drivers

Make sure an encoder is available: AMD uses Mesa VA-API, Intel uses the Intel
media VA-API driver, and NVIDIA requires its proprietary driver for NVENC.
Software encoding is available as a slower fallback.

## Desktop-specific setup

### KDE Plasma 6.7+

```bash
sudo zypper --non-interactive install kscreen6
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
sudo zypper --non-interactive install \
  xdg-desktop-portal \
  xdg-desktop-portal-hyprland \
  xdg-desktop-portal-gtk
```

### Finish the RPM installation

Restart to apply group membership, `uinput`, and desktop environment changes:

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

### Step 1 — Update Tumbleweed

```bash
sudo zypper refresh
sudo zypper dup
```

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

reboot. Then verify that Sunshine can create input devices:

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

Disable Mutter hardware cursor rendering so the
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
