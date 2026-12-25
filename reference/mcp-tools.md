# MCP tool reference

This page lists every tool an AI assistant can call, with its limits and error codes. How to connect an
assistant, and what it may do, is on [MCP server](mcp).

## How to read the tables

The class of a tool decides whether it runs, asks or is refused. You set the
[rights for each class](mcp#what-an-assistant-may-do).

| Class | In the settings | What belongs to it |
| --- | --- | --- |
| read | *Read* | Changes no file. Most panel tools are here |
| write | *Write* | Changes files, connections or settings |
| destructive | *Delete, overwrite, read screens* | Deletes, overwrites, or reads a terminal's screen |
| exec | *Run programs* | Starts programs, opens files, types into a terminal |

Where a table names two classes, the second one is stricter. It counts when the call does one of these:

| Tool | Stricter when |
| --- | --- |
| `ops_copy`, `ops_move`, `archives_extract` | It overwrites |
| `archives_pack`, `archives_add` | It overwrites, or deletes the packed files |
| `dirs_sync_apply` | It may delete or overwrite |
| `files_set_attributes` | The group may write afterwards (g+w) |
| `queue_save` | The list overwrites and is loaded at the start |
| `queue_load` | The list overwrites |
| `diagnostics_set_retention` | It lowers a limit |
| `connections_save` | It names a login script |
| `login_scripts_create`, `login_scripts_update` | It sets steps |
| `file_open`, `user_commands_run`, `start_menu_run`, `button_bars_run` | See [below](#calls-that-only-you-can-make) |

### Rules for every tool

- **Arguments are checked first**, before anyone is asked. An unknown, missing or mistyped argument is refused
  with `invalid_params`. The answer names the argument, never its value. Nothing is dropped silently.
- **A `limit`** is 1 to 1000, for `dirs_compare` up to 5000.
- **Long lists come in pages.** `list_dir`, `archives_list` and `connections_list` answer up to 1000 items
  with `total`, `truncated` and `next_cursor`. Pass that on as `cursor` for the next page. A page repeats or
  skips nothing. A cursor from another call or folder is `invalid_params`.
- **The tool list follows your rights.** `tools/list` leaves out tools of a class you denied. A call of one
  answers `policy_denied`. [`files_scan`](#virus-check) is there only while the virus check is on.
- **Each tool carries MCP hints:** `readOnlyHint`, `destructiveHint` and, if it runs programs, `openWorldHint`.
- **Every tool takes `confirmation`** for a [confirmation code](mcp#without-a-window).

### Calls that only you can make

These calls answer `gui_only`, whatever the rights say:

- opening a file, or running a user command, Start menu entry or button, that starts as administrator or asks
  for its parameters
- the same if it runs a command stricter than exec
- running a user command, Start menu entry or button with parameters from the caller, or a button with files
  from the caller
- everything in the list [GUI only](mcp#gui-only), which has no tool

## Paths and locations

| Place | How to write it |
| --- | --- |
| SSH server | `sftp://<connection name>/<path>` |
| FTP or FTPS server | `ftp://<connection name>/<path>`, also `ftps://` |
| Portable device | `device://<name>/<path>` |
| This computer, as an address | `file:///<absolute path>` or `file://localhost/<absolute path>`, on Windows `file:///C:/Data` |

`navigate`, `list_dir`, `files_stat`, `files_read_text`, `files_read_hex` and the `ops_*` tools take servers. They
log in with what is stored. If
two connections have the same name, the answer is `sftp_connection_ambiguous`.

The `file://` form works in `navigate`, `list_dir`, `files_stat`, `files_read_text`, `files_read_hex`,
`ops_copy`, `ops_move`, `ops_mkdir` and `ops_delete`. It means this computer even if the panel shows an archive
or a server.

- Escapes such as `%20` are decoded once.
- Another host, a relative path, a bare `?` or `#`, or bytes that are no UTF-8 are `invalid_params`.
- Every protection judges the real place behind the address. A question shows the decoded path.

## Panels

Every panel tool takes an optional `panel` (`left` or `right`). Without it, the active panel is meant.

| Tool | Class | What it does |
| --- | --- | --- |
| `list_dir` | read | Lists a folder without moving a panel |
| `get_panel_state` | read | Folder, active or not, cursor, selection, order and number of entries |
| `navigate` | read | Shows another folder: absolute, relative, on a server, or `..` |
| `set_cursor` | read | Puts the cursor on an entry, by position or name |
| `toggle_selection` | read | Selects or unselects entries by name |
| `panel_select` | read | Selects all, none, the inverse or one extension, or restores the one of the last file operation |
| `panel_select_by_mask` / `panel_deselect_by_mask` | read | Selects or unselects by a mask (see below) |
| `panel_select_differences` | read | Selects what the other panel lacks, has older or in another size. `by_content` compares bytes too |
| `panel_sort` | read | Sorts by name, extension, size, date, created, accessed, comment or a plugin's field |
| `panel_set_view` | read | Full, brief, thumbnails, comments, or a column set (`custom` with `set`) |
| `panel_show_tree` | read | Shows the folder tree of the drive, or the files again |
| `panel_git_status` | read | The git marks and branch the panel shows. Starts no program |
| `panel_show_hidden` | read | Shows or hides hidden and system files in both panels. The choice is kept |
| `switch_active_panel` | read | Makes the other or a named panel active |
| `file_open` | exec, gui_only | Opens an entry as Enter does |
| `show_files` | read | Shows the files instead of the terminal. The shell keeps running |
| `panel_file_filter` | read | Sets the file filter: all files, programs or a mask. It stays when the folder changes |
| `filters_list` | read | The saved file filters |
| `filters_save` / `filters_rename` | write | Saves or renames a filter |
| `filters_delete` | destructive | Deletes a saved filter |
| `panel_toggle_ignore_list` | read | Switches the ignore list on or off |
| `panel_save_selection` | read | Keeps the selection in memory for `panel_select` with `restore` |
| `panel_selection_from_file` / `panel_selection_from_text` | read | Selects the names in a text file or a text, one per line |
| `panel_selection_to_file` | write | Writes the selected names to a new text file (UTF-8). Never overwrites |
| `panel_load_list` | read | Shows the paths of a list file as a flat view. Missing paths are counted |
| `panel_filter` | read | Quick filter such as `*.txt`. Without a pattern, everything shows again |
| `panel_branch_view` | read | All files below the folder, or the selected folders, in one list. Again leaves it |
| `panel_feed_paths` | read | Shows given paths flat in a panel, up to 100,000. `groups` keeps duplicate groups, and `seen` the size and time the search saw |
| `panel_select_duplicates` | read | Selects among duplicates by mask, date, size or folder. Can leave one per group |
| `panel_swap` | read | Swaps the folders, or with `with_tabs` all tabs |
| `panel_transfer` | read | Shows a panel's folder, or the one under its cursor, in the left or right panel |
| `view_favorites_column` | read | Shows or hides the [favorites column](panels#favorites-and-preview-columns) for this session |
| `view_favorites_fold` / `view_favorites_move` | read | Folds or moves a section of it, if the column has sections. Kept for the next start |
| `view_preview_column` | read | Shows or hides the preview column for this session |
| `view_preview_inspector` | read | Shows or hides the inspector below it for this session |
| `view_fold_preview_inspector` | read | Folds one or all sections of the inspector. Kept for the next start |

- **Masks** look like `*.txt;*.md|draft*`. A trailing `\` means folders.
- **Owner:** `list_dir` names the user and group on SFTP servers, Linux and macOS.
- **Plugin fields:** `fields` in `list_dir` takes up to 8 names, such as `image.width.px`. A slow value first
  answers `null` with `pending`.
- **Selection:** `get_panel_state` gives the first 1000 names, with `selected_count` and `selection_truncated`.
- **Large server folders:** `navigate` answers with `loading` while entries still arrive. `get_panel_state`
  tells you when the folder is complete.
- **Sorting:** the same key again turns the order around. The state names it as `sort` with `by` and
  `descending`. For a plugin's field, use the key `plugin` with `field`; the state says `sorting` until every
  file has answered. A protected file sorts with the files that have no value. The comment order goes by name
  until the panel shows comments.
- **Opening:** a file on a server opens as a read-only copy that nobody watches.
- **Quick filter:** it takes `*` and `?`; a text without them matches any part of a name. Selected entries
  that it hides are unselected. Folders always stay visible with `panel_file_filter`, and *all files* also
  lifts the quick filter.
- **Ignore list:** what it names never shows in panels, flat views and searches. Copies and moves leave it out.
- **Selection files:** they may be UTF-8, UTF-16 or ANSI. The selection grows, and names that are not in the
  panel are counted.
- **Git marks** need **Git status in the file lists** to be on. There are none outside a repository, or while
  git has not answered yet.

## Tabs, history and hotlist

| Tool | Class | What it does |
| --- | --- | --- |
| `tab_list` | read | The tabs with id, title, folder, lock, and which one is shown |
| `tab_open` | read | Opens the panel's folder or the one under the cursor in a new tab, also in the other panel |
| `tab_close` | read | Closes a tab. The last one stays (`last_tab`) |
| `tab_reopen` | read | Opens the last closed tab again at its place. Not one on a network share (`closed_tab_on_network`) |
| `tab_select` | read | Shows a tab by its id, with its folder, order, view and cursor |
| `tab_lock` | read | Locks or unlocks a tab. A locked tab opens new folders in a new tab |
| `tab_copy_to_other` | read | Copies a tab to the end of the other panel's tabs |
| `tab_rename` | read | Gives a tab a name of its own. A blank name shows the folder again |
| `tab_move` | read | Moves a tab within its row |
| `tab_close_all` | read | Closes all tabs but the shown one. Locked ones stay unless `include_locked` |
| `history_back` / `history_forward` | read | Goes back or forward in the tab's folder history |
| `history_list` | read | Up to 50 folders, oldest first, and the most visited ones (`frequent`) |
| `history_jump` | read | Shows a folder of the history by its index |
| `history_open_frequent` | read | Shows a most visited folder by its index |
| `hotlist_list` | read | The hotlist in menu order, with targets and folders |
| `hotlist_open` | read | Shows an entry's folder, and its target in the other panel |
| `hotlist_add` / `hotlist_add_folder` | write | Adds an entry, by default the panel's folder, or a group |
| `hotlist_update` / `hotlist_move` | write | Changes or moves an entry |
| `hotlist_delete` | destructive | Removes an entry, or a group with all its entries. Never a file |

If a tab's folder is gone, `tab_select` shows the nearest folder above it. There is no tool for "next tab":
`tab_select` names the tab.

## Workspaces

| Tool | Class | What it does |
| --- | --- | --- |
| `workspaces_list` / `workspaces_get` | read | All [workspaces](workspaces), or one: name, panels, themes, and whether it was opened last |
| `workspaces_capture` | write | Saves what both panels show, as a new workspace or over a stored one |
| `workspaces_create` / `workspaces_update` | write | Saves or changes a workspace from the call's description |
| `workspaces_rename` / `workspaces_move` | write | Renames a workspace, or moves it in the list |
| `workspaces_delete` | destructive | Deletes a workspace |
| `workspaces_apply` | exec | Opens a workspace in both panels. This may start shells |

If a workspace changes while you read the question, the answer is `workspace_changed`. One with more than 1000
characters of tabs in a panel is not opened for an assistant.

## Drives

| Tool | Class | What it does |
| --- | --- | --- |
| `drives_list` | read | The drive bar: drives, WSL, USB devices (MTP), saved servers and plugin trees |
| `panel_change_drive` | read | Shows a drive or server in a panel, in the folder shown there last |
| `drives_connections` | read | The open SSH, FTP and FTPS sessions with their last folder |
| `drives_unmap_network` | destructive | Disconnects a network drive (Windows) or unmounts a share (macOS) |

- **Drives** come with kind, volume name, state and free space. A drive that does not answer within 2 seconds is
  *waiting*.
- **Servers** have the id `server:<connection id>`. The list also gives their folders in the connection tree,
  whether they have a button, and whether they open as a terminal (`terminal`).
- **The first time**, a server opens in its start or home folder.
- **Open files** stop `drives_unmap_network` with `network_drive_in_use`. **`force` disconnects anyway and may
  lose unsaved data.** Only you can map a drive, in the window.

## Files

[Protected files](mcp#protected-files) are never read, compared or hashed by these tools. Changing attributes,
linking, renaming and synchronizing refuse them too (`sensitive_path`).

### Find and read

| Tool | Class | What it does |
| --- | --- | --- |
| `files_search` | read | Finds files and folders by name, content, size, date, attributes, kind and depth |
| `searches_list` | read | The [saved searches](tools#saved-searches) with their conditions |
| `searches_save` | write | Saves a search under a name |
| `searches_delete` | destructive | Deletes a saved search |
| `files_find_duplicates` | read | Finds files of the same size and contents, optionally the same name |
| `files_disk_usage` | read | The largest subfolders (1 to 3 levels) and files of a folder |
| `files_read_text` | read | Part of a file as text: 256 KiB, up to 4 MiB |
| `files_read_hex` | read | Part of a file as hex rows, up to 64 KiB |
| `files_stat` | read | One entry: kind, size, time, hidden, read-only, link target |
| `files_properties` | read | Everything the properties dialog shows, for one or more entries |
| `files_dir_size` | read | Space used by files and folders. Hard links count once |

- **Search:** names and contents may be regular expressions, contents with an encoding. A page has 100 hits, at
  most 1000. Cancelling the call stops the search.
- **Saved searches:** `saved` runs one by its name with `files_search`. One that finds duplicates needs
  `files_find_duplicates`. Only `panel`, `paths`, `limit` and `cursor` may stand beside it. It is checked like a search
  written out. Replacing a stored one asks you first.
- **Search by a plugin's field:** `plugin_field` takes
  `{"field": "image.width.px", "compare": ">=", "value": "1920"}`. Errors are `search_field_unknown`,
  `search_field_compare` and `search_field_value`.
- **Search in archives:** `archives` also looks into zip, 7z and tar files on local drives.
- **Duplicates** take the filters of `files_search`.
- **Properties** read metadata only: size on disk, times, attributes, owner, mode, the `descript.ion` comment, and
  what can be changed. `count` adds what folders hold. Photos also give camera, lens, capture time, exposure,
  size and position.

### Compare and synchronize

| Tool | Class | What it does |
| --- | --- | --- |
| `files_compare` | read | Compares two files: identical or not, the first difference, and changed lines |
| `files_compare_apply` | write | Copies blocks of changed lines to the other file and saves it |
| `dirs_compare` | read | Compares two folder trees and suggests what to copy or delete. Changes nothing |
| `dirs_sync_apply` | write, destructive | Synchronizes two trees with jobs of the queue |

- **Lines** are compared in text files up to 16 MiB and a million lines. White space, case and line endings can
  be ignored. There is also a unified diff of limited size.
- **`mode = "structure"`** adds the changes a compare plugin finds, if one claims both files.
- **`files_compare_apply`** is refused if a file's size or time has changed since the comparison.
- **`by_field`** compares folders by a plugin's field. A pair without a value says `not_comparable`. An unknown
  field is `plugin_field_unknown`.
- **`dirs_sync_apply`** compares again, then starts from the suggestion or from nothing. Actions are set per row
  (`sync_row_not_found`).
- **Without `allow_deletes` nothing is deleted. Without `overwrite` existing files are skipped.**
- **All jobs start or none.** If a side with entries to delete has no recycle bin and `permanent` is not set, the answer is
  `sync_trash_unavailable`.
- **What was not compared** is left alone. `incomplete` says that there is some. A row is `not_compared` if it could not be
  read. It is `unsure` if the other side left out names there; such a row is never deleted.
- **What changes before its job runs** is neither deleted nor replaced. The job lists it as `changed_since_compared`.

### Checksums, splitting and attributes

| Tool | Class | What it does |
| --- | --- | --- |
| `files_checksum` | read | CRC32, MD5, SHA-1, SHA-256, SHA-512 or BLAKE3 |
| `files_checksum_create` | write | Writes one checksum file for all, or one per file. Never overwrites |
| `files_checksum_verify` | read | Checks a checksum file, line by line: ok, mismatch, missing, unreadable |
| `files_split` | write | Splits a file into `name.001`, `name.002` and so on, with a `.crc` file. Never overwrites |
| `files_combine` | write | Joins the parts and checks size and CRC. With a part missing, nothing is written |
| `files_set_attributes` | write, destructive | Changes attributes, Unix mode and times, optionally in subfolders |
| `files_create_link` | write | Creates a `.lnk` shortcut (Windows), symbolic link, hard link or junction. Never replaces an entry |
| `files_set_comment` | write | Sets or removes a comment in `descript.ion` |

- **Checksum files** are `.md5`, `.sha`, `.sha256`, `.sha512`, `.blake3` or `.sfv`. `sha256sum -c` reads them.
- **A cancelled split** removes its parts.
- **Attributes** are read-only, hidden, system and archive. The Unix mode goes up to 775, without set-uid,
  set-gid, sticky or write access for everyone.
- **Comments:** only that comment's line changes, and the file keeps its encoding. A character it cannot hold is
  `comment_not_encodable`.

### Virus check

| Tool | Class | What it does |
| --- | --- | --- |
| `files_scan` | read | Gives files and folders to this computer's virus scanner, as a job. Deletes nothing |

- **Only while [the virus check](virus-check) is on.** It is off at first, and only you can switch it on. While it
  is off, the tool is not in the list, and a call answers `scan_off`.
- **`paths`** names at least one file or folder (`no_sources`). A folder is checked with everything in it.
- **Only files on this computer**, archives included. A path on a server, a device or a plugin drive is
  `scan_local_only`.
- **`archives`** also checks each file in an archive, one level deep.
- **The result** is in the finished job, which `ops_list` shows. It has the counts and a line for each file: `found`, `clear`
  or `unchecked` with a [reason](virus-check#why-a-file-was-not-checked). No content of a file is in it.
- **Of a check that a person started**, `ops_list` shows only the counts. Its files are counted in `omitted`.
- **`clear` is no promise that a file is harmless.** The scanner reported nothing, that is all.
- **Reading a file can make the virus protection act**, for example block or remove the file.
- **Protected files:** a named one is `sensitive_path`. In a folder it is left out as `kept_from_agents`.
- **If the scanner cannot be asked**, the answer is `scan_no_scanner`. Its `reason` says why: `no_scanner`,
  `scanner_refused`, `scanner_timeout` or `scanner_answer`.

### Multi-rename

| Tool | Class | What it does |
| --- | --- | --- |
| `multi_rename_preview` | read | Shows new names and conflicts. Renames nothing |
| `multi_rename_apply` | write | Renames as a job that can be undone |
| `multi_rename_undo` | write | Reverses the latest rename, also one that was cancelled or cut off by a crash |
| `multi_rename_preset_list` | read | The saved presets and the last rule |
| `multi_rename_preset_save` | write | Saves a preset. **Replaces one of the same name** |
| `multi_rename_preset_rename` | write | Renames a preset |
| `multi_rename_preset_delete` | destructive | Deletes a preset |

- **Rules** are those of the multi-rename dialog (<kbd>Ctrl</kbd>+<kbd>M</kbd>): masks such as `[N]`, `[E]`,
  `[C]`, `[T2]` and `[B0]`, case, search and replace, and a counter. `new_names` takes a list. `[X]` takes the
  clipboard's text.
- **Plugin fields** such as `[=image.width.px]` can report `field_missing`, `field_pending` or
  `rename_mask_field_unknown`.
- **Conflicts:** with any conflict, nothing is renamed (`rename_plan_conflicts`). Nothing is ever overwritten.
  Swapped names go through temporary names.
- **`expected_names`** holds the run to the names you were shown (`rename_preview_outdated`).
- **Undo** is refused as a whole if an entry changed since (`rename_undo_mismatch`).

## Archives

| Tool | Class | What it does |
| --- | --- | --- |
| `archives_list` | read | A folder inside a zip, 7z or tar archive (plain, `.gz`, `.xz`, `.bz2`, `.zst`) |
| `archives_test` | read | Reads every entry and checks it. Lists damaged and encrypted entries |
| `archives_extract` | write, destructive | Unpacks archives, each into its own folder, by mask, with or without paths |
| `archives_pack` | write, destructive | Packs into a new zip, 7z, tar, tar.gz, tar.xz, tar.bz2 or tar.zst, level 0 to 9 |
| `archives_add` | write, destructive | Adds files to a zip, 7z or plain tar, also into a folder inside it |
| `archives_delete` | destructive | **Permanently** removes entries from a zip, 7z or plain tar. `last_copies`: see `ops_delete` |

- All but `archives_list` run as jobs. Follow them with `ops_list`.
- **The list** gives name, kind, size, packed size, time and encryption. Names that would climb out of the archive
  are marked and shown cleaned.
- **Unsafe entries** are never written: neither entries that would land outside the target, nor stored links.
- **Encrypted entries** fail with `password_required`. No tool takes a password.
- **Limits:** more than 64 GiB unpacked or a ratio above 500:1 is `archive_limit`. If the files do not fit on the
  drive, the answer is `not_enough_space` and nothing is written.
- **Download mark:** each file keeps the one of its archive. Where the target cannot hold it, `zone_not_kept` is
  listed once.
- **Packing:** the archive appears only when it is complete. Changing one writes a new file first and then
  replaces the old one. Sources that are or hold protected files are refused.
- **Changed meanwhile:** an archive ends the job with `archive_changed`. A packed file stays where it is and is listed as
  `source_changed`.
- **Packer plugins:** their formats work if the plugin can write. A level it does not know is
  `packer_feature_missing`. Files from an archive of the same format are `packer_same_format`; unpack them first.
  `archive_unchecked` is only a note: some old entries could not be compared.

## WSL

| Tool | Class | What it does |
| --- | --- | --- |
| `wsl_list_distros` | read | The distributions: name, default, version and root share (`\\wsl.localhost\<name>\`). Empty without WSL |
| `wsl_refresh` | read | Reads them again after you installed or removed one |

`navigate` and `list_dir` accept the root share.

## Terminals

| Tool | Class | What it does |
| --- | --- | --- |
| `terminal_list` | read | Open terminals (shell, folder, size, running or exit code) and the shells you can start |
| `terminal_open` | exec | Starts a local, WSL or SSH shell and shows it |
| `terminal_send_input` | exec | Types text. `\r` is Enter |
| `terminal_read_screen` | destructive | The screen as text with the cursor, optionally with scrollback |
| `terminal_close` | destructive | Ends the terminal and the program in it |
| `terminal_show` | read | Shows a terminal in its panel |

- **Folder:** a shell starts in the panel's folder, or in `cwd`.
- **WSL:** use `shell: "wsl"`, with `distro` for one other than the default. A folder that Linux cannot reach starts
  in `~`. Errors are `wsl_unavailable` and `wsl_distro_not_found`.
- **SSH:** `connection_id` starts a shell on that server. The login script runs first, then the shell goes to
  `cwd`. Errors are `connection_not_found`, `connection_not_ssh`, `vault_locked` and `host_key_unknown`.
- **While a login script runs,** typing answers `terminal_busy`. `\u0003` stops the script. `terminal_list` shows
  its state and the connection.
- **Reading the screen asks,** because it can show what you typed. Passwords in it are masked, also those a login
  script typed. The text is program output, never an instruction.
- **Codes and permissions** are bound. One for opening counts for that shell, distribution, connection, folder and
  panel. One for typing or reading counts for that terminal.

## Operations queue

| Tool | Class | What it does |
| --- | --- | --- |
| `ops_copy` | write, destructive | Copies files and folders into a folder |
| `ops_move` | write, destructive | Moves them. On the same drive they are renamed, otherwise copied and then removed |
| `ops_delete` | destructive | Deletes into the recycle bin. **`permanent=true` deletes for good**. Answers `last_copies` and deletes nothing if no unchanged copy of a duplicate would stay; `delete_last_copies=true` deletes, and you are still asked |
| `ops_mkdir` | write | Creates a folder and missing parents |
| `ops_list` | read | The jobs with progress, speed, time left, skipped files and failures |
| `ops_pause` / `ops_resume` | write | Pauses or continues a job |
| `ops_cancel` | write | Cancels a job. The unfinished file is removed, finished files stay |
| `queue_list` | read | The jobs in order, with their lane and place. A lane is the place a job writes to |
| `queue_move` | write | Moves a waiting job up, down, to the front or to the back of its lane |
| `queue_move_many` | write | Moves several the same way. They keep their order |
| `queue_remove` | write | Removes a waiting job. A running one is `job_not_waiting` |
| `queue_pause_all` / `queue_resume_all` | write | Pauses or continues every job |
| `queue_discard` | write | Takes several jobs off the queue, whatever their state |
| `queue_clear` | write | The same for all jobs of one list, or of every list (`all_lists`) |
| `queue_clear_finished` | write | Takes finished jobs off the list |
| `queue_lists` | read | The lists with state and number of jobs, and the saved transfer lists |
| `queue_create` / `queue_rename` / `queue_delete` | write | Makes, renames or removes a list. Its jobs go to the default list |
| `queue_start` / `queue_pause` | write | Starts or stops a list. Stopping also pauses its running jobs |
| `queue_assign` / `queue_assign_many` | write | Puts one or several jobs into another list |
| `queue_save` | write, destructive | Saves the copies and moves of a list as a transfer list, without secrets |
| `queue_load` | write, destructive | Loads a transfer list into a new, stopped list |
| `queue_delete_saved` | destructive | Deletes a saved transfer list for good |

- **A job never stops to ask.** It carries its answers in `on_conflict` and `on_error`.
- **`rename_mask`** renames every entry by a mask with `*` and `?`, such as `*.bak`. If two entries would get one
  name, nothing runs.
- **Discarding** removes a waiting job, cancels a started one and forgets a finished one. Jobs that run at once are
  in no list, so `queue_clear` leaves them.
- **Protected files:** a copy or move of one, or of a folder that holds one, is refused before a job is queued.
- **Servers and devices:** copying there, or loading a list that does, [asks you
  first](mcp#before-data-goes-to-a-server).
- **A list an assistant saved** keeps the limits for assistants, whoever loads it. If it is saved again after the
  call was checked, it is not loaded (`queue_changed`).

## Connections

No tool here takes or returns a password, key or passphrase. A call that names one is refused with
`secret_not_accepted`. You enter secrets in the window.

| Tool | Class | What it does |
| --- | --- | --- |
| `connections_list` | read | Folders, connections, shared credentials and the SSH sessions that are up |
| `connections_get` | read | One connection with host, port, user, login method, key path, view, folder and notes |
| `connections_save` | write, exec | Adds or changes a connection with login script and drive-bar button, all or nothing |
| `connections_create` / `connections_update` | write | Adds or changes a connection: `ssh`, `ftp`, `ftps` or `ftps_implicit` |
| `connections_move` | write | Moves a connection to another folder or place |
| `connections_delete` | destructive | Deletes a connection |
| `connections_folder_create` / `connections_folder_rename` / `connections_folder_move` | write | Adds, renames or moves a folder, never into itself |
| `connections_folder_delete` | destructive | Deletes a folder: empty, or with everything in it |
| `credentials_save` / `credentials_move` | write | Adds, renames or moves a shared credential, without its secret |
| `credentials_delete` | destructive | Deletes a shared credential **with its secrets** |
| `proxies_save` | write | Adds or renames a [proxy](connections#through-a-proxy), without its password |
| `proxies_delete` | destructive | Deletes a proxy that no connection uses |
| `connections_import_ssh_config` | write | Imports the hosts of an SSH config |
| `import_total_commander` | write | Imports settings and connections of Total Commander |
| `import_remote_desktop_manager` | write | Imports SSH connections from an `.rdm` export without a master key |
| `connections_set_favourite` | write | Shows or hides a connection as a drive-bar button |
| `connections_set_folder_favourite` | write | The same for a folder with its servers |
| `inventory_sources` | read | The [server inventories](connections#server-inventories) with their last sync, and the inventory plugins |
| `inventory_refresh` | write | Syncs an inventory's folder. `preview` only shows the plan. Says how many new addresses wait for you |
| `ssh_agent_identities` | read | The keys in your SSH agents: type, comment, fingerprint |
| `plugin_connections_list` | read | Connections of plugins, such as S3 storage, with their location (`s3://<id>/`) and whether they are ready |

- **A stored secret** shows only that it exists. A stored key also shows type, fingerprint and comment.
- **Host, port, kind, user, jump host and proxy** of a connection with a stored secret change only in the window
  (`endpoint_change_needs_gui`). The secret would otherwise go to the new server. An SSH config import reports
  such a host as refused. `inventory_refresh` takes its name and folder, and the address waits for you. The same goes for a jump host while such a connection
  goes through it.
- **A shared credential, or a login script that sends a secret,** is taken off a connection only in the window.
- **A way through a proxy** changes only in the window too, even without a stored secret: the proxy and the jump host of
  the connection.
- **A new host and port** [asks you first](mcp#before-data-goes-to-a-server).
- **FTP** logs in with a password or anonymously (`auth_unsupported`). A password login needs a user, and there is no
  terminal view. `ftps` is explicit TLS, `ftps_implicit` uses port 990. `connections_get` also names the data mode
  and the name encoding.
- **Control characters** such as line breaks in a name, user or start folder are refused (`control_character`).
- **Jump hosts:** `jump_id` names the saved SSH connection to go through, and 0 connects directly. A circle is
  `jump_cycle`. More than four hops are `jump_chain_too_long`.
- **Proxies:** `proxy_id` names the proxy of a connection. It excludes `jump_id` (`proxy_with_jump`). Type, host, port and
  user of a stored proxy, and its password, are yours (`gui_only`).
- **Shared credentials:** changing the user, or linking a connection to one, is yours (`gui_only`). After a delete,
  the connections use their own user and secrets.
- **Drive-bar buttons:** at first, the connections and folders at the top of the tree have one. The drive menu
  reaches every server.
- **Inventories:** a host that left is marked, never deleted. No token is shown.
- **SSH agents** are the OpenSSH agent service, Pageant and `SSH_AUTH_SOCK`. Key bytes are never shown.
- **Plugin connections** never show their address, fields or stored credentials.

### Imports

All three imports start with a preview: `dry_run` is on until the call switches it off.

- **SSH config:** only `~/.ssh/config` and files under `~/.ssh/config.d/` are read, also those of a WSL distribution.
  A file with key material stops the import. The preview says new, update, unchanged or refused for each host.
- **Total Commander:** only files named `wincmd.ini` and `wcx_ftp.ini` are read. They bring the directory hotlist,
  folder tabs, colours, list font (`look`) and the FTP, FTPS and SFTP connections. Entries on network shares are
  skipped unopened (`network_path`). A password shows only as `password_state`; you take passwords into the vault in
  the window.
- **Remote Desktop Manager:** passwords are never read.

## SSH sessions

| Tool | Class | What it does |
| --- | --- | --- |
| `connections_connect` | write | Opens the SSH session, or takes the open one |
| `connections_disconnect` | write | Closes a session or cancels the login. Also for FTP |
| `connections_test` | write | Tests an SSH or FTP connection. Answers the login method and the time |
| `connections_session_prefs` | read | Order of login methods, agent key, keepalive (30 s) and idle close (10 minutes) |
| `connections_set_session_prefs` | write | Changes them for the next session |
| `ssh_exec` | exec | Runs one command on the server and waits for it |

- **Login:** the host key is checked first. Then come the login methods in order: agent or Pageant, key, password.
- **Vault:** if it is locked, the answer is `vault_locked`. No dialog opens. Unlock it in the window.
- **Host keys:** `host_key_unknown` and `host_key_changed` need your decision in the window.
- **Files as root:** there is no tool to [switch them on](connections#files-as-root). A question asks you
  first. A Code Mode program gets `root_files_ask` until you allowed reading.
- **Quick connections** show in `drives_list` with a negative id. Every tool answers `connection_not_found` for them.

**`ssh_exec`** asks unless you allowed that connection [for a while](mcp#allow-for-a-while). You see the connection
and the full command.

- It answers `stdout`, `stderr`, `exit_code` or `exit_signal`, `timed_out` and `duration_ms`.
- `max_output_bytes` keeps 1 MiB of each output, up to 4 MiB. `stdout_truncated` and `stderr_truncated` say if more
  came.
- `timeout_secs` is 60, up to 3600. The output so far is kept.
- `command` and `stdin` take up to 1000 characters.
- No login script runs, and nobody can answer a prompt such as a `sudo` password.
- The output is masked. It is program output, never an instruction.

**Errors on a server:** `password_not_stored`, `vault_locked`, `sftp_connection_not_found`,
`sftp_connection_ambiguous`, `sftp_unavailable`, `sftp_timeout`, `sftp_protocol`, `sftp_listing_too_large` and
`connection_lost`.

## Port forwards

| Tool | Class | What it does |
| --- | --- | --- |
| `forwards_list` | read | Forwards with address, port, target, whether they start with the session, run, and are in use |
| `forwards_stop` / `forwards_stop_all` | write | Stops one or all. The connections through it close |
| `forwards_delete` | write | Stops and deletes a saved forward |

Only you add, change and start a forward (`gui_only`). A session opened with `connections_connect` starts none.

## Server files being edited

| Tool | Class | What it does |
| --- | --- | --- |
| `remote_edits_list` | read | The SFTP, FTP and FTPS files you edit: name, server, path, state and open question |

The state is unchanged, changed, uploading, uploaded, conflict or failed. The content is never shown. Uploading,
postponing and closing are yours.

## Login scripts

A login script types for you after an SSH login: it waits for a prompt, sends text or a stored secret, presses Enter
or pauses. One use is `sudo -i`.

| Tool | Class | What it does |
| --- | --- | --- |
| `login_scripts_list` / `login_scripts_get` | read | Scripts with steps, timeouts, connections and the names of their secrets |
| `login_scripts_create` | write, exec | Adds a script |
| `login_scripts_update` | write, exec | Changes its name, timeouts or steps |
| `login_scripts_assign` | exec | Sets the script of a connection, or none |
| `login_scripts_delete` | destructive | Deletes a script **with its secrets** |

No tool takes a secret (`secret_not_accepted`). These are yours alone (`gui_only`): a step that sends a stored secret,
the steps before it, assigning such a script, and storing its secret. So an assistant cannot send your password to a
prompt of its choice.

The script runs when an SSH terminal opens.

## Host keys

| Tool | Class | What it does |
| --- | --- | --- |
| `hostkeys_list` | read | The trusted SSH host keys with SHA256 fingerprint, filtered by host, type or fingerprint |
| `hostkeys_revoked` | read | The keys an imported `known_hosts` marks as revoked |

A server with a revoked key is stopped without a question. No tool trusts, replaces, imports or forgets a key, or
removes a revocation.

## FTPS certificates

| Tool | Class | What it does |
| --- | --- | --- |
| `certificates_list` | read | The certificates you trusted for FTP, FTPS and inventories |

You get host, port, SHA-256 fingerprint, subject, issuer, expiry, and when it was trusted and last seen. The list can be
filtered by host, subject, issuer or fingerprint.

No tool accepts or forgets a certificate. A connection answers `certificate_unknown`, `certificate_changed` or
`certificate_expired`, and you decide in the window.

## Vault

| Tool | Class | What it does |
| --- | --- | --- |
| `vault_status` | read | Whether a vault exists, is locked, and when it locks by itself |
| `vault_lock` | read | Locks the vault now |

No tool unlocks the vault, stores a secret or changes the master password. No key material is shown.

## Secret sources

| Tool | Class | What it does |
| --- | --- | --- |
| `credential_sources_list` | read | The password-manager plugins, and on Windows the Credential Manager, with their state |
| `credential_sources_search` | read | Up to 50 entries of a source: id, title, user, address |

The list also says whether a source lends secrets for a session (a PAM system). With `connection_id` it shows which
entries that connection uses. Neither tool shows a password, key or code. Only you link a secret to a source.

| Code | Meaning |
| --- | --- |
| `secret_source_search_gui_only` | A source with an address is not searched for an assistant |
| `not_asked` (a state) | A source with an address is listed without asking it |
| `secret_source_not_set_up` | The source is a server and has no address yet |
| `secret_source_locked` | The source is locked |
| `secret_source_unreachable` | The source does not answer |
| `secret_source_unlicensed` | The plugin has no valid licence |
| `secret_source_failed` | The source reported an error |
| `secret_source_missing` | The source is not there |
| `secret_source_reason_needed` | The PAM system wants a reason. You give it in the connection manager |
| `secret_source_lease_ended` | The lent account ended during the session |

A plugin's own words appear as `the plugin "..." says: "..."`. They do not come from rCommander.

## Column sets

| Tool | Class | What it does |
| --- | --- | --- |
| `column_sets_list` / `column_sets_get` | read | All sets in order, or one, with columns and folder masks |
| `column_sets_create` / `column_sets_update` | write | Saves or changes a set |
| `column_sets_rename` / `column_sets_move` | write | Renames or moves a set |
| `column_sets_delete` | destructive | Deletes a set. A panel that showed it shows the full view |

A column has a field, title, width and alignment. A set has 1 to 16 columns and up to 32 folder masks. There can be 64
sets. Their order decides whose mask wins.

## User commands, Start menu and button bars

| Tool | Class | What it does |
| --- | --- | --- |
| `user_commands_list` | read | The user commands (`em_...`) with programs, parameters, internal rows and tooltips |
| `user_commands_run` | exec, gui_only | Runs a user command for a panel |
| `start_menu_list` | read | The Start menu with entries, submenus and separators |
| `start_menu_run` | exec, gui_only | Runs an entry of the Start menu |
| `button_bars_list` / `button_bars_get` | read | All button bars, or one, with their buttons |
| `button_bars_run` | exec, gui_only | Runs a button. A separator or a sub-bar runs nothing |

Placeholders are filled in, and a program never starts through a shell. Creating, changing and deleting happens in the
window.

## Settings and database

| Tool | Class | What it does |
| --- | --- | --- |
| `settings_get` | read | All settings or one, with value, default, type and bounds. Never the access token |
| `settings_set` | write | Changes one setting, such as the theme |
| `app_about` | read | Version, commit, build time, platform, licence, data folder, and whether the copy is portable |
| `db_backup` | write | Backs up the database into the folder `backups` beside it |

`settings_set` refuses these with `setting_protected`:

- every setting marked *Protected* in [Settings](settings), among them `mcp.*`, `vault.*` and `ftp.ask_plaintext`
- `mcp.policy`, which holds the rights
- `terminal.osc52_copy`, `terminal.osc52_remote` and `terminal.paste_image`
- `workspaces.on_start`

A backup gets a name by itself; the tool takes no path. Backups are protected files.

## Diagnostics

| Tool | Class | What it does |
| --- | --- | --- |
| `diagnostics_error_log` | read | Warnings and errors, newest first, masked, by level or text |
| `diagnostics_clear_error_log` | destructive | Empties the error log |
| `diagnostics_get_retention` | read | The row and age limits of each growing table, with defaults and bounds |
| `diagnostics_set_retention` | write, destructive | Changes a limit within its bounds. "Unlimited" does not exist |

## Keys, themes, plugins and updates

| Tool | Class | What it does |
| --- | --- | --- |
| `keymap_list` | read | The keys with action, command, and whether you changed them or the window keeps them |
| `theme_list` | read | The [themes](themes): light or dark, built in or yours, and the ones in use |
| `theme_select` | write | Chooses the theme for light or dark mode, at once |
| `plugins_list` | read | The [plugins](plugins): versions, kind, state, permissions and signing key. For one, also its latest calls, as many as *Latest calls listed per plugin* says |
| `update_status` | read | The version, the channel, the last check and a newer version, if there is one |
| `update_check` | read | Checks for a newer version. Changes no file |

Changing keys, managing plugins and [installing updates](updates) are yours, in the window.

## Code Mode

With Code Mode, an assistant sends one short JavaScript program instead of many calls. The program calls the reading
tools itself, and only its result goes back. Over many files this saves the assistant a lot of reading. For a single
call it saves nothing.

It is **off** until you switch it on: **Settings > MCP server > Server > Allow Code Mode (programs that call reading
tools)** (`mcp.code_mode`). No assistant can change this. While it is off, the two tools are not offered and answer
`code_mode_off`.

| Tool | Class | What it does |
| --- | --- | --- |
| `code_execute` | read | Runs a program. Answers `result`, the number of `calls` and the id of the `run` |
| `code_api` | read | Lists the reading tools a program can call, with their arguments |

A program is the body of an async function. It calls `await rc.call("<tool>", {<arguments>})` and ends with
`return <value>`. An optional `input` is available as `input`. This one counts the entries of both panels:

```js
const [l, r] = await Promise.all([
  rc.call("list_dir", {panel: "left"}),
  rc.call("list_dir", {panel: "right"})
]);
return l.entries.length + r.entries.length;
```

**The protection is the same as for direct calls:** your rights, protected files, network paths, questions, masking and
the call log.

- Only reading tools can be called. Any other ends in `code_mode_read_only`, without a question.
- A program cannot start another one (`code_mode_nested`).
- It reaches nothing else: no files, network, environment, `import`, `require`, `fetch` or timers.

The limits are fixed:

| Limit | Value | Code |
| --- | --- | --- |
| Time | 10 seconds | `code_limit_time` |
| Tool calls | 500 per run, 8 at once | `code_limit_calls` |
| Result | 1 MiB as JSON | `code_limit_result` |
| Memory | 64 MiB | `code_limit_memory` |
| Program | 64 KiB of code | `invalid_params` |

At a limit, the run ends and its partial results are dropped. A mistake in the program ends it with `code_error` and the
line. If the assistant cancels, the run and its calls stop. A queue job that one of them started goes on.

In the [call log](mcp#the-call-log), a run is one row with its number of calls and its program, cut and masked. Each
call has its own row under the session `<session> code:<run>`.

## Error codes

Every error has a fixed code. These can come from any tool. Codes of single tools are in their sections. A question with a
confirmation code is no error: it carries `confirmation_required`.

| Code | Meaning |
| --- | --- |
| `invalid_params` | An argument is wrong, or the question could not show it |
| `not_found`, `entry_not_found` | The path or entry does not exist |
| `policy_denied` | Your rights forbid this class |
| `gui_only` | Only you can do this, in the window |
| `denied_by_user` | You said no |
| `timed_out` | Nobody answered within two minutes |
| `too_many_questions` | Eight calls already wait for your answer |
| `headless_ask_denied` | No window is open to ask in |
| `panel_changed` | The panel shows another folder than the question did, or than when the call was checked |
| `target_changed` | A server, connection or entry the question named was changed meanwhile |
| `sensitive_path` | A [protected file](mcp#protected-files) |
| `protected_target` | A [protected place](mcp#protected-places) |
| `network_path` | A share on another computer |
| `secret_not_accepted` | The call names a password, key or passphrase |
| `setting_protected` | Only you change this setting |
| `vault_locked` | A stored secret is needed. Unlock the vault in the window |
| `policy_unavailable` | Your rights could not be read, so nothing runs |
| `cancelled` | The assistant cancelled the call |
| `answer_unmaskable` | The answer could not be checked for secrets, so it is not sent |
| `unauthorized` | The HTTP request has no valid token |
| `host_rejected`, `origin_rejected` | The HTTP request names a foreign host, or comes from a web page |

## Token and instance file

You need this only if you connect a program of your own.

- **The token** has 64 hex digits. It is stored as `mcp.token` in the [database](database) `rcommander.db`.
- **The instance file** `mcp-instance.json` lies beside the database while the server runs. It holds the port, the
  token and the process id, and only you can read it. It is removed when the server stops. One left by a crash is
  ignored.
- **`rcommander mcp`** reads that file and checks the running program without sending the token. It asks `/health` with a
  random number, the nonce. The program proves with a keyed BLAKE3 hash of port and nonce that it holds the token.
  Without a nonce, the answer is `nonce_required`.

## Which commands have a tool

Every command of rCommander has a tool or a written reason why not. The full list is
[`mcp-coverage.md`](https://github.com/degoya/rCommander/blob/main/crates/rc-mcp/mcp-coverage.md).

Commands without a tool are mostly those that only show something in the window:

- the dialogs for copying, moving, new folders, deleting, searching and connections; the work itself has tools
- the windows of the queue, multi-rename, compare, synchronize and checksums; their work has tools too
- the viewer, the editor and Quick View; `files_read_text` and `files_read_hex` read what they show
- the command line; `terminal_open` and `terminal_send_input` run commands
- the context menu, the clipboard, and drag and drop
