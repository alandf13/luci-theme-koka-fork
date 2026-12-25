# luci-theme-koka-fork

Fork of Koka Modern for LuCI based on upstream tag `v2026.12.15-r272`.

## Changes

- **Unified blur setting** — a single **Menu and content blur** control (0–40 px, default 18) in **System → Koka → Interface** controls both menus and central panels.
- **Glass toggle** — **Glass: On/Off** switch added to Koka settings (`localStorage['koka-glass']`).
- **Background endpoint** — new CGI `theme/www/cgi-bin/luci-theme-koka-bg` serving `/etc/koka/login-bg` (PNG/JPEG detection); removed the `--bu: none !important` override.

## Installation

Requirements: OpenWrt 24.10+ with LuCI 25.x and root SSH access to the router.

### Option A — Manual install

1. Copy the repository to the router:
   ```sh
   scp -r luci-theme-koka-fork root@192.168.1.1:/root/
   ```
2. Connect to the router:
   ```sh
   ssh root@192.168.1.1
   ```
3. Run the installer:
   ```sh
   sh /root/luci-theme-koka-fork/install-koka-theme.sh
   ```
4. Reopen LuCI and refresh the page with **Ctrl+F5**.

The installer copies the theme, builds `cascade.css` from `engine/cascade.base.css` and `koka-skin.css`, and activates Koka. Existing `/etc/config/koka` settings are preserved on reinstall.

### Option B — Build and install a package

1. On a machine with Python 3, run from the repository root:
   ```sh
   python3 packages/build-packages.py --no-sign --version 2026.12.15-r272
   ```
   Outputs: `dist/luci-theme-koka_2026.12.15-r272_all.ipk` and `dist/luci-theme-koka-2026.12.15-r272.apk`.
2. Copy the package for your package manager to the router and install it:
   - opkg: `opkg install /tmp/luci-theme-koka_2026.12.15-r272_all.ipk`
   - apk: `apk add --allow-untrusted /tmp/luci-theme-koka-2026.12.15-r272.apk`
3. Refresh LuCI with **Ctrl+F5**.
