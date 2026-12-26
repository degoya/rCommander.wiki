# Keyboard shortcuts

All standard keys of rCommander. The first table has the ones you need most. Below it, every key is
sorted by task.

**Ctrl+Shift+P opens the command palette.** Type a few letters of what you want to do and press
Enter. It also finds commands that have no key.

To change a key, open **Settings > Keyboard > Shortcuts**. There you can change, add or remove keys.
The menus and the command palette then show your keys.

## The most important keys

| Key | Action |
| --- | --- |
| Ctrl+Shift+P | Command palette |
| Tab | Switch to the other panel |
| Enter | Open: show a folder, start a program, open a file, verify a checksum file |
| Backspace, Ctrl+PgUp | Up one level |
| Insert | Select the entry under the cursor and move down |
| F3 | View the file |
| F4 | Edit the file |
| F5 | Copy to the other panel |
| F6 | Move to the other panel |
| F7 | New folder |
| F8, Del | Delete to the recycle bin |
| Shift+F6 | Rename in place |
| Alt+F7 | Find files |
| Alt+F5 | Pack |
| Alt+F6, Alt+F9 | Unpack |
| Ctrl+T | New tab |
| Alt+F1 | Drive menu of the left panel |
| Alt+F2 | Drive menu of the right panel |
| Ctrl+F | Connection manager |
| Ctrl+Ö / Ctrl+;, Ctrl+^ / Ctrl+\` | Switch between file list and terminal (also in a terminal) |
| F10 | Quit rCommander |

## All keys

**In the panels:** [Moving and opening](#moving-and-opening) ·
[Going to a folder or drive](#going-to-a-folder-or-drive) ·
[Selecting files](#selecting-files) ·
[Viewing, copying and deleting files](#viewing-copying-and-deleting-files) ·
[File details and links](#file-details-and-links) ·
[Finding and comparing](#finding-and-comparing) ·
[Archives, checksums and splitting](#archives-checksums-and-splitting) ·
[Views, sorting and filters](#views-sorting-and-filters) ·
[Tabs and workspaces](#tabs-and-workspaces) ·
[Servers](#servers) ·
[Terminal and command line](#terminal-and-command-line) ·
[The program](#the-program)

**In dialogs and windows:** [Command palette (Ctrl+Shift+P)](#command-palette-ctrlshiftp) ·
[Quick search and command line](#quick-search-and-command-line) ·
[Prompts and popups](#prompts-and-popups) ·
[Menus and lists](#menus-and-lists) ·
[Lister (F3) and Quick View (Ctrl+Q)](#lister-f3-and-quick-view-ctrlq) ·
[Connection manager (Ctrl+F)](#connection-manager-ctrlf) ·
[Queue window (Ctrl+Shift+Q)](#queue-window-ctrlshiftq) ·
[Multi-rename (Ctrl+M)](#multi-rename-ctrlm) ·
[Compare by content (Ctrl+Shift+F3) and synchronize (Alt+Shift+F2)](#compare-by-content-ctrlshiftf3-and-synchronize-altshiftf2) ·
[Terminal (only in rCommander)](#terminal-only-in-rcommander) ·
[Function-key bar and mouse](#function-key-bar-and-mouse)

## Key names, other keyboards and macOS

**Num** means a key of the number pad, **Menu** the context-menu key.

A key written like **Ctrl+Ö / Ctrl+;** is one key with a different print on each keyboard. What
counts is its place, also after you switch the layout. The menus and the palette show what your
layout prints on it.

| Place of the key | German | US | Others |
| --- | --- | --- | --- |
| Right of L | Ctrl+Ö | Ctrl+; | Ctrl+Ñ on a Spanish keyboard |
| Left of 1 | Ctrl+^ | Ctrl+\` | Ctrl+² on a French keyboard |

**On macOS, Cmd does what Ctrl does.** Cmd+R refreshes, for example, and Cmd+Shift+P opens the
palette. Ctrl still works. The menus and the palette write the keys as the Mac does: Ctrl+Shift+F
is ⇧⌘F.

If you want to leave Cmd to the system, turn off **Settings > Keyboard > Keys > Cmd works as Ctrl on
macOS**. Ctrl then shows as ⌃.

## Keys of the panels

These keys work while the active panel shows its files. While it shows a terminal, the keys go to the
shell, except those marked *also in a terminal* or *only in a terminal*.

*Name* is what you enter for a key's action in a [command of your own](commands).

### Moving and opening

| Key | Action | Name |
| --- | --- | --- |
| Up | Cursor up | `cursor_up` |
| Down | Cursor down | `cursor_down` |
| Left | Cursor to the previous column (brief view) | `cursor_left` |
| Right | Cursor to the next column (brief view) | `cursor_right` |
| PgUp | Cursor a page up | `cursor_page_up` |
| PgDn | Cursor a page down | `cursor_page_down` |
| Home | Cursor to the first entry | `cursor_first` |
| End | Cursor to the last entry | `cursor_last` |
| Enter | Open: show a folder, start a program, open a file, verify a checksum file | `file.open` |
| Ctrl+PgDn | Open the entry under the cursor, also an archive | `panel.open_entry` |
| Backspace, Ctrl+PgUp | Up one level | `parent_folder` |
| Ctrl+\\ | Root of the drive | `root_folder` |
| Tab | Switch to the other panel | `panel.switch_active` |
| Shift+Tab | Between the file list, its separate tree and the preview column | `tree_focus` |
| Ctrl+R, F2 | Reread the panel | `panel.refresh` |

### Going to a folder or drive

| Key | Action | Name |
| --- | --- | --- |
| Alt+F1 | Drive menu of the left panel | `drive_menu_left` |
| Alt+F2 | Drive menu of the right panel | `drive_menu_right` |
| Ctrl+D | Directory hotlist | `hotlist.list` |
| Alt+Down | Folder history | `history.list` |
| Alt+Left | Back in the folder history | `history.back` |
| Alt+Right | Forward in the folder history | `history.forward` |
| Alt+F10 | Folder tree dialog | `tree_dialog` |
| Ctrl+Left | Folder under the cursor in the left panel | `transfer_left` |
| Ctrl+Right | Folder under the cursor in the right panel | `transfer_right` |
| Ctrl+U | Swap the panels' folders | `panel.swap` |
| Ctrl+Shift+U | Swap the panels with their tabs | `swap_with_tabs` |

### Selecting files

| Key | Action | Name |
| --- | --- | --- |
| Insert | Select the entry under the cursor and move down | `panel.toggle_cursor_selection` |
| Space | Select the entry under the cursor; count a folder's size | `panel.select_and_size` |
| Shift+Up | Select while moving up | `select_up` |
| Shift+Down | Select while moving down | `select_down` |
| Shift+PgUp | Select a page up | `select_page_up` |
| Shift+PgDn | Select a page down | `select_page_down` |
| Shift+Home | Select to the first entry | `select_first` |
| Shift+End | Select to the last entry | `select_last` |
| Ctrl+A, Ctrl+Num + | Select all | `panel.select_all` |
| Ctrl+Num - | Unselect all | `panel.deselect_all` |
| Num * | Invert the selection | `panel.invert_selection` |
| Num + | Select by mask | `panel.select_by_mask` |
| Num - | Unselect by mask | `panel.deselect_by_mask` |
| Alt+Num + | Select all files with the same extension | `select_extension` |
| Alt+Num - | Unselect all files with the same extension | `deselect_extension` |
| Num / | Restore the selection before the last operation | `panel.restore_selection` |
| Shift+F2 | Select the files that differ from the other panel | `compare.select_differences` |

### Viewing, copying and deleting files

**Files deleted with Shift+F8 or Shift+Del are gone for good.** They do not go to the recycle bin.
Some places have no recycle bin at all: see [File operations](panels#file-operations).

| Key | Action | Name |
| --- | --- | --- |
| F3 | View the file | `view_file` |
| Alt+F3 | View with the alternative viewer | `view_file_alt` |
| Shift+F3 | View only the file under the cursor | `view_file_cursor_only` |
| Ctrl+Q | Quick View | `panel.toggle_quick_view` |
| F4 | Edit the file | `edit_file` |
| Shift+F4 | New text file | `new_text_file` |
| F5 | Copy to the other panel | `copy` |
| Shift+F5 | Copy within the folder | `copy_here` |
| F6 | Move to the other panel | `move` |
| Shift+F6 | Rename in place | `rename` |
| Ctrl+M | Multi-rename tool | `multi_rename.open_dialog` |
| F7 | New folder | `mkdir` |
| F8, Del | Delete to the recycle bin | `delete` |
| Shift+F8, Shift+Del | Delete permanently | `delete_permanent` |
| Ctrl+C | Copy the files to the clipboard | `clipboard_copy_files` |
| Ctrl+X | Cut the files to the clipboard | `clipboard_cut_files` |
| Ctrl+V | Paste the files from the clipboard | `clipboard_paste_files` |
| Ctrl+Shift+C | Copy the full paths to the clipboard | `copy_full_paths` |
| Ctrl+Shift+Q | Queue of the file operations | `queue.window` |

### File details and links

| Key | Action | Name |
| --- | --- | --- |
| Alt+Enter | Properties and attributes | `file.properties` |
| Shift+F10, Menu | Context menu | `panel.context_menu` |
| Ctrl+L | Occupied space of the selection | `file.dir_size` |
| Alt+Shift+Enter | Count the size of every folder | `panel.count_dir_content` |
| Ctrl+Shift+L | Disk usage | `files.disk_usage_dialog` |
| Ctrl+Z | Edit the file comment | `file.set_comment` |
| Ctrl+Shift+F5 | Create a link or shortcut | `file.create_link` |

### Finding and comparing

| Key | Action | Name |
| --- | --- | --- |
| Alt+F7 | Find files | `files.find_dialog` |
| Ctrl+Shift+F3 | Compare two files by content (external compare tool when one is set) | `compare.by_content` |
| Alt+Shift+F2 | Synchronize folders | `sync.open_dialog` |

### Archives, checksums and splitting

**Alt+Shift+F5 deletes the files after packing them.**

| Key | Action | Name |
| --- | --- | --- |
| Alt+F5 | Pack | `archive.pack` |
| Alt+Shift+F5 | Pack and delete the packed files | `pack_and_delete` |
| Alt+F6, Alt+F9 | Unpack | `archive.extract` |
| Alt+Shift+F9 | Test archives | `archive.test` |
| Ctrl+Shift+F9 | Create checksum files | `checksum_create` |
| Ctrl+Shift+F10 | Verify checksums | `checksum_verify` |
| Ctrl+Shift+F11 | Split a file | `split_file` |
| Ctrl+Shift+F12 | Combine split files | `combine_files` |

### Views, sorting and filters

| Key | Action | Name |
| --- | --- | --- |
| Ctrl+F1 | Brief view | `view_brief` |
| Ctrl+F2 | Full view | `view_full` |
| Ctrl+Shift+F1 | Thumbnails view | `view_thumbnails` |
| Ctrl+Shift+F2 | Comments view | `panel.toggle_comments` |
| Ctrl+F8 | Folder tree in the panel | `panel.show_tree` |
| Ctrl+Shift+F8 | Separate tree: off, one, two | `panel.cycle_separate_tree` |
| Ctrl+B | Branch view | `panel.branch_view` |
| Ctrl+Shift+B | Branch view of the selection | `branch_view_selection` |
| Ctrl+F3 | Sort by name (again: reverse) | `sort_name` |
| Ctrl+F4 | Sort by extension (again: reverse) | `sort_ext` |
| Ctrl+F5 | Sort by date (again: reverse) | `sort_date` |
| Ctrl+F6 | Sort by size (again: reverse) | `sort_size` |
| Ctrl+S | Quick filter | `panel.filter` |
| Ctrl+Shift+S | Quick filter: the last filter again | `filter_last` |
| Ctrl+F10 | Show all files | `file_filter_all` |
| Ctrl+F11 | Show programs only | `file_filter_programs` |
| Ctrl+F12 | User-defined file filter | `panel.file_filter` |

### Tabs and workspaces

| Key | Action | Name |
| --- | --- | --- |
| Ctrl+T | New tab | `tabs.open` |
| Ctrl+Up | Folder under the cursor in a new tab | `tab_open_cursor` |
| Ctrl+Shift+Up | Folder under the cursor in a new tab of the other panel | `tab_open_cursor_other` |
| Ctrl+W | Close the tab | `tabs.close` |
| Ctrl+Shift+T | Reopen closed tab | `tabs.reopen` |
| Ctrl+Tab | Next tab | `tabs.next` |
| Ctrl+Shift+Tab | Previous tab | `tab_previous` |
| Ctrl+Shift+A | List of the tabs, or of the terminal's sessions (also in a terminal) | `tab_list` |
| Ctrl+Shift+W | Workspaces | `workspaces.manager` |

### Servers

| Key | Action | Name |
| --- | --- | --- |
| Ctrl+F | Connection manager | `connections.manager` |
| Ctrl+N | Quick connection to an SSH server | `connections.quick_connect` |
| Ctrl+Shift+F | Disconnect the active panel's connection | `disconnect` |

### Terminal and command line

| Key | Action | Name |
| --- | --- | --- |
| Ctrl+Ö / Ctrl+;, Ctrl+^ / Ctrl+\` | Switch between file list and terminal (also in a terminal) | `panel.toggle_terminal` |
| Ctrl+Shift+Ö / Ctrl+Shift+;, Ctrl+Shift+^ / Ctrl+Shift+\` | New terminal, with a shell choice | `terminal.open` |
| Ctrl+Ä / Ctrl+' | Terminal over the whole window width, and back (also in a terminal) | `terminal.maximize` |
| Ctrl+Alt+V | Paste the clipboard's image into the terminal as a file path (also in a terminal) | `terminal.paste_image` |
| Ctrl+Shift+G | Search in the terminal's output (only in a terminal) | `terminal.find` |
| Ctrl+Enter | Name under the cursor into the command line | `cmdline_insert_name` |
| Ctrl+Shift+Enter | Full path under the cursor into the command line | `cmdline_insert_path` |
| Ctrl+P | The panel's folder into the command line | `cmdline_insert_folder` |
| Alt+F8 | Command line history | `cmdline_history` |

### The program

| Key | Action | Name |
| --- | --- | --- |
| Ctrl+Shift+P | Command palette | `palette` |
| Alt+Shift+F11 | Keyboard into the button bar | `button_bar_focus` |
| Alt+Shift+F12 | Keyboard into the vertical button bar | `vertical_button_bar_focus` |
| F10 | Quit rCommander | `app.quit` |

## Commands without a key

[Commands without a key](commands-without-a-key) says how you reach every other command.

## Keys inside the window's parts

These keys work in one part of the window or in one dialog, while it has the keyboard. They are not in
**Settings > Keyboard > Shortcuts**.

### Command palette (Ctrl+Shift+P)

| Key | Action |
| --- | --- |
| Letters | Find an action by its name or its key, such as `ctrl+f3`; every word must match |
| Up, Down, PgUp, PgDn | Choose a row |
| Enter, click | Run it, as its key would |
| Esc | Close the palette |

### Quick search and command line

**Quick search** jumps to the first name that starts with the letters you type. `*` and `?` work too.

| Key | Action |
| --- | --- |
| Ctrl+Alt+letters | Start a quick search |
| Down | Next match |
| Up | Previous match |

Other keys to start it, and matching anywhere in a name: **Settings > Folders > Search and filters**.

**The command line** is under the panels.

| Key | Action |
| --- | --- |
| Letters | Type into the command line |
| Enter | Run the line in the active panel's folder |
| Shift+Enter | Run it and keep the console open |
| Up, Down | The previous command lines |
| Esc | Empty the command line, or lift the panel's filter |

### Prompts and popups

These keys work in every dialog:

| Key | Action |
| --- | --- |
| Tab | Next field, button, checkbox or list |
| Shift+Tab | The one before |
| Alt+underlined letter | Press the button or checkbox with that letter, or go to the field or list it belongs to |
| The underlined letter alone | The same, while a button or checkbox has the keyboard |
| F10 | The same as Esc; without a dialog F10 quits |

The letters are underlined while you hold Alt. To see them always, turn on **Settings > Keyboard > Keys >
Always underline access keys**. What F10 does is set beside it, under **F10**.

These keys work in some places only:

| Key | Where | Action |
| --- | --- | --- |
| Up, Down | Selecting by mask (Num +, Num -) | The last 20 masks |
| Enter | Selecting by mask | Select |
| Esc | Selecting by mask | Close without selecting |
| Arrows, Home, End, Enter, Space, Esc | Folder history (Alt+Down), hotlist (Ctrl+D), drive menu (Alt+F1, Alt+F2) | Choose an entry, take it or close |
| A drive letter | Drive menu | Go to that drive |
| Esc | While folder sizes are counted | Stop counting |
| Enter | Settings | OK |

### Menus and lists

These keys work in the context menus, in the drive menu and in the lists of tabs and sessions.

| Key | Action |
| --- | --- |
| Shift+F10, Menu | Open the context menu of what is under the cursor |
| Up, Down, Home, End | Choose an entry |
| Enter, Space | Take it |
| Esc | Close the menu |
| A letter | Take the entry that starts with it; if there are several, go to the next one |

In the file list, the context menu is for the selection or the file under the cursor. In the drive menu
it is for the drive, in the list of tabs for the tab.

**Ctrl+Shift+A** lists all tabs of the panel, also those behind `»`. While the panel shows its terminal,
it lists the terminal's sessions, also from inside the terminal.

| Key in this list | Action |
| --- | --- |
| Del | Close the tab or session under the cursor |
| Ctrl+Up, Ctrl+Down | Move the tab one place to the left or right |

The drive menu lists every drive, also those behind the drive bar's `»`.

### Lister (F3) and Quick View (Ctrl+Q)

**Choose the view:**

| Key | Action |
| --- | --- |
| 1 | Text |
| 2 | Binary |
| 3 | Hex |
| 4 | Image |
| 5 | A Markdown file: preview or text |
| 7 | A document shown by a viewer plugin: its next view, such as coloured text or tree |
| W | Wrap lines, or not |
| T | Tab width 8, 4 or 2 |

**Choose the encoding of a text:**

| Key | Action |
| --- | --- |
| A | Windows-1252 |
| S | Code page 437 (DOS) |
| 6 | UTF-16 LE |
| 8 | UTF-8 |
| E | Next encoding |

**Move, search and copy:**

| Key | Action |
| --- | --- |
| Up, Down | Scroll by a line |
| PgUp, PgDn, Space | Scroll by a page; Space goes down |
| Home, End | Go to the start or the end |
| Left, Right | Scroll a text sideways when its lines are not wrapped |
| N | Next file: of the panel, or of the marked files you opened the viewer with |
| P | Previous file of the same |
| F2 | Read the file again |
| Shift+F | Follow the file: show new lines as it grows, or stop |
| F7, Ctrl+F | Search for text, with or without case, or for hex bytes |
| F3 | Find next |
| Shift+F3 | Find previous |
| Ctrl+G | Go to an offset |
| Ctrl+A | Select all, also in the Markdown preview |
| Ctrl+C | Copy the selected text, also in the Markdown preview |
| Esc | Stop a search, close a bar, close the viewer |

**Change the size:**

| Key | Action |
| --- | --- |
| Ctrl+`+`, Ctrl+Num +, Ctrl+`=` | Larger text, up to 72 pt; an image zooms in |
| Ctrl+`-`, Ctrl+Num - | Smaller text, down to 6 pt; an image zooms out |
| Ctrl+wheel | Larger or smaller |
| Ctrl+0 | Text back to the viewer font size; an image fits the window |
| Num +, `+`, `=` | Zoom an image in |
| Num -, `-` | Zoom an image out |
| F | Image fit to the window, or at 100 % |
| R | Turn the image right |
| Shift+R | Turn the image left |

**Move in a tree**, for example of a JSON file:

| Key | Action |
| --- | --- |
| Right | Unfold a node, or go to its first child |
| Left | Fold a node, or go to its parent |
| Up, Down, PgUp, PgDn, Home, End | Move through the rows |

### Connection manager (Ctrl+F)

In the tree:

| Key | Action |
| --- | --- |
| Up, Down, Home, End, PgUp, PgDn | Move |
| Right | Open a folder |
| Left | Close a folder, or go to the folder above |
| Letters | Type into the filter, which then has the keyboard |
| Enter | Open the server in the active panel, as files or a terminal (*Opens as*); open or close a folder |
| Shift+Enter | Open a terminal on the SSH server |
| Ctrl+Enter | Connect to the SSH server; the manager stays open |
| Insert | New connection |
| F7 | New folder |
| Shift+F5 | Duplicate the connection |
| F2 | Rename |
| F8, Del | Delete, after a question |
| Space | Show the connection or folder in the drive bar, or no longer |
| Ctrl+Up, Ctrl+Down | Move the entry up or down among its kind |
| Ctrl+Left | Move the entry out of its folder |
| Ctrl+Right | Move the entry into the folder above it |
| Ctrl+X, Ctrl+V | Cut and paste a connection or folder |
| Shift+F10, Menu | The menu of the tree: the toolbar's actions, new connection, new folder, duplicate |
| Tab | To the buttons under the tree, into the form and through its fields |
| Shift+Tab | To the filter |
| Esc | Close a question or the menu, otherwise the manager |

Keys that type nothing in the filter, such as Up and Down, still work the tree.

In the form:

| Key | Action |
| --- | --- |
| Tab, Shift+Tab | Next or previous field |
| Left | Previous value of a choice |
| Right, Space | Next value of a choice |
| Enter | Save |
| Esc | Close a question, otherwise the manager |

### Queue window (Ctrl+Shift+Q)

The keys act on the selected jobs. Without a selection they act on the job under the cursor.

| Key | Action |
| --- | --- |
| Up, Down | Move the cursor; the selection stays |
| Shift+Up, Shift+Down | Extend the selection |
| Space, Insert | Select or unselect the job and go to the next |
| Ctrl+A | Select all jobs of the list |
| Ctrl+Up, Ctrl+Down | Move waiting jobs up or down |
| Ctrl+Home, Ctrl+End | Move waiting jobs to the front or the end |
| P | Resume the paused jobs among them; if none is paused, pause them |
| Del | Take the jobs off the queue; asks first when one of them has started, and cancels it |
| Enter | Answer the question of the job under the cursor |
| Shift+F10, Menu | The queue's menu |
| Esc | Close the menu, otherwise the window; the jobs go on |

Two keys send a job there:

- **F2** in the copy or move dialog (F5, F6) puts the job into the queue.
- **F2** or **Esc** in a job's progress window sends the running job to the background.

### Multi-rename (Ctrl+M)

| Key | Action |
| --- | --- |
| Alt+N | Rename mask |
| Alt+X | Extension mask |
| Alt+S | Search for |
| Alt+R | Replace with |
| Alt+A | *^ Case* |
| Alt+1 | *1x* |
| Alt+E | *[E]* |
| Alt+G | *RegEx* |
| Alt+B | *Subst.* |
| Alt+C | Upper and lower case |
| Alt+T | Counter |
| Alt+D | *&lt;Default&gt;* |
| Alt+P | Preset name |
| F2 | Save the preset |
| Alt+L | Write a log |
| Ctrl+Up, Ctrl+Down | Move a file in the list |
| Alt+O | Sort by the old name |
| Tab, Shift+Tab | Through the fields |
| Enter | Start |
| Alt+U | Undo the last multi-rename |
| F5 | Next step: the new names become the old ones, the rule goes back to *&lt;Default&gt;* |
| Alt+M, Shift+F10 | *More...*: names from a file or the clipboard, edit names, next step |
| Esc, F10 | Close |

### Compare by content (Ctrl+Shift+F3) and synchronize (Alt+Shift+F2)

When you compare two files:

| Key | Action |
| --- | --- |
| Alt+Down | Next difference |
| Alt+Up | Previous difference |
| Up, Down, PgUp, PgDn, Home, End | Scroll; in the structure view, move in the list |
| Enter | In the structure view: show the change in the text |
| F6, Alt+M | Edit mode on or off |
| Ctrl+S | Save the changed files |
| Esc | Close; asks first when changes are not saved |

In the edit mode:

| Key | Action |
| --- | --- |
| Up, Down, PgUp, PgDn, Home, End | Move the cursor |
| Ctrl+Left | Work on the left file |
| Ctrl+Right | Work on the right file |
| Alt+Right | Copy the block of differences under the cursor to the right |
| Alt+Left | Copy it to the left |
| Enter | Change the line under the cursor; Enter again takes what you typed, Esc drops it |
| Insert | Add a new line |
| Del | Delete the line under the cursor |
| Ctrl+Z, Alt+Backspace | Undo |
| Ctrl+Y | Redo |

When you synchronize folders:

| Key | Action |
| --- | --- |
| Enter | Compare the folders |
| Up, Down, PgUp, PgDn, Home, End | Move in the list |
| Space, click | Change the action of a row |
| F3, double click | Compare a pair of files by content |
| Esc | Stop a running comparison, then close |

### Terminal (only in rCommander)

Every key goes to the shell, except the keys in this table and these four:

- the key that switches between file list and terminal: Ctrl+Ö or Ctrl+^, on a US keyboard Ctrl+; or
  Ctrl+`, on a French one Ctrl+²
