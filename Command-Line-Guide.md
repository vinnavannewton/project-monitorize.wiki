# Monitorize Command-Line Guide

Set up the Monitorize host, edit its settings, and control streaming from a terminal or over SSH. Use a build that includes the CLI and matching host setup helpers.

| Installation | Command |
| --- | --- |
| Native package | `monitorize` |
| Source install | `linux/venv/bin/monitorize` from the checkout root |
| Flatpak | `flatpak run com.vinnavan.Monitorize` |

The examples use `monitorize`. For a source checkout with an existing virtual environment, you can also run `venv/bin/python -m monitorize` from the `linux` directory. For administrator actions, run the host CLI outside Flatpak.

## Set up and connect

Run the commands as the account that will host the stream. If you use SSH for administrator actions, connect with a terminal using `ssh -t USER@HOST` and authorize the requested changes when prompted.

```sh
monitorize setup --status
monitorize setup --input --firewall
"${EDITOR:-nano}" "$(monitorize config path)"
monitorize reload
monitorize start
monitorize status
```

- `setup` by itself initializes the JSON profile. `setup --status` checks permissions, firewall scope, and host dependencies.
- `--input` grants access for mouse, keyboard, and touch input. If setup reports that a fresh desktop login is required, sign out and back in before testing input.
- `--firewall` opens the Monitorize ports. For firewalld, review the zones in `setup --status` and add `--zone ZONE` to select the intended network. Repeat `--zone` to select more than one.
- Use `setup --kms` if the selected capture method requires KMS permission. Use `setup --vkms` if you need to authorize passwordless virtual display creation with the installed monitorize-vkms component. `vkms enable` and `vkms disable` manage that authorization separately.
- If terminal authorization is unavailable on a source install, run `python3 scripts/stage-remote-login.py` from the checkout root and follow its printed installation steps for the matching host helpers.

Desktop hosting uses a running graphical session. The Monitorize window can stay closed, and the controller keeps running after SSH disconnects. Use the address and port shown by `status` to add the host in Moonlight if discovery does not find it. When Moonlight shows a PIN, run `monitorize pair` and enter it at the prompt. Run `monitorize stop` to stop hosting.

## Edit monitorize.json

`config path` and `config init` both prepare the profile and print its path. Edit the generated file so you have the keys and values for your build.

| Section | What you can configure |
| --- | --- |
| `general` | Desktop preferences, listener startup and recovery, streaming backend, and display layout behavior |
| `primary` | Extend or Mirror, display creator or mirror target, resolution, refresh rate, audio, capture, and encoding |
| `second` | Settings for the second virtual display. Set `enabled` to `true` to use it with Extend. |
| `presets` | Saved display configurations |
| `sunshine` | Advanced settings for desktop-managed Sunshine instances `1` and `2` |
| `startup.desktop` | Whether Monitorize starts at desktop login |
| `boot` | Current login-screen policy. Change it with the authorized `boot` commands. |

For example, set `primary.resolution` to `"1920x1080"` and `primary.fps` to `"60"` for a fixed mode. Set `primary.use_client_display_settings` to `true` to take the mode from Moonlight in Extend. For Extend, set `primary.virtual_display_creator` to `"native"` or `"vkms"`. Set `streaming_customized` to `true` on a display to use explicit encoder, codec, and GPU choices. Keep the generated `schema_version` and keys. The file uses standard JSON, with double-quoted strings and unquoted booleans such as `true`.

Save the file in your editor, then run `monitorize reload`. If validation fails, Monitorize keeps the last accepted settings. If hosting is stopped, the next `start` uses the saved settings. If a running session needs a disruptive restart, `status` shows the pending change. Run `monitorize reload --restart` when you are ready to interrupt the stream.

## Host before login

On a supported display manager with the remote-login components installed, run `monitorize boot status` to check readiness. Use `monitorize boot enable` to enroll the host or `monitorize boot enable-next-boot` to schedule enrollment for the next boot. Follow any reboot instruction shown by the command.

| Command | What it does |
| --- | --- |
| `boot start` / `boot stop` | Resume or pause the login-screen listener for this boot. |
| `boot disable` | Turn off boot hosting. |
| `boot login-virtual-on` / `boot login-virtual-off` | Select a supported virtual display or the existing display for the login screen on the next boot. |
| `boot timeout --seconds 30` | Set the idle display cleanup delay. Accepts 1–600 seconds. |
| `boot-wifi status` | List saved Wi-Fi profiles and their eligibility for connecting before login. |
| `boot-wifi configure --profile UUID` | Configure the selected profile and prompt for its password. Use `--password-stdin` to read the password from standard input. |

Pair with the login-screen host using the same `pair` command. After logging into the desktop from Moonlight, reconnect if the login-screen stream ends during the handoff.

## Other commands

| Command | What it does |
| --- | --- |
| `status --json` | Show machine-readable listener state. Desktop status also shows the selected profile and pending configuration changes. |
| `pair --list` | List pending requests. Use `pair --request ID` when more than one client is waiting. Use `--instance 1` or `--instance 2` to select a display and `--pin-stdin` to supply the PIN through standard input. |
| `preset list` / `preset launch "Tablet"` | List presets or start one without changing the default settings. Launch a preset with desktop hosting stopped and boot remote login disabled. |
| `boot recover` / `boot recover-disable` | Resume interrupted boot maintenance or retry disabling boot hosting. |
| `recover network` | Recover NetworkManager. |
| `recover vkms` / `recover restart-vkms` | Recover or restart the VKMS host service. |
| `recover repair-boot` / `recover boot-controller` | Repair supported source-install boot assets or restore the managed desktop controller. |

Run `monitorize --help` to list commands or `monitorize COMMAND --help` for a command's options. Use `--json` with commands that support it when scripting. PINs and Wi-Fi passwords belong in the prompt or standard input.
