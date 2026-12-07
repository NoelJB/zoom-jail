# zoom-jail

Confine Zoom floating toolbars and video overlays to a single X11 virtual workspace on Linux without hijacking `Esc` from Emacs or Vim.

## Why This Exists

On Linux X11 desktops, Zoom's client creates floating screen-share control bars and video overlays (`as_toolbar`, `as_preview`, `annotate_toolbar`, and `zoom_linux_float_video_window`) using X11 `override_redirect` flags or sticky window hints. As a result:

1. **Workspace pollution:** Floating toolbars and video thumbnails follow you across every virtual workspace, covering browser tabs, terminals, and editors.
2. **The `Esc` key trap:** Zoom's built-in shortcut to hide floating meeting controls (`Ctrl+Alt+Shift+H`) registers a global `Esc` listener to restore the bar—breaking modal editors like Emacs and Vim even when Zoom does not have focus.
3. **No `zoomus.conf` option:** While `enableMiniWindow=false` disables the minimized-window thumbnail, Zoom exposes no configuration setting to confine screen-share toolbars or floating video overlays to a single workspace.

`zoom-jail` watches X11 `_NET_CURRENT_DESKTOP` property events via `xprop -spy` and uses `xdotool` to unmap Zoom's visible floating overlays whenever you switch away from Zoom's workspace, remapping only those windows when you return.

## Features

* **Zero non-stdlib Python dependencies:** Uses only Python 3 standard library modules alongside standard X11 CLI utilities.
* **Auto-detects Zoom's workspace:** Tracks whichever workspace currently holds your main Zoom `Meeting` or `Zoom Workplace` window, or locks to an explicit 0-based workspace index passed on the CLI.
* **Emacs & Vim safe:** Unmaps X11 windows directly without triggering Zoom's global `Esc` listener.
* **Crash-resilient:** Queries live X11 window IDs dynamically on each workspace switch, surviving Zoom crashes and restarts.
* **Safe XID cleanup:** Tracks unmapped window IDs in memory, verifies Zoom ownership before remapping (preventing accidental interaction with recycled X11 resource IDs), and restores hidden overlays on `SIGINT`, `SIGTERM`, and `SIGHUP`.
* **Wayland-aware:** Detects `XDG_SESSION_TYPE=wayland` and exits cleanly, since Wayland compositors isolate surfaces per workspace natively.

## Requirements

* Python 3.10+
* Standard X11 command-line tools: `xprop`, `xdotool`, and `wmctrl`

### Installing Dependencies

* **Debian / Ubuntu / Linux Mint:**
  ```bash
  sudo apt update && sudo apt install -y xdotool wmctrl x11-utils
  ```
* **Fedora:**
  ```bash
  sudo dnf install -y xdotool wmctrl xorg-x11-utils
  ```
* **Arch Linux:**
  ```bash
  sudo pacman -S --needed xdotool wmctrl xorg-xprop
  ```

## Installation

```bash
git clone https://github.com/NoelJB/zoom-jail.git
cd zoom-jail
install -Dm755 zoom-jail ~/.local/bin/zoom-jail
```

*(Ensure `~/.local/bin` is in your `$PATH`, or copy `zoom-jail` to `/usr/local/bin/zoom-jail`.)*

## Usage

### Auto-Detect Zoom's Workspace (Recommended)

Run `zoom-jail` in the background (before or after launching Zoom):

```bash
zoom-jail &
```

Whichever workspace holds your main Zoom `Meeting` window acts as Zoom's home workspace. Switching to any other workspace hides Zoom's floating toolbars and video thumbnails; switching back restores them.

### Lock to a Specific Workspace

Pass a **0-based** X11 workspace index (most desktop environments and window managers label workspaces starting at `1` in their UI, which corresponds to X11 index `0`, workspace `2` corresponds to `1`, and so on; you can verify indices with `wmctrl -d`):

```bash
zoom-jail 1 &
```

### Command-Line Help

```bash
zoom-jail --help
```

## Optional: Autostart via `systemd` User Service

A sample `systemd` user unit is provided in `contrib/zoom-jail.service` (configured with `ConditionEnvironment=XDG_SESSION_TYPE=x11` so it only starts on X11 sessions):

```bash
mkdir -p ~/.config/systemd/user
cp contrib/zoom-jail.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now zoom-jail.service
```

*(Note: `contrib/zoom-jail.service` invokes `%h/.local/bin/zoom-jail` by default; update `ExecStart` if you installed `zoom-jail` elsewhere.)*

## Troubleshooting

If a future Zoom release introduces a new floating overlay window title that is not hidden automatically, start a screen share and inspect the X11 window tree:

```bash
xwininfo -tree -root | grep -iE "zoom|toolbar|preview"
```

Add the matching window name to `OVERLAY_NAMES` at the top of `zoom-jail`.

## Tested Environments

* **Zoom Workplace for Linux:** `7.2.5.6661` (`.deb` package)
* **Desktop / Window Manager:** Linux Mint (Cinnamon / Muffin on X11)

## Contributing

Bug reports and pull requests are welcome—especially when Zoom updates introduce new overlay window titles or desktop-environment-specific quirks.

* **Reporting new overlay windows or WM quirks:** Please include your desktop environment / window manager, Zoom client version, and the output of both commands while actively screen-sharing:
  ```bash
  wmctrl -lx | grep -i zoom
  xwininfo -tree -root | grep -iE "zoom|toolbar|preview|meeting"
  ```
* **Pull requests:** Keep changes dependency-free (Python 3.10+ standard library plus standard X11 CLI utilities) and preserve clean `SIGINT`/`SIGTERM`/`SIGHUP` overlay restoration.

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
