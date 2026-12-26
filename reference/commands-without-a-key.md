# Commands without a key

Most commands of rCommander have no key of their own. This page says how you reach each of them.

**The quickest way:** press **Ctrl+Shift+P** and type a few letters of what you want to do.

You need this page only to look something up. The keys are on
[Keyboard shortcuts](keyboard-shortcuts). The first column has the internal name of a command.

**On this page:** [In the command palette](#in-the-command-palette) ·
[In a dialog, a menu or a list](#in-a-dialog-a-menu-or-a-list) ·
[When rCommander asks](#when-rcommander-asks) ·
[Shown in the window](#shown-in-the-window) ·
[Not in the window](#not-in-the-window) ·
[Commands with a key](#commands-with-a-key)

## In the command palette

Press **Ctrl+Shift+P** and type the name.

| Command | Name in the palette | What it does |
| --- | --- | --- |
| `button_bar.manager` | *Button bars* | Open the button bars' window (Configuration > Button bar...) |
| `compare.open_diff` | *Compare two files by content* | Open the diff window for two files, picked as compare.files picks them |
| `db.backup` | *Back up the database* | Back up the database into the backup folder beside it, under a generated name |
| `file.associations` | *Internal associations* | Open the internal associations' window |
| `forwards.stop_all` | *Stop all port forwards* | Stop every running port forward, or those of one connection |
| `mcp.revoke` | *Revoke what MCP may do without asking* | Take back every MCP call a person allowed for a session: the next one asks again |
| `panel.open_terminal_here` | *Terminal in the panel's folder* | Start a shell of the default profile in a panel's folder, shown by that panel or the other one |
| `panel.root_files` | *Show the server's files as root, or as the login user* | Show the SSH server's files in a panel as root over sudo, or as the login again |
| `panel.save_selection` | *Save the selection* | Keep the panel's selection in memory; panel.restore_selection (Num /) brings it back |
| `panel.toggle_auto_columns` | *Switch the automatic column sets on or off* | Switch the automatic column sets by folder mask on or off; the choice is stored |
| `panel.toggle_hidden` | *Show or hide hidden files* | Show or hide hidden and system entries in both panels; the choice is kept |
| `panel.toggle_ignore_list` | *Switch the ignore list on or off* | Switch the ignore list on or off: the names and paths it lists never show in the panels, the search and copies |
| `panel.toggle_watch` | *Switch the file watcher on or off* | Switch the file watcher on or off: shown folders are read again when they change; the choice is stored |
| `remote_edit.window` | *Server files being edited* | Open the list of server files being edited |
| `scan.files` | *Check for viruses* | Check files and folders for viruses with this computer's virus scanner; nothing is changed or deleted |
| `start_menu.manager` | *Change Start menu* | Open the own commands' window at its Start menu tab (Change Start menu...) |
| `start_menu.run` | A row per Start menu entry, such as Start: Notepad - also the menu bar's Start menu and a key of its own, start:<id>, from the Shortcuts tab | Run an entry of the Start menu for a panel: its program, internal rows or own command |
| `tabs.close_all` | *Close all tabs* | Close every tab of a panel but the active one; locked tabs stay unless included |
| `tabs.copy_to_other` | *Copy the tab to the other panel* | Copy a tab of a panel to the end of the other panel's tabs |
| `tabs.lock` | *Lock or unlock the tab* | Lock or unlock a tab; a locked tab opens every new folder in a new tab |
| `theme.select` | A row per theme of each mode, such as Theme (dark): Nord - also OK or Apply after a theme was chosen on the settings' Themes tab, and a key of its own from the Shortcuts tab's Add key for a theme | Choose the colour theme of the light or the dark mode; the window draws with it at once |
| `update.check` | *Check for updates* | Check for a newer rCommander now against the signed manifest; changes no file |
| `usercmd.manager` | *User commands* | Open the own commands' window |
| `usercmd.run` | A row per own command, such as Command: Notepad - also a key of its own, em_<name>, from the Shortcuts tab's Add key for an own command, and a Start menu entry that runs it | Run an own command (em_) for a panel: its program with the placeholders filled in, its internal rows or another own command |
| `vault.lock` | *Lock the vault* | Lock the vault now: stored secrets need the master password again |
| `view.favorites_fold` | A row per section of the sectioned favorites column, while it is in sections: Fold or unfold section | Fold, unfold or turn over one section of the favorites column in sections, kept for the next start |
| `view.favorites_move` | A row per section of the sectioned favorites column, while it is in sections, that moves it to the end; before another section is the heading's drag | Move one section of the favorites column in sections before another, or to the end |
| `view.fold_preview_inspector` | A row per section of the inspector under the preview column, while it is shown: Fold or unfold inspector section | Fold or unfold a section of the inspector under the preview column's Quick View, kept for the next start |
| `view.toggle_bar` | A row per bar of the window, such as Show/hide the button bar - also the View menu | Show or hide a bar of the window: the button bar, the vertical one, the drive bar, the command line, the status bar or the function-key bar |
| `view.toggle_button_bar` | The row Show/hide the button bar - also the View menu's Button bar, the bar's context menu, and cm_VisButtonBar in an own command or a button, which a key of the Shortcuts tab can run | Show or hide the button bar above the panels |
| `view.toggle_favorites_column` | *Show/hide the favorites column* | Show or hide the column of drives, devices, WSL and servers left of the panels for this session |
| `view.toggle_preview_column` | *Show/hide the preview column* | Show or hide the Quick View column right of the panels, following the active panel, for this session |
| `view.toggle_preview_inspector` | *Show/hide the preview inspector* | Show or hide the inspector under the preview column's Quick View for this session |
| `view.toggle_vertical_button_bar` | The row Show/hide the vertical button bar - also the View menu's Vertical button bar, the bar's context menu, and cm_VisButtonBar2 in an own command or a button | Show or hide the vertical button bar between the panels |
| `workspaces.apply` | A row per workspace, such as Workspace: Servers - also Enter or a double click in the workspaces window, the menu bar's Workspaces menu, and a key of its own from the Shortcuts tab's Add key for a workspace | Make both panels show a workspace: its tabs, the file list or a terminal (a shell may start), the active panel, the divider |
| `wsl.refresh` | *Reread the WSL distributions* | Read the installed WSL distributions again |

## In a dialog, a menu or a list

Sorted by the place where you find them.

### Connection manager

| Command | How | What it does |
| --- | --- | --- |
| `certificates.list` | The form of an FTPS connection shows the certificate trusted for its server; the settings' Host keys page lists them all | The trusted FTPS certificates, optionally filtered by host, subject, issuer or fingerprint |
| `certificates.remove` | Forget at the trusted certificate in the form of an FTPS connection, or Remove on it in the settings' Host keys page | Forget a trusted FTPS certificate; the next connection asks again |
| `connections.connect` | The connection's Connect | Open the SSH session of a connection: host key checked, login by agent, key or password from the vault |
| `connections.create` | Insert: a new connection, Enter saves the form | Add a connection to a folder of the connection tree (no secrets) |
| `connections.delete` | F8 or Delete on a connection, after a question | Delete a connection from the connection tree |
| `connections.duplicate` | Shift+F5 or Duplicate on a connection: a copy with its secrets, its name open to change | Copy a connection with its secrets into its folder, right under it, with a number added to its name |
| `connections.import_ssh_config` | The manager's ssh_config import page | Import the hosts of an OpenSSH config (~/.ssh/config by default); dry_run only previews; never a secret |
| `connections.key_setup` | Set up key sign-in... under the form of an SSH connection | Look at an SSH connection's server and ask whether its key sign-in is set up; changes nothing |
| `connections.key_setup_answer` | Add line, Try sign-in or Cancel in the question of Set up key sign-in | Answer that question: yes stores the key, enters its public half on the server and signs in with it |
| `connections.move` | Ctrl+X and Ctrl+V in the tree | Move a connection into another folder or to another place in its folder |
| `connections.root_files` | The form of an SSH connection reads its option Files as root (sudo) | Whether an SSH connection shows its server's files as root, and where its sftp-server is |
| `connections.save` | Enter saves the connection's form: its fields, secrets, login script and drive-bar mark at once | Save a connection in one step: fields, secrets, login script and drive-bar mark, all or nothing |
| `connections.set_favourite` | Space on a connection marks it for the drive bar | Show a connection among the servers of the drive bar, or take it away |
| `connections.set_folder_favourite` | Space on a folder, or its star in the toolbar, marks it for the drive bar | Show a folder of the connection tree as a button of the drive bar, or take it away |
| `connections.set_root_files` | Files as root (sudo) in the form of an SSH connection, with the path of sftp-server; Enter saves the form | Show an SSH connection's files as root over sudo, or as its login again |
| `connections.test` | The connection's Test | Test a connection: connect, check the host key, log in, disconnect; answers the method and the time |
| `connections.update` | F2 on a connection renames it | Change fields of a connection (no secrets) |
| `credentials.delete` | F8 or Delete on a shared credential, after a question that counts the connections using it | Delete a shared credential; the connections that use it fall back to their own secrets |
| `credentials.move` | Ctrl+X and Ctrl+V or dragging a shared credential in the tree | Move a shared credential into another folder of the connection tree |
| `credentials.save` | New credential under the tree, then Enter saves its form; F2 on one renames it | Save a shared credential in one step: name, user and secrets, all or nothing |
| `folders.create` | F7 in the tree | Add a folder to the connection tree |
| `folders.delete` | F8 or Delete on a folder, after a question | Delete a connection folder: empty, or recursive with everything inside |
| `folders.move` | Ctrl+X and Ctrl+V in the tree | Move a connection folder; never into itself or one of its subfolders |
| `folders.rename` | F2 on a folder | Rename a connection folder |
| `forwards.delete` | Delete on a port forward under the form of an SSH connection | Delete a saved port forward of a connection, stopping it first when it runs |
| `forwards.save` | Add forward or Edit under the form of an SSH connection, then Save forward | Add or change a local port forward of an SSH connection: its port here and its target |
| `forwards.start` | Start on a port forward under the form of an SSH connection; one marked to start with the session starts when it connects | Start a local port forward: listen on its port and carry each connection over the SSH session |
| `forwards.stop` | Stop on a running port forward under the form; Ctrl+Shift+F on the connection stops all of its forwards | Stop a running port forward: its listener and every connection through it close |
| `import.remote_desktop_manager` | The manager's Import RDM export... page under the tree | Import the SSH connections of a Remote Desktop Manager export (.rdm without a master key); dry_run only previews; never a password |
| `inventory.refresh` | Inventories under the tree: Preview or Sync on a source; the schedule of inventory.refresh_minutes syncs one synced before | Sync an inventory source's folder of connections with the hosts its inventory lists now; with preview only the plan |
| `inventory.source_delete` | Inventories under the tree: Delete on a source | Remove an inventory source and its stored token; its connections stay |
| `inventory.source_save` | Inventories under the tree: Save a source's name, plugin, address and token | Set up or change an inventory source: plugin, address, folder and the token it sends |
| `inventory.take_over` | Take over beside a connection's new address, or Take over all on the Inventories page | Take over the new addresses an inventory names for connections with stored secrets, as they were shown |
| `login_scripts.assign` | The connection's form: its login script | Set the login script a connection types after it logged in, or none |
| `login_scripts.clear_secret` | The login-script editor: a step's secret | Remove a secret stored with a login script |
| `login_scripts.create` | The login-script editor | Add a login script: steps that wait for prompts and send text or stored secrets |
| `login_scripts.delete` | The login-script editor | Delete a login script with its secrets; its connections run none |
| `login_scripts.set_secret` | The login-script editor: a step's secret | Store a secret encrypted with a login script, under a label |
| `login_scripts.update` | The login-script editor | Change a login script's name, steps or timeouts (no secrets) |
| `plugin_connections.delete` | Delete on a plugin's connection in the tree, or in its form | Remove a plugin's connection with its stored secrets; its open tabs go home |
| `plugin_connections.list` | The connections of plugins in the tree, and the plugins a new connection offers | The connections of connection plugins: name, plugin, location and whether each can be opened; never what was entered |
| `plugin_connections.place` | F2, Ctrl+X and Ctrl+V or dragging a plugin's connection in the tree | Give a plugin's connection another name or folder; its address, approval and secrets stay as they are |
| `plugin_connections.save` | The form of a plugin's connection: Save | Set up or change a plugin's connection: name, folder, address, fields and the secrets it uses |
| `proxies.delete` | F8 or Delete on a proxy no connection uses, after a question | Delete a proxy with its password; refused while a connection uses it |
| `proxies.save` | New proxy under the tree, then Enter saves its form; F2 on one renames it | Save a proxy in one step: name, kind, address, user and password |
| `secrets.checkout_reason` | The connection's form: Secret source, Checkout reason, Set | The reason a PAM system is given when the connection's next login checks out its secret |
| `secrets.import_key` | The connection's form: a key file | Take a private key file (OpenSSH, PEM, PKCS#8, PuTTY ppk) and its passphrase into the vault |
| `secrets.source_access` | Under the tree: Secret sources, a source's address | The address entered for a secret source, whether it is approved and which fields hold a value |
| `secrets.source_access_delete` | Under the tree: Secret sources, Remove address | Remove a secret source's address with its approval and the values stored for it |
| `secrets.source_access_save` | Under the tree: Secret sources, the address, its approval and its access, Save | Enter the address of a secret source, approve it and store the values it is opened with |
| `secrets.source_map` | The connection's form: Secret source, an entry the search found | Take a connection's password, key, passphrase or one-time code from an entry of a secret source instead of the vault |
| `secrets.source_search` | The connection's form: Secret source, Search | Search a secret source: entry ids, titles, users and addresses, never a value |
| `secrets.source_test` | Under the tree: Secret sources, Test | Ask a secret source at its address whether it answers |
| `secrets.source_unmap` | The connection's form: Secret source, Vault | Take a connection's secret from the vault again instead of a secret source |
| `secrets.sources` | The connection's form: Secret source lists the sources and their state | The installed secret sources and whether each answers; with a connection, its references |
| `ssh.exec` | Run command... at an SSH connection | Run one command on an SSH connection without a terminal: stdout, stderr and the exit code, under a time and size limit |
| `terminal.open_ssh` | Terminal at an SSH connection, or the terminal key on an SFTP panel | Start a shell on an SSH connection's server in a terminal session, after its login script |

### Settings

| Command | How | What it does |
| --- | --- | --- |
| `column_sets.create` | The settings' Columns tab (File lists): New, or Copy of the marked set | Save a new column set: a name, its columns (field, title, width, alignment) and folder masks |
| `column_sets.delete` | The settings' Columns tab (File lists): Delete on the marked set | Delete a column set; a panel or tab showing it shows the full view |
| `column_sets.move` | The settings' Columns tab (File lists): Up and Down move the marked set | Give a column set another place in the list |
| `column_sets.rename` | The settings' Columns tab (File lists): the name field, then Save | Give a column set another name |
| `column_sets.update` | The settings' Columns tab (File lists): Save stores the columns and masks; dragging a set's column in the header stores its width | Change a column set's columns and folder masks |
| `diagnostics.set_retention` | The settings dialog: the limits of the growing tables | Change the row or age limit of a growing table, within its bounds |
| `hostkeys.import_known_hosts` | Import known_hosts on the settings' Host keys page | Import the host keys of an OpenSSH known_hosts file (the user's own by default) |
| `hostkeys.remove` | Remove or Delete on a key of the settings' Host keys page, after a question | Forget a trusted SSH host key; the next connection asks again |
| `hostkeys.remove_revoked` | Remove or Delete on a revoked key of the settings' Host keys page, after a question | Remove an SSH host key from the revoked keys; it is judged as any other again |
| `import.total_commander` | The settings' Import page: Import from Total Commander... | Import Total Commander's hotlist, tabs, FTP connections, list colours and list font (wincmd.ini, wcx_ftp.ini); dry_run only previews; never a password |
| `import.total_commander_passwords` | Take the passwords in the import from Total Commander the settings open, with the master password | Take the FTP passwords of connections imported from Total Commander into the vault |
| `keymap.set` | OK or Apply after a key changed on the settings' Shortcuts tab | Store the deviations from the standard keymap (keys.overrides); only a person moves a key |
| `plugins.disable` | Disable at a plugin on the settings' Plugins page | Switch an installed plugin off; it is listed but never runs |
| `plugins.enable` | Enable at a plugin on the settings' Plugins page | Switch an installed plugin on again |
| `plugins.install` | Install in the preview of the settings' Plugins page | Install a .rcplug package after its preview, confirming an unknown signing key by its fingerprint |
| `plugins.list` | The settings' Plugins page lists every installed plugin with its versions and log | The installed plugins: versions, kind, switch, suspension, permissions and signing key; one plugin with its latest calls |
| `plugins.preview` | Install... on the settings' Plugins page: the preview of a package | What a .rcplug package is before it is installed: name, version, author, claimed files, permissions, key standing |
| `plugins.remove` | Remove at a version of a plugin on the settings' Plugins page | Remove one installed version of a plugin; refused while an open viewer uses it |
| `plugins.remove_old` | Remove old versions... on the settings' Plugins page, after its question | List the old installed plugin versions (not running or not verifying), or remove the confirmed ones still old; one an open viewer uses stays |
| `plugins.resume` | Resume at a suspended plugin on the settings' Plugins page | Let a plugin suspended after repeated failures run again |
| `plugins.revoke_digest` | Withdraw version... at a plugin's running version on the settings' Plugins page, after its question | Withdraw one installed plugin version by its content digest, with an optional reason; no document opens with it again and it never loads again (one already open keeps its session) |
| `plugins.revoke_key` | Revoke key... at a plugin signed by a confirmed key on the settings' Plugins page, after its question | Revoke a confirmed plugin signing key by its fingerprint; no document opens with a plugin signed by it again and none of them loads again (one already open keeps its session) |
| `plugins.rollback` | Roll back at a plugin on the settings' Plugins page | Run the previous installed version of a plugin instead of the current one |
| `scan.test_scanner` | Test scanner on the Virus check tab of the page Programs, also in the results window | Try the virus scanner with the harmless test pattern and a harmless text |
| `settings.set` | The settings dialog | Change one setting; MCP and vault settings are refused (only a person changes them) |
| `theme.delete` | Delete at an own theme on the settings' Themes tab, while no mode draws with it | Delete an own colour theme; not a built-in one, nor the theme a mode draws with |
| `theme.save` | New, Duplicate, Rename, Import and the editor's Save on the settings' Themes tab | Save an own colour theme from the Themes tab's editor or import; never over a built-in one |
| `update.download` | The Updates page of the settings: Download | Download the offered version, kept only when its size and SHA-256 match the manifest |
| `update.install` | The Updates page of the settings: Install and restart | Install the offered version and restart, downloading it first when needed; the old one comes back if the new fails |
| `vault.change_password` | The settings' Vault page: Change master password..., and the command palette's row Change the master password, both while a master password is set; GUI only, so MCP cannot run it | Change the master password; every stored secret is re-encrypted in one transaction |

### File operations

| Command | How | What it does |
| --- | --- | --- |
| `archive.add` | F5 or F6 with the inside of an archive in the target panel opens the pack dialog adding to it | Add files and folders to an existing zip, 7z or tar archive (into a folder inside it) as a queued job; the archive is rewritten beside itself and replaced when complete |
| `archive.delete` | The question of F8, Delete, Shift+F8 or Shift+Delete inside an archive | Remove entries from a zip, 7z or tar archive for good (no recycle bin) as a queued job; the archive is rewritten beside itself and replaced when complete |
| `ops.cancel` | The progress window of a job the dialog started | Cancel a job; the file being written is removed |
| `ops.copy` | The copy dialog (F5) runs it as ops.copy_to | Copy files and directories into a directory, as a queued job |
| `ops.copy_to` | The copy dialog (F5, Shift+F5) | Copy to a typed target: into a directory, or one entry under a new name (the F5 dialog) |
| `ops.delete` | The delete question (F8, Delete, Shift+F8, Shift+Delete) | Delete files and directories (recycle bin or permanently) as a queued job |
| `ops.mkdir` | The new-folder dialog (F7) | Create a directory and its missing parents, as a queued job |
| `ops.move` | The move dialog (F6) runs it as ops.move_to | Move files and directories into a directory, as a queued job |
| `ops.move_to` | The move and rename dialog (F6, Shift+F6) | Move to a typed target: into a directory, or one entry renamed (the F6 dialog) |
| `ops.pause` | The progress window of a job the dialog started | Pause a job between two buffers |
| `ops.resume` | The progress window of a job the dialog started | Resume a paused job |

### Queue window

| Command | How | What it does |
| --- | --- | --- |
| `queue.assign_many` | Move to list on the selected jobs in the queue window (Ctrl+Shift+Q), or its context menu | Put several jobs into another list of the queue at once |
| `queue.clear` | Clear list or Clear all lists in the queue window's context menu (Shift+F10), after a question | Take every job of a list, or of every list, off the queue: waiting ones removed, started ones cancelled, finished ones forgotten |
| `queue.clear_finished` | Clear finished in the queue window (Ctrl+Shift+Q) | Take the finished jobs off the queue's list |
| `queue.create` | New list in the queue window (Ctrl+Shift+Q) | Make a new list of the queue under a name, empty or with the jobs named; it starts stopped |
| `queue.delete` | Delete list in the queue window (Ctrl+Shift+Q) | Remove a list of the queue; its jobs go to the default list, nothing is cancelled |
| `queue.delete_saved` | Delete saved list in the queue window (Ctrl+Shift+Q), after a question | Delete a saved transfer list for good |
| `queue.discard` | Delete on the selected jobs in the queue window (Ctrl+Shift+Q), after a question when one has started | Take several jobs off the queue: waiting ones removed, started ones cancelled (the file being written is removed), finished ones forgotten |
| `queue.load` | Load a saved list in the queue window (Ctrl+Shift+Q) | Load a saved transfer list into a new, stopped list of the queue; entries that cannot be loaded are named |
| `queue.move_many` | Ctrl+Up, Ctrl+Down, Ctrl+Home and Ctrl+End on the selected jobs in the queue window (Ctrl+Shift+Q) | Move several waiting jobs up, down, to the front or to the back of their lanes, keeping their order |
| `queue.pause` | Stop list in the queue window (Ctrl+Shift+Q) | Stop a list of the queue: its waiting jobs are held, its running ones pause |
| `queue.pause_all` | Pause all in the queue window (Ctrl+Shift+Q) | Pause every job of the queue, running or waiting |
| `queue.rename` | Rename list in the queue window (Ctrl+Shift+Q) | Name a list of the queue anew |
| `queue.resume_all` | Resume all in the queue window (Ctrl+Shift+Q) | Resume every paused job of the queue |
| `queue.save` | Save list in the queue window (Ctrl+Shift+Q) | Save a list's copies and moves as a transfer list to load later (paths and connection ids, no secrets) |
| `queue.start` | Start list in the queue window (Ctrl+Shift+Q) | Start a list of the queue: its jobs run as their lanes free up |

### Multi-rename

| Command | How | What it does |
| --- | --- | --- |
| `multi_rename.apply` | Start in the multi-rename dialog (Ctrl+M) | Rename entries of a folder by masks, case and search and replace, as a queued job logged for undo; refused while the preview has conflicts |
| `multi_rename.next_step` | Next step (F5, or the More... button) in the multi-rename dialog (Ctrl+M) after a run | The names of a multi-rename's entries after the latest run, as the sources of a next step |
| `multi_rename.preset_delete` | The preset menu of the multi-rename dialog (Ctrl+M) | Delete a saved multi-rename preset |
| `multi_rename.preset_list` | The preset list of the multi-rename dialog (Ctrl+M) | List the saved multi-rename presets by name, each with its rule, and the rule last used |
| `multi_rename.preset_rename` | The preset menu of the multi-rename dialog (Ctrl+M) | Give a saved multi-rename preset another name |
| `multi_rename.preset_save` | Save in the preset menu of the multi-rename dialog (Ctrl+M) | Save a multi-rename rule as a preset under a name, replacing one of that name |
| `multi_rename.preview` | The preview table of the multi-rename dialog (Ctrl+M) | Preview a multi-rename: each entry's new name, the kind of change and its conflict |
| `multi_rename.undo` | Undo (Alt+U) in the multi-rename dialog (Ctrl+M) | Reverse the latest multi-rename as far as it got; refused when an entry no longer fits |

### Checksums, splitting and combining

| Command | How | What it does |
| --- | --- | --- |
| `checksum.compute` | Start in the checksum dialog (Ctrl+Shift+F9) computes them as a queued job (checksum.queue) | The digest (CRC32, MD5, SHA-1, SHA-256, SHA-512, BLAKE3) of one or more files |
| `checksum.create` | Start in the checksum dialog (Ctrl+Shift+F9) writes the checksum files as a queued job (checksum.queue) | Write checksum files for files and folders: one per file or one for all |
| `checksum.queue` | Start in the checksum, split or combine dialog (Ctrl+Shift+F9 to F12) | Run what a checksum dialog asks (create, verify, split, combine) as a queue job |
| `checksum.verify` | Start in the verify dialog (Ctrl+Shift+F10) verifies as a queued job (checksum.queue) | Check the files a checksum file lists: ok, mismatch, missing per line |
| `file.combine` | Start in the combine dialog (Ctrl+Shift+F12) combines as a queued job (checksum.queue) | Put split parts (.001 or .crc) back together into a new file, CRC checked |
| `file.split` | Start in the split dialog (Ctrl+Shift+F11) splits as a queued job (checksum.queue) | Split a file into parts of a given size with a Total Commander .crc file |

### Find files

| Command | How | What it does |
| --- | --- | --- |
| `files.find_duplicates` | The find-files dialog: Find duplicate files on its Advanced tab groups the files found | Find duplicate files below start folders by size, name and contents, group by group |
| `files.search` | The find-files dialog runs the search | Find files and folders by name masks or regex, content, size, date, attributes and a content plugin's field, page by page |
| `panel.feed_paths` | The find-files dialog: feed the hits to the panel | Show given files and folders, such as search hits, flat in a panel |
| `panel.select_duplicates` | Feed to listbox of a duplicate result, then Num+ in the panel opens Select duplicate files | Select files of a duplicate search result in a panel by mask, date, size or folder, leaving one per group if asked |
| `searches.delete` | The find-files dialog: Delete on its Saved searches tab, on the search chosen in the list | Delete a saved search by its name |
| `searches.list` | The find-files dialog lists them on its Saved searches tab; a click or the arrows take one into the fields | List the saved searches of the find-files dialog by name, with their conditions |
| `searches.save` | The find-files dialog: Save on its Saved searches tab, or Enter in its name field | Save a search under a name, replacing one of the same name only when asked to |

### File filter

| Command | How | What it does |
| --- | --- | --- |
| `filters.delete` | Delete beside the saved filters in the Ctrl+F12 dialog, on the filter chosen in the list | Delete a saved file filter by its name |
| `filters.list` | The Ctrl+F12 dialog lists the saved filters; a click or the arrows take one into the fields, a double click shows its files | The saved file filters (Ctrl+F12), each a name and a mask |
| `filters.rename` | Rename beside the saved filters in the Ctrl+F12 dialog: the chosen filter takes the name typed | Give a saved file filter another name |
| `filters.save` | Save beside the saved filters in the Ctrl+F12 dialog, or Enter in its name field: the mask under the name typed | Save a file filter's mask under a name, replacing one of the same name |

### Directory hotlist

| Command | How | What it does |
| --- | --- | --- |
| `hotlist.add` | The hotlist's Add current folder (Ctrl+D) | Add a folder to the hotlist, by default the panel's own, optionally with a folder for the other panel |
| `hotlist.add_folder` | The hotlist dialog (Ctrl+D, Configure) | Add a folder (a submenu) to the hotlist |
| `hotlist.delete` | The hotlist dialog (Ctrl+D, Configure) | Remove a hotlist entry, or a hotlist folder with everything in it |
| `hotlist.move` | The hotlist dialog (Ctrl+D, Configure) | Move a hotlist entry or folder to another place or into another hotlist folder |
| `hotlist.open` | An entry of the hotlist (Ctrl+D) | Show a hotlist entry's folder in a panel, and its target in the other panel |
| `hotlist.update` | The hotlist dialog (Ctrl+D, Configure) | Change a hotlist entry's name, path or target, or a hotlist folder's name |

### Drive menu

| Command | How | What it does |
| --- | --- | --- |
| `drives.map_network` | Map network drive... under the drives of the drive menu (Alt+F1, Alt+F2), a drive's context menu (Shift+F10 on it in the drive menu, or a right click), or the command palette | Map a network share to a free drive letter (on macOS: mount it under /Volumes); the system asks the person for the credentials |
| `drives.unmap_network` | Disconnect network drive... in the drive menu (Alt+F1, Alt+F2), a network drive's context menu (Shift+F10 on it in the drive menu, or a right click), or the command palette | Disconnect a network drive; with open files only when forced, which may lose unsaved data |
| `panel.change_drive` | A drive of the drive menu (Alt+F1, Alt+F2) | Show a drive in a panel, in the directory the panel last showed on it |

### Tabs and terminal sessions

| Command | How | What it does |
| --- | --- | --- |
| `tabs.move` | Drag a tab within its tab bar; in the list of tabs (Ctrl+Shift+A) Ctrl+Up and Ctrl+Down move the tab under the cursor | Move a tab of a panel to another place in its row, as dragging it in the tab bar does |
| `tabs.rename` | A tab's menu (a right click on the tab, or Shift+F10 in the list of tabs, Ctrl+Shift+A): Rename tab... asks in the panel | Give a tab its own name, kept in every folder it shows; a blank name shows the folder's again |
| `tabs.select` | A tab of the list of tabs (Ctrl+Shift+A); Ctrl+Tab and Ctrl+Shift+Tab walk the tabs | Show a tab of a panel by its id |
| `terminal.close` | Delete on a session in the list of the terminal's sessions (Ctrl+Shift+A in a terminal); a session also closes when its shell ends | End a terminal session and its program (whatever runs in it is lost) |
| `terminal.show` | A session of the list of the terminal's sessions (Ctrl+Shift+A in a terminal); Ctrl+Ö shows the panel's terminal | Show a terminal session in its panel, in place of the panel's files or other session |

### Workspaces

| Command | How | What it does |
| --- | --- | --- |
| `workspaces.capture` | Insert or New: a new workspace of the panels as they are, named first; Take current state into the one at the cursor; also the menu's Save current state as | Save what both panels show now as a new workspace, or over the panels of a stored one |
| `workspaces.delete` | Delete or F8 on a workspace, after a question | Delete a workspace |
| `workspaces.move` | Ctrl+Up and Ctrl+Down, or the arrow buttons, move the workspace at the cursor | Give a workspace another place in the list |
| `workspaces.rename` | F2 or Rename on the workspace at the cursor, the new name typed in the list | Give a workspace another name |
| `workspaces.update` | Save, or Apply with changes, stores the form: name, themes, active panel, split, tabs and terminals | Change a workspace's name, panels or themes |

### Button bars

| Command | How | What it does |
| --- | --- | --- |
| `button_bar.delete` | Delete in the button bars' window, after a question | Delete a button bar; not one another bar opens as its sub-bar |
| `button_bar.import` | Import .bar... in the button bars' window: Import after the preview | Import a Total Commander .bar file and its sub-bars as button bars |
| `button_bar.import_preview` | Import .bar... in the button bars' window, then Read | Read a Total Commander .bar file and its sub-bars into what an import would make |
| `button_bar.rename` | A new name in the button bars' window, then Save | Rename a button bar |
| `button_bar.save` | Save in the button bars' window; a button's menu (right click or Shift+F10 on it) deletes it; Shift and a drop of a file on a bar adds one | Save a button bar: its name and buttons, each a command or a sub-bar, or a separator |

### Start menu

| Command | How | What it does |
| --- | --- | --- |
| `start_menu.delete` | Delete or F8 on the row at the cursor, after a question; a submenu with its rows | Delete a row of the Start menu; a submenu with everything in it |
| `start_menu.move` | Ctrl+Up and Ctrl+Down among its neighbours, Ctrl+Right into the submenu above, Ctrl+Left out of its own, or the arrow buttons | Give a row of the Start menu another place or submenu |
| `start_menu.save` | Add or Insert, then Save or Enter: an entry with its command, a submenu or a separator | Save a row of the Start menu: an entry with its command, a submenu or a separator |

### User commands

| Command | How | What it does |
| --- | --- | --- |
| `usercmd.delete` | Delete or F8 on the own command at the cursor, after a question | Delete an own command |
| `usercmd.save` | New or Insert, then Save or Enter: the form's name, command, parameters, folder, window, elevation and tooltip | Save an own command: a program with parameters, internal rows or another own command |

### Database

| Command | How | What it does |
| --- | --- | --- |
| `app.make_portable` | The database dialog's Backup tab: Make this copy portable..., asked first | Make this copy portable: a checked copy of the database and the installed plugins into data beside the program, then the marker rcommander.portable; takes effect at the next start |
| `config.export` | The database dialog's Export: settings, connections, trusted keys and the hotlist to a file | Export settings, connections, trusted host keys and certificates, hotlist and tabs to a file, unencrypted or sealed with an export password |
| `config.import` | The database dialog's Import: read an export, then import the rows ticked | Import an rCommander export: dry_run previews new, changed and conflicting rows; secrets go straight into the vault |
| `db.backup_to` | The database dialog: back up to a chosen file | Back up the database to a file or folder a person chose |
| `db.restore` | The database dialog: restore a backup at the next start | Check a backup and replace the database with it at the next start |

### Menu bar

| Command | How | What it does |
| --- | --- | --- |
| `panel.load_list` | Commands > Load list file...: the system's open dialog asks for the file | Show the paths of a list file in a panel as a flat view, missing ones skipped and counted |
| `panel.selection_from_file` | Mark > Load selection from file...: the system's open dialog asks for the file | Select the entries a text file names, one per line (UTF-8, UTF-16 or ANSI); missing names are counted |
| `panel.selection_from_text` | Mark > Load selection from clipboard: the window reads the clipboard's text | Select the entries a text names, one per line, as the window reads it from the clipboard |
| `panel.selection_to_file` | Mark > Save selection to file...: the system's save dialog asks for the file | Write the names of the panel's selection to a new text file, one per line (UTF-8) |

### Elsewhere

| Command | How | What it does |
| --- | --- | --- |
| `button_bar.run` | A click on a button, or Enter on it after Alt+Shift+F11 or Alt+Shift+F12; files dropped on a program's button | Run a button of a bar for a panel: its program, internal rows or own command; files dropped on a program's button follow its parameters |
| `cmdline.run` | Type a command line and press Enter (Shift+Enter keeps the console open) | Run a command line in a panel's folder: cd and a drive move the panel, any other line starts in the system's shell in a console window |
| `compare.apply_blocks` | The diff window's edit mode (F6): Copy -> and Copy <- (Alt+Right, Alt+Left) copy a block, Ctrl+S saves | Copy blocks of differing lines of two compared text files to the other side and save it |
| `compare.dirs` | Compare in the synchronize-dirs dialog (Alt+Shift+F2) compares the two trees | Compare two directory trees, by a content plugin's field on request, and propose a synchronization, row by row |
| `compare.files` | The diff window (Ctrl+Shift+F3) compares the two files by content | Compare two files by content: first differing byte, line diff for text |
| `connections.disconnect` | Ctrl+Shift+F closes the active panel's connection; also the manager's Disconnect | Close the SSH or FTP session of a connection, or cancel its setup; panels showing the server go back to a local folder |
| `file.run_association` | The commands of a file's internal association at the top of its context menu, each marked (internal) | Run a command of a file's internal association, as its context menu entry does |
| `file.set_attributes` | The properties dialog: change attributes | Change attributes, Unix mode and times of entries, optionally down their folders |
| `files.disk_usage` | The disk-usage window (Ctrl+Shift+L) walks the folder and lists it by size | What a folder holds by size: its subfolders to a depth, largest first, and its largest files |
| `history.jump` | A folder of the history list (Alt+Down) | Show a folder of the tab's history by its index in history.list |
| `history.open_frequent` | A folder of the most visited ones at the lower end of the history list (Alt+Down) | Show one of the most visited folders by its index in history.list's frequent |
| `panel.cancel_dir_sizes` | Escape stops the count | Stop counting folder sizes for a panel's size column |
| `panel.cancel_io` | Escape stops a folder that keeps the panel waiting | Stop the calls that wait on a drive, share or server that does not answer; they end with cancelled |
| `panel.set_cursor` | The arrow keys and the quick search (Ctrl+Alt+letters) put the cursor | Put a panel's cursor on an entry, by index or name |
| `panel.show_files` | Ctrl+Ö in the terminal shows the files again | Show a panel's files instead of its terminal; the shell keeps running |
| `panel.thumbnail_zoom` | Ctrl and the mouse wheel over the thumbnails view (Ctrl+Shift+F1) zoom its tiles | Make the thumbnails' tiles a step larger or smaller (64 to 512 pixels); writes thumbnails.size |
| `panel.toggle_selection` | Insert and Space select by the cursor; MCP names the entries | Select or deselect entries of a panel by name |
| `remote_edit.close` | Done on a file in the list of server files being edited; Discard in the question about a change kept at the last quit | Stop editing a server file: its local copy goes (Done, Discard) |
| `scan.save_report` | Save report... in the results window, which opens when the check ends | Save the report of a virus check as a new text file |
| `sync.apply` | Synchronize in the synchronize-dirs dialog (Alt+Shift+F2), which queues the same plan | Run a synchronization of two trees as copy and delete jobs of the queue |
| `view.open` | F3 opens the Lister when no external viewer is set | Open a file in the window's viewer (Lister): text, binary, hex or image |

## When rCommander asks

rCommander opens these questions by itself.

| Command | The question | What it does |
| --- | --- | --- |
| `archive.password` | The password question of an encrypted archive while unpacking | Answer an extraction's password question; the password lives for that job only |
| `certificates.answer` | The question about an FTPS certificate the system does not trust, when a connection opens | Answer the question about an FTPS certificate: accept once, trust and save, or cancel |
| `hostkeys.answer` | The question about an unknown host key when a connection opens | Answer the question about an unknown SSH host key: connect once, trust, or cancel |
| `hostkeys.replace` | The question about a changed host key when a connection opens | Replace a stored SSH host key with the changed key a server presented |
| `mcp.answer` | The question of an MCP call waiting in the window | Answer the question of an MCP call waiting in the window: allow, allow for the session, or deny |
| `ops.answer` | The question of a running job: a conflict or a failing file | Answer the question a job waits on: a conflict or a failing file |
| `plugins.answer` | The question of a file-system or connection plugin in the window | Answer the question an installed file-system or connection plugin asks |
| `remote_edit.skip` | Not now, Cancel or Later in the questions about a saved server file | Leave a server file's change in its copy for now (Not now, Cancel, Later) |
| `remote_edit.upload` | Upload, Overwrite, Upload as copy or Overwrite in place in the questions about a saved server file; Upload now in the list of server files being edited | Upload a server file's copy: checked first, over the server's file, as a copy beside it or in place |
| `vault.create` | The question for a master password when the first secret is stored | Set the master password when the first secret is stored; it cannot be recovered |
| `vault.remove` | The offer to remove the vault once the last stored secret is gone | Remove the vault and its master password once no secret is stored |
| `vault.unlock` | The master-password question when a connection needs a stored secret | Unlock the vault with the master password, when a connection needs a stored secret |

## Shown in the window

You need no command for these: the window shows them.

| Command | Where you see it | What it does |
| --- | --- | --- |
| `app.about` | The settings' About page (About rCommander in the command palette) | Which build runs: version, commit, build time, platform, licence, authors and addresses |
| `archive.list` | A panel lists an archive's entries (Enter or Ctrl+PgDn on the archive) | The entries of a directory inside an archive, with packed size, encrypted and unsafe-name marks |
| `button_bar.get` | The button bars' window: the bar chosen, its items and the form of the one at the cursor | One button bar with its buttons: commands, sub-bars, symbols, tooltips, separators |
| `button_bar.list` | The button bar, the vertical button bar, their menus and the button bars' window | Every button bar with its buttons |
| `column_sets.get` | The settings' Columns tab shows the marked set in its editor | One column set: its name, columns and folder masks |
| `column_sets.list` | The settings' Columns tab, the column header's menu (a right click) and the palette's rows Column set: <name> | The column sets in their order, which also decides whose folder mask wins |
| `connections.get` | The connection manager's form | One connection: host, port, user, auth method, key path, view, notes |
| `connections.list` | The connection manager's tree | The connection tree: folders and connections in display order |
| `diagnostics.get_retention` | The settings dialog's limits of the growing tables | The row and age limits of each growing table, with defaults and bounds |
| `drives.connections` | The drive bar's buttons of the open connections and their mark in the drive menus (Alt+F1, Alt+F2); a right click or Shift+F10 on one disconnects it | The connections with a session open now (SSH, FTP, FTPS), each with the folder last shown there |
| `drives.list` | The drive bar and the drive menus (Alt+F1, Alt+F2), which list every drive, also those behind the bar's » | The drive bar: drives with kind, volume and free space, portable devices, WSL distributions, servers |
| `files.read_hex` | The Lister (F3) in its hex view | A capped window of a file as hex rows, as xxd prints them; private keys withheld |
| `files.read_text` | The Lister (F3) in its text view | A capped window of a file as text in its detected encoding, and whether it was cut |
| `files.stat` | The full view's columns and the properties (Alt+Enter) | One entry by its path, local, ftp:// or sftp://<connection>/<path>: kind, size, time |
| `forwards.list` | The port forwards under the form of an SSH connection, and the status bar's count of the running ones | A connection's local port forwards with whether each runs, or every running one |
| `hostkeys.list` | The settings' Host keys page lists the trusted keys; its search field filters them | The trusted SSH host keys, optionally filtered by host, key type or fingerprint |
| `hostkeys.list_revoked` | The settings' Host keys page lists the revoked keys after the trusted ones; its search field filters them | The SSH host keys a known_hosts file revoked, optionally filtered |
| `inventory.sources` | The connection manager's Inventories page | The inventory sources with their last sync, and the installed inventory plugins; never a token |
| `keymap.list` | The Shortcuts tab of the settings' Keyboard page | The keys in force: every row of the keymap with its key, command, context, whether the person changed it and whether the window keeps it |
| `login_scripts.get` | The login-script editor | One login script: steps, timeouts, its secrets by label, its connections |
| `login_scripts.list` | The login-script editor's list and the connection's form | Every login script, by name, without secret values |
| `ops.list` | The progress window and the background bar under the panels | The jobs of the operations queue with their state and progress |
| `panel.get_state` | The panel, its path bar and its status line | A panel's path, cursor, selection and entry count; which panel is active |
| `panel.git_status` | The git letters and dots beside the names and the branch in the panel's status line, with panels.git_status on | The git marks and branch a panel knows of its folder; starts no process |
| `panel.list_dir` | A panel lists a folder | The entries of a directory (a panel's by default), with content plugin fields on request, without moving a panel |
| `queue.list` | The queue window lists every job of the queue (Ctrl+Shift+Q) | The operations queue in its order: each job with its lane and its place among the waiting ones |
| `queue.lists` | The queue window's list and saved-list choosers (Ctrl+Shift+Q) | The lists of the queue with their state and job count, and the saved transfer lists |
| `remote_edit.list` | The list of server files being edited, and the status bar's N server files open | The server files being edited through local copies: name, server, path, state and the question waiting, never their content |
| `secrets.provide_password` | The question for the password a login script needs, when a connection opens without it | The connection's password its login script needs, for the next shell or stored in the vault |
| `settings.get` | The settings dialog | Every setting (or one) with its value, default, type and bounds; never the MCP token |
| `start_menu.list` | The Start menu's tab of the own commands' window, the menu bar's Start menu and the palette's Start rows | The Start menu in menu order: entries with their commands, submenus, separators |
| `tabs.list` | The tab row above the panel | A panel's tabs: id, title, folder, whether locked and which one is shown |
| `terminal.list` | The shell choice of a new terminal (Ctrl+Shift+Ö) | The open terminal sessions and the shells a new one can run |
| `terminal.read_screen` | The terminal itself; MCP reads it as text | A terminal's screen (and scrollback) as text, with the cursor position |
| `theme.list` | The Themes tab of the settings' Appearance page lists every theme, the one of each mode chosen | The colour themes: id, name, mode (light or dark), built in or own, and whether it is the mode's theme |
| `update.status` | The Updates page of the settings and the notice in the status bar show it | Running version, channel, last check and its result, the offer with its notes, download and install state |
| `usercmd.list` | The own commands' window's list, the palette's Command rows and the Shortcuts tab's own command keys | The own commands (em_) with their programs, parameters, rows and tooltips |
| `vault.status` | The connection manager's vault line | Whether a vault exists, whether it is locked, and its idle lock; never key material |
| `workspaces.get` | The workspaces window's form shows the workspace at the cursor | One workspace: its name, what each panel shows, its themes, whether it is active |
| `workspaces.list` | The workspaces window's list, the Workspaces menu and the palette's rows | The workspaces in their order, the one applied last marked active |
| `wsl.list_distros` | The drive bar lists the WSL distributions | The installed WSL distributions: name, default, version, root share |

## Not in the window

These have no way in, each for the reason given.

| Command | Why | What it does |
| --- | --- | --- |
| `agent.list_identities` | A read-out for MCP: the connection form offers the agent as a way to log in and needs no list of its keys | The keys the running SSH agents hold (ssh-agent, OpenSSH service, Pageant): type, comment, fingerprint; never key bytes |
| `connections.session_prefs` | The session settings (login order, keep-alive, idle close) have no page in the connection form yet; MCP reads them | A connection's SSH session settings: auth order, agent key, keepalive, idle close |
| `connections.set_session_prefs` | The session settings (login order, keep-alive, idle close) have no page in the connection form yet; MCP changes them | Change a connection's SSH session settings, used by its next session |
| `diagnostics.clear_error_log` | A tool for diagnosis over MCP; no dialog shows the error log, so none clears it - a log viewer is a feature of its own | Delete every line of the error log |
| `diagnostics.error_log` | A read-out for diagnosis over MCP; a log viewer in the window is a feature of its own | The stored warn and error lines, newest first, masked; by level or text |
| `panel.reread` | The window reads the panels again by itself after a file operation; Ctrl+R is panel.refresh | Read a panel again as it is, as the window does after a file operation: a flat view (branch view, find results) stays with its cursor and selection |
| `queue.assign` | One job for MCP: the queue window puts its selection into a list with queue.assign_many | Put a job into another list of the queue; a stopped list holds it until it starts |
| `queue.move` | One job for MCP: the queue window moves its selection, one job or several, with queue.move_many | Move a waiting job up, down, to the front or to the back of its lane: the order decides which starts next |
| `queue.remove` | One waiting job for MCP: the queue window takes its selection off, a started job too, with queue.discard | Take a waiting job out of the queue before it starts |
| `terminal.send_input` | No key needed: typing in a terminal goes to its shell directly | Type text into a terminal session, as if from the keyboard |
| `workspaces.create` | The window makes a workspace of the panels as they are (workspaces.capture); one from a whole spec is for agents over MCP | Save a new workspace: a name, what each panel shows, a theme for each mode |

## Commands with a key

What each key does is on [Keyboard shortcuts](keyboard-shortcuts#keys-of-the-panels).

| Command | Keys |
| --- | --- |
| `app.quit` | F10 |
| `archive.extract` | Alt+F6, Alt+F9 |
| `archive.pack` | Alt+F5, Alt+Shift+F5 |
| `archive.test` | Alt+Shift+F9 |
| `button_bar.focus` | Alt+Shift+F11, Alt+Shift+F12 |
| `checksum.dialog` | Ctrl+Shift+F9, Ctrl+Shift+F10, Ctrl+Shift+F11, Ctrl+Shift+F12 |
| `clipboard.copy_names` | Ctrl+Shift+C |
| `compare.by_content` | Ctrl+Shift+F3 |
| `compare.select_differences` | Shift+F2 |
| `connections.manager` | Ctrl+F |
| `connections.quick_connect` | Ctrl+N |
| `file.create_link` | Ctrl+Shift+F5 |
| `file.dir_size` | Ctrl+L |
| `file.open` | Enter |
| `file.open_external` | F3, Alt+F3, Shift+F3, F4 |
| `file.properties` | Alt+Enter |
| `file.set_comment` | Ctrl+Z |
| `files.disk_usage_dialog` | Ctrl+Shift+L |
| `files.find_dialog` | Alt+F7 |
| `history.back` | Alt+Left |
| `history.forward` | Alt+Right |
| `history.list` | Alt+Down |
| `hotlist.list` | Ctrl+D |
| `multi_rename.open_dialog` | Ctrl+M |
| `ops.dialog` | Shift+F4, F5, Shift+F5, F6, Shift+F6, F7, F8, Del, Shift+F8, Shift+Del |
| `panel.branch_view` | Ctrl+B, Ctrl+Shift+B |
| `panel.context_menu` | Shift+F10, Menu |
| `panel.count_dir_content` | Alt+Shift+Enter |
| `panel.cycle_separate_tree` | Ctrl+Shift+F8 |
| `panel.deselect_all` | Ctrl+Num - |
| `panel.deselect_by_mask` | Num - |
| `panel.drive_menu` | Alt+F1, Alt+F2 |
| `panel.file_filter` | Ctrl+F10, Ctrl+F11, Ctrl+F12 |
| `panel.filter` | Ctrl+S, Ctrl+Shift+S |
| `panel.invert_selection` | Num * |
| `panel.move_cursor` | Up, Down, PgUp, PgDn, Home, End, Left, Right |
| `panel.navigate` | Backspace, Ctrl+PgUp, Ctrl+\\ |
| `panel.open_entry` | Ctrl+PgDn |
| `panel.refresh` | Ctrl+R, F2 |
| `panel.restore_selection` | Num / |
| `panel.select_all` | Ctrl+A, Ctrl+Num + |
| `panel.select_and_size` | Space |
| `panel.select_by_mask` | Num + |
| `panel.select_extension` | Alt+Num +, Alt+Num - |
| `panel.select_range` | Shift+Up, Shift+Down, Shift+PgUp, Shift+PgDn, Shift+Home, Shift+End |
| `panel.set_view` | Ctrl+F1, Ctrl+F2, Ctrl+Shift+F1 |
| `panel.show_tree` | Ctrl+F8 |
| `panel.sort` | Ctrl+F3, Ctrl+F4, Ctrl+F5, Ctrl+F6 |
| `panel.swap` | Ctrl+U, Ctrl+Shift+U |
| `panel.switch_active` | Tab |
| `panel.toggle_comments` | Ctrl+Shift+F2 |
| `panel.toggle_cursor_selection` | Insert |
| `panel.toggle_quick_view` | Ctrl+Q |
| `panel.toggle_terminal` | Ctrl+Ö / Ctrl+;, Ctrl+^ / Ctrl+\` |
| `panel.transfer` | Ctrl+Left, Ctrl+Right |
| `queue.window` | Ctrl+Shift+Q |
| `sync.open_dialog` | Alt+Shift+F2 |
| `tabs.close` | Ctrl+W |
| `tabs.next` | Ctrl+Tab, Ctrl+Shift+Tab |
| `tabs.open` | Ctrl+T, Ctrl+Up, Ctrl+Shift+Up |
| `tabs.reopen` | Ctrl+Shift+T |
| `terminal.find` | Ctrl+Shift+G |
| `terminal.maximize` | Ctrl+Ä / Ctrl+' |
| `terminal.open` | Ctrl+Shift+Ö / Ctrl+Shift+;, Ctrl+Shift+^ / Ctrl+Shift+\` |
| `terminal.paste_image` | Ctrl+Alt+V |
| `workspaces.manager` | Ctrl+Shift+W |

363 commands: 66 with a key, 297 without one.

> Generated by `scripts/keyboard-reference.sh` from the program's own list of keys and commands. Do not
> edit this page by hand.
