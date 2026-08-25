## <img src="https://raw.githubusercontent.com/NixOS/nixos-artwork/master/logo/nix-snowflake-colours.svg" height="28" alt="NixOS"> NixOS / Nix (Flake)

Requires Nix 2.27+ and Git. Monitorize must use a `git+https` source URL because it includes recursive Sunshine submodules. A source build needs roughly 50 GiB of free VM disk space.

### Prerequisites

On a stock NixOS installation, enable flakes and install Git in the system configuration:

```nix
nix.settings.experimental-features = [ "nix-command" "flakes" ];
environment.systemPackages = with pkgs; [ git ];
```

Apply the configuration normally before using the flake.

### NixOS

Create `/etc/nixos/flake.nix`. Replace `my-hostname` and `yourname`:

```nix
{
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
          users.users.yourname.extraGroups = [ "monitorize-input" ];
        }
      ];
    };
  };
}
```

Build and install:

```bash
sudo nix flake update --flake /etc/nixos monitorize
sudo nixos-rebuild switch --flake /etc/nixos#my-hostname
```

Log out and back in, then launch `monitorize`. The module installs Monitorize and Sunshine, configures `/dev/uinput`, and opens the required Sunshine firewall ports.

### Update

```bash
sudo nix flake update --flake /etc/nixos monitorize
sudo nixos-rebuild switch --flake /etc/nixos#my-hostname
```

### Run without the NixOS module

```bash
nix run 'git+https://github.com/vinnavannewton/project-monitorize.git?submodules=1'
```

Or install it in a Nix profile:

```bash
nix profile install 'git+https://github.com/vinnavannewton/project-monitorize.git?submodules=1'
```

These commands do not configure `/dev/uinput` access or the firewall.

### GNOME

```nix
environment.variables.MUTTER_DEBUG_DISABLE_HW_CURSORS = "1";
```

Monitorize supports Plasma 6.7+, GNOME 50+, and supported Hyprland releases. AMD/Intel need VA-API drivers; NVIDIA needs the proprietary driver for NVENC. Software encoding is available as a fallback.
