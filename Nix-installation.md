## <img src="https://raw.githubusercontent.com/NixOS/nixos-artwork/master/logo/nix-snowflake-colours.svg" height="28" alt="NixOS"> NixOS / Nix (Flake)

A Nix flake is included. App dependencies are handled automatically.

No separate `python3-devel` / `python3-dev` package is needed on NixOS or Nix. The flake builds Monitorize with Nix's Python package set.

### Try without installing:

```bash
nix run github:vinnavannewton/ProjectMonitorize
```

> `nix run` only runs the app. It does not configure system uinput permissions.
> For touch/stylus input on NixOS, use the declarative NixOS module below.

### Install on NixOS (declarative):

Add the flake to your system configuration:

```nix
# flake.nix
{
  inputs.monitorize.url = "github:vinnavannewton/ProjectMonitorize";

  outputs = { nixpkgs, monitorize, ... }: {
    nixosConfigurations.myhost = nixpkgs.lib.nixosSystem {
      modules = [
        monitorize.nixosModules.default
        {
          programs.monitorize.enable = true;

          # Replace <yourname> with your Linux username.
          users.users.<yourname>.extraGroups = [ "monitorize-input" ];
        }
      ];
    };
  };
}
```

Then rebuild:

```bash
sudo nixos-rebuild switch
```

Log out and back in, or reboot, so the group change takes effect.

The NixOS module installs the app, creates the dedicated `monitorize-input` group, creates the udev rule for `/dev/uinput`, and loads the `uinput` kernel module.

### Install imperatively (any distro with Nix):

```bash
nix profile install github:vinnavannewton/ProjectMonitorize
```

> `nix profile install` only installs the app. It does not create system groups, udev rules, or load kernel modules.
> On non-NixOS distros, follow that distro's input permission setup.
> On NixOS, the declarative module is recommended.

### Desktop-Specific (NixOS):

KDE Plasma and Hyprland tools (`kscreen-doctor`, `wlr-randr`) are bundled in the package wrapper — no extra packages needed.

For **GNOME**, add this to your NixOS config:

```nix
environment.variables.MUTTER_DEBUG_DISABLE_HW_CURSORS = "1";
```