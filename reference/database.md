# Database

rCommander keeps everything it must remember in one SQLite file, `rcommander.db`.

| System | Where |
| --- | --- |
| Windows | `%APPDATA%\degoya\rCommander\data\rcommander.db` |
| Linux | `~/.local/share/rcommander/rcommander.db` |
| Portable copy (Windows, Linux) | `data/rcommander.db` next to the program, when the file `rcommander.portable` lies there |

Settings, page *About*, names the data folder in use. Portable mode is described under
[Installation](installation#portable-mode).

Next to it, while the app serves MCP, lies `mcp-instance.json` (see [MCP server](mcp)), and the
folder `backups` holds the backups an assistant makes and the copy rCommander saves before a
restore. How to back up and restore: [Backup and restore](backup).

## What is in it

Only **durable state**: things you set up and expect to find again.

| Table | Holds |
| --- | --- |
| `settings` | One row per setting, such as the window geometry, the MCP port and policy. |
| `connection_folders`, `connections` | The connection tree. A connection's password, private key and passphrase are stored in it **encrypted** with the vault key; only the public half of a stored key (type, fingerprint, comment) is readable. Imported connections remember where they came from, so a second import updates them. An SSH connection names its jump host here, and a key's OpenSSH certificate is kept in clear beside the key: it is public. |
| `connection_forwards` | The local port forwards of SSH connections, at most 32 per connection; they go with their connection. |
| `vault_meta` | At most one row: how the vault key is derived from the master password, and a check value. Never the password or the key. |
| `connection_root_files` | Which connections show their files as root, and the path of `sftp-server` if you entered one. |
| `known_hosts` | The SSH host keys you trusted. |
| `tls_certificates` | The FTPS server certificates you trusted, by host and port with their SHA-256 fingerprint. |
| `user_commands`, `start_menu_items` | Your user commands (`em_...`) and the Start menu, at most 512 rows each. |
| `button_bars` | The button bars, "Default" among them, at most 64. |
| `column_sets` | Your column sets, at most 64. |
| `error_log` | rCommander's warnings and errors. |

Each secret is encrypted on its own and bound to its table, column and row, so it cannot be
moved to another connection; see [Connections](connections#passwords-keys-and-the-master-password).

## What is kept, and for how long

A table that grows with use has limits; nothing grows without bound.

| Table | Default | Can be set between |
| --- | --- | --- |
| `error_log` | 5 000 lines, 30 days | 100 to 50 000 lines, 1 to 365 days |
| `dir_frequent` (the most visited folders) | 500 folders, 365 days since the last visit | 50 to 5 000 folders, 30 to 3 650 days |

Change them in Settings, page *Retention* (the settings `retention.<table>.max_rows` and
`retention.<table>.max_age_days`, such as `retention.error_log.max_rows`); there is no "unlimited". A sweep at start, every hour and
after every 5 000 new lines removes what is over a limit, oldest first, and gives the space back
to the disk a few megabytes at a time, so the rest of rCommander never waits long for the file.

Only warnings and errors go into the error log, never informational or debug messages, and
passwords or tokens in them are masked before they are stored. A line that repeats the one
before it word for word is stored once.

## When the graphics card loses its device

A graphics driver reset, standby or a change of GPU can take the device from under rCommander;
its windows then draw nothing any more. rCommander notices and asks in a Windows message box
whether to restart. *Yes* keeps the tabs and places, and transfers continue at the next start;
*No* leaves the window as it is. Settings, page *Appearance*, tab *Window*, *Ask to restart when the graphics
are lost* (`appearance.gpu_loss_notice`, on) switches the question off. An AI assistant can read and clear
the log and change the limits over MCP (`diagnostics_*` tools).
