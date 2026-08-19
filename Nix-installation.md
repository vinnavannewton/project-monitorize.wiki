## <img src="https://raw.githubusercontent.com/NixOS/nixos-artwork/master/logo/nix-snowflake-colours.svg" height="28" alt="NixOS"> NixOS / Nix (Flake)
A Nix flake is included — all dependencies are handled automatically.

### Try without installing:

```bash
nix run github:vinnavannewton/project-monitorize
```

### Install on NixOS (declarative):

Add the flake to your system configuration:
```nix
# flake.nix
{
  inputs.monitorize.url = "github:vinnavannewton/project-monitorize";

  outputs = { nixpkgs, monitorize, ... }: {
    nixosConfigurations.myhost = nixpkgs.lib.nixosSystem {
      modules = [
        monitorize.nixosModules.default
        {
          programs.monitorize.enable = true;

          # Automatically opens firewall ports for streaming (default: true)
          # programs.monitorize.openFirewall = true;

          # Replace <yourname> with your Linux username.
          users.users.<yourname>.extraGroups = [ "monitorize-input" ];
        }
      ];
    };
  };
}
```
Log out and back in, or reboot, so the changes take effect.

The NixOS module installs the app, creates the dedicated `monitorize-input` group, creates the udev rule for `/dev/uinput`, loads the `uinput` kernel module, and opens the firewall ports.

### Prevent Firewall Blocking Wi-Fi Mode (Manual / Non-Module):

If not using `programs.monitorize.openFirewall`, allow the ports manually in `configuration.nix`:

```nix
networking.firewall = {
  allowedTCPPorts = [ 47984 47989 47990 48010 49084 49089 49090 49110 ];
  allowedUDPPorts = [ 5353 ];
  allowedUDPPortRanges = [
    { from = 47998; to = 48010; }
    { from = 49098; to = 49110; }
  ];
};
```

---

### Install imperatively (any distro with Nix):

```bash
nix profile install github:vinnavannewton/project-monitorize
```

### Desktop-Specific (NixOS):

KDE Plasma and Hyprland tools (`kscreen-doctor`, `wlr-randr`) are bundled in the package wrapper — no extra packages needed.

For **GNOME**, add this to your NixOS config:

```nix
environment.variables.MUTTER_DEBUG_DISABLE_HW_CURSORS = "1";
```
