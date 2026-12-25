# Updates

rCommander looks for new versions by itself and tells you when there is one. Normally it installs the new version
when you quit, so you do not have to do anything.

## Install an update now

> **Terminals, the programs in them and SSH sessions end** when rCommander restarts. The vault is locked again
> afterwards. AI programs lose their connection for a moment.

1. The status bar says when a new version is there. To look right away, choose **Help > Check for updates...**.
2. Open **Settings > Updates**. It shows the version, its date, its size and what is new.
3. Click **Install and restart**. rCommander starts again with your folders and tabs.

If you installed rCommander with a package manager,
[update it there](#installed-through-a-package-manager).

## Installing

**Install and restart** downloads the update if needed, checks it, closes rCommander, replaces the program files and
starts the new version. The page shows the progress. You can close the settings meanwhile.

- **While a job is in the queue**, the button reads **Install once the queue is empty**.
- **If the download fails**, nothing is installed.
- **If the updater gives up**, the status bar shows the reason, and you can install again.
- **If the new version does not start**, the next start brings back the old version and the copy of your database.
  Even a full disk loses nothing here. You can start rCommander twice without harm.
- **If rCommander cannot update this copy**, the page shows **Download** instead and tells you why. Then
  [update by hand](#updating-by-hand).

## Installing by itself

Choose under **Settings > Updates > Install updates automatically**:

| Choice | What happens |
| --- | --- |
| **Off** | You install |
| **When quitting** (default) | The update is downloaded in the background and installed when you quit. The next start runs it |
| **When idle** | The same. rCommander also restarts by itself when it has had nothing to do for a while |

**When quitting** never makes you wait. An unfinished download is started again next time. If you quit while jobs are
still in the queue, the update is not installed this time. If a window has
unsaved changes, you are asked first.

**When idle** waits for **Minutes without input before an idle update**, by default 30. In this time there must be no
input, no job, no terminal and no SSH session. A dialog, the settings or unsaved changes in a window also
hold it back.

A version that failed to install is not tried again by itself. You can still install it with the button.

Only the zip or tar.gz package can install updates by itself. For other copies, the setting shows the reason and
cannot be changed.

## Checking

rCommander checks once a day, for the first time a few minutes after it starts. **Help > Check for updates...** always
works, even if the automatic check is off. If a check gets no answer, the known offer and its download stay.

**What GitHub learns:** your IP address, the time and your rCommander version, as with any download. rCommander sends
no cookie and no ID, and nothing about your system. If you do not want this, switch off **Check for updates
automatically** or use a mirror.

These settings are under **Settings > Updates**. Their ranges are in the
[settings reference](settings#updates).

| Setting | What it is for |
| --- | --- |
| **Hours between checks** | How often rCommander looks |
| **Channel** | *Stable* offers finished versions. *Beta* also offers previews |
| **Update source** | A mirror: an `https://` folder with the same files. They are checked just as strictly |
| **Proxy for updates** | Empty uses the system's proxy, `direct` uses none. Or enter `http://host:port` or `https://host:port` |

**With Beta** you also get the finished version that follows a preview. You are never offered an older version than yours.

**A mirror** holds `rcommander-update-stable.json`, `rcommander-update-beta.json` and the packages below them, as GitHub
does. **The system's proxy** is the one in the Windows Internet options, or in `HTTPS_PROXY`; `NO_PROXY` names exceptions.

A proxy that asks for a login does not work. Use **Copy download address** on the page and fetch the file yourself.

## What is checked before anything is installed

- **The description of the update** must be signed with rCommander's release key, which is built into the program. A
  description that is unsigned, signed by someone else, outdated or replayed is refused.
- **The package** must have the right size and SHA-256 checksum before it is unpacked.
- **Your database** is copied first.

The connection uses the post-quantum key exchange `X25519MLKEM768` if the server offers it. Whether an update is
genuine depends on the signature alone.

## Installed through a package manager

Homebrew, Scoop, winget, apt and dnf update rCommander themselves. rCommander still tells you about a new stable
version, but it does not install it. **Settings > Updates** shows the command, for example
`scoop update rcommander`, and **Copy command** copies it. All commands are under
[Package managers](installation#package-managers).

## Afterwards

The first start after an update says so in the status bar. **What's new** opens the list of changes in your browser,
and **Close** hides the line. **Show what is new after an update** switches this off.

rCommander keeps the newest copy of the database for 14 days. You can change this with **Days to keep the database copy
after an update**; 0 keeps it forever. Old program files that Windows still uses are deleted later.

## Updating by hand

> **In a [portable copy](installation#portable-mode), keep the folder `data` and the file
> `rcommander.portable`.** Your settings and connections are in there.

1. Download the archive for your system from
   [GitHub Releases](https://github.com/degoya/rCommander/releases).
2. Compare its checksum with the one in the file `SHA256SUMS`.
3. Close rCommander. On Windows, also close an AI program that started `rcommander mcp`, because it uses the same
   file.
4. Replace the program files with the new ones.

## Taking an update back by hand

An update that fails takes itself back. You need this section only when rCommander says that the
previous version could not be put back completely, or that its database was not put back. What is
needed is then still on your disk:

| What | Where |
| --- | --- |
| The previous program files | The folder `.previous` in the program folder; or the package of the old version from [GitHub Releases](https://github.com/degoya/rCommander/releases) |
| The database as it was before the update | `update/pre-update/rcommander-<version>-<time>.db` in the [data folder](database) |

1. Close rCommander, and any MCP client that started `rcommander mcp`.
2. If the message says that the previous version is back, go on with step 3. Else move everything in
   `.previous` back into the program folder, over the files there, or unpack the old package over it.
3. In the data folder, move `rcommander.db`, and `rcommander.db-wal` and `rcommander.db-shm` if they
   are there, to another folder. Copy the file from `update/pre-update` into the data folder and
   name it `rcommander.db`. What you changed since the update is not in it.
4. Delete `update/journal.json` in the data folder, so that the next start does not act on it.
5. Start rCommander.

If `rcommander.db` is missing before you begin, look into `update/replaced-database`: the database
as the new version left it lies there when rCommander had already set it aside.

## Assistants (MCP)

An AI assistant can ask which version runs and whether there is a new one. Only you can download or install an update
or change these settings.
