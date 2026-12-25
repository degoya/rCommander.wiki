# Backup and restore

Your settings, connections, trusted servers and stored passwords are in one file, the
[database](database) `rcommander.db`. A backup is a checked copy of this file. You can make one at
any time, also while rCommander works.

> **Keep your master password.** Without it, nobody can use the passwords and keys in a backup, not even you. It
> cannot be recovered.

To take only some of your setup to another computer, use an
[export](#export-and-import-settings-and-connections) instead.

## Back up from the window

1. Choose **Configuration > Database...**. In the command palette it is *Database backup and restore*. The
   dialog opens on the tab **Back up**.
2. Keep the suggested file, or enter another one. The suggestion is
   `Documents\rCommander Backups\rcommander-<date>-<time>.db`. If you enter a folder, the file gets such a name by
   itself. A folder of your own must already exist.
3. Tick **Replace the file if it exists** only if you want to overwrite an older backup.
4. Click **Back up**. The status bar shows the path and the size.

A backup that fails or is cancelled leaves nothing behind.

The files of the [plugins](plugins) you installed are not in the backup. They are in the folder `plugins` next
to the database.

### How long backups stay

> **Do not keep your own backups in the folder `backups` next to the database.** rCommander tidies up there and
> deletes the oldest backups with a generated name.

It does so after the command *Back up the database* in the command palette, and after an AI assistant has made a
backup. Both save into this folder without asking for a place. **Settings > Import/Export > Automatic backups to
keep** says how many stay.

Files you named yourself and the safety copies of a [restore](#restore) are left alone. In any other folder,
rCommander never deletes a backup.

## Back up from the command line

```powershell
rcommander backup D:\Backups\                      # a folder: the name is made for you
rcommander backup D:\Backups\rcommander.db --overwrite
```

- Without `--overwrite`, an existing file stays as it is.
- It works while the rCommander window is open.
- On success it prints `Database backed up: <path> (<size> bytes)` and ends with exit code 0. An error goes to
  the error output, with exit code 1.
- On Windows, choose a folder that only you can read: the file takes the permissions of its folder. On Linux and
  macOS only you can read the file (`0600`).

A Windows shell does not wait for rCommander to finish. If your script needs the exit code, wait for it:

- cmd: `start /wait rcommander backup <target>`
- PowerShell: `Start-Process rcommander -ArgumentList 'backup','<target>' -Wait -PassThru`

rCommander has no timetable for backups. Let the task scheduler of your system run the command.

## Portable mode

A [portable copy](installation#portable-mode) keeps its database in `data` next to the
program, and its own backups in `data\backups`. Backing up and restoring work the same way. The suggested target is
still your *Documents* folder. If the backup is to stay on the stick, choose a folder there, but not
`data\backups`: [rCommander tidies up in it](#how-long-backups-stay).

**Make this copy portable...** in the same dialog moves your setup next to the program. See
[Portable mode](installation#portable-mode).

## What is inside, and why the master password matters

| In the backup | How |
| --- | --- |
| Names, hosts, users, ports and notes of your connections, host keys, settings, histories | **Plain text**: anyone with the file can read them |
| Passwords, private keys and passphrases | **Encrypted**: useless without the master password |

On Linux and macOS, only you can read the database itself.

## Restore

> **Restoring replaces the whole database**, not only settings, connections and stored passwords. Trusted servers,
> favourites, tabs, themes, workspaces, user commands, button bars, histories and the rights of AI assistants also
> go back to the state of the backup. What you added since then is only in the safety copy of step 3.
>
> **The old master password comes back too.** You need the one that was in force when the backup was made. After
> you change your master password, keep the old one as long as you keep old backups. Or make a new backup and
> delete the old ones.

1. Choose **Configuration > Database...** and open the tab **Restore**.
2. Enter the backup file, or pick it with **Browse...**, and click **Restore**. rCommander checks the file.
3. It then saves your current state as `rcommander-<date>-<time>-before-restore.db` and tells you where. The file
   is in the folder `backups` next to the database.
4. Restart rCommander. The backup takes effect at this start.

If another rCommander window or an AI program that uses rCommander still has the database open, the restore waits.
Close them all and restart rCommander.

You can restore only in the window, not on the command line.

**When a file is refused**, nothing changes. rCommander refuses a backup that:

- is damaged or not an rCommander database
- comes from a newer version of rCommander
- *holds a table, trigger or view rCommander does not create*, so something else has changed it

At the restart, rCommander uses only the file it has checked. A file that something else put there or changed is
renamed to `rcommander.db.restore-rejected`. Your database stays, and rCommander tells you.

## Export and import settings and connections

An export is a file ending in `.rcexport`. Unlike a backup, it can hold just a part of your setup, and it does
not need the master password of this computer. Import it on another computer and choose there what you want.

### Export

> **Without encryption, exported passwords and keys are readable by anyone who has the file.** With encryption,
> remember the export password: it cannot be recovered, and without it the file cannot be imported.

1. Choose **Configuration > Export settings and connections...**. **Export...** under **Settings >
   Import/Export** and the command palette lead there too.
2. Enter the file. The suggested folder `Documents\rCommander Backups` is created if it is missing. **Any
   other folder must already exist.** An existing file is replaced only if you tick
   **Replace the file if it exists**. Then tick what goes into the export:
   - **Settings**: every setting, the protected ones too, and your own themes
   - **Connections, folders and login scripts**: also hosts, users, ports, key file paths and notes
   - **Trusted host keys and certificates**: the SSH servers and FTPS certificates you trusted
   - **Hotlist and tabs**: your favourite folders and the tabs of both panels
3. Keep **Encrypt with an export password (recommended)** ticked and type a password twice. It belongs to this file
   only. It may be the same as the master password.
4. Tick **Include passwords, private keys and passphrases** only if they are to go along. The export password then
   needs at least 8 characters. Without encryption you have to confirm the warning. If the vault is locked, the
   dialog asks for the master password.
5. Click **Export**. The status bar shows the file and its size.

**Never in an export:**

- the access token for AI assistants and their rights, the vault itself, and window positions
- favourites and tabs on a server or in an archive
- shared credentials, the secrets for one-time codes, server inventories, plugins and their connections
- of a connection: its session settings, the OpenSSH certificate of its key, *Show in the drive bar*, and whether it
  shows files as root
- host keys marked as revoked
- user commands, the Start menu, button bars, workspaces, column sets and saved queue lists
- saved filters, multi-rename presets, the order of the drive bar, histories and logs

A backup holds all of this, apart from the files of the plugins.

The dialog remembers the parts and the encryption you chose, but not the tick for passwords and keys. You can also set this under **Settings > Import/Export**.

### Import

1. Choose **Configuration > Import settings and connections...**, or **Import...** under **Settings >
   Import/Export**.
2. Enter the file or pick it with **Browse...**. Type its export password if it is encrypted, and click **Read** or
   press Enter. Nothing is imported yet.
3. Look through the table. New and changed entries are ticked. Tick or untick each one, or use **Select all** and
   **Select none**.
4. Click **Import**. The status bar says how many entries were written.

| Status | What it means |
| --- | --- |
| **New** | Not on this computer yet |
| **Already there** | The same here and in the file |
| **Changed** | Different here. The table shows both values |
| **Not imported** | Cannot be taken. The table says why |

Passwords and keys go straight into the vault. The dialog asks for the master password if the vault is locked,
or for a new one if there is no vault yet.

You can import the same file again. Known connections are updated, not doubled.

### What is never taken without your tick

These entries have a warning and are not ticked:

- **A different host key or certificate** than the one you trust. Tick it only if you know that the server's key
  really changed.
- **A protected setting**, for example for AI assistants, the vault, plugins, updates, the
  encryption of exports or the programs for F3 and F4.
- **A connection that now points to another server** while it has stored passwords or keys here. They would go to
  that server.
- **A connection that takes its password from a password manager.** It would be sent to the server in the file.
- **A network share or device path** as a favourite, tab, start folder or key file. Opening it sends your Windows sign-in to that
  server.

If a theme or a jump host is missing here, the connection is imported without it. The exception is a way through
a proxy: if a part of it is missing, the connection is not imported. If a port forward could not be added, the table says so after the import.

A whole file is refused, and nothing changes, if:

- the export password is wrong, or the file is damaged or was changed
- it comes from a newer rCommander
- it is larger than 8 MiB
- opening it would need more than 256 MiB of memory, 8 passes or 4 parallel lanes. This keeps a crafted file from
  stalling your computer

### Security notes

- Encrypt your exports, and keep the password apart from the file.
- An unencrypted export still shows your hosts, users and folders, even without passwords.
- Delete exports you no longer need, above all unencrypted ones with passwords.

## Assistants and backups

An AI assistant can make a backup, but only in the folder `backups` and under a name it cannot choose. It can
never read or restore a backup, and never export or import. See
[Protected files](mcp#protected-files).
