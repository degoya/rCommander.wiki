# Panels in detail

This page is for looking things up: options, limits and rare cases. How to use the panels is in
[Panels](panels). Every setting with its default is in [Settings](settings), every key in
[Keyboard shortcuts](keyboard-shortcuts).

## Window and start folders

- Each panel starts in your home folder, unless you set another [start folder](settings#folders). If one on a
  share does not answer within 2 seconds, the panel opens at your home folder and the status bar says so.
- The window remembers its size, its position and whether it was maximized. Its title names the version and the
  maker.
- **The divider between the panels** keeps its place across restarts. Each panel keeps a usable width. A
  double-click puts it back in the middle. While a terminal fills both panels (Ctrl+Ä / Ctrl+') there is none.
- **The buttons F3 to F8** can be hidden with *Show the function-key bar* (**Settings > Appearance > Bars**).
  The keys still work.
- **A message too long for its line** ends with *…*. Rest the pointer on it to read it whole.

## Path bar

At *Go to:* you can type:

- **A folder** on this computer.
- **A server's folder:** `sftp://<connection name>/<path>` or `ftp://<connection name>/<path>`.
- **A Windows folder variable:** `%LOCALAPPDATA%\Temp` or `%USERPROFILE%\Documents`. `APPDATA`, `ProgramFiles`,
  `ProgramData`, `TEMP` and the like work too. Any other `%NAME%` stays as typed.
- **A `file://` address:** `file:///<path>`, `file://localhost/<path>`, on Windows `file:///C:/Data`. It always
  means this computer. That helps inside an archive or on a server, where a plain `/home/you` would stay inside.
  Codes such as `%20` are read once. Another host, a relative path or a bare `?` or `#` is refused.

Variables and `file://` addresses also work with `cd` in the command line, `file://` as the target of a copy or
move too.

**Breadcrumb path bar** (**Settings > File lists > Layout**) shows the folders as buttons with `›` between them.
A line below shows the number of items and the free space. Hidden files count only while they are shown. A path
that is too long starts with `…`, which goes to the nearest folder that was cut. A click on the empty rest opens
*Go to:*. The buttons are for the mouse only.

**Old Windows folders** such as `Application Data` or `Anwendungsdaten` are links that Windows refuses to list.
Entering one shows the folder it leads to (`AppData\Roaming`). Any other folder that refuses you says *access
denied*.

**A folder that cannot be read** shows the reason in the panel, and you can go on from there.

## How the lists look

The settings are under **Settings > File lists > Rows**, unless stated otherwise.

- **Long names** are cut at the end, or in the middle with *Shorten long file names*. The whole name shows after
  half a second under the pointer; you can set the delay.
- **Invisible characters** in a name show as a code, such as `\u{202e}`. So a file `photo\u{202e}gpj.exe` cannot
  pose as the picture `photoexe.jpg`. Joiners that an emoji or a script such as Persian needs stay as they are.
- **Column widths** are the same for both panels and kept across restarts. The name takes the room that is left.
  No column gets narrower than it can show. Drag the gap left of a title to change a width; a double-click there
  brings the standard back. Widths are in pixels at the standard font size and grow with the font.
- **Folders** show `<DIR>` in the size column. In the brief view they show as `[name]`, and Left and Right move
  between the columns.
- **Every other row** is tinted (*Alternate row colours*). The cursor and selected files keep their own colour.
  *Extra row height (pt)* makes the rows of the full and brief view higher.
- **File icons** are *Native*, *Generic* or *Off*. Simple symbols stand in until Windows' icons are loaded, in
  archives and on other systems.
- **Hidden files** have a pale icon with a red **!** when shown (*Mark hidden and system files with !*). On
  Windows, files with the hidden or system attribute count as hidden, elsewhere names starting with a dot. The
  switch is also in the **View** menu and is kept across restarts. It has no key at first; Ctrl+H is free for
  it.
- **Sizes** are in B, KiB, MiB and GiB. **Dates** follow your system's language, **numbers** the language of
  rCommander: `1,234` in English, `1.234` in German and Spanish, `1 234` in French.
- **The Owner column** shows user and group (`alice:staff`) on SFTP servers, and for local folders on Linux and
  macOS. Turn it on under **Settings > File lists > Columns**.
- **Large folders** show their first rows at once. The status line says *Reading the folder: … entries so far*.
  Going to another folder stops the reading.
- **The scroll bar:** a click above or below the thumb scrolls a screen. While you drag it, the pointer may
  leave the bar.

**Colours by file type** (**Settings > Appearance > Themes**, below the themes):

- Each rule has a [mask](#masks), such as `*.exe;*.bat`, or `*\` for folders, and a colour for the light and one
  for the dark look. An empty dark colour means the light one. *...* opens the colour dialog.
- The first rule that matches counts. *Up* and *Down* change the order, *Add rule* and *Remove* the list.
- Selected files keep the selection colour.

## Column sets

A column set is a view with columns of your choice. Make one under **Settings > File lists > Columns**, or with
**View > Column sets...**:

1. *New* adds a set, *Copy* starts from an existing one. Give it a *Name*.
2. Add up to 16 columns with *Add column*. *Column up* and *Column down* order them, *Remove* takes one away.
3. *Save* keeps it. Up to 64 sets are kept; *Up* and *Down* order them.

> *Delete* removes a set at once, without a question.

To show a set, right-click a column title and choose it. The menu also has the other views and *Configure...*.
The command palette has *Column set: \<name\>* for each set.

- **Fields:** *Name*, *Extension*, *Size*, *Packed size*, *Modified*, *Created*, *Last access*, *Attributes*,
  *Rights*, *Owner*, *Group*, *Comment* and **Git** (the git status as a word). There are also
  [fields from plugins](plugins#columns-from-plugins), such as a picture's width. A field that is not
  known stays empty.
- **Each column** has a title (empty: the field's name), a width of 24 to 640 pixels and an alignment. Dragging
  its edge changes the width in the set.
- **The name** always comes first and takes the rest of the width. Without an *Extension* column it shows the
  whole name.
- **The attributes** show Windows' flags as `rahs`, with `-` for one that is not set, elsewhere the rights.
- **Sorting** by a click works for *Created*, *Last access* and *Comment* too, but not for attributes, rights,
  owner, group and the packed size.

**Sets that show by themselves.** Give a set *Folder masks*, separated by `;`, such as `D:\Photos\*;sftp://*`.
They are compared with the path in the path bar.

- A panel that enters a matching folder shows the set. The first matching set in the list wins.
- *Where no folder mask matches* sets what shows elsewhere: *Unchanged*, *Full view* or *Brief view*.
- A view you choose by hand stays until the panel enters a folder of another set. A tab you switch to keeps its
  view.
- **View > Automatic column sets** turns this on and off.

**The comments view** (Ctrl+Shift+F2 or **View > Comments**) shows name, extension and [comment](#comments). The
same key goes back. Comments are read only while a *Comment* column shows; F2 reads them again.

## Thumbnails in detail

The view is also under **View > Thumbnails**. The settings are under **Settings > File lists > Thumbnails**.

> *Explorer's thumbnails for other files* (Windows) adds PDFs, videos and documents. It runs thumbnail programs
> that other software installed, inside rCommander, on every file you look at. Leave it off unless you trust
> them.

- **Keys:** the arrows move by one tile or line. PgUp and PgDn move a page, less one line. The rest works as in
  the lists.
- **On disk:** thumbnails of local files are kept in your cache folder, so they show at once next time. When the
  cache is full, the ones unused for longest go at the start. *Clear cache* empties it.
- **Servers, devices and archives:** nothing is read there until you turn on *Thumbnails on servers, devices and
  in archives*. Then pictures up to 32 MiB are read whole. Their thumbnails are never kept on disk.
- **Speed:** only the visible tiles and one line below are made, up to eight at a time. The
  [Lister's limits for pictures](tools#lister-f3) apply.
- **Large JPEGs** use the small picture the camera stored in them, if it fits. Otherwise the photo is read at a
  half, a quarter or an eighth of its size, which saves memory.

## Folder tree in detail

- **In the panel:** Ctrl+F8 or **View > Tree in panel**. The tree opens unfolded down to the panel's folder.
  Ctrl+F1, Ctrl+F2, Ctrl+F8 or another drive bring the files back.
- **Beside the panels:** Ctrl+Shift+F8 or **View > Separate tree**. One tree stands left of both panels and
  follows the active one, or each panel has its own. Drag its right edge to change the width; a double-click
  puts it back.
- **In a dialog:** Alt+F10 or **View > Folder tree dialog...**. Enter or *OK* sends the active panel to the
  folder, Esc cancels.
- **When the panel follows:** once the tree's cursor rests for a moment. With *Tree: Enter opens the folder in
  the panel* (**Settings > File lists > Layout**) it follows only after Enter or a double-click.
- **What it shows:** the folders of one drive or server. It works on local drives, network shares, WSL,
  archives, SFTP and FTP servers and devices. It reads a folder only when you unfold it, and again after its
  panel was read again.
- **Limits:** a tree holds at most 100,000 folders, then it says so. Copying, deleting, the context menu and
  drag and drop do not work in a tree yet.

| Key in a tree | Action |
| --- | --- |
| Up, Down, PgUp, PgDn, Home, End | Move the cursor |
| Right | Unfold the folder, or go to its first subfolder |
| Left | Fold it, or go to its parent |
| Letters | Jump to the next folder that starts with them, among those already read |
| F2 | Read the folder again |
| Enter | Open the folder in the panel; in the dialog, go there and close |

## Favorites column

The settings are under **Settings > File lists > Layout**. The **View** menu shows or hides this column and the
preview column until you quit. Neither has a key at first. A window that is too narrow hides the preview column
first, then the favorites column.

A click on a row shows it in the active panel, whose drive is marked. The rows are for the mouse; from the
keyboard, the drive menu (Alt+F1, Alt+F2) has every entry.

**Standard folders in the favorites column and the drive menu** adds the heading **Favorites**:

- It lists your home folder, Desktop, Documents and Downloads. On macOS, Applications follows; on Windows and
  Linux, Pictures, Music and Videos. Folders you renamed or moved are found. One you make later appears after a
  restart.
- The drive menu starts with the same folders.

**Sections in the favorites column** sorts it into **Favorites**, **Devices** (drives, WSL, phones and cameras),
**Connections** (your servers) and **Shares** (network drives under their server, with their free space):

- Drives show their volume name, the root shows as *Computer*, your home folder as *Home*. The drive menu keeps
  its own names.
- A click on a heading folds the section. To move it, hold the heading for a moment and drop it on another one.
  Moving the pointer out of the window cancels.
- The command palette does the same with *Fold or unfold section: ...* and *Move section to the end: ...*.
- Folds and order are kept across restarts.

**Disconnect** stands at the right of a share. On macOS it disconnects at once; a share with open files stays,
and the status line says why. On Windows it opens *Disconnect network drive*, because Windows then also forgets
the drive for the next sign-in.

## Preview column

**View > Quick View column** shows the file under the cursor in [Quick View](tools#quick-view-ctrlq),
right of the panels.

- It starts with your first key or click, and reads nothing before. For a terminal or a tree it stays empty.
- **Shift+Tab** gives it the keyboard while it shows a file (after a separate tree, if there is one). **Esc**,
  **Tab** or a click give the keyboard back.
- **Ctrl+Q** still opens Quick View in the other panel.

*Inspector in the preview column* (**Settings > File lists > Layout**) adds two sections below the preview.
**General** has name, type, size, location and dates. **Permissions** has owner, group and mode, on Windows the
attributes.

- They show only what the list already knows.
- A click on a heading folds the section, also after a restart. The command palette has *Fold or unfold
  inspector section: ...* too.
- *Show/hide the preview inspector* in the command palette lasts until you quit.

## Sort order

- `..` comes first, then folders, then files. ▲ or ▼ marks the column and direction. The cursor stays on its
  entry.
- Upper and lower case count alike. Symbols come before digits, digits before letters.
- Hyphens and apostrophes count only between names that are otherwise the same. So `--- incoming ---` sorts by
  its leading blank, first.
- Letters with accents sort at their base letter: `Äpfel` next to `Apfel`, `Éclair` among the E's, `ß` as `ss`.
  Between names that are otherwise the same, the one without the accent comes first.

Three settings under **Settings > File lists > Rows** change this:

- *Sort names*: like Windows, as above; like Linux, in the byte order of `ls` with capitals first; or by the
  panel's target. That is Windows' order on this computer's drives and Linux' on SSH and FTP servers and in WSL.
- *Sort numbers by their value*: switched off, `file10` comes before `file2`.
- *Always sort folders by name*: switched on, folders stay from A to Z. Files follow the column and direction you
  choose. Counted folder sizes do not move folders then.

## Selecting in detail

The settings are under **Settings > Folders > Selection and mouse**.

- **Space** also counts the size of a folder. With *Space moves the cursor to the next entry* off, the cursor
  stays.
- **Shift with the arrows** gives the entries you pass the opposite of the cursor entry's state.

### Masks

- `*` stands for any characters, `?` for one.
- Several masks are separated by `;` or spaces. Put a mask with spaces in double quotes: `"my notes*";*.md`.
- Exclusions follow after `|`.
- A mask means files only. One that ends in `\` means folders only. With *Num+, Num- and Shift+F2 select folders
  too*, a mask without `\` takes folders too, and `*.*` takes every folder but `..`.
- The field starts with your last mask. Up and Down go through the last 20, and the four newest stand beside it
  to click.

The same rules hold in the search, when unpacking and when synchronizing.

### Selecting with the mouse

| Mouse | Action |
| --- | --- |
| Click | Moves the cursor; the selection stays |
| Ctrl+click | Selects or unselects the row |
| Shift+click | Selects from the last row clicked, or the cursor, to this one, in place of the old selection |
| Ctrl+Shift+click | Adds those rows to the selection |
| Click the name under the cursor, then wait | Renames it, as Shift+F6 does |

- `..` is never selected.
- With *A click clears the selection (as in Explorer)* a plain click unselects everything. On a selected row
  that happens only when you let go, so you can still drag the selection. A click with Ctrl or Shift never
  starts a drag.
- **Renaming:** the name opens for editing once the time of a double-click has passed. In the full view only the
  name counts, in the brief view and thumbnails the whole cell. Dragging, a key or a click elsewhere cancels it.
  *Clicking twice slowly on a name renames it* turns it off.

### Saving and loading a selection

All in the **Mark** menu, except the list file. The text files must lie on this computer's disks.

- *Save selection* keeps the selection. *Restore selection* (Num `/`) brings it back, also in another folder
  with the same names.
- *Save selection to file...* writes the names to a text file (UTF-8), one per line. A flat list, such as the
  [branch view](#branch-view-in-detail), writes relative paths.
- *Load selection from file...* and *Load selection from clipboard* select the names in a text (UTF-8, UTF-16 or
  ANSI; names may stand in `"`). Names that are not there are passed over: *3 selected, 1 not found*.
- **Commands > Load list file...** shows a file with one full path per line as a flat list. The folder they
  share is its root. Missing entries are passed over and counted.

## Quick search and filters

The settings are under **Settings > Folders > Search and filters**.

**Quick search** (Ctrl+Alt with letters):

- AltGr works too on a German keyboard, for letters that type nothing with it.
- `*` and `?` work as wildcards. Any key that is not part of the search ends it.
- *Quick search starts with* can make it Alt with letters, or letters alone. With letters alone, the command
  line takes text only after a click into it.
- Other settings match anywhere in a name, tell upper from lower case, or show only the matches. Enter then
  keeps that, Escape shows everything again.

**The filter** (Ctrl+S) shows in the path bar, such as *Filter: \*.txt*. Entries it hides are unselected.
**Ctrl+Shift+S** applies the last filter again.

### File filters

The commands are also in the **View** menu. *All files* (Ctrl+F10) lifts the quick filter too.

- A file filter hides files, never folders. It is kept after a restart and shows in the path bar.
- *Programs (Ctrl+F11)* sets which extensions are programs. Outside Windows, files with an execute bit count
  too.
- Each tab has its own filter. With *Keep the file filter separately for each tab* off
  (**Settings > Folders > Start and tabs**), the tabs of a panel share one.

The dialog *User-defined file filter* (Ctrl+F12) takes a mask; Up and Down bring back earlier ones. To keep one,
give it a name and press *Save*. A click or the arrows load a saved filter, a double-click applies it at once.
*Rename* and *Delete* change the chosen one.

### Ignore list

The ignore list hides names and folders everywhere: in the lists, the flat views, the search and the folder
sizes.

> Copies and moves leave ignored entries where they are. But
> **deleting a folder deletes the ignored entries in it too**. The question of F8 says how many there are.

Turn on *Use the ignore list* and fill *Ignore list*, one entry per line:

- `*.bak` or `Thumbs.db`: a name or mask, hidden in every folder.
- `%USERPROFILE%\AppData`: this folder on this computer.
- `\Path`: this folder on every drive.
- A `\` at the end: folders only.

*Add selected* adds the selected entries, or the one under the cursor: on this computer with its full path,
elsewhere by name. **View > Ignore list** switches the list on and off. It can have up to 1,000 lines.

## Branch view in detail

The list fills in the background. It follows the panel's sorting and its switch for hidden files. Going to any
other folder ends it.

**After a copy, a move or a deletion** the list stays, with the cursor and what is still selected. Files that are gone
leave it. The same holds for the results of [Find files](tools#find-files). A result you rename leaves
that list, because it holds the paths that were found.

## Drives in detail

The settings are under **Settings > Folders > Drives**, unless stated otherwise.

- **The bar:** each drive has a symbol for its kind: fixed, removable, network, CD/DVD or RAM disk. The current
  one is filled. With one bar for both panels, a click acts on the active panel.
- **The drive menu** (Alt+F1, Alt+F2): the arrows, Home and End move, Enter or the drive's letter chooses, Esc
  closes. Shift+F10, the Menu key or a right click opens the menu of a drive.
- **WSL** distributions open at `\\wsl.localhost\<distro>\`.
- **Servers:** see [Servers in the drive bar](connections-details#servers-in-the-drive-bar).
- **New drives,** such as a USB stick, appear within a few seconds.
- **The drive line** under the bar shows the drive, the name in brackets and the free space, such as *[System]
  42 GiB free of 476 GiB*. A click on the drive opens the drive menu. The active panel's line has your accent
  colour. At the root, **\\** and **..** are greyed out. If the text is shortened, point at it.
  **Settings > File lists > Layout** can switch the name and the buttons off.

### Which folder a drive opens

WSL distributions and servers count as drives here.

- **To a drive the other panel shows:** the panel opens the other panel's folder. With the left panel in
  `D:\test`, choosing *D:* or typing `d:` on the right opens `D:\test` there too. *A drive change goes to the
  other panel's folder* turns this off.
- **To any other drive:** the folder the panel last showed there, or else the root.
- **To the drive it is already on:** the drive bar and menu leave the panel where it is. A letter in the command
  line still goes to the other panel's folder. *A drive letter in the command line (such as d:) follows the
  other panel on the same drive too* turns that off.

### Phones and cameras

Phones, tablets and cameras connect over USB (MTP). On Linux this needs gvfs, as in GNOME and KDE.

- If a device sends nothing for 5 minutes while a file is read, rCommander says so. The copy does not hang.
- Storages such as "Internal storage" and "SD card" are the top folders. A locked phone shows a hint instead of
  an empty list.
- You can copy both ways (F5, F6), make folders (F7) and delete (F8), as far as the device allows. What it does
  not allow is refused before anything starts. Cancelling a copy leaves nothing on the device.
- On Windows you can type the path: `device://<device name>/<path>`, such as
  `device://Pixel 8/Internal storage/Download`. Two devices with the same name are told apart by their id.
- **A device does one thing at a time.** On Windows, its panel shows the file and the progress while files go to
  it. The list stays as it was. Ctrl+R, and copying a file that is on its way, say that the device is busy.
  Afterwards both panels are read again.
- *Say when a transfer to a portable device is running* turns these messages off. Ctrl+R then waits for the
  transfer, and a second copy of the same file starts like any other.
- Each device stands in the drive bar under its own name. Devices appear and disappear within a few
  seconds. *Show portable devices in the drive bar* turns them off.

### Network drives

*Map network drive...* and *Disconnect network drive...* are in the drive menu, in the right-click menu of a
drive and in the command palette. They have no key. On Linux they do not exist.

> If files are open when you disconnect, rCommander asks first. Programs that have them open may then lose
> unsaved changes.

The system asks for the user name and password and can keep them. rCommander never sees them.

- **On Windows,** enter the folder as `\\server\share`, choose a free letter and, if you like, *Reconnect at
  sign-in*. The button and its tooltip show the share. A drive Windows remembers is in the bar too and connects
  when you open it.
- **On macOS,** enter `smb://server/share` or `\\server\share`. There is no letter: the share appears under
  `/Volumes` and in the drive bar. *Disconnect network drive...* unmounts it, *Disconnect anyway* even while
  files are open. Mounted SMB, AFP, NFS and WebDAV volumes show as network drives with their address.

### Drives that do not answer

- Names and free space are asked in the background for at most 2 seconds. An empty CD drive or a lost network
  drive shows *Not ready*. Network drives are asked only when you open them, so a sleeping one is not woken.
- Opening a folder or a file waits at most 20 seconds for the first answer. A large folder then has 5 minutes to
  list itself. After that rCommander says *The drive or share did not answer in time*.
- **Esc** stops the wait, from half a second on. The panel stays where it was. This also works while a server
  connects, logs in, opens a folder or starts a shell.
- If a share fails during a copy, the part already copied is kept. The job waits in the queue and can be
  resumed.

## Tabs in detail

The settings are under **Settings > Folders > Start and tabs**.

- **The row** shows the tabs that fit, always with the active one, and **»** for the full list. A long folder
  name is shortened in the middle, and the full path is then its tooltip.
- **In the list of tabs** (Ctrl+Shift+A) choose with the arrows or the first letter. Enter shows the tab, Delete
  closes it, Ctrl+Up and Ctrl+Down move it, Shift+F10 opens its menu.
- **Ctrl+Shift+Up** opens the folder under the cursor in a new tab of the other panel.
- **Dragging:** a mark shows where the tab goes. Escape or leaving the row cancels. Locked tabs move too. *Drag
  tabs to reorder them* turns it off.
- **A tab's menu** (right click) has *Lock tab*, *Copy tab to the other panel*, *Rename tab...*, *Close tab*,
  *Close all tabs* and *Reopen closed tab*.
- **Rename tab...** takes up to 64 characters. The name stays when the tab goes to other folders, after a
  restart and in [workspaces](workspaces). An empty name brings the folder's name back.
- **Close all tabs** closes all but the active one and first asks about locked tabs. With *Ask before closing
  all tabs* off, it closes the unlocked ones at once. The terminals in the closed tabs end. It is also in the
  **Commands** menu and has no key at first.
- **Reopen closed tab** (Ctrl+Shift+T) is also in the **Commands** menu. The tab comes back at its place with its
  folder, history, sort order, view, name, lock, file filter and cursor.
  - Each panel remembers its last 20 closed tabs until you quit, also those of *Close all tabs*.
  - A tab with a terminal comes back with its files, as its terminal has ended.
  - A tab on a server connects. If that fails, the tab stays remembered.
- **The last tab** cannot be closed.
- **Each tab** keeps its folder, sort order, view, cursor and terminals.
- **At the start** tabs on a share that does not answer cost 2 seconds at most. The status bar says when a tab's
  folder is gone. A tab on a server keeps its name, lock, sort order and view. A tab on a plugin's drive opens
  its folder again. If the plugin does not answer within 2 seconds, it says *Not connected yet*.

### Folder history in detail

- Each tab remembers its last 50 folders.
- In the list (Alt+Down), `*` and `?` work in the filter. Backspace takes a letter back. Escape clears the
  filter first, then closes.
- The list also shows your most visited folders, each with its count. *Most visited folders in the history list*
  sets how many. The counts halve every 30 days. 0 shows none and counts nothing.

### Hotlist in detail

*Configure...* opens the *Directory hotlist* dialog. You can rename, delete and reorder entries (*Up*, *Down*)
and group them with *New hotlist folder* and *Move to*. An entry can also name a *Folder for the other panel*,
which then opens there at the same time. Deleting a folder with entries in it asks first.

You can
[import the hotlist and folder tabs of Total Commander](connections#import-from-total-commander).

### Swapping panels

With Ctrl+U each panel keeps its terminal. With Ctrl+Shift+U the terminals move with their tabs.

## Copying and moving

The settings are under **Settings > Transfers > Copying**, unless stated otherwise.

### The keys in detail

- **F3** with files selected goes through all of them. **Shift+F3** shows only the file under the cursor.
  **Alt+F3** uses the other viewer: Lister if you set an external one, otherwise the program Windows uses for
  the file.
- **F4** opens the editor set under **Settings > Programs > Programs**. If none is set, that is Notepad on Windows.
  Elsewhere it is the program in `$VISUAL` or `$EDITOR`, or else the system's own.
- **Shift+F6** can also change only upper and lower case.
- **F7** offers the name under the cursor: a file's without the extension, a folder's whole. Type to
  replace it. Two settings change this. The cursor lands on the new folder.

### The copy dialog

- **Target:** a relative path counts from the source folder. On a server, a drive or share such as `D:\` or
  `\\nas\share` means this computer.
- **If a file exists at the target** sets the answer beforehand: *Ask*, *Overwrite all*, *Skip all*, *Overwrite
  older* or *Rename all*.
- **Keep time stamps and permissions** (on) keeps the modification time, and the Unix rights between two Unix
  systems.
- **F2** queues the job; the delete dialogs have it too. Once you have a second queue list, *Queue list for F2*
  picks the list and remembers it.

A file or folder that would be moved onto itself, for example through a link or another drive letter, stays
where it is. The job names it.

### When a target exists or a file fails

The dialog shows both files (*New*, *Existing*). Besides overwriting, skipping and renaming, for this file or
all, it offers:

- *Overwrite all older*, *Copy all larger* and *Copy all smaller*
- *Rename the existing one*, and *Rename to* with a name you can edit
- *Compare*, and *Resume* for an interrupted copy

In a window of its own the question starts on *Skip*, for a failing file on *Retry*. Tab goes through the
answers.

### Progress and background jobs

- **The progress window** has a bar for the current *File* and one for the *Total* with time, files, bytes,
  speed and time left. While files are still being counted, it says *about ... left*. A resumed file starts
  where it stopped.
- *Pause* and *Cancel* act on the job. *Background*, F2 or Esc sends it to the bar under the panels.
- **The bar** lists the first jobs, each with *Pause* and *Cancel*, then *N more in the queue*. The job in the
  progress window is not listed. *Jobs listed under the panels* (**Settings > Transfers > Queue**) sets how
  many. Click the count to fold the bar.
- *Pause all*, *Resume all* and *Cancel all* act on every job in the bar. *Show* brings your first job back into
  the progress window, *Queue* opens the queue window.
- **Afterwards** both panels are read again and the copied files are unselected. F6 unselects as soon as it
  starts.

**What waits and what does not:** a job confirmed with OK starts at once, even while other jobs write to the
same place. So do new folders, packing, unpacking, checksums, splitting, combining, synchronizing and
multi-rename. **Settings > Transfers > Queue** can put those tools into the queue. Several files from one OK are
copied one after the other; one you pause lets the next go first.

### Copying under new names

A `*` or `?` in the last part of the target gives every entry a new name. This is called a mask.

- **F5 and F6** offer `<other folder>\*.*` with the cursor before the mask.
- **Shift+F5** on several entries offers `*.*`, to copy them beside themselves.
- **Shift+F6** on two or more opens a rename dialog with `*.*`. *Shift+F6 on several selected items opens a
  dialog* turns that off; Shift+F6 then renames in the list.

Name and extension are handled apart, split at the last dot:

| In the mask | Writes | With `test.txt` |
| --- | --- | --- |
| a letter | that letter | `*.bak` gives `test.bak` |
| `?` | the old name's character at this place | `h?.txt` gives `he.txt` |
| `*` | the rest of the old name from this place | `F*Rest.*` gives `FestRest.txt` |
| `**` | the whole old name (or extension) | `start_**_rest.*` gives `start_test_rest.txt` |
| `*?` | nothing, and starts again at the old name's first character | |

All names are worked out first. **The whole job is refused, and nothing is copied or moved,** when:

- two entries would get the same name, or one would take another's old name
  ([Multi-rename](tools#multi-rename) can do that);
- the file system does not allow a name;
- a copy beside itself would keep its name, or a rename would change nothing;
- the target is in an archive, or the wildcard is in a folder part of the target.

### Links to folders

A link to a folder is a symbolic link or, on Windows, a junction. **A move on the same drive** moves the link;
its target stays where it is. **To another drive or a server**, the setting *Links to folders* decides:

- *Copy the folder's contents* (at first) makes a plain folder with the contents. A move then removes only the
  link, once everything has arrived, never the folder it leads to. If something in the folder was left out, the
  link stays too.
- *Copy the link* makes the link again at the target. If the target cannot hold links, the error says so.
- *Skip* leaves it out and counts it as skipped.

A link that leads back into its own path is not followed. Broken links and special files are not copied.

### Large files and download marks

- **Large files:** from 1 MiB on, copies between this computer's drives and shares use the system's own copy. On
  Windows, a copy within one share then happens on the server. On Linux, Btrfs and XFS can share the data.
  rCommander copies itself when verifying, when resuming, on macOS and when the system's copy fails.
- **Download marks** (Windows): downloaded files carry a mark, so that Windows warns before they run and Office
  opens them in Protected View. Copies on this computer keep it. Files from an SFTP or FTP server get it, those
  from a phone or camera do not. FAT and exFAT drives cannot hold it; the job then notes *Copied, but without
  the mark that it came from the internet*. The same holds for [unpacking](archives#unpacking).

## The queue in detail

The settings are under **Settings > Transfers > Queue**.

### The window

- **Each job** shows its kind, source, target, place, progress and state: *Waiting*, *Counting*, *Running*,
  *Waiting for an answer*, *Done*, *Cancelled* or *Failed*. A running job has a coloured stripe and shows its
  file, speed and time left. The line under the list shows the speed of all running jobs together.
- **The place column** shows what the job waits for: *Local* for the drives here, the server or the share. Or it says
  *Runs at once*. It is left out while all jobs share one.
- **The window** stays above the main window, minimizes with it and opens where you left it. Ctrl+Shift+Q brings
  it to the front. Escape, F10 or X closes it. When a job asks a question, the main window comes to the front,
  where the question is.
- *Queue in a window of its own* off shows the queue over the main window instead.
- **Buttons** do what the keys do, plus *Pause all* or *Resume all*, and *Remove finished*.

### Jobs

- **One job per file or folder:** several files make several jobs, in the order selected. An answer *for all*
  holds for all of them, and *Cancel* in a question or in the progress window stops them all. You can still move
  or remove single ones. *One queue job per file or folder* off makes one job of the selection.
- **Jobs that run at once** stand at the top, marked *Runs at once*. You can pause and cancel them, but not move
  them, put them in a list or save them. *Show jobs that run at once in the queue* off hides them. The bar under
  the panels then counts them as *N more in the background*.
- **Order:** a running job keeps its place. A paused waiting job lets those behind it go first. New jobs can
  join at any time.
- **Interrupted transfers** come back paused after a restart; see [Transfers](connections#transfers). These
  are copies and moves between folders of this computer, and to or from a saved server. Other jobs end when you quit:
  deleting, packing, checksums, and copies over a quick connection or a plugin drive.

### Keys

The keys act on the selected jobs. A click selects one job, Ctrl+click adds one, Shift+click selects a range.
The line under the list says how many are selected.

> Removing a job that has started cancels it and removes the file being written.

| Key | Action |
| --- | --- |
| Up / Down | Move the cursor; the selection stays |
| Shift+Up / Shift+Down | Extend the selection |
| Space / Insert | Select or unselect the job and go to the next |
| Ctrl+A | Select all jobs of the list |
| Ctrl+Up / Ctrl+Down | Move waiting jobs up or down; several keep their order |
| Ctrl+Home / Ctrl+End | Move waiting jobs to the front or the end |
| P | Resume paused jobs, one after the other; if none is paused, pause |
| Delete | Remove the jobs; asks once if one has started |
| Enter | Answer the job's question |
| Shift+F10, Menu key | Open the menu |
| Escape | Close the menu or the window; the jobs go on |

**The menu** (also a right click) can move, remove and select jobs too. It also has *Move to* another list,
*Move to a new list...*, *Clear this list* and *Clear all lists*. Clearing removes every job, finished or not, and cancels running ones.
One question first says how many have not finished.

### Queue lists

Besides the default list you can keep lists with names:

- *New list*, *Rename list* and *Delete list* manage them. The jobs of a deleted list move to the default list.
- *Start list* and *Stop list* run them. A new or loaded list waits until you start it.
- *Move to list* puts the selected jobs into another list.
- Lists that write to the same drive or server share its turn and limits.
- *Save list* keeps the copies and moves of a list: sources, target and options, never a password. *Load* brings
  it back, *Delete saved list* asks first. *Load at start* loads it at the next start, and a notice says how
  many.

## Dragging and the clipboard

- **Out of rCommander** (Windows): the program you drop on decides whether it copies or moves. You can switch
  windows with Alt+Tab while dragging. Over rCommander itself the pointer always shows *copy*, but Shift still
  moves.
- **Into rCommander:** the files go through the background queue, with progress and questions.
- **More than 10,000 files** cannot be pasted at once; nothing is pasted then. Of a larger drop, the first 10,000 are
  taken, and a message counts the rest.
- **Files on a server or in an archive** are first downloaded to a temporary folder. Above 256 MiB rCommander
  asks. The other panel must show a local folder. Ctrl+X does not work for them. The temporary copies are
  deleted when rCommander closes.
- **Refused:** paths that are not plain full paths, such as those with `.` or `..`, devices and streams.

## Command line in detail

- **`cd`** also works as `cd..`, `chdir` and `cd /d <path>`, with [folder variables](#path-bar) and `file://`
  addresses.
- **Other lines** run in a console window, on Windows through `cmd`.
- **`*` in front** starts the line as administrator after Windows' question; `*cmd` opens an administrator
  console here. On Linux and macOS it starts nothing.
- **Ctrl+Shift+Enter** adds the full path of the entry under the cursor, **Ctrl+P** the panel's folder. Quotes
  are added when needed.
- **History:** the last 30 lines are kept across restarts. Up and Down go through them while the line has the
  keyboard.
- **In an archive** the command line is off and says so.
- **On an SSH server** Enter opens *Run a command on \<name\>*; see
  [Running a command](connections#running-a-command). `cd` still moves the panel.

## Context menu in detail

- **On Windows, in a local folder,** you see the Explorer's menu with its extensions, *Send to* and *Open with*.
  On top are *Copy to...*, *Rename* and *rCommander properties*. The folder's menu, beside the files or on `..`,
  has *New* and *Paste*.
- **In archives, on other systems** and where Windows has no menu, rCommander shows its own: *Open*, *View*,
  *Edit*, *Copy to...*, *Move to...*, *Rename*, *Delete*, *Properties*, *New folder* and *Refresh*. It shows
  each entry's key; **Settings > Keyboard > Keys** can hide them.
- **Internal associations** add their commands at the top, marked *(internal)*, such as *open (internal)*.
- **Check for viruses** is in every one of these menus, for files and folders, while the
  [virus check](virus-check) is on.
- **Copy name** and **Copy full path** write one line per entry. In an archive the path is the archive's path
  followed by the path inside. On a server it is `sftp://<connection name>/<path>` or
  `ftp://<connection name>/<path>`.

## Properties and attributes

- **Properties** (Alt+Enter) shows type, link target, size, *Size on disk*, *Created*, *Modified*, *Accessed*
  and the comment, on Linux and macOS also owner and mode. Several entries are added up. *Count sizes* counts
  folders.
- **Photos** (JPEG, PNG, WebP) also show *Camera*, *Lens*, *Taken*, *Exposure*, *Dimensions* and *Position*, if
  the file holds them.
- **Attributes** can be changed in the same dialog: *Read-only*, *Hidden*, *System*, *Archive*, the Unix *Mode
  (octal)* and the times. *Now* fills in the current time. *Process subfolders* changes everything below too:
  *Files*, *Folders* or both.
- **Folder sizes** are counted in the background; Esc stops. Hard links count once. While a list is sorted by
  size, folders not yet counted stand as the smallest.

### Links

*Create link* (Ctrl+Shift+F5) makes a *Shortcut* (`.lnk`), a *Symbolic link*, a *Hard link* or a *Junction*.
Kinds that do not work here are greyed out. A symbolic link needs Windows' Developer Mode or administrator
rights. The dialog says so and suggests a junction.

### Comments

Ctrl+Z edits the comment of the entry under the cursor. Comments are kept in the file `descript.ion` in the
folder, where other file managers find them too. Where upper and lower case count, `README` and `readme` each have
their own comment.

- An empty comment removes it. The other comments and the file's encoding stay as they are.
- A character that the encoding does not have is refused with a message. That can happen with Cyrillic in an old
  Western file. A plain ASCII file becomes UTF-8 instead.

## Server panels in detail

- *Rights* shows the Unix rights like `ls -l`, such as `drwxr-xr-x`; on FTP only if the server sends them.
  *Owner* shows the names the SFTP server gives.
- **A large folder** fills while you look at it. The cursor and your selection stay. If the connection breaks,
  the entries that arrived stay and the status line says why.
- **Links** show as links. You can enter a link to a folder.
- **Names a server must not send** are left out: with `/`, `\` or a control character, a drive such as `C:`, or
  `..`.
- **When the server fails** or refuses, the panel shows the message instead of the list. The next step connects
  again.

**Transfers:**

- A file arrives as `<name>.rcpart` and gets its real name when it is complete. If the name gets too long, the
  temporary one is shortened. A file it replaces stays until then.
- A file that someone else puts there meanwhile is never replaced. The copy says that the target exists.
- New folders, renaming and deleting go through the background queue.

How many run at once, resuming and rights: [Transfers in detail](connections-details#transfers-in-detail).

## Reading folders again

The settings are under **Settings > Folders > Refresh**.

**When you come back** from another program, panels with a folder on this computer or in WSL are read again. The
cursor, selection and scroll position stay. Changing between rCommander's own windows reads nothing. Servers and
archives are never read this way, network drives only with *On return, also network drives and shares*.

**After a command in the terminal** the panels are read again too, for local and WSL terminals; see
[Terminal](terminal#new-files-show-at-once). This works without the file watcher.

**The file watcher** reads a panel as soon as its folder changes. You can also switch it with *Switch the file
watcher on or off* in the command palette. Search results are not watched. The cursor and selection stay.

- A WSL folder, or one the system does not report on, is checked once a second.
- With many changes the panel is read about once a second at most, less often for large folders.
- If the folder is deleted, the panel goes to the nearest folder above it.
- With the watcher on, coming back to the window skips folders that did not change.
- *Also when size, date or attributes change*: with it, a running download reads the panel over and over.
- *Watch network drives and shares too*: some servers keep a connection open for each folder, or stop reporting
  without notice.
- *Drives never watched*: drive letters such as `DE`, and `\` for every network path, WSL included. Spaces,
  commas and semicolons are dropped, other characters are refused.
- *Read while another program is in front*: off, the panel is read once when you come back.

## Internal associations in detail

The window opens with **File > Internal associations by file kind...** or from
**Settings > Programs > Associations**. The rules are tried from top to bottom, and the first matching mask
counts.

- **A rule** has a [mask](#masks), a description, a symbol and the command **open**, which Enter and a
  double-click run. More commands with names, such as *view* or *print*, appear in the context menu.
- **A command** is a program with parameters, a list of rCommander's commands (Total Commander's `cm_` names
  work too), or one of your [user commands](commands).
- **A program needs the file:** `%1` or `"%1"` is the file, `%2` all selected files; `%N`, `%S` and `%L` work as
  for [user commands](commands#parameters). Without one of them the rule cannot be saved.
- **Keys:** Insert adds a rule, Delete or F8 removes it, Ctrl+Up and Ctrl+Down move it, Enter saves.
- **Archives** open as folders unless a mask names their extension, such as `*.zip`. `*` and `*.*` do not count.
  Folders are never associated.
- **Settings:** *Use the internal associations* switches them all. *Load extra commands from all matching types*
  offers the commands of every matching rule in the context menu, not only the first's.

## Git status in detail

**Settings** (**Settings > File lists > Rows**): *Local drives* covers fixed and removable drives and WSL, *Also
network drives* adds network drives and shares. *Dim the files git ignores* and *Git branch in the status line*
switch those parts off. Server panels, archives and devices never show git marks.

**What you see:**

- The letter is coloured; the name keeps its own colour. Ignored files are dimmed.
- A folder's dot has the colour of the most important change: conflict, changed, added, renamed, untracked, in
  this order.
- The status line shows the branch, with the commits ahead (↑) and behind (↓), or `HEAD` and the commit. Deleted
  files are counted there.
- The marks follow shortly after the list, which never waits for git. They are renewed when the folder is read
  again, after a copy or move, and when you come back to the window.

**Which git runs:** the first `git` in the folders of `PATH`, then, on Windows, Git for Windows in
`Program Files`. Only absolute folders in `PATH` count, never the panel's own folder. *Git program*
(**Settings > Programs > Programs**) names another one. In a WSL folder the distribution's `/usr/bin/git` runs, but only
while the distribution is running. Without git, or with one older than 2.36, there are no marks.

**Safety:**

- Outside a repository no git process starts.
- The configuration of a repository can name programs to run, also in one you unpacked or cloned. rCommander
  switches this off: no fsmonitor, no filter drivers, no index written, at most 5 seconds and 16 MiB of output.
- A repository that belongs to another user (git's `safe.directory`) shows no marks.

**Git LFS:** because filter drivers are off, a file with a new time stamp may show **M** although nothing
changed. `git status` in a terminal shows the truth.
