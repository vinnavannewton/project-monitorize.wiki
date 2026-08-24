## <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/41/Fedora_icon_(2021).svg/960px-Fedora_icon_(2021).svg.png" height="28" alt="Fedora"> Fedora

Monitorize supports Fedora 44 x86_64 with KDE Plasma 6.7+, GNOME 50+, or a
supported Hyprland session.

## Index

- [Method 1: Install the RPM (Recommended)](#method-1-install-the-rpm-recommended)

- [Method 2: Install from source (Advanced)](#method-2-install-from-source-advanced)

## Method 1: Install the RPM (Recommended)

The RPM contains Monitorize, the KDE virtual-output helper, and the pinned
Sunshine backend. You do not need Git, compilers, npm, CMake, submodules, or a
permanent source checkout.

### Step 1 — Download the RPM

Open the [latest Monitorize release](https://github.com/vinnavannewton/project-monitorize/releases/latest).

### Step 2 — Install Monitorize

```bash
cd ~/Downloads
sudo dnf install ./monitorize-[0-9]*.fc44.x86_64.rpm
```

### Step 3 — Enable touch and input

The RPM creates the `monitorize-input` group, installs the `/dev/uinput` rule,
and configures the `uinput` module. Add your user to that group:

```bash
sudo usermod -aG monitorize-input "$USER"
```

### Step 4 — Allow Moonlight connections

If you use firewalld, enable the Monitorize service installed by the RPM.

```bash
sudo firewall-cmd --permanent --add-service=monitorize
sudo firewall-cmd --reload
```

If you do not use firewalld, configure the equivalent rules in your firewall.

## Encoder drivers

Make sure encoders are properly installed in your system, AMD uses Mesa VA-API, Intel uses the Intel media VA-API driver, and NVIDIA
requires its proprietary driver for NVENC. 

## Desktop-specific setup

### KDE Plasma 6.7+

```bash
sudo dnf install -y kscreen
```

### GNOME 50+

Disable Mutter hardware cursor rendering so the cursor remains visible in the
virtual-monitor stream:

```bash
sudo sh -c 'touch /etc/environment &&
  sed -i "/^MUTTER_DEBUG_DISABLE_HW_CURSORS=/d" /etc/environment &&
  printf "%s\n" "MUTTER_DEBUG_DISABLE_HW_CURSORS=1" >> /etc/environment'
```

### Hyprland

```bash
sudo dnf install -y \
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

## 

## Method 2: Install from source (Advanced)

Use this method if you want to build Monitorize and its pinned Sunshine backend
from source. The source installation remains tied to its cloned directory.

### Step 1 — Enable RPM Fusion

```bash
bash -c 'sudo dnf install -y https://download1.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm'
```

### Step 2 — Install build dependencies

```bash
sudo dnf install -y --skip-unavailable \
  git \
  cmake \
  gcc \
  gcc-c++ \
  nodejs \
  npm \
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
  vulkan-loader-devel \
  libX11-devel \
  libxcb-devel \
  libXfixes-devel \
  libXrandr-devel \
  libXtst-devel \
  libXi-devel \
  pipewire \
  python3 \
  python3-jinja2 \
  python3-dbus \
  python3-gobject \
  python3-devel \
  python3-pip \
  python3-virtualenv \
  python3-pyqt6 \
  qt6-qtdeclarative \
  qt6-qtquickcontrols2 \
  qt6-qtsvg \
  qt6-qtwayland \
  avahi
```

### Step 3 — Configure input permission

```bash
sudo groupadd -f monitorize-input
sudo usermod -aG monitorize-input "$USER"
echo 'KERNEL=="uinput", MODE="0660", GROUP="monitorize-input"' | sudo tee /etc/udev/rules.d/99-monitorize-uinput.rules
sudo udevadm control --reload-rules && sudo udevadm trigger
sudo modprobe uinput
echo uinput | sudo tee /etc/modules-load.d/uinput.conf
```

### Step 4 — Configure firewalld

If you use firewalld, allow mDNS and both Sunshine instances:

```bash
sudo firewall-cmd --permanent --add-service=mdns

sudo firewall-cmd --permanent --add-port=47984/tcp
sudo firewall-cmd --permanent --add-port=47989/tcp
sudo firewall-cmd --permanent --add-port=47990/tcp
sudo firewall-cmd --permanent --add-port=48010/tcp
sudo firewall-cmd --permanent --add-port=47998-48010/udp

sudo firewall-cmd --permanent --add-port=49084/tcp
sudo firewall-cmd --permanent --add-port=49089/tcp
sudo firewall-cmd --permanent --add-port=49090/tcp
sudo firewall-cmd --permanent --add-port=49110/tcp
sudo firewall-cmd --permanent --add-port=49098-49110/udp

sudo firewall-cmd --reload
```

Complete the relevant [desktop-specific setup](#desktop-specific-setup) above.

### Step 5 — Clone and install

```bash
git clone --recurse-submodules https://github.com/vinnavannewton/project-monitorize.git
cd project-monitorize
git submodule update --init --recursive
cd linux/scripts
chmod +x install.sh
./install.sh
```

> **Keep the clone:** the launcher and virtual environment point into this
> folder. Moving or deleting `project-monitorize` breaks the source
> installation. Run `linux/scripts/install.sh remove` before deleting it.

Restart after installation, then verify input access:

```bash
reboot
```

```bash
test -r /dev/uinput && test -w /dev/uinput && echo "uinput ready"
```

### Update a source installation

```bash
cd project-monitorize
git pull --ff-only --recurse-submodules
git submodule update --init --recursive
cd linux/scripts
./install.sh
```