- the terminal over the whole window: Ctrl+Ä, on a US keyboard Ctrl+'
- the list of the terminal's sessions: Ctrl+Shift+A
- the search in the terminal's output: Ctrl+Shift+G, on a Mac also Cmd+F

| Key | Action |
| --- | --- |
| Ctrl+Shift+C | Copy |
| Ctrl+Shift+V | Paste |
| Ctrl+C with selected text | Copy the selection and clear it |
| Ctrl+C without a selection | Interrupt the program |
| Ctrl+V with text on the clipboard | Paste it; without text the program gets Ctrl+V |
| Ctrl+Alt+V | Save the clipboard's image as a PNG file and paste its path (Windows) |
| Right click with selected text | Copy the selection and clear it |
| Right click without a selection | Paste (Windows) |
| Shift+mouse | Select text even while a program such as Claude Code or vim takes the mouse |
| Shift+PgUp, Shift+PgDn, mouse wheel | Scroll back through the history |
| Enter, Shift+Enter | In the search bar: the next match, the one before |
| Esc | In the search bar: close it, the terminal has the keyboard again |
| 1-9 | In the shell choice: start that shell |
| Enter | In the shell choice: start the shell under the cursor |
| Esc | In the shell choice: cancel |

A program that takes the mouse gets the wheel, the middle and the right button itself. Examples are tmux
with `mouse on`, htop and Midnight Commander. Hold Shift to keep them for the terminal.

