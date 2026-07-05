## <img src="https://raw.githubusercontent.com/NixOS/nixos-artwork/master/logo/nix-snowflake-colours.svg" height="28" alt="NixOS"> NixOS / Nix (Flake)
A Nix flake is included — all dependencies are handled automatically.

### Try without installing:

```bash
nix run github:vinnavannewton/ProjectMonitorize
```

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
Log out and back in, or reboot, so the changes takes effect.

The NixOS module installs the app, creates the dedicated `monitorize-input` group, creates the udev rule for `/dev/uinput`, and loads the `uinput` kernel module.

### Prevent Firewall Blocking Wi-Fi Mode:

Allow Monitorize so Android can discover and connect to the desktop:

```nix
networking.firewall = {
  allowedTCPPorts = [ 7110 ];
  allowedUDPPorts = [ 5353 7113 ];
};
```

If you use third display, also allow TCP `7114`:

```nix
networking.firewall = {
  allowedTCPPorts = [ 7110 7114 ];
  allowedUDPPorts = [ 5353 7113 ];
};
```

---

### Install imperatively (any distro with Nix):

```bash
nix profile install github:vinnavannewton/ProjectMonitorize
```

### Desktop-Specific (NixOS):

KDE Plasma and Hyprland tools (`kscreen-doctor`, `wlr-randr`) are bundled in the package wrapper — no extra packages needed.

For **GNOME**, add this to your NixOS config:

```nix
environment.variables.MUTTER_DEBUG_DISABLE_HW_CURSORS = "1";
```
