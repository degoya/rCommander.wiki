# Installation

rCommander has no installer and needs no administrator rights: you unpack it and start it. If you prefer a
package manager, see [Package managers](#package-managers).

## Download

Get the file for your system from [rcommander.net](https://rcommander.net) or from
[GitHub Releases](https://github.com/degoya/rCommander/releases), which also has the older versions.

### Windows

1. Download `rcommander-<version>-windows-x64.zip`.
2. Unpack it into a folder of your choice.
3. Start `rcommander.exe`.

### Linux

You need glibc, the system's C library, in version 2.39 or newer. Ubuntu 24.04 has it. `ldd --version` shows yours.

1. Download `rcommander-<version>-linux-x64.tar.gz`, or `-linux-arm64.tar.gz` for an ARM computer.
2. Unpack it.
3. Start `./rcommander` from a terminal in that folder.

### macOS

You need macOS 11 or newer.

1. Download `rcommander-<version>-macos-aarch64.zip` for Apple Silicon, or `-macos-x86_64.zip` for an Intel Mac.
2. Unzip it and move `rCommander.app` to *Applications*.
3. Right-click the app and choose **Open**. You need this only for the first start.

macOS asks because the app is not notarised, which means that Apple has not checked it. If step 3 does not
open it, go to **System Settings > Privacy & Security** and choose **Open Anyway**. Or run this in a terminal:

```bash
xattr -dr com.apple.quarantine /Applications/rCommander.app
```

On a Mac the menus are at the top of the screen, and Cmd works as Ctrl. Two settings change this look and
feel: **Settings > Appearance > Window > Mac look on macOS** and
**Settings > Keyboard > Keys > Cmd works as Ctrl on macOS**.

### Check your download

You can do this before you unpack the file. Every release has a file `SHA256SUMS` with the checksums of its files.
Yours must be the same: `Get-FileHash <file>` shows it in PowerShell, `sha256sum <file>` on Linux and
`shasum -a 256 <file>` on macOS. `VERSION.txt` in each archive names the version.

Next: [First steps](first-steps).

## Package managers

| System | Install | Update |
| --- | --- | --- |
| macOS (Homebrew) | `brew install --cask degoya/rcommander/rcommander` | `brew upgrade rcommander` |
| Linux (Homebrew) | `brew install degoya/rcommander/rcommander` | `brew upgrade rcommander` |
| Windows (Scoop) | `scoop bucket add rcommander https://github.com/degoya/scoop-rcommander`, then `scoop install rcommander` | `scoop update rcommander` |
| Windows (winget) | `winget install degoya.rCommander` | `winget upgrade degoya.rCommander` |
| Debian, Ubuntu | the apt repository below, then `sudo apt install rcommander` | `sudo apt update && sudo apt install --only-upgrade rcommander` |
| Fedora | the dnf repository below, then `sudo dnf install rcommander` | `sudo dnf upgrade --refresh rcommander` |

- **winget** gets a new version only after Microsoft has reviewed it. If winget does not find rCommander, use
  Scoop or the zip.
- **Homebrew on macOS** installs the same app as the zip. The first start needs [the same step](#macos).
- **Updates** come from the package manager. rCommander never replaces such a copy itself. **Settings >
  Updates** shows the command to run, with **Copy command**.

**apt** (Debian, Ubuntu):

```bash
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://degoya.github.io/rcommander-packages/rcommander-packages.asc | sudo tee /etc/apt/keyrings/rcommander-packages.asc > /dev/null
curl -fsSL https://degoya.github.io/rcommander-packages/rcommander.sources | sudo tee /etc/apt/sources.list.d/rcommander.sources > /dev/null
sudo apt update
sudo apt install rcommander
```

The repository is signed with the key `56CC FFDA 649C C165 4735 8850 48F1 6D81 F44C B87E`.

**dnf** (Fedora):

```bash
sudo curl -fsSL -o /etc/yum.repos.d/rcommander.repo https://degoya.github.io/rcommander-packages/rcommander.repo
sudo dnf install rcommander
```

The `.deb` and `.rpm` packages put rCommander into the start menu. You can also download them from the release
page.

### Tiling window managers (Hyprland, Sway, i3)

One rule makes rCommander's dialogs float:

```
# Hyprland
windowrulev2 = float, class:^(rcommander-popup)$
# Sway
for_window [app_id="rcommander-popup"] floating enable
# i3
for_window [class="rcommander-popup"] floating enable
```

The main window has the class `rcommander`, every dialog window `rcommander-popup` (`app_id` on Wayland,
`WM_CLASS` on X11). `hyprctl clients` or `xprop WM_CLASS` shows them.

On Linux rCommander uses the system's fonts, the ones that `fc-match sans-serif` and `fc-match monospace` name.

## Updates

An unpacked copy checks for new versions and installs them when you quit. You can change that, or replace the
files by hand: see [Updates](updates).

## Where your data lives

Your settings, connections and encrypted passwords are in one file, `rcommander.db`, in your user profile. The
exact place is on [Database](database), and **Settings > About** shows it as *Data folder*.

> **Deleting the data folder** deletes your settings, connections and stored passwords for good. In a
> [portable copy](#portable-mode) it is inside the program folder. [Back up](backup) first if you may
> need them again.

**To remove rCommander**, delete the program folder, or uninstall it with your package manager. The data in your
user profile stays until you delete it yourself.

### Portable mode

A portable copy keeps its data next to the program, for example on a USB stick. This works with the zip on
Windows and the tar.gz on Linux.

> **Whoever finds the stick can read** connection names, hosts, user names, host keys and the history without
> a password. Passwords and private keys stay encrypted with your master password.

1. Open **Configuration > Database...** and choose **Make this copy portable...**.
2. Confirm with **Make portable**. rCommander copies the database and the installed plugins into the folder
   `data` next to the program. A database that is already there is never overwritten.
3. Choose **Restart now**. Until then, changes still go to the old folder.

**Settings > About** now shows the data folder with *(portable)*. Backups, update files and the shell
integration are in `data` too. Updates leave the folder alone.

**To start with an empty copy**, put an empty file named `rcommander.portable` next to `rcommander.exe` (on
Linux `rcommander`) before you start it.

**To go back**, delete `rcommander.portable`. From the next start rCommander uses the data in your profile
again. The `data` folder stays where it is.

rCommander ignores the file `rcommander.portable`, and says so in the status line, when:

- a package manager installed this copy, because its next upgrade would delete the data
- the program's folder cannot be written, such as `C:\Program Files`
- the program's folder is on a network drive, where the database is not safe
- `data` is a link or a junction, which is a Windows folder link
- it runs on macOS, where the file would break the signed app

On a stick with FAT or exFAT, Linux cannot make the files private to you. rCommander starts anyway and notes it
in its error log.

## Contributing

Bug reports and ideas are welcome as [issues](https://github.com/degoya/rCommander/issues). The repository on
GitHub is a copy that is refreshed with every release. A pull request is therefore a proposal: the maintainer
applies it by hand and credits you. `CONTRIBUTING.md` there explains how. `SECURITY.md` tells you how to report
a vulnerability privately.

## Building from source

You need this only if you want to change rCommander. It is developed in WSL2 on Windows and built there for
Windows with `cargo-xwin`. Install `rustup` first. Then, in a WSL2 Ubuntu or Debian:

```bash
sudo apt install build-essential clang cmake lld llvm nasm ninja-build pkg-config
cargo install cargo-xwin --version 0.25.0 --locked
git clone https://github.com/degoya/rCommander.git
cd rCommander
scripts/run-windows.sh
```

The last command builds rCommander, copies it to `%LOCALAPPDATA%\rcommander-dev\` and starts it. The first
build also installs the right Rust version and the Windows target.

- `scripts/package-windows.sh` builds the zip under `artifacts/windows/`. It needs a signing key for the
  bundled plugins.
- `scripts/check.sh` runs the formatting, lint and test checks.
- `scripts/README.md` lists every script.
