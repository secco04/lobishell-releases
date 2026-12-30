# LobiShell Desktop

LobiShell is a connection manager and terminal for people who look after servers. SSH, Mosh, RDP,
VNC and Proxmox VE open as tabs in one window, next to a file browser, port forwards, snippets and a
password safe. It runs on Windows, Linux and macOS and is the desktop sibling of the LobiShell
Android app.

You don't need an account, and there is no LobiShell cloud. Your data stays on your computer unless
you turn on sync, which goes to your own WebDAV server or Google Drive.

**[Download the latest version](https://github.com/secco04/lobishell-releases/releases/latest)** ·
[how to install it](#installing)

This repository only holds the release files.

## What it does

### Connections

| Type | How it opens |
|---|---|
| SSH | Tab with a full terminal |
| Mosh | Tab; built in, so no `mosh-client` is needed on your computer. The host needs `mosh-server` |
| RDP | Tab. With an RD Gateway, shared drives or all monitors, the system's own RDP client opens instead |
| VNC | Tab, directly or through an SSH host |
| Proxmox VE | The Proxmox web UI in a tab, plus a VM and container list with start/stop, snapshots and settings |
| RustDesk | Your installed RustDesk client: in a tab on Linux, in its own window on Windows and macOS |
| Telnet, serial port, local shell | Tab |

### SSH

- Log in with a password, a private key, a user certificate or a FIDO2 security key, including
  two-factor prompts.
- Post-quantum key exchange (ML-KEM-768 with X25519) with every server that offers it, such as
  OpenSSH 9.9 and later.
- Reach hosts through jump hosts or a SOCKS5 proxy. Agent and X11 forwarding are supported.
- Local, remote and dynamic (SOCKS5) port forwards keep running without an open terminal.
- Port knocking before connecting, and Wake-on-LAN for hosts that are switched off.

### Working with servers

- **Terminal:** split view, typing into all panes at once, a tmux session picker, optional session
  recording with replay.
- **Files:** browse over SFTP, upload and download files, download whole folders, edit text files. The
  editor keeps a file's encoding and line endings, and a save that is cut off doesn't lose the old
  version.
- **Snippets:** save commands and run them by hand or every few minutes.
- **Monitoring:** CPU, memory, disk and temperatures of Linux hosts over SSH.
- **Network scan:** find hosts on your local network and save them as connections.
- **Agent:** use an AI command-line tool such as Claude Code that is already installed on a remote
  host.

### Passwords

- The Password Safe is encrypted with its own master password (AES-256-GCM) and shows TOTP codes.
- Browser extensions for Chrome, Edge, Brave, Opera and Firefox fill in and save logins.
- The app can lock itself after a period of inactivity.

### Sync, import and export

- Sync connections, identities, port forwards, snippets and folders with the Android app and other
  computers, through WebDAV or Google Drive.
- Import from `~/.ssh/config`, PuTTY, mRemoteNG and `.rdp` files. Export to `ssh_config` or CSV.
- Open a Devolutions Remote Desktop Manager SQLite file as a shared workspace. This needs
  PowerShell 7 and the `Devolutions.PowerShell` module.

The interface is available in 12 languages.

## What it doesn't do

- **No telemetry.** The app contacts the hosts you connect to, the sync service you set up, and
  GitHub to check for updates.
- **No automatic error reports.** *Report a problem* collects logs and, if you want, recorded steps
  with pictures of the app window in one file. You can look through it first, encrypt it, and send it
  by mail yourself.
- **No hosted service.** There is no LobiShell server that stores your data or relays connections.
- **No VPN.** It uses the network your computer already has.
- **No server components.** `mosh-server`, tmux and AI tools have to be installed on the host by you.
- **No teams.** It is built for one person.
- **No FTP.** The file browser speaks SFTP only.

### Current limits

- **RDP:** no sound in a tab. The system's own RDP client plays it.
- **Mosh:** a jump host or SOCKS5 proxy only carries the sign-in. The session itself is UDP and has to
  reach the host directly.
- **File browser:** whole folders can be downloaded but not uploaded, and only empty folders can be
  deleted.
- **Sync:** the Password Safe is not synced.
- **Linux:** packages are x86-64 only.
- **RustDesk and SPICE consoles** need RustDesk or virt-viewer installed.

## Security

- **Saved passwords and keys** are encrypted through the operating system: DPAPI on Windows, Keychain
  on macOS, the system keyring on Linux. On Linux without a keyring they are stored **unencrypted**,
  and the app warns you about it.
- **Sync** only uploads passwords and keys if you set a sync password. The file is then encrypted on
  your computer first. Without a sync password, everything else is uploaded unencrypted.
- **Host identity:** SSH host keys and self-signed RDP and Proxmox certificates are confirmed the
  first time and remembered. If one changes, the app asks again.
- **Session recording** is off by default. Recordings are plain text and can contain secrets.
- **Updates** installed from within the app are checked against an Ed25519 signature first. That is
  what the `.sig` and `.sig2` files of a release are for.

## Installing

Get the latest version from the
[releases page](https://github.com/secco04/lobishell-releases/releases/latest).

| System | File |
|---|---|
| Windows | `LobiShell.Setup.<version>.exe` |
| Debian, Ubuntu, Mint | `.deb` |
| Fedora, openSUSE | `.rpm` |
| Arch | `.pacman` |
| Other Linux | `.AppImage` |
| macOS 13 or later (Apple Silicon and Intel) | the command below |

The Password Safe browser extensions are the two `lobishell-password-safe-…` zip files.

**Windows:** the installer has no code-signing certificate, so SmartScreen may warn you. Choose
"More info" → "Run anyway".

**macOS:** run this in Terminal:

```bash
curl -fsSL https://github.com/secco04/lobishell-releases/releases/latest/download/install-mac.sh | bash
```

It picks the right build, checks it against the release's checksums and installs it into
`/Applications`. The app is not notarized by Apple. If you download the zip in a browser instead,
allow it once under System Settings → Privacy & Security → "Open Anyway".

If macOS blocks hosts on your local network, allow LobiShell under System Settings → Privacy &
Security → Local Network. Where that switch has no effect, which is common in virtual machines, use
"Connect through relay anyway" in the warning bar. The relay needs Apple's Command Line Tools.