You can turn off most of these keys under **Settings > Terminal > Copy and paste**, and the search
under **Settings > Terminal > Shell**.

### Function-key bar and mouse

**The function-key bar** under the panels shows the keys. It changes while you hold Shift, Ctrl or Alt.
A click runs the key.

**On a tab:**

| Mouse | Action |
| --- | --- |
| Click | Show the tab |
| Middle click | Close it |
| Right click | Lock, copy or close it |
| Drag | Move it to where the accent bar shows, a locked tab too |

Esc cancels the drag, and so does leaving the bar. To switch dragging off, use **Settings > Folders >
Start and tabs > Drag tabs to reorder them**. A locked tab has a `*` before its title and opens every new
folder in a new tab.

**In a file list:**

| Mouse | Action |
| --- | --- |
| Click | Put the cursor on the row |
| Ctrl+click | Select the row, or unselect it |
| Shift+click | Select the rows from the last clicked one to this one, instead of the selection |
| Ctrl+Shift+click | Add these rows to the selection |
| Right click on a file | The file's context menu |
| Right click beside the rows or on `..` | The folder's context menu |

`..` is never selected. A click keeps the selection. To change that, turn on **Settings > Folders >
Selection and mouse > A click clears the selection (as in Explorer)**.

### Planned keys

No key is waiting for a later version. The letters of the buttons in a dialog are under
[Prompts and popups](#prompts-and-popups).

> Generated by `scripts/keyboard-reference.sh` from the program's own list of keys and commands. Do not
> edit this page by hand.
