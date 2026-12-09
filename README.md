# Ovis

Your coding agents, on desktop, phone and browser. Ovis runs on the computer where your agents
work, and your phone or any browser connects to it. It is built on
[herdr](https://github.com/herdrdev/herdr) and never replaces herdr, its sessions or your own
terminal.

## Install

On Linux or macOS, run:

```bash
curl -fsSL https://raw.githubusercontent.com/Mineru98/ovis-releases/main/install.sh | sh
```

If you already use herdr or the Herdr app, this sets Ovis up beside it.

### Requirements

- Linux x64 or arm64, or macOS. Windows is not supported, and there is no build for Alpine or
  32-bit ARM.
- `curl` and `git`.
- herdr 0.9.0 or newer. The installer installs herdr if it is missing.

You do not need Bun, Node, Python or a compiler.

### Before you run it

The installer works for your user only, without `sudo`. It can change the following:

- **herdr.** It installs herdr if it is missing.
- **Ovis.** It installs the release's compiled server into `~/.local/share/ovis`, after checking
  the release's signature and each file's size and SHA-256. It adds Ovis to herdr as a plugin, so
  Ovis starts with herdr.
- **Tailscale.** If Tailscale is running, it serves the app to your tailnet with `tailscale serve`
  and prints the address as a QR code. This changes your Tailscale configuration.
- **Startup.** If herdr is not running, the installer starts it, and may set up a service that
  starts it again:
  - On a Linux PC used without a desktop, a user service named `ovis-herdr`. This needs
    lingering, which the installer turns on if it can do so without a password.
  - On a Mac, the `sh.ovis.herdr-server` LaunchAgent, which starts herdr at login.

With herdr, to set up no service and leave lingering as it is, add `--no-service`:

```bash
curl -fsSL https://raw.githubusercontent.com/Mineru98/ovis-releases/main/install.sh | sh -s -- --no-service
```

To serve Tailscale on a specific HTTPS port, for example to keep 443 free:

```bash
curl -fsSL https://raw.githubusercontent.com/Mineru98/ovis-releases/main/install.sh | OVIS_TAILSCALE_HTTPS_PORT=8443 sh
```

On a PC that has herdr-core (`hc`, the core the Herdr desktop app runs on) and no herdr, the
installer installs neither herdr nor the plugin, and runs Ovis on herdr-core. It sets up a user
service that starts Ovis at login: `ovis.service` on Linux (with systemd), or the
`sh.ovis.server` LaunchAgent on macOS.

## Check that it works

```bash
curl -s http://127.0.0.1:7317/api/health
```

The answer is JSON that contains `"ok":true`. Then open <http://127.0.0.1:7317> in your browser.

`ovis status` shows what is running, and `ovis stop` stops Ovis.

## Use it on your phone

Scan the installer's QR code with a phone signed in to the same Tailscale account. Open the
address in your browser and add it to your home screen.

- Without a token (see [Security](#security)), your own Tailscale devices get in as you. Other
  people's logins are refused.
- To let in another device, pair it: **Settings → Phone & devices** on the PC shows a six-digit
  code and a QR code.

If Tailscale was not running when you installed, start it and run the install command again, with
the same options.

This distribution provides no hosted relay or app by default. You do not need an account to
connect over Tailscale.

## Security

Anyone who can reach a server that has no token and no paired device can type into your terminals.
Ovis listens on `127.0.0.1` by default. Do not bind it to `0.0.0.0` or a LAN address, or put it
behind a proxy other people can reach, without a token (`OVIS_TOKEN`).

On a PC other people log in to, set a token too: without it, any local user counts as this PC.

With the herdr plugin, this creates a token without printing it and restarts Ovis:

```bash
CONFIG_ENV="$(herdr plugin config-dir mineru98.ovis)/env"
touch "$CONFIG_ENV" && chmod 600 "$CONFIG_ENV"
printf 'OVIS_TOKEN=%s\n' "$(openssl rand -hex 32)" >> "$CONFIG_ENV"
herdr plugin action invoke mineru98.ovis.stop
herdr plugin action invoke mineru98.ovis.start
```

On herdr-core, add the `OVIS_TOKEN=` line to `~/.config/ovis/env` instead, then restart Ovis.

A token sent over plain `http://` can be read on the network path, so use HTTPS for any address
others can reach.

## Update

Run the install command again, with the same options. It installs nothing when you already have
that version.

## About this repository

It holds the installer (`install.sh`) and the release assets for Ovis: the compiled server, the web
client, signed manifests, remote PC bundles, the Rust PTY host, the ACP keeper and the launcher. It
does not hold the source code of Ovis.
