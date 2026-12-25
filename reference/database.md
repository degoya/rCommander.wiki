# Database

rCommander keeps what it must remember in one file, `rcommander.db`. This page says where the file is, what is in it and
how long logs and histories stay. To save a copy, see [Backup and restore](backup).

## Where it is

| System | File |
| --- | --- |
| Windows | `%APPDATA%\degoya\rCommander\data\rcommander.db` |
| Linux | `~/.local/share/rcommander/rcommander.db` |
| macOS | `~/Library/Application Support/de.degoya.rCommander/rcommander.db` |
| [Portable copy](installation#portable-mode) on Windows and Linux | `data/rcommander.db` next to the program, if the file `rcommander.portable` is there |

**Settings > About** shows the data folder in use. On Linux, `XDG_DATA_HOME` replaces `~/.local/share` if you have set it.

> Close rCommander before you move or replace files here. A changed or lost database costs you settings, connections and
> stored passwords.

The same folder also holds:

| Name | What it is |
| --- | --- |
| `rcommander.db-wal`, `rcommander.db-shm` | Belong to the database while it is open. Recent changes can still be in there |
| `backups` | Backups made by an assistant or by *Back up the database* in the command palette, and the safety copy from before a restore |
| `plugins` | The installed plugins |
| `update` | Downloads and database copies of [updates](updates) |
| `remote-edits` | Copies of server files that you are editing |
| `mcp-instance.json` | How AI programs find rCommander, while the [MCP server](mcp) runs |

## What is in it

**Settings and window**

- all settings, the size and place of the window, and what assistants may do
- the open tabs of both panels, and your favourite folders (hotlist)
- your [themes](themes), [workspaces](workspaces) and column sets (up to 64)

**Your own tools**

- [user commands and the Start menu](commands), up to 512 rows each
- [button bars](button-bar), up to 64
- saved queue lists

**Connections**

- the tree of folders and [connections](connections), with jump hosts, themes and session settings
- port forwards, up to 32 per connection; they are deleted with it
- which connections show files as root, and the path of `sftp-server` if you entered one
- shared credentials and login scripts
- where a password comes from if it is in a password manager, and the address and login of that source
- server inventories and connections of plugins
- where an imported connection came from, so that a second import updates it

**Trust and plugins**

- the SSH host keys you trusted, and those marked as revoked
- the TLS certificates you trusted, by server and port with their SHA-256 fingerprint
- the installed plugins, the signing keys you trusted or revoked, and withdrawn versions

**Logs and histories** are in the table [below](#what-is-kept-and-for-how-long).

### Who can read it

| What | How it is stored |
| --- | --- |
| Passwords, private keys, passphrases and other secrets | **Encrypted** with a key that needs your master password |
| Everything else, such as server names, users and histories | **Plain text** |
| Of a stored key: type, fingerprint, comment, public part and OpenSSH certificate | Plain text, because they are public |
| The master password | **Never stored**, only a value to check it |

Each secret is encrypted on its own and tied to its place. Nobody can move it to another connection. See
[Passwords, keys and the master password](connections#passwords-keys-and-the-master-password).

## What is kept, and for how long

Everything that grows with use has two limits, a number of entries and an age. Change them under **Settings >
Retention**. You cannot switch a limit off.

| What | Name in the settings | Default | Allowed |
| --- | --- | --- | --- |
| Warnings and errors | `error_log` | 5,000 lines, 30 days | 100 to 50,000 lines, 1 to 365 days |
| Steps of multi-rename, for undo | `rename_log` | 100,000 steps, 30 days | 1,000 to 1,000,000 steps, 1 to 365 days |
| Interrupted transfers that can be resumed | `transfer_jobs` | 100,000 jobs, 30 days | 100,000 to 1,000,000 jobs, 1 to 365 days |
| Calls of plugins | `plugin_executions` | 10,000 calls, 30 days | 100 to 100,000 calls, 1 to 365 days |
| Calls of AI assistants | `mcp_audit_log` | 10,000 calls, 30 days | 100 to 100,000 calls, 1 to 365 days |
| Folder history of the panels | `dir_history` | 2,000 folders, 90 days | 100 to 20,000 folders, 1 to 365 days |
| Most visited folders | `dir_frequent` | 500 folders, 365 days since the last visit | 50 to 5,000 folders, 30 to 3,650 days |

The full names of the settings are `retention.<name>.max_rows` and `retention.<name>.max_age_days`.

rCommander deletes the oldest entries first: at each start, every hour, and after 5,000 new lines in the error log. The
file becomes smaller again.

The error log holds only warnings and errors. Passwords and tokens in them are masked. A line that repeats the one before
is stored once. An AI assistant can read and clear this log and change the limits.

## When the graphics card loses its device

After a driver reset, standby or a change of graphics card, rCommander's windows may stay blank. A Windows message box then
asks whether to restart rCommander:

- **Yes** keeps your tabs and places. Copies and moves usually come back paused at the next start; other jobs end.
  **Unsaved changes in the compare window are lost.** The box says so if there are any.
- **No** leaves the window as it is.

**Settings > Appearance > Window > Ask to restart when the graphics are lost** switches the question off.
