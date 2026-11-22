# LobiShell Desktop - downloads

SSH, Mosh, RDP, VNC and RustDesk client for Windows, Linux and macOS - the desktop sibling of the
LobiShell Android app. This repository only holds the release files; get them under
[Releases](https://github.com/secco04/lobishell-releases/releases/latest).

- **Windows:** `LobiShell Setup <version>.exe`
- **Linux:** `.deb` (Ubuntu/Debian/Mint), `.x86_64.rpm` (Fedora/openSUSE), `.pacman` (Arch), or the `.AppImage`
- **macOS:** in Terminal

  ```bash
  curl -fsSL https://github.com/secco04/lobishell-releases/releases/latest/download/install-mac.sh | bash
  ```

  It picks the Apple Silicon or Intel build, checks it against `SHA256SUMS-mac.txt` and installs it
  into `/Applications`. The app is signed with LobiShell's own certificate but not notarized by
  Apple, so a zip downloaded in a browser has to be allowed once under System Settings → Privacy &
  Security → "Open Anyway".

The `.sig` files let the app install updates itself after checking their signature.
