# Installation

> **Early development.** Expect rough edges and changes between releases.

## Download

Every release is on [GitHub Releases](https://github.com/degoya/rCommander/releases), and the
current one on [rcommander.net](https://rcommander.net). rCommander ships portable for Windows,
Linux and macOS: no installer and no administrator rights are needed. Each archive carries a
`VERSION.txt` that names the version and the build profile.

- **Windows x64:** `rcommander-<version>-windows-x64.zip` - unpack it anywhere and start
  `rcommander.exe`.
- **Linux x64 and arm64:** `rcommander-<version>-linux-x64.tar.gz` or `-linux-arm64.tar.gz`
  (glibc 2.39 or newer, e.g. Ubuntu 24.04) - unpack it and start `./rcommander` from a terminal.
- **macOS (Apple Silicon and Intel):** `rcommander-<version>-macos-aarch64.zip` or
  `-macos-x86_64.zip` - unzip it and move `rCommander.app` to *Applications*. The app is signed ad
  hoc, not notarised, so the first start needs a right-click on it and *Open* (or
  `xattr -dr com.apple.quarantine /Applications/rCommander.app` in a terminal).
  On a Mac rCommander looks like a Mac app: its menus are in the menu bar at the top of the
  screen, Cmd works as Ctrl, and it draws in macOS's colours and fonts with your accent colour.
  **Settings > Appearance > Window > Mac look on macOS** switches to the look of the other systems at the
  next start; **Settings > Keyboard > Keys > Cmd works as Ctrl on macOS** leaves Cmd to the system.

Every release lists its files with their SHA-256 in `SHA256SUMS`.

## Package managers

rCommander installs and updates through the usual package managers as well:

| System | Install | Update |
| --- | --- | --- |
| macOS (Homebrew) | `brew install --cask degoya/rcommander/rcommander` | `brew upgrade rcommander` |
| Linux (Homebrew) | `brew install degoya/rcommander/rcommander` | `brew upgrade rcommander` |
| Windows (Scoop) | `scoop bucket add rcommander https://github.com/degoya/scoop-rcommander`, then `scoop install rcommander` | `scoop update rcommander` |
| Windows (winget) | `winget install degoya.rCommander` | `winget upgrade degoya.rCommander` |
| Debian, Ubuntu | the apt repository below, then `sudo apt install rcommander` | `sudo apt update && sudo apt install --only-upgrade rcommander` |
| Fedora | the dnf repository below, then `sudo dnf install rcommander` | `sudo dnf upgrade --refresh rcommander` |

winget lists rCommander once Microsoft has reviewed its first submission. The Homebrew cask
installs the same not-notarised app as the zip, so the first start needs the right-click and
*Open* described above.

**apt** (Debian, Ubuntu), the repository signed with the key
`56CC FFDA 649C C165 4735 8850 48F1 6D81 F44C B87E`:

```bash
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://degoya.github.io/rcommander-packages/rcommander-packages.asc | sudo tee /etc/apt/keyrings/rcommander-packages.asc > /dev/null
curl -fsSL https://degoya.github.io/rcommander-packages/rcommander.sources | sudo tee /etc/apt/sources.list.d/rcommander.sources > /dev/null
sudo apt update
sudo apt install rcommander
```

**dnf** (Fedora):

```bash
sudo curl -fsSL -o /etc/yum.repos.d/rcommander.repo https://degoya.github.io/rcommander-packages/rcommander.repo
sudo dnf install rcommander
```

The `.deb` and `.rpm` packages put rCommander into the start menu. Every release also carries them
for download beside the archives.

An installation through a package manager is updated by that package manager: rCommander never
replaces it itself, and **Settings > Updates** shows the command to run, with *Copy command*.

### Tiling window managers (Hyprland, Sway, i3)

rCommander's main window has the window class `rcommander`, every dialog window
`rcommander-popup` (Wayland `app_id`, X11 `WM_CLASS`). One rule makes the dialogs float:

```
# Hyprland
windowrulev2 = float, class:^(rcommander-popup)$
# Sway
for_window [app_id="rcommander-popup"] floating enable
# i3
for_window [class="rcommander-popup"] floating enable
```

`hyprctl clients` or `xprop WM_CLASS` shows the classes. The interface and monospace fonts are
the system's (what `fc-match sans-serif` and `fc-match monospace` name).

## Updates

rCommander checks for new versions by itself and installs a signed update on your word, or by
itself when you quit or while it is idle - see [Updates](updates). To replace the files
by hand, close rCommander first, and close an MCP client (Claude Desktop, Claude Code) that
started `rcommander mcp` without a window running: that process runs the same file until its
client ends.

## Where your data lives

All settings, the connection tree and the encrypted vault are kept in one database file,
`rcommander.db`, in your user profile (on Windows under `%APPDATA%`). Removing rCommander means
deleting the program folder and, if you want, that file. A master password exists only if you
store passwords or keys; see [Connections](connections).

Settings, page *About*, names the *Data folder* in use.

### Portable mode

A copy of rCommander unpacked from the zip (Windows) or the tar.gz (Linux) can keep its data
next to the program instead of in your profile - on a USB stick, say. An empty file named
`rcommander.portable` next to `rcommander.exe` (or `rcommander`) makes the `data` folder next to
the program the data folder: the database, installed plugins, backups, the update's files and
the shell integration all live there. *About* then shows the folder with *(portable)*.

**Moving an existing setup:** **Configuration > Database...**, *Make this copy portable...*
copies the database and the installed plugins into `data` and writes the marker last, then
offers *Restart now*; until the restart changes still go to the old folder. A database that is
already in `data` is never overwritten. Without that step, a new marker with an empty `data`
starts with the defaults.

**Back to your profile:** delete `rcommander.portable` next to the program; the profile's data is
used again from the next start (the `data` folder stays where it is).

The marker is passed over, with a notice in the status line, and the data stays in your profile
when:

- a package manager (winget, Scoop, Homebrew, a `.deb` or `.rpm`) installed this copy - its next
  upgrade would take the data folder with it;
- the program's folder cannot be written, such as `C:\Program Files`;
- the program's folder is on a network drive, where the database cannot be kept reliably;
- `data` is a link or a junction;
- on macOS, where a marker inside the signed app would break it.

**What lies readable on the drive:** connection names, hosts, user names, host keys and the
history are in the database without a password; passwords and private keys stay encrypted with
your master password. On a file system without Unix permissions (a FAT or exFAT stick on Linux)
the files cannot be made private to you; rCommander starts anyway and notes it in its error log.
Updates keep `data` and the marker as they are.

## Building from source

The source is on GitHub, [degoya/rCommander](https://github.com/degoya/rCommander). rCommander is
developed in WSL2 on Windows and cross-built for Windows with `cargo-xwin`. In short, inside a
WSL2 Ubuntu or Debian:

```bash
sudo apt install build-essential clang cmake lld llvm nasm ninja-build pkg-config
cargo install cargo-xwin --version 0.23.1 --locked
git clone https://github.com/degoya/rCommander.git
cd rCommander
scripts/run-windows.sh            # builds, copies the .exe to %LOCALAPPDATA%\rcommander-dev\ and starts it
scripts/package-windows.sh        # builds the zip under artifacts/windows/
```

`rustup` must be installed; the pinned Rust version and the Windows target are installed
automatically on the first build. `scripts/check.sh` runs the formatting, lint and test checks;
the repository's `scripts/README.md` lists every script.

## Contributing

Bug reports and ideas are welcome as [issues](https://github.com/degoya/rCommander/issues). The
GitHub repository is an export of the development repository, refreshed at every release: a pull
request is a proposal the maintainer applies by hand, with credit. The repository's
`CONTRIBUTING.md` explains how, and `SECURITY.md` how to report a vulnerability privately.
