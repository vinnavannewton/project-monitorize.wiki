## <img src="https://raw.githubusercontent.com/NixOS/nixos-artwork/master/logo/nix-snowflake-colours.svg" height="28" alt="NixOS"> NixOS / Nix (Flake)

Requires Nix 2.27+ and Git. Monitorize must use a `git+https` source URL because it includes recursive Sunshine submodules. A source build needs roughly 50 GiB of free VM disk space.

On x86_64, the default package builds Sunshine with NVIDIA CUDA/NVENC,
VA-API, KWin/Wayland/portal capture, and software encoding. CUDA is compiled
into Sunshine at build time; NVIDIA hardware is not required to build it. AMD
and Intel hosts use VA-API when their host drivers support it, with software
encoding available as a fallback. The optional `monitorize-no-cuda` package
omits CUDA. NixOS must allow the unfree CUDA toolkit packages when building the
default package; NVIDIA users generally already allow unfree packages for the
NVIDIA driver. The flake allows only CUDA-named unfree packages in its own
package set.

### Prerequisites

On a stock NixOS installation, enable flakes and install Git in the system configuration:

```nix
nix.settings.experimental-features = [ "nix-command" "flakes" ];
environment.systemPackages = with pkgs; [ git ];
```

Apply the configuration normally before using the flake.

If your NixOS configuration does not already allow the CUDA toolkit packages,
add this narrowly scoped permission to `configuration.nix`:

```nix
nixpkgs.config.allowUnfreePredicate = pkg:
  pkgs.lib.hasPrefix "cuda" (pkgs.lib.getName pkg);
```

Then rebuild NixOS before building Monitorize. You can install the no-CUDA
variant instead with `programs.monitorize.package = pkgs.monitorizeNoCuda;`.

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

Log out and back in, then launch `monitorize`. The module installs Monitorize
and its private Sunshine, configures `/dev/uinput`, enables Avahi service
publishing for Moonlight discovery, and opens the required Sunshine firewall
ports. The CUDA-enabled package can still use VA-API or software encoding on
systems without an NVIDIA GPU.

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
