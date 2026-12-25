# Panels

rCommander shows two folders side by side. Each half of the window is a **panel**. You usually open the folder
you take files from in one panel and the folder they should go to in the other. Then one key copies or moves
them across.

Limits and rare cases are in [Panels in detail](panels-details), all keys in
[Keyboard shortcuts](keyboard-shortcuts). On a Mac, Cmd does what Ctrl does here.

## The two panels

![Two panels: on the left the active one with a blue frame and the cursor on the folder Documents, on the right a folder with two selected files, and below them the command line and the buttons F3 to F8](images/screenshots/panels-dark.png)

- **One panel is active.** It has the coloured frame, and what you do happens there. **Tab** switches to the
  other panel, and so does a click into it.
- **The other panel is the target.** Copying and moving go from the active panel to the other one.
- **The cursor** is the highlighted row. **Selected** files have a different text colour, like the two on the
  right in the picture.
- **The drive bar** at the top lists your drives and servers. The **path bar** below it shows which folder you
  are in.

### Go to a folder

1. Click a drive in the drive bar, or press **Alt+F1** for the left panel or **Alt+F2** for the right one and
   choose there.
2. Press **Enter** on a folder to open it, or double-click it. The arrow keys move the cursor.
3. Go back up with **Backspace**, or with Enter on the `..` row at the top. The cursor is then on the folder you
   came from.

