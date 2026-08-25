## <img src="https://raw.githubusercontent.com/NixOS/nixos-artwork/master/logo/nix-snowflake-colours.svg" height="28" alt="NixOS"> NixOS / Nix (Flake)

Monitorize's Nix package builds Monitorize and its customized Sunshine fork together. It does not need a separate Monitorize or Sunshine binary download.

> [!IMPORTANT]
> Sunshine is a recursive Git submodule. Do **not** use `github:` for Monitorize: that fetcher downloads a tarball and omits submodules. Use the `git+https` URL shown below. Nix 2.27 or newer and Git are required.

For a first build in a virtual machine, allocate at least **50 GiB** of virtual disk space. The Sunshine build and Nix store need significant temporary space.

### NixOS installation

#### 1. Bootstrap Git and flakes

On a fresh NixOS installation, open the normal configuration before creating `/etc/nixos/flake.nix`:

```bash
sudo nano /etc/nixos/configuration.nix
```

Add these lines inside its main `{ ... }` block. If `environment.systemPackages` already exists, add `git` to that existing list instead of creating a second one.

```nix
nix.settings.experimental-features = [ "nix-command" "flakes" ];

environment.systemPackages = with pkgs; [
  git
];
```

Apply this bootstrap configuration **before** creating a flake:

```bash
sudo nixos-rebuild switch
git --version
```

For a QEMU/virt-manager guest with SPICE clipboard support, also add:

```nix
services.qemuGuest.enable = true;
services.spice-vdagentd.enable = true;
```

Reboot the guest after enabling those services.

#### 2. Create the system flake

Replace `my-hostname` with the output of `hostname`, and replace `yourname` with the output of `whoami`.

```bash
sudo nano /etc/nixos/flake.nix
```

```nix
{
  description = "NixOS with Monitorize";

  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";

    monitorize = {
      url = "git+https://github.com/vinnavannewton/project-monitorize.git?submodules=1";
      inputs.nixpkgs.follows = "nixpkgs";
    };
  };

  outputs = { nixpkgs, monitorize, ... }: {
    nixosConfigurations.my-hostname = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux";

      modules = [
        ./configuration.nix
        monitorize.nixosModules.default
        {
          programs.monitorize.enable = true;

          # Grants this user access to /dev/uinput for touch/input.
          users.users.yourname.extraGroups = [ "monitorize-input" ];
        }
      ];
    };
  };
}
```

#### 3. Build and activate

```bash
sudo nix flake update --flake /etc/nixos monitorize
sudo nixos-rebuild switch --flake /etc/nixos#my-hostname
```

The first build can take a while. When it completes, reboot or log out and back in, then launch **Monitorize** from the application menu or run:

```bash
monitorize
```

The NixOS module installs Monitorize and bundled Sunshine, creates the `monitorize-input` group and `/dev/uinput` udev rule, loads the `uinput` kernel module, and opens the two Sunshine port ranges plus mDNS by default.

#### Update Monitorize

```bash
sudo nix flake update --flake /etc/nixos monitorize
sudo nixos-rebuild switch --flake /etc/nixos#my-hostname
```

### Pairing troubleshooting

After starting a Monitorize stream, wait a few seconds for Sunshine's local HTTPS API before entering the Moonlight PIN. If pairing reports that it cannot connect to the Sunshine API, collect:

```bash
pgrep -a sunshine
ss -ltn | grep -E '47989|47990'
tail -n 100 ~/.config/monitorize/sunshine-1/sunshine.log
```

This is a local `127.0.0.1` API check, so a firewall rule does not cause that specific error.

### Try without installing

This runs the package without configuring system-wide `/dev/uinput` access or the firewall:

```bash
nix run 'git+https://github.com/vinnavannewton/project-monitorize.git?submodules=1'
```

### Imperative install on any Linux distribution with Nix

```bash
nix profile install 'git+https://github.com/vinnavannewton/project-monitorize.git?submodules=1'
```

This cannot configure the host's `uinput` module, udev rule, user group, or firewall. Prefer the NixOS module above on NixOS. On other distributions, configure those host prerequisites manually before using touch/input or Moonlight discovery.

### Desktop-specific notes

The package supplies `kscreen-doctor` for KDE. Hyprland supplies `hyprctl` as part of the running desktop environment.

For **GNOME**, add this to your NixOS configuration:

```nix
environment.variables.MUTTER_DEBUG_DISABLE_HW_CURSORS = "1";
```

Monitorize supports Plasma 6.7+, GNOME 50+, and supported Hyprland releases. AMD and Intel require the host VA-API driver; NVIDIA requires the proprietary driver for NVENC. Sunshine software encoding remains available as a fallback.
