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
  qt6-base-dev \
  libxkbcommon0 \
  psmisc \
  liboeffis1 \
  liboeffis-dev
```

### Step 3 — Input Permission:

```bash
echo 'KERNEL=="uinput", MODE="0660", GROUP="input"' | sudo tee /etc/udev/rules.d/99-uinput.rules
sudo udevadm control --reload-rules && sudo udevadm trigger
sudo usermod -aG input $USER
```
Log out and back in or reboot for group change to take effect.

### Step 4 — Prevent Firewall Blocking Wi-Fi Mode:

If UFW is enabled, allow Monitorize so Android can discover and connect to the desktop:

```bash
sudo ufw allow 5353/udp
sudo ufw allow 7110/tcp
sudo ufw allow 7113/udp
```

If you use third display, also allow:

```bash
sudo ufw allow 7114/tcp
```

### Step 5 — Desktop-Specific (Debian / Ubuntu)

### ~~KDE Plasma~~:

KDE support requires Plasma 6.7+ which isn't avaliable on debian/ubuntu yet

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