To jump up several levels, click a part of the path in the path bar. To type a path, click the free space behind
it. [More about the path bar](panels-details#path-bar)

### Select files

Without a selection, a command takes the file or folder under the cursor. To take several at once, select them
first:

- **Ins** or **Space** selects the entry under the cursor and moves down. Press it on a selected entry to
  unselect it.
- With the mouse, **Ctrl+click** selects or unselects one entry, **Shift+click** selects a range.
- **Ctrl+A** selects everything, **Ctrl+Num `-`** nothing. *Num* is the number pad.

### Copy or move files

1. Open the source folder in one panel and the target folder in the other.
2. In the source panel, select the files.
3. Press **F5** to copy or **F6** to move. A dialog shows the target, and you can change it.
4. Press **Enter**. If a file of that name is already there, rCommander asks what to do.

### Delete files

> **Shift+F8** and **Shift+Del** delete permanently. This cannot be undone. In some places there is
> [no recycle bin](#deleting).

1. Select the files and press **F8** or **Del**.
2. Confirm the question. The files go to the recycle bin.

## File operations

The buttons at the bottom of the window show what **F3** to **F8** do. Hold Shift, Ctrl or Alt and they show
what the keys do then. A click on a button works like the key.

| Key | Action |
| --- | --- |
| F3 | View the file ([Lister](tools#lister-f3), or your own viewer) |
| F4 | Edit the file |
| Shift+F4 | Make a new text file and edit it |
| F5 | Copy to the other panel |
| Shift+F5 | Copy into the same folder, under a new name |
| F6 | Move to the other panel |
| Shift+F6 | Rename |
| F7 | New folder; `a\b\c` makes several levels at once |
| F8, Del | Delete to the recycle bin |
| Shift+F8, Shift+Del | Delete permanently |

### Copying and moving

In the dialog of F5 and F6:

- **The target** can be changed. A folder means *into this folder*. For a single file you can type a new name,
  and it is copied or moved under that name.
- **OK** starts at once. A small window shows the progress; *Background* there lets you go on working.
- **F2** puts the job into the [queue](#queue-window) instead, behind the others going to the same place.
- *Verify each file after copying* reads each copy back to check it.

You can copy between this computer and servers, and between two servers.

**If the target already exists**, a dialog shows both files. You can overwrite, skip or rename, for this file or
for all. **If a file fails**, you choose *Retry*, *Skip*, *Skip all* or *Cancel*.

To rename while copying, end the target with a mask, a pattern for names: `*.bak` turns `test.txt` into
`test.bak`. See [Copying under new names](panels-details#copying-under-new-names). For larger
renames there is [Multi-rename](tools#multi-rename).

More: [Copying and moving](panels-details#copying-and-moving).

### Deleting

Servers, network drives, WSL folders, phones and cameras have no recycle bin, and on Linux rCommander uses none.
F8 and Del delete nothing there, and the question says so. **Shift+Del** or **Shift+F8** deletes there,
permanently.

If you want F8 to work there too, turn on *Delete permanently where there is no recycle bin* under
**Settings > Transfers > Copying**. F8 then asks whether to delete permanently.

## Opening files

- **Enter** or a **double-click** opens a folder, starts a program, or opens a file in the program your system
  uses for it. You can [choose other programs](#internal-associations) for rCommander.
- **Zip, 7z and tar archives** open like folders; see [Archives](archives).
- **Ctrl+PgDn** opens only folders and archives. It never starts a program.
- **F2** or **Ctrl+R** reads the folder again. The cursor and the selection stay where they can.
- A **right click** or **Shift+F10** opens the [context menu](#context-menu).

## Selecting

Besides Ins, Space and the mouse:

- **Shift** with the arrow keys, PgUp, PgDn, Home or End selects while you move. Going over a selected range
  again unselects it.
- **Num `+`** selects by a **mask**, a pattern for names: `*.txt` means all text files. **Num `-`** unselects by
  a mask, **Num `*`** swaps selected and unselected.
- **Alt+Num `+`** selects all files with the same extension as the one under the cursor.
- **Num `/`** brings back the selection of the last file operation.

`*` in a mask stands for any characters and `?` for one. Separate several masks with a space or `;`, and put
exceptions after `|`: `*.txt *.md|draft*` takes all text and Markdown files except those starting with "draft".

The line under each panel adds up the selection, such as *1.2 MiB of 40 MiB in 3 of 120 files, 0 of 8 folders*.

More: [masks](panels-details#masks),
[the mouse](panels-details#selecting-with-the-mouse),
[saving and loading a selection](panels-details#saving-and-loading-a-selection).

## Quick search and filter

- **To jump to a file**, hold **Ctrl+Alt** and type the start of its name. Down and Up go to the next and
  previous match, Esc ends the search.
- **To see only some files**, press **Ctrl+S** and type. The filter stays after Enter and shows in the path bar.
  Esc lifts it, and so does leaving the folder.

To search in subfolders, use [Find files](tools#find-files). More:
[Quick search and filters](panels-details#quick-search-and-filters).

### File filters

A file filter stays when you change folders. **Ctrl+F11** shows only programs, **Ctrl+F12** files of your
choice, **Ctrl+F10** all files again. [Details](panels-details#file-filters)

### Ignore list

To hide files for good, such as `Thumbs.db`, put them on the ignore list.
**Deleting a folder still deletes the ignored files in it.**
[How to set it up](panels-details#ignore-list)

## Views

Each panel has its own view:

- **Ctrl+F2, full view:** name, extension, size and date.
- **Ctrl+F1, brief view:** names only, in several columns.
- **Ctrl+Shift+F1, thumbnails:** small pictures of your images.
- **Ctrl+Shift+F2, comments:** your own notes beside the names.

To change widths, drag the gap to the left of a column's title, or the gap between the two panels. A
double-click puts it back. If a name is cut, rest the pointer on it to read it whole.

More: [How the lists look](panels-details#how-the-lists-look). For light, dark and your own colours
see [Themes](themes).

### Column sets and the comments view

You can make views with columns of your choice, also ones that show by themselves in certain folders. See
[Column sets](panels-details#column-sets).

### Thumbnails

**Ctrl+Shift+F1** shows PNG, JPEG, GIF, WebP, BMP and ICO files as small pictures and everything else as an
icon. **Ctrl and the mouse wheel** change the size. Ctrl+F1 or Ctrl+F2 go back to a list.

On servers, on phones and in archives you see icons only, unless you
[allow more](panels-details#thumbnails-in-detail).

## Sorting

Click a column title to sort by it, and click again to turn the order around. The keys are **Ctrl+F3** for the
name, **Ctrl+F4** for the extension, **Ctrl+F5** for the date and **Ctrl+F6** for the size. Date starts with the
newest, size with the largest.

Folders always stay on top. Numbers sort by their value: `file2` comes before `file10`.

Do you want folders from A to Z while files are sorted by date? Switch on *Always sort folders by name* under
**Settings > File lists > Rows**.
[Exact order, and how to change it](panels-details#sort-order)

## Drive bar

The bar above each panel shows everything you can open there. A click shows it in the panel below.

- **Drives** - fixed, removable, network, CD/DVD.
- **WSL** distributions, the Linux systems inside Windows.
- **Servers** (SSH, FTP) you marked for the bar in the [connection manager](connections), and quick connections
  that are open.
- **Phones, tablets and cameras** on USB. On an Android phone, first choose *File transfer* in its USB
  notification. Not on macOS.

If there is not enough room, **»** at the end lists the rest. **Alt+F1** and **Alt+F2** open the same list for
the left and right panel. The button at the far end switches to one bar for both panels.

The line below the bar shows the drive, its name and the free space. **\\** there goes to the root of the drive,
**..** one folder up.

**When you change the drive**, the panel opens the folder the other panel shows on that drive. Otherwise it goes
to the folder it last showed there.

**To connect a network drive**, right-click a drive and choose *Map network drive...* (Windows and macOS).
*Disconnect network drive...* is in the same menu.

**If a drive or a server does not answer**, press **Esc** to stop waiting. The panel stays where it was.

More: [Drives in detail](panels-details#drives-in-detail).

## Tabs

A panel can hold several folders, each in a tab. The tab row appears with the second tab.

> Closing a tab also ends the [terminals](terminal#terminals-in-folder-tabs) in it.

- **Ctrl+T** opens the folder in a new tab, **Ctrl+Up** the folder under the cursor.
- **Ctrl+Tab** goes to the next tab, **Ctrl+W** closes the tab.
- **Ctrl+Shift+T** opens the last closed tab again. Press it again for the one before.
- **Ctrl+Shift+A** lists all tabs of the panel.
- Drag a tab to move it. A middle click closes it.
- A right click locks, renames or copies a tab. A **locked tab** shows `*` and keeps its folder: opening another
  folder makes a new tab.

[Tabs in detail](panels-details#tabs-in-detail)

### Tabs after a restart

Your tabs come back at the next start. If a folder is gone, its tab opens the nearest folder above it.

A tab on a server says *Not connected yet*. Select it and press Enter, or click in the panel, to connect. Until
then rCommander contacts no server and asks for no password.

## Folder history

**Alt+Left** and **Alt+Right** go back and forward through the folders of the tab. **Alt+Down** lists them, with
your most visited folders below. Type part of a path to filter the list.
[Details](panels-details#folder-history-in-detail)

## Directory hotlist

The hotlist is your list of favourite folders. **Ctrl+D** opens it: choose a folder to go there, or *Add current
folder* to add this one. *Configure...* lets you rename, sort and group the entries.
[Details](panels-details#hotlist-in-detail)

## Swapping and sending folders

- **Ctrl+U** swaps the folders of the two panels. **Ctrl+Shift+U** swaps all their tabs.
- **Ctrl+Left** and **Ctrl+Right** show the folder under the cursor in the left or right panel. If the cursor is
  not on a folder, they show the active panel's folder.

## Queue window

Copies started with OK run at once. With **F2** in the copy dialog you line jobs up instead: jobs to the same
drive run one after the other, to the same server two at a time, to different places side by side.

**Ctrl+Shift+Q** opens the queue window. It shows every job with its progress and the time left. The jobs go on
when you close it.

- **P** pauses or resumes the job under the cursor.
- **Ctrl+Up** and **Ctrl+Down** change the order of waiting jobs.
- **Del** removes a job. If it is running, you are asked first, and the file being written is removed.
- **Speed limit (KiB/s)** limits [all transfers with servers](connections#limit-the-speed).

A transfer that could not be finished waits as *Interrupted - resume or cancel*, also after a restart.

You can also save lists of jobs and load them again. More:
[The queue in detail](panels-details#the-queue-in-detail).

## Drag and drop and the clipboard

- **Between the panels:** drag files to the other panel, and the copy dialog opens. Hold **Shift** as you let go
  to move them. If you drag a selected file, the whole selection goes along.
- **From the Explorer:** files dropped on a panel are copied into its folder, or moved with Shift.
- **To other programs** (Windows): drag files to the Explorer, the desktop, a mail or a browser.
- **Clipboard:** **Ctrl+C**, **Ctrl+X** and **Ctrl+V** exchange files with the Explorer.

Files on servers and in archives have
[a few special rules](panels-details#dragging-and-the-clipboard).

## Command line

Letters you type go into the line below the panels. **Enter** runs the line in the active panel's folder, in a
console window of its own. **Shift+Enter** keeps that window open so you can read the output. **Esc** clears the
line.

- `cd <folder>`, `cd ..` and a drive such as `d:` move the panel.
- **Ctrl+Enter** puts the name under the cursor into the line.
- **Alt+F8** lists the last lines.
- On Windows, `*` in front of the line [starts it as administrator](commands#starting-as-administrator).

The command line works in local folders. On an SSH server it offers to run the line there.
[Details](panels-details#command-line-in-detail)

For a shell inside the panel press **Ctrl+Ö** (**Ctrl+;** on a US keyboard). The same key brings the files back;
see [Terminal](terminal).

## Context menu

**Right-click** a file, or press **Shift+F10**, to open its menu. It holds for the selection, or for the clicked
entry when that is not selected. On Windows it is the Explorer's menu with rCommander's entries on top. A right
click beside the files opens the folder's menu, for example to paste.

*Copy name* and *Copy full path* put text on the clipboard.
[Details](panels-details#context-menu-in-detail)

## Properties, attributes and links

- **Alt+Enter** shows the *Properties*: size, dates, attributes, for photos also the camera data. You can change
  attributes and dates here.
- **Space** on a folder counts its size. **Alt+Shift+Enter** counts all folders in the panel, **Ctrl+L** the
  space of the selection.
- **Ctrl+Z** writes a comment for the file.
- **Ctrl+Shift+F5** makes a shortcut or a link.
- **Ctrl+Shift+C** copies the full paths as text.

[Details](panels-details#properties-and-attributes)

## Branch view

**Ctrl+B** shows all files below the folder in one list, including those in subfolders, each with its path from
here (`sub\file.txt`). **Ctrl+Shift+B** does so for the selected folders and files only. You can copy, move,
delete and open the files as usual: this acts on the real files.

**Ctrl+B again** goes to the folder of the file under the cursor. **Ctrl+R** or F2 returns to the folder you
started from. The list stops at 100,000 files. [Details](panels-details#branch-view-in-detail)

*Feed to listbox* in [Find files](tools#find-files) shows the files found in the same kind of list.

## Folder tree

- **Ctrl+F8** shows the folder tree in place of the files. The other panel shows the folder you stand on.
  Ctrl+F8 again brings the files back.
- **Ctrl+Shift+F8** puts a tree beside the panels: first one for both, then one for each, then none.
  **Shift+Tab** moves the keyboard between the files and the tree.
- **Alt+F10** opens the tree in a dialog, to go to a folder quickly.

The **Right** and **Left** arrows unfold and fold a folder.
[Details and all keys](panels-details#folder-tree-in-detail)

## Favorites and preview columns

Two more columns can stand beside the panels. Both are off at first; the **View** menu shows them.

- **Show favorites column:** your drives, devices, WSL distributions and servers as a list on the left.
- **Quick View column:** a preview of the file under the cursor on the right.

To have them at every start, turn them on under **Settings > File lists > Layout**. More:
[Favorites column](panels-details#favorites-column) and
[Preview column](panels-details#preview-column).

## Hidden and system files

Hidden files are not shown at first. Click *Hidden files: hidden* at the bottom of a panel to show them, and
again to hide them. This holds for both panels.

## File icons

The lists show an icon for each file, on Windows the same as the Explorer. You can change that under
**Settings > File lists > Rows**.

## Server panels

A server opens in a panel like a drive: from the drive bar, from the
[connection manager](connections#opening-a-server), or with **Ctrl+N** for an SSH server you have not saved.
Opening, sorting, searching, copying, renaming and deleting work as on your own drives.

- **Deleting is permanent**, because servers have no [recycle bin](#deleting).
- **A lost connection leaves no half files** under the real name. The transfer goes on later where it stopped.
- **Ctrl+Ö** (**Ctrl+;**) opens a [terminal on an SSH server](terminal#ssh-terminals) in the panel's folder.
- **Ctrl+Shift+F** closes the connection.

[Server panels in detail](panels-details#server-panels-in-detail)

## Coming back from another program

When you come back from another program, both panels read their folders again.

## File watcher

To see changes while you stay in rCommander, turn on *Read the panels again when their folder changes* under
**Settings > Folders > Refresh**. New, deleted and renamed files then appear within about a second.

Servers and archives are never watched. There **F2** reads the folder again.
[Details](panels-details#reading-folders-again)

## Internal associations

You can choose which program opens which kind of file inside rCommander, without changing your system:

1. Choose **File > Internal associations by file kind...** and press **Insert** for a new rule.
2. Enter a mask such as `*.log *.txt`.
3. Enter the program with `"%1"` behind it. `%1` stands for the file.
4. Press **Enter** to save. With unsaved changes, *Close* [asks first](commands#unsaved-changes).

Enter and a double-click then use this program. F3 and F4 do not: they keep your viewer and editor.
[Rules, further commands and settings](panels-details#internal-associations-in-detail)

## Git status

In a folder managed with git, the list can mark what has changed: **M** changed, **A** added, **U** new and not
tracked, **R** renamed, **C** conflict. A dot marks folders with changes below them, and the line under the
panel shows the branch.

This is off at first. Turn it on with *Git status in the file lists* under **Settings > File lists > Rows**. You
need git 2.36 or newer. [Details](panels-details#git-status-in-detail)

## Planned

FTP transfers copy every file byte for byte. An ASCII mode is planned.

## Related pages

- [Panels in detail](panels-details)
- [Tools](tools) and [Archives](archives)
- [Connections](connections) and [Terminal](terminal)
- [MCP server](mcp): lets an AI assistant use the panels
