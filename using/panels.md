# Panels

> **Pre-alpha.** Everything on this page is in the current build except the section *Planned* at
> the end. SSH servers open in a panel over SFTP, FTP and FTPS servers over FTP; F5 and F6 copy
> and move between this machine and servers, and a broken transfer resumes where it stopped.

## The two panels

- **Two panels** side by side, each starting in its start folder (your home folder unless you
  set another in the [settings](first-steps#settings)). A start folder on a
  share that does not answer within 2 seconds is given up: the panel opens at your home folder
  and the status bar says so, so the window never waits for a dead share. Exactly one is active
  and marked; Tab switches. The window title shows the name, version and author
  ("rCommander 0.25.1 - made with ♥ by Alexander Herling / DEGOYA.digital").
- **The path bar** above each list shows the folder as segments: click one to go there. Click the
  free space after the last segment and the bar turns into a *Go to:* field for a typed path,
  also a server's as `sftp://<connection name>/<path>` or `ftp://<connection name>/<path>`; Enter goes, Esc cancels.
  `file:///<path>` (or `file://localhost/<path>`; on Windows `file:///C:/Data`) is always a
  folder on this computer, also typed inside an archive or in a server's panel, where a plain
  `/home/you` would stay inside. `%20` and the like are read once; another host, a relative path
  or a bare `?` or `#` is refused. The same holds for `cd` and for a copy or move target.
  Environment variables are filled in: `%LOCALAPPDATA%\Temp` or
  `%USERPROFILE%\Documents` go there (the folder variables Windows sets - `APPDATA`,
  `LOCALAPPDATA`, `USERPROFILE`, `ProgramFiles`, `ProgramData`, `TEMP` and the like); any other
  `%NAME%` stays as typed. The same holds for `cd` in the [command line](#command-line).
- **Breadcrumb path bar** (Settings, page *File lists*, tab *Layout*, off by default): the path bar shows the
  folders as buttons separated by `›`, and under them a line with the folder's item count and the
  drive's free space ("6 items, 15 GiB available"; hidden files count only when they are shown).
  A path too long for the panel is cut at its start by `…`, which goes to the nearest folder that
  was cut. A click on the empty rest of the row opens the *Go to:* field as before. The buttons
  are for the pointer; the keyboard keeps the path prompt.
- **Compatibility folders such as `Anwendungsdaten` or `Application Data`** in your user folder are
  links Windows keeps for old programs, and Windows refuses to list them. Entering one shows the
  folder it leads to (`AppData\Roaming`) with that folder's path; a folder
  that is no link and refuses you still says *access denied*.
- **A `..` row** heads every folder that has a parent: Enter on it goes up,
  and after going up the cursor stands on the folder you came from.
- **The window remembers** its size, position and whether it was maximized.
- **A terminal in the panel:** Ctrl+Ö / Ctrl+; switches a panel to a shell in its folder and
  back; see [Terminal](terminal).
- **An AI assistant can drive the panels** through the MCP server inside the app (the status bar
  shows its address); an assistant's `navigate` moves the panel you are looking at. See
  [MCP server](mcp).

## Views

Each panel has its own view and sort order.

- **Full view** (Ctrl+F2): one row per entry with name, extension, size and date. Folders show
  `<DIR>` in the size column.
- **Brief view** (Ctrl+F1): names only, in as many columns as fit; folders are shown as
  `[name]`. Left and Right move between the columns.
- **Thumbnails** (Ctrl+Shift+F1, **View > Thumbnails**): a grid of tiles, each a picture's
  thumbnail - or the entry's icon - over its name. See [Thumbnails](#thumbnails).
- Both views draw only the rows you see, so large folders scroll without waiting.
- **A large folder shows its first rows at once** - on your own drives, on a share and in WSL as
  on a server: while the rest is read the status line says *Reading the folder: … entries so
  far*. Going to another folder stops the reading.
- **The scroll bar** works as in Windows: drag its thumb and the list follows until you let go,
  even with the pointer off the bar; a click above or below the thumb scrolls a screen.
- **Columns never overlap:** each cell stays inside its column. A name too long for it is
  shortened at its end (`Board.Games.2019…`); rest the pointer on it for half a second and the
  full name shows. *Settings > File lists > Rows* has *Shorten long file names* (at the end or in the
  middle, so start and end stay readable) and the tooltip's delay. Extension, size and date keep
  their width; the name takes the rest.
- **Hidden characters in names are spelled out.** A control, zero-width, direction-changing or
  other invisible character in a name shows as its code, such as `\u{202e}`, in the file list,
  the status lines and the dialogs, so a file `photo\u{202e}gpj.exe` cannot pose as the picture
  `photoexe.jpg`. A joiner inside an emoji or between the letters of a script that needs it
  (Persian, say) stays as it is.
- **Column widths:** drag the gap to the left of a column's title to make that column wider or
  narrower; the name column gives or takes the difference, and no column gets narrower than it
  can show. A double click on the gap sets the column back to its default width. The widths are
  the same for both panels and are kept across restarts.
- **The divider between the panels:** drag the gap between them to share the width differently
  (each panel keeps at least a usable width); a double click puts it back in the middle. The
  share is kept across restarts. While a terminal fills both panels (Ctrl+Ä / Ctrl+') there is no
  divider.
- **Every other row is lightly tinted** so the eye keeps its line; the cursor and marked files
  always show their own colour. Turn it off under Settings, *File lists*, *Rows*, *Alternate row colours*.
- **Taller rows**: Settings, *File lists*, *Rows*, *Extra row height (pt)* adds 0 to 12
  points to every row of both lists, in the full and the brief view. The thumbnails keep their size.
- **Colours**: the panels draw with the colour theme of the light or the dark mode - see
  [Themes](themes): built-in themes, your own ones and their editor.
- **Colours by file type:** Settings, *Appearance*, tab *Themes*, below the themes, *Colours by file type* holds rules - a mask as for Num+
  (`*.exe;*.bat`, `*\` for folders, `|` before exclusions) with a colour for the light look and
  one for the dark (empty: the light one); *...* beside a colour opens the colour dialog for it.
  A name - and its extension in the full view - takes the colour of the first rule it matches;
  *Up* and *Down* change the order, *Add rule* and *Remove* the list. A marked name keeps the
  marked colour.
- **Sizes** read as B, KiB, MiB, GiB; **dates** follow the order of your system's language.
  Numbers and sizes take the digit grouping and decimal mark of the interface's language:
  `1,234` and `1.5 KiB` in English, `1.234` and `1,5 KiB` in German and Spanish, `1 234` and
  `1,5 Kio` in French.
- **An *Owner* column** shows user and group (`alice:staff`) where they are known: on an SFTP
  server, and local folders on Linux and macOS. It is off at first; turn it on under Settings, *File lists*, *Columns*, *Owner column*. Its width is dragged like the others.

### Column sets and the comments view

Besides the full and the brief view, a panel can show columns of your choosing.

- **A column set** is a name and 1 to 16 columns, each a field - *Name*, *Extension*, *Size*,
  *Packed size*, *Modified*, *Created*, *Last access*, *Attributes*, *Rights*, *Owner*, *Group*
  or *Comment* - with a title (the field's name when empty), a width of 24 to 640 pixels and an
  alignment. The name always comes first and takes the rest of the width; without an
  *Extension* column it shows the whole name. *Attributes* shows Windows' flags (`rahs`, `-` for
  one that is not set), elsewhere the rights. A field a place does not know - the last access on
  an FTP server, say - stays empty.
- **Settings, page *File lists*, tab *Columns*** (or **View > Column sets...**) makes and edits
  them: *New*, *Copy*, *Up*, *Down* and *Delete* for the list of sets; for the set chosen its
  *Name*, its *Columns* (*Add column*, *Column up*, *Column down*, *Remove*) and *Folder masks*;
  *Save* keeps it. Up to 64 sets are kept. Deleting asks nothing - a set is quickly made again.
- **Showing a set:** a right click on the column header opens the menu of the views - *Full
  view*, *Brief view*, *Comments*, each column set, and *Configure...*; the command palette has a
  row *Column set: <name>* for each. Drag a column's edge to change its width; the set keeps it.
- **Sorting** by *Created*, *Last access* and *Comment* works with a click on their title, as by
  the other columns; attributes, rights, owner, group and the packed size do not sort.
- **Fields of plugins,** such as a picture's width, are offered beside these fields; see
  [Columns from plugins](plugins#columns-from-plugins).
- **Automatic column sets:** a set's *Folder masks* (separated by `;`, such as
  `D:\Photos\*;sftp://*`) are compared with the path as the path line shows it. A panel entering
  a folder that a mask matches shows that set; the first set in the list wins. Where no mask
  matches, *Where no folder mask matches* (*Unchanged*, *Full view*, *Brief view*) decides. A
  view you choose by hand stays until the panel enters a folder of another set. *Switch to a
  column set by folder* (same tab) or **View > Automatic column sets** turns this off. A tab
  you switch to keeps the view it had.
- **The comments view** (**Ctrl+Shift+F2**, **View > Comments**, again to go back) shows name,
  extension and each entry's comment from the folder's `descript.ion` (see
  [Properties](#properties-attributes-and-links)). Comments are read only while a view shows a
  *Comment* column, after the list itself, so other views pay nothing for them; F2 reads them
  again.

An assistant lists, makes, changes and deletes column sets over [MCP](mcp) (deleting
asks you first) and switches a panel to a set or to the comments view.

### Thumbnails

**Ctrl+Shift+F1** shows the panel as a grid of tiles, the thumbnail view: PNG,
JPEG, GIF, WebP, BMP and ICO files show a small picture of themselves, everything else its icon,
each over its name. Ctrl+F1 or Ctrl+F2 go back to a list.

- **The arrows** move a tile left or right and a line up or down; PgUp and PgDn move a page of
  lines less one. Selecting, opening and the F-keys work as in the lists.
- **Ctrl and the mouse wheel** make the tiles larger or smaller; *Tile size* (Settings, page *File lists*, tab *Thumbnails*; 32 to 512 pixels, 96 at first) keeps it.
- Only the tiles on screen and one line below are made, in the background - the tiles on screen
  first, as many at a time as the computer has cores less one, eight at most - with
  the Lister's limits for pictures; a tile scrolled away before its turn is skipped, so a large
  folder scrolls without waiting.
- **Large photos** fill quickly: a JPEG's tile is made from the small picture the camera stored
  inside it when that is large enough and has the photo's proportions, else from the photo read
  at a half, a quarter or an eighth of its size - a 24-megapixel photo needs about 1 MiB of
  memory for its tile instead of 69 MiB.
- **On disk:** with *Keep thumbnails on disk* (on) the thumbnails of local files are kept in your
  cache folder, so a folder shows them at once the next time. *Disk cache size (MiB)* (16 to
  4096) bounds it: at the start the thumbnails used longest ago go. *Clear cache* empties it.
- **Servers, devices and archives** show icons only, and nothing is read for a thumbnail, until
  you turn on *Thumbnails on servers, devices and in archives*; then pictures up to 32 MiB are
  read whole and their thumbnails stay in memory only.
- **Explorer's thumbnails** (Windows): *Explorer's thumbnails for other files* (off) gives PDFs,
  videos and documents the thumbnail Explorer shows. This runs the thumbnail handlers other
  programs installed inside rCommander, on every file you look at - leave it off unless you trust
  them.

An assistant switches a panel to the thumbnails view over [MCP](mcp)
(`panel_set_view`).

## Folder tree

A folder tree shows the folders of the drive or server a panel is on.
Every tree reads only what you open: a folder lists its subfolders when you unfold it, so there
is never a scan of a whole drive and no tree file is written. It works on local drives, network
shares, WSL, in archives, on SFTP and FTP servers and on devices.

- **Tree in the panel** (**Ctrl+F8**, **View > Tree in panel**): the panel shows the tree of its
  drive in place of the files, unfolded down to its folder. The other panel follows the tree's
  cursor once it rests for a moment; with *Tree: Enter opens the folder in the panel* (Settings,
  page *File lists*, tab *Layout*) only after Enter or a double-click. **Ctrl+F1**, **Ctrl+F2**, Ctrl+F8 again or
  another drive show the files again.
- **Separate tree** (**Ctrl+Shift+F8**, **View > Separate tree**) switches between no tree, one
  tree left of both panels that follows the active one, and one tree beside each panel - the
  setting *Separate tree* (Settings, page *File lists*, tab *Layout*). It follows its panel's folder and leads
  it: a folder chosen in the tree opens in the panel, with the same rule as above. Drag the
  tree's right edge to change its width (*Separate tree's width*); a double-click puts it back.
  **Shift+Tab** moves the keyboard between a file list and its tree.
- **Folder tree dialog** (**Alt+F10**, **View > Folder tree dialog...**): the tree of the active
  panel's drive in a dialog; **Enter** (*OK*) sends the active panel to the folder chosen, **Esc**
  cancels.

| Key in a tree | Action |
| --- | --- |
| Up, Down, PgUp, PgDn, Home, End | Move the cursor |
| Right / Left | Unfold the folder, or step to its first subfolder / fold it, or step to its parent |
| Letters | Jump to the next folder with that start among those already read |
| F2 | Read the folder under the cursor again |
| Enter | Open the folder in the panel (in the dialog: go there and close) |

A tree reads a folder again after its panel was read again. It holds at most 100,000 folders;
past that it says so and reads no more. File operations, the context menu and drag and drop in a
tree come later. An assistant shows or hides a panel's tree over MCP (`panel_show_tree`).

## Favorites and preview columns

Two columns can stand beside the panels, each off by default:

- **Favorites column**, left of the panels: the drive menu's entries - drives, devices, WSL
  distributions and servers - as a standing list. A click shows the entry in the active panel;
  the drive the active panel is on is marked.
- **Preview column**, right of the panels: Quick View docked beside them, following the cursor of
  the active panel from the first key or click. It reads nothing before that, and shows nothing
  for a terminal or a tree panel. **Shift+Tab** gives it Quick View's keys while it shows a file
  (after a separate tree, when there is one); **Esc**, **Tab** or a click give them back.
  **Ctrl+Q** stays Quick View in the other panel.
  - *Inspector in the preview column* (Settings, *File lists*, *Layout*; off by default)
    puts two sections under the preview: **General** - name, type, size, location and dates - and
    **Permissions** - owner, group and mode, on Windows the attributes. They show what the panel
    already lists about the file in the preview; what a listing does not carry is left out. A click
    on a heading folds the section, and the folds are kept across restarts. The command palette has
    *Fold or unfold inspector section: ...* for each and *Show/hide the preview inspector* for the
    session; an assistant has `view_fold_preview_inspector` and `view_preview_inspector`.

Two more settings beside them, both off by default, say what the favorites column lists:

- *Standard folders in the favorites column and the drive menu* puts a **Favorites** heading above
  the drives, with your standard folders that exist: your home folder, Desktop, Documents and
  Downloads, then Applications on macOS or Pictures, Music and Videos on Windows and Linux - each
  where the system keeps it, so a renamed or moved folder is found. A click shows the folder in
  the active panel, also from inside an archive or from a server; the folder the panel shows is
  marked. The drive menu (**Alt+F1**, **Alt+F2**) starts with the same folders, for the arrows,
  **Enter** and letters. The folders are looked up once, at the first key or click after the
  start; a folder made later appears after a restart.
- *Sections in the favorites column* lists the column as **Favorites** (the standard folders,
  when their setting is on), **Devices** (this computer's drives, WSL distributions, phones and
  cameras), **Connections** (your servers) and **Shares** (network drives under their server,
  each with its free space), under plain names: a drive by its volume name, the root as
  *Computer*, your home folder as *Home*. The drive menu keeps its own groups and names.
  - A click on a section's heading **folds** or unfolds it. Hold a heading for a moment (0.4 s)
    and it lifts: drop it on another heading and it **takes that place**. Moving the pointer out
    of the window drops the move. The command palette has *Fold or unfold section: ...* and
    *Move section to the end: ...* for each section; an assistant has `view_favorites_fold` and
    `view_favorites_move`. Folds and order are kept across restarts.
  - A share has a **Disconnect** button at the right of its row (Windows and macOS). On macOS it
    disconnects the share at once; a share with open files stays, and the status line says why.
    On Windows it opens the *Disconnect network drive* dialog with that share chosen, because
    disconnecting there also makes Windows forget the drive for the next sign-in.

The rows of the column are for the pointer; from the keyboard every entry is in the drive menu.

*Favorites column* and *Preview column* (Settings, page *File lists*, tab *Layout*) say which columns stand at the
start. **View > Show favorites column** and **View > Quick View column**, or the command palette,
show or hide one for the session; neither has a key of its own - give one under Settings >
Keyboard > Shortcuts. A window too narrow for the panels hides the preview column first, then the favorites
column. An assistant shows or hides them over MCP (`view_favorites_column`,
`view_preview_column`).

## Sorting

| Key | Sorts by |
| --- | --- |
| Ctrl+F3 | Name |
| Ctrl+F4 | Extension |
| Ctrl+F5 | Date (newest first) |
| Ctrl+F6 | Size (largest first) |

A click anywhere on a column title sorts by that column. The same key or header again turns the order
around; the header marks the column and direction with ▲ or ▼. Folders always stay on top,
`..` first, and names sort naturally, ignoring case: `file2` comes before `file10`. As in
Explorer, names starting with a symbol such as `_` come before those
starting with a digit, and digits before letters; hyphens and apostrophes count only between
names that are otherwise the same, so `--- incoming ---` sorts by its leading blank, first.
Letters with accents sort at their base letter, as in Explorer: `Äpfel` next
to `Apfel`, `Éclair` among the E's, `ß` as `ss`; an accent decides only between names otherwise
the same, the one without it first.
Settings, page *File lists*, tab *Rows*: *Sort names* can sort like Linux instead (the byte order of `ls`,
capitals first) or by the panel's target - Windows' order on this computer's drives, Linux' on
SSH and FTP servers and inside WSL; *Sort numbers by their value* off sorts `file10` before
`file2`. The cursor
stays on its entry when the order changes.

## Selecting

| Key | Action |
| --- | --- |
| Ins | Select or unselect the entry under the cursor and move down |
| Space | The same; on a folder it also counts the folder's size into the size column. With *Space moves the cursor to the next entry* off (Settings, Folders, tab *Selection and mouse*), the cursor stays on the entry |
| Shift+arrows, Shift+PgUp/PgDn, Shift+Home/End | Select while moving |
| Num `+` | *Select group:* select the files matching a mask |
| Num `-` | *Unselect group:* unselect the files matching a mask |
| Num `*` | Invert the selection |
| Ctrl+A, Ctrl+Num `+` | Select all |
| Ctrl+Num `-` | Unselect all |
| Alt+Num `+` / Alt+Num `-` | Select / unselect every file with the extension of the one under the cursor |
| Num `/` | Select again what the last file operation took |

**Masks** take `*` and `?` as wildcards, several masks separated by `;` or
spaces, a mask with spaces in double quotes, and exclusions after `|` - for example
`*.txt *.md|draft*` or `"my notes*";*.md`. The same rules hold in the search, the unpack mask and
synchronizing. A mask applies to files only; one that
ends in `\` applies to folders only. With *Num+, Num- and Shift+F2 select folders too* on
(Settings, page *Folders*, tab *Selection and mouse*; off by default) a mask without `\` takes folders of a fitting name too,
`*.*` every folder but `..`. The mask field opens in the panel with your last mask;
Up and Down go through the last 20 masks, and the four newest stand beside the field to click.
Enter applies it, Esc cancels.

**Shift with the arrows** gives the entries you pass the opposite of the cursor entry's state,
so the same keys select and unselect a range.

**With the mouse** you select as in the Explorer, in the full and the brief view alike:

| Mouse | Action |
| --- | --- |
| Click | Put the cursor on the row; the selection stays |
| Ctrl+click | Select or unselect the row; the rest of the selection stays |
| Shift+click | Select the rows from the last row you clicked (or the cursor) to this one, in place of the selection before |
| Ctrl+Shift+click | Add those rows to the selection |
| Click the name of the file under the cursor, wait | Rename it in the list, as Shift+F6 does |

The cursor goes to the row you click, and `..` is never selected. A plain click keeps the
selection; turn on *A click clears the selection (as in Explorer)*
(Settings, page *Folders*, tab *Selection and mouse*; off by default) to have it cleared as in the Explorer. A click on a
selected row clears it only when you let go without dragging, so you can still drag all selected
rows at once. A click with Ctrl or Shift never starts a drag.

**Renaming with the mouse** works as in the Explorer: click the name of the
file the cursor is already on, and once the time of a double-click has passed without a second
click, its name opens for editing in the list, just as with Shift+F6. A quick double-click still
opens the file. In the full view only the name counts, not the size or date beside it; in the
brief view and the thumbnails the whole cell does. Moving the pointer to drag, pressing a key or
clicking elsewhere in that moment renames nothing. Switch it off with *Clicking twice slowly on a
name renames it* (Settings, page *Folders*, tab *Selection and mouse*; on by default).

**The status line** under each panel sums the selection against the whole folder, for example
*1.2 MiB of 40 MiB in 3 of 120 files, 0 of 8 folders*. A message too long for the room beside
the git branch and the switches is cut at its end with *…*; hover over it to read it whole. The
window's status bar at the bottom does the same.

**Saving and loading a selection** (menu **Mark**):

- *Save selection* keeps the panel's selection; **Num `/`** (*Restore selection*) brings it back,
  also in another folder with the same names.
- *Save selection to file...* writes the selected names, one per line (in a flat view their
  relative paths), to a text file in UTF-8.
- *Load selection from file...* and *Load selection from clipboard* select the names a text file
  (UTF-8, UTF-16 or ANSI, names in `"` allowed) or the clipboard's text lists. Names that are not
  in the folder are passed over; the status line says *3 selected, 1 not found*.

The files must lie on this computer's disks. **Commands > Load list file...** shows a list file -
one full path per line - as a flat list, like the [branch view](#branch-view), with the folder
they share as its root; missing entries are passed over and counted.

## Opening files

- **Enter** or a **double-click** on a folder opens it; on a file it starts a program or opens
  the file in the program Windows associates with it - unless one of rCommander's own
  [internal associations](#internal-associations) takes the file first.
- **Enter on a zip, 7z or tar archive** opens it like a folder; see [Archives](archives).
- **Ctrl+PgDn** opens only folders and archives, never starts a program.
- **Backspace** or **Ctrl+PgUp** goes up one level, **Ctrl+\\** to the root of the drive.
- **F2** or **Ctrl+R** reads the folder again, keeping cursor and selection where they can stay.
- A folder that cannot be read shows its message in the panel; the panel stays usable.

## Internal associations

rCommander can open files by type with programs of your choosing, ahead of
the system's associations. **File > Internal associations by file kind...** (or Settings, page
*Programs*, tab *Associations*, *Internal associations...*) lists the rules in the order they are tried; the first
whose mask matches counts.

- **A rule** has a **mask** as for Num+ (`*.log *.txt`, masks after `|` excluded), a description,
  a symbol, the command **open** - what Enter and a double-click run - and further named commands
  for the context menu, such as *view* or *print*.
- **A command** is a program with parameters, rows of rCommander's commands (also Total
  Commander's `cm_` names), or one of your own commands - the same fields as *User commands*. A
  program needs the file: `%1` (or `"%1"`) is the file, `%2` every marked file, or `%N`, `%S`,
  `%L` as for user commands.
  Nothing is added by itself, so a program without one of them cannot be saved.
- **Ctrl+Up** and **Ctrl+Down** move the rule at the cursor; **Insert** makes a new one, **Delete**
  or **F8** removes it, **Enter** saves. **Close** drops what was not saved.
- **An archive** (zip, 7z, tar ...) is taken only by a mask that names its extension, such as
  `*.zip`; with `*` or `*.*` it still opens like a folder. Folders are never associated.
- **F3 and F4** do not use the internal associations: they stay with Lister
  or your viewer and your editor.

Settings, page *Programs*, tab *Associations*: *Use the internal associations* (on) switches them off and on; *Load
extra commands from all matching types* (off) adds the named commands of every matching rule to
the context menu, not only the first's. Only you change these settings; an agent over MCP can
read them, and its *file_open* follows them as Enter does - a rule that starts as administrator or
asks for its parameters is yours to run.

## Coming back from another program

When you switch to rCommander from another program, both panels read their folder again if it
is on this computer (WSL included): a file you just saved elsewhere is there, and the cursor, the
selection and the scroll position stay. Moving between rCommander's own windows reads nothing
again. Server panels and archives are never read again this way; network drives and shares only with
*Also network drives and shares* on. Both switches are on the *Folders* page of the settings, tab *Refresh*
(*Read the panels again on return to the window*).

## File watcher

With *Read the panels again when their folder changes* (Settings, page *Folders*, tab *Refresh*; off by
default) the folders the two panels show are watched: a file another
program creates, deletes or renames appears within about a second, and the cursor and the
selection stay. The command palette's *Switch the file watcher on or off* toggles it; it has no
key at first.

- Only folders on this computer are watched; a WSL folder, or one the system does not report on,
  is looked at once a second instead. Server panels and archives are never watched.
- Many changes at once - a build, an unpacked archive - read the panel at most about once a
  second, more rarely when the folder is large. A folder that is deleted leaves the panel in the
  nearest folder above it.
- *Also when size, date or attributes change* (off) reads the panel when a file only grows or
  gets a new date - off by default, since a download in progress would read the panel over and
  over.
- *Also network drives and shares* (off) watches those too; some servers keep a connection open
  for each watched folder or stop reporting without notice.
- *Drives never watched* (`panels.watch_exclude`, empty) names drives whose folders are not
  watched at all, not even looked at once a second: drive
  letters such as `DE`, and `\` for every network path (`\\server\share`), which includes a WSL
  distribution's `\\wsl.localhost\...`. Letters are taken in either case and kept once; spaces,
  commas and semicolons between them are dropped, any other character is refused. A panel on such
  a drive is read as with the watcher off.
- *Read while another program is in front* (on); off, a change is only noted, and the panel is
  read once when you come back.
- With the watcher on, coming back to the window skips a panel whose folder did not change.

A local or WSL terminal also reads the panels again when its shell is back at its prompt after a
command, so a file the command made appears - without the watcher too; see
[Terminal](terminal#settings) (*Read the panels again when a terminal command ends*).

## Hidden and system files

Hidden files (the hidden or system attribute on Windows, a leading dot elsewhere) are hidden by
default. The status line has a switch, *Hidden files: hidden* / *shown*;
it applies to both panels and is kept across restarts. There is no default key for it
(Ctrl+H stays free). Shown, a hidden or system file or folder has its icon faded with a red **!**
over it (*Mark hidden and system files with !*, Settings, page *File lists*, tab *Rows*).

## Git status

In a folder inside a git repository, the file list can show what git says about each entry, as
VS Code's explorer does.

- A letter at the right of a file's name: **M** changed, **A** added, **U** untracked (new),
  **R** renamed, **C** a conflict to resolve. The letter is coloured; the name keeps the colour
  of its file-type rule.
- A dot after a folder that has changes below it, in the colour of the most important one
  (conflict, changed, added, renamed, untracked).
- Files and folders git ignores (`.gitignore`) are dimmed.
- The panel's status line shows the branch with the commits ahead of (↑) and behind (↓) its
  upstream, or `HEAD` and the commit when it is detached; the whole name is in a tooltip. Files
  deleted from the folder are counted there, since they are no longer listed.
- A column set can show a **Git** column with the status as a word.

The marks follow about a third of a second after a panel shows a folder: when you open it,
press F2 or Ctrl+R, after a copy or a move, and when you come back to the window. The list never
waits for git; until git answers it shows no marks.

**Switching it on.** *Git status in the file lists* (Settings, page *File lists*, tab *Rows*) is **off** by
default: rCommander starts no git process until you choose *Local drives* (fixed and removable
drives and WSL distributions) or *Also network drives* (network drives and shares too). Only you
can switch it on - an agent over MCP cannot, and an agent's navigation starts git only where you
did. *Dim the files git ignores* and *Git branch in the status line* switch those parts off. Server
panels, archives and portable devices never show git marks.

**Which git.** The first `git` in the folders of `PATH` (absolute folders only, never the panel's
folder), on Windows then Git for Windows in `Program Files`; *Git program* (page *Programs*)
names another one - also only yours to change. git 2.36 or newer is needed; an older one shows
no marks. In a folder on a WSL distribution's share, the distribution's own `/usr/bin/git` runs,
and only while the distribution is running: rCommander never starts it for this. Without git
there are simply no marks.

**Safety.** rCommander looks for `.git` itself, so outside a repository no process starts. A
repository's own configuration could otherwise make `git status` run programs - an unpacked
archive or a clone may carry such a configuration - so git runs hardened: no fsmonitor, every
filter driver switched off, no index written, at most 5 seconds and 16 MiB of output. A
repository owned by another user (git's `safe.directory`) shows nothing.

**Git LFS.** Because filter drivers are switched off, an LFS file whose time stamp changed may
show as changed (**M**) although its content did not. `git status` in a terminal shows the truth.

## Drive bar

Above each panel sits a drive bar; the button at its end switches to one bar above both panels
and back, and the choice is kept. When a bar is too narrow for every drive, it shows the drives
that fit, in their order, and ends with **»**, which lists exactly the ones left out, in the same
order. Every menu of the bar opens right under the button you click, kept inside the window.
From the keyboard, Alt+F1 and Alt+F2 open the same menu; Shift+F10 or the Menu key in it open the
context menu of the drive under the cursor, as a right click on the drive does.

- **Drives:** every drive letter with a symbol for its kind - fixed, removable, network, CD/DVD,
  RAM disk. A click shows the drive in that panel (with one shared bar: in the active panel). The
  panel's current drive is filled.
- **WSL:** the WSL distributions installed on this machine; a click opens
  `\\wsl.localhost\<distro>\`.
- **Servers:** the connections marked *Show in the drive bar* in the connection manager (by
  default those at the top level of the tree) and the quick connections open now (Ctrl+N), each a
  button of its own; each folder with the star (by default those at the top of the tree) is one
  button that lists only its servers, a subfolder's indented under its name. A click on a server shows it in that panel
  ([server panels](#server-panels)).
- **Devices:** phones, tablets and cameras on USB (MTP) under their own name, with a phone
  symbol; on Windows through Windows Portable Devices, on Linux through gvfs (GNOME, KDE). Their
  storages ("Internal storage", "SD card") are the top folders. On an Android phone choose *File
  transfer* in its USB notification first; a locked phone shows a hint instead of an empty
  list. Files copy both ways (F5, F6), folders are made (F7) and deleted (F8) where the device
  allows it; what it does not allow is refused before anything starts. A copy to the device
  shows its real progress while the file goes over, and cancelling it leaves nothing on the
  device. On Windows a folder on a device is written `device://<device name>/<path>` (for example
  `device://Pixel 8/Internal storage/Download`) in the path bar, the path prompt and the copy
  dialog, so a copy keeps the device as its target; you can type it too. Two devices of the same
  name are told apart by the device's id instead of its name.
  A device does one thing at a time. On Windows, while a copy or move onto it runs, a panel showing the
  device says so in its status line with the file at work and the progress, and its list stays
  as it was. Ctrl+R there says that the device is busy instead of waiting, and copying a file
  that is being transferred right now says so instead of asking whether to overwrite it. When
  the transfer has finished, both panels are read again and the new files appear. Settings >
  Folders > Drives > *Say when a transfer to a portable device is running* turns this off.
  Devices appear and disappear within a few seconds of plugging them in; Settings > Folders > Drives >
  *Show portable devices in the drive bar* turns them off. Not on macOS.
- **The drive line** under the bar stands out from the window; the active panel's is tinted in
  your accent colour. It shows the panel's drive (a click opens the drive menu), the volume name in
  brackets - for a server its name, for WSL the distribution - and the free space, for example
  *[System] 42 GiB free of 476 GiB*; the tooltip of a drive button says the same. At its right end
  **\\** goes to the root of the drive and **..** one folder up, as Ctrl+\\ and Backspace do; both
  are greyed out at the root. In a narrow panel the name and the free space are shortened in the
  middle, and the whole line shows when you point at it. *Settings > File lists > Layout* switches the
  volume name and the two buttons off.
- **Alt+F1 / Alt+F2** open the drive menu of the left / right panel: arrows, Home and End move,
  Enter or a drive's letter chooses, Esc closes.
- **Network drives:** *Map network drive...* - in the drive menu under the drives, on a right
  click on a drive, or in the command palette - asks for the folder `\\server\share`, a free
  letter and *Reconnect at sign-in*; Windows itself asks for the user name and password and keeps
  them, rCommander never sees them. *Disconnect network drive...* in the same places disconnects
  one; if files on it are open, rCommander asks whether to disconnect anyway. A network drive's
  button and tooltip show the share it is mapped to. There is no key of its own. A drive Windows
  remembers from the last sign-in is in the bar too and connects when you open it, as in the
  Explorer; Windows asks for the password if it does not have it.
- **Network drives on macOS:** *Map network drive...* takes `smb://server/share` (or
  `\\server\share`) and has no letter: macOS asks for the user name and password in its own
  dialog and can keep them in the keychain, rCommander never sees them. The share is mounted under
  `/Volumes` and appears in the drive bar; *Disconnect network drive...* unmounts it, and
  *Disconnect anyway* does so even while files on it are open. Mounted SMB, AFP, NFS and WebDAV
  volumes show as network drives with their address. Linux has no network drive commands.
- **Back where you were:** changing to a drive the other panel shows opens the other panel's
  folder: with the left panel in `D:\test`, `d:` in the command line or
  *D:* in the right panel's drive bar or drive menu opens `D:\test` on the right too. Otherwise
  the panel returns to the folder it last showed on that drive, else the drive's root. Changing to
  the drive the panel is already on by the drive bar or drive menu leaves it where it is; a drive
  letter in the command line opens the other panel's folder then too (with the right panel in
  `D:\` and the left in `D:\x\y`, `d:` on the right opens `D:\x\y`) - turn off *A drive letter in
  the command line (such as d:) follows the other panel on the same drive too* to leave it there
  as well. Turn off *A drive change goes to the
  other panel's folder* (Settings, page *Folders*, tab *Drives*; on by default) to go by the panel's own memory
  only. WSL distributions and servers count as drives here too.
- **No waiting for slow drives.** Volume names and free space are asked in the background with a
  two-second limit; an empty CD drive or a disconnected network drive shows *Not ready* instead
  of freezing the window. Network drives are asked only when you open them, so a sleeping share
  is not woken. New drives (a USB stick) appear within a few seconds.
- **A drive or share that stops answering.** Every call on this computer's drives and shares has
  a time limit: opening a folder, a file or its details waits at most 20 seconds for the first
  answer, and a large folder then has five minutes to list itself. When the limit runs out
  rCommander says *The drive or share did not answer in time*; the window stays usable all
  along. Press **Escape** while a folder keeps the panel waiting (after half a second) to stop
  the wait at once; the panel stays where it was. A share that stops answering in the middle of
  a copy counts as a lost connection: the copy keeps the part it wrote and waits in the queue as
  resumable.


## Tabs

Each panel can hold several folder tabs. The tab row appears above the
panel as soon as it has two tabs. The active tab is joined to its list, in the list's colour;
the others are dimmed. A long folder name is shortened in the middle, and only then is the full
path its tooltip.

| Key | Action |
| --- | --- |
| Ctrl+T | Open the panel's folder in a new tab |
| Ctrl+Up | Open the folder under the cursor in a new tab |
| Ctrl+Shift+Up | Open the folder under the cursor in a new tab of the other panel |
| Ctrl+W | Close the tab (the last one stays) |
| Ctrl+Tab / Ctrl+Shift+Tab | Next / previous tab |
| Ctrl+Shift+A | The list of all the panel's tabs, also those behind `»` and also with one tab; Ctrl+Up / Ctrl+Down there move the tab under the cursor |

- **Reorder by dragging:** drag a tab along its row and let go where the accent mark shows; a
  plain click still selects it, Escape or leaving the row cancels. Locked tabs move too, and the
  order is kept across restarts (Settings, page *Folders*, tab *Start and tabs*: *Drag tabs to reorder them*).
- **A tab's menu** (right click) shows each entry's key, as Windows menus do - *Close tab*
  Ctrl+W; so do the file list's own menu and the queue's (Settings, page *Keyboard*, tab *Keys*, can hide the
  keys).
- **Too many tabs for the row:** a tab is never cut in half. The row shows the tabs that fit
  (always including the active one) and ends with **»**, which lists every tab of the panel with
  its full path; choose one with the arrows and Enter, or a click.

- **With the mouse:** a click shows a tab, a middle click closes it, a right click opens its menu:
  *Lock tab*, *Copy tab to the other panel*, *Rename tab...*, *Close tab*, *Close all tabs*.
- **Rename tab...** gives the tab a name of its own (*Tab name:*, at most 64 characters); it stays
  as the tab moves to other folders, survives a restart and goes with workspaces. An empty name
  shows the folder's name again.
- **Close all tabs** (also in **Commands** and the palette; no key at first, set one under
  Settings, page *Keyboard*, tab *Shortcuts*) closes every tab of the panel but the active one, after asking
  whether the locked tabs close too. *Ask before closing all tabs* (Settings, page *Folders*, tab *Start and tabs*)
  off closes the unlocked ones at once.
- **With the keyboard:** in the list of tabs (Ctrl+Shift+A) the arrows or a tab's first letter
  choose, Enter shows the tab, Delete closes it, and Shift+F10 or the Menu key open its menu.
- **A locked tab** shows `*` before its title and keeps its folder: opening another folder from it
  opens a new tab instead.
- Each tab keeps its own folder, sort order, view and cursor - and its own terminals: a click on
  a tab shows its files or its shell (see [Terminal](terminal#terminals-in-folder-tabs)). Closing
  a tab, or *Close all tabs*, ends the terminals of the tabs it closes.
- **Tabs come back after a restart**, locked ones included. A tab whose folder no longer exists
  opens the nearest folder above it, and the status bar says so. The tabs' folders are looked
  for all at once, so tabs on a share that does not answer hold the start up by 2 seconds at
  most.

### Tabs after a restart

- **On a plugin's drive** a tab opens in its folder again. A plugin that does not answer within
  2 seconds leaves its tabs *Not connected yet*.
- **On a connection** (SFTP, FTP or a plugin's) a tab keeps its name, lock, sort order and view and says
  *Not connected yet*. Select the tab, press Enter or click in the panel to connect. Until then
  rCommander contacts no server and asks for no password.

## Folder history

Each tab remembers the last 50 folders it showed.

- **Alt+Left / Alt+Right** go back and forward.
- **Alt+Down** lists the tab's folders; choose one with the arrows and Enter. Typing filters the
  list by part of a path (`*` and `?` work); Backspace takes a letter back, Escape clears the
  filter first.
- Below the history, *Most visited folders* lists the folders you open most, with their count.
  *Most visited folders in the history list* (Settings, page *Folders*, tab *Start and tabs*; 10) sets how many; the
  counts halve every 30 days, and 0 shows none and counts nothing.

## Directory hotlist

**Ctrl+D** opens the hotlist, your list of favourite folders: choose one to go there, *Add current
folder* adds the panel's folder, *Configure...* opens the *Directory hotlist* dialog. There you
rename, reorder (*Up*, *Down*), delete and group entries into hotlist folders (*New hotlist
folder*, *Move to*); an entry can also name a *Folder for the other panel*, which the other panel
opens at the same time.

The hotlist and the folder tabs of Total Commander can be imported; see
[Import from Total Commander](connections#import-from-total-commander).

## Swapping and sending folders

| Key | Action |
| --- | --- |
| Ctrl+U | Swap the folders of the two panels; each panel keeps its terminal |
| Ctrl+Shift+U | Swap the panels' whole tab rows, each tab with its terminals |
| Ctrl+Left / Ctrl+Right | Show the folder under the cursor (or the active panel's folder) in the left / right panel |

## File operations

The **function-key bar** at the bottom of the window shows what F3 to F8 do; hold Shift, Ctrl or
Alt and it shows what they do with that key. A click on a button does what the key does. Settings,
page *Appearance*, tab *Bars*, hides the bar (*Show the function-key bar*); the keys work either way.

| Key | Action |
| --- | --- |
| F3 | View the file under the cursor: rCommander's own viewer, or the external viewer set in Settings (see [Tools](tools#lister-f3)); with files marked, Lister steps through those |
| Alt+F3 | View with the other viewer: Lister when an external viewer is set, else the program Windows associates with the file |
| Shift+F3 | View only the file under the cursor, even with files marked |
| F4 | Edit in your editor (Settings, page *Programs*, tab *Programs*; Notepad when empty) |
| Shift+F4 | New text file: asks for a name, creates the file and opens it in the editor |
| F5 | Copy to the other panel |
| Shift+F5 | Copy here: the file beside itself under a new name |
| F6 | Move to the other panel |
| Shift+F6 | Rename in the list; changing only the case of a name works too |
| F7 | New folder; several levels at once, such as `a\b\c`, and the cursor lands on the new one. The name under the cursor is offered, selected, so typing replaces it; a file's name comes without its extension (`README.md` offers `README`), a folder's whole. Switch that off with *F7 offers the name under the cursor*, or keep the extension with *F7 leaves out a file's extension* (Settings, page *Transfers*, tab *Copying*) |
| F8, Del | Move to the recycle bin, after a question |
| Shift+F8, Shift+Del | Delete permanently, after a warning that this cannot be undone |

**Where there is no recycle bin** - an SFTP or FTP server, a network share or drive, a WSL folder -
F8 and Del delete nothing and say that there is no recycle bin; Shift+F8 deletes permanently. With
*Delete permanently where there is no recycle bin* switched on (Settings, page *Transfers*, tab *Copying*), F8 and
Del there ask the Shift+F8 question instead - it asks to delete them permanently - and deletes
them after OK. Off by default.

**The copy and move dialog** shows the target, which you can edit: a relative path counts from the
source folder; a folder means *into it*, and for a single entry a new name copies or moves it under
that name. *If a file exists at the target* presets the answer (*Ask*, *Overwrite all*, *Skip
all*, *Overwrite older*, *Rename all*), *Verify each file after copying* reads each copy back, and
*Keep time stamps and permissions* (on) keeps each file's modification time, and its Unix rights
between two Unix sides.
A file or folder moved onto itself - the same place reached through a second connection, a link or
another drive letter - stays where it is, and the job names it instead.
**OK** runs the job at once in a small progress window with *Pause*, *Cancel* and *Background*
(F2 or Esc) - also while queued jobs write to the same place; it never waits in the queue, but the
[queue window](#queue-window) lists it as *Runs at once*. **F2** in the
dialog puts the job into the queue: the dialog closes and the job waits
behind the others going to the same place. The delete dialogs (F8, Del, Shift+F8, Shift+Del) have
F2 too. A new folder (F7), packing and unpacking, checksums, splitting and combining files,
synchronizing folders and multi-rename start at once as well, even while a copy writes to the same
drive; to queue packing, checksums, sync and multi-rename instead, switch off *Packing, checksums,
sync and multi-rename run at once* (Settings, page *Transfers*, tab *Queue*).

**The progress window** has two bars. *File* is the file being copied,
its name above the bar and how much of it is done at the right; it starts again with each file
and, for a copy that continues an interrupted one, where the earlier copy stopped. *Total* is the
whole operation - all the files and folders you selected, the ones already done included - with
the time since it started beside it, and the files and bytes done, the speed and the time left
under it. Speed and time left are those of the whole operation, not of the file at work: copying
1000 files, you see how long all of them will take. While a part of the selection has not been
counted yet, the time left reads *about ... left*. Once a second queue list exists, *Queue list for F2* picks the list, and F2 remembers the
choice.

**Background jobs** collect in a bar under the panels; you keep working. Click the bar's count to
open or fold it. The bar is a preview of the [queue window](#queue-window): open, it lists the
window's first five jobs in the window's order, each with *Pause* and *Cancel*, and *N more in the
queue* counts what the window lists beyond them (Settings, page *Transfers*, tab *Queue*: *Jobs listed under
the panels*). The job in the progress window is not repeated in the bar. On the bar itself,
*Pause all* (or *Resume all*) and *Cancel all* act on every job of the bar, *Show* brings the
first of your own jobs back into the progress window, and *Queue* opens the queue window. Jobs that write to different places run side by side; jobs to the same place
(the same drive or server) run one after the other, in the order of the queue. The jobs of one
operation confirmed with OK run one after the other: a waiting one you cancel is gone at once, a
paused one lets the next go first.

**Large files go through the operating system's copy.** A file of 1 MiB or more copied or moved
between two places on this computer's drives and shares goes through the system's own copy: on
Windows, within one network share the server then copies the file itself and your network stays
nearly idle; on Linux, Btrfs and XFS can share the data instead of writing it again. Progress,
*Pause*, *Cancel*, the answers for existing files, time stamps, attributes and the download mark
work as before. *Verify each file after copying*, a copy that continues an interrupted one and
macOS keep rCommander's own copy, which also takes over when the system's copy fails.

**The download mark stays** (Windows). A file you downloaded carries the mark a browser gives a
download (the *Mark of the Web*), so SmartScreen asks before it runs and Office opens it in
Protected View. A copy or move onto this computer's drives keeps that mark; a file copied from an
SFTP or FTP server gets the Internet zone with the server named as its origin; files from a
portable device get none, as in Explorer. A drive that cannot hold the mark (FAT, exFAT) gets
the files without it; the job lists one note, *Copied, but without the mark that it came from
the internet*, and still finishes. Unpacking does the same; see [Archives](archives#unpacking).

**Links to folders** - a symbolic link or a junction to a folder - are copied and moved this way:
a move within one drive renames the link itself; its target stays where it is.
To another drive or a server, *Links to folders* (Settings, page *Transfers*, tab *Copying*) decides: *Copy the
folder's contents* (the default) brings the folder it leads to as a plain folder, and a move then
removes only the link, once everything below it has arrived - never the folder it leads to;
*Copy the link* makes the link anew at the target, leading where it led (where the target can
hold no links, the error says so); *Skip* passes it over and counts it as skipped. A link that
leads back into a folder on its own path is not followed, so a copy never runs without end.
Broken links and special files are not copied.

**Copying or moving under new names (a mask).** A `*` or `?` in the last
part of the F5 or F6 target renames every entry on the way. F5 and F6 offer
`<other folder>\*.*` with the cursor before the mask, so typing a mask is quick; **Shift+F5** on
several selected entries offers `*.*` to copy them beside themselves, and **Shift+F6** on two or
more opens a rename dialog with `*.*` (*Shift+F6 on several selected items opens a dialog*,
Settings, page *Transfers*, tab *Copying*, on; off keeps the editor in the list). Name and extension are worked
on apart, split at the last dot:

| In the mask | Writes |
| --- | --- |
| a letter | that letter |
| `?` | the old name's character at this place |
| `*` | the rest of the old name from this place |
| `**` | the whole old name (or extension), wherever it stands |
| `*?` | nothing, and starts again at the old name's first character |

So with `test.txt`: `*.bak` gives `test.bak`, `h?.txt` gives `he.txt`, `F*Rest.*` gives
`FestRest.txt` and `start_**_rest.*` gives `start_test_rest.txt`. Every new name is worked out
before anything is copied, and the whole operation is refused - nothing moves - when two entries
would get the same name, a name is one the file system refuses, a copy beside itself keeps its
name, a rename changes nothing, or one entry would take another's old name (*Multi-rename*,
Ctrl+M, orders such chains). A mask into an archive, or a wildcard in a folder part of the target,
is refused too. An answer *for all* in the conflict dialog holds for every entry. An assistant
passes a mask over MCP (`rename_mask` of `ops_copy` and `ops_move`).

**When a target exists**, a dialog shows both files (*New*, *Existing*) and offers *Overwrite*,
*Overwrite all*, *Skip*, *Skip all*, *Overwrite all older*, *Copy all larger*, *Copy all smaller*,
*Rename*, *Rename all*, *Rename the existing one* and *Rename to* with an editable name. **When a
file fails**, you choose *Retry*, *Skip*, *Skip all* or *Cancel*. In a window of its own the question
opens with the keyboard on *Skip*, for a failing file on *Retry*; Tab goes through its answers.

Afterwards both panels are read again and the copied files are unselected; F6 unselects what it
moves as soon as it starts.

## Queue window

**Ctrl+Shift+Q**, or *Queue* on the background bar, opens the queue window: every job with its
kind, source and target, the place it writes to, its state (*Waiting*, *Counting*, *Running*,
*Waiting for an answer*, *Done*, *Cancelled*, *Failed*) and its progress. A running job has an
accent stripe at its left and its state in the accent colour. Under it you see the file it is on,
under the job's own path, and at the right edge how much is done, the speed and the time left.
With more than one job running, the line under the list shows how many run and their speed
together (Settings page *Transfers*, tab *Queue*, *Show the speed of all running jobs together*, on). The
column of the place a job writes to - *Local*, a server or share by its name, or *Runs at once* -
is left out while every job listed shares one (*Leave out the lane column while all jobs share
one lane*, on). New jobs join while the queue runs.

**Jobs run at once** - copies, moves and deletes confirmed with OK rather than F2, new folders,
packing, unpacking, checksums, sync and multi-rename - stand at the
top of the default list as a group of their own, marked *Runs at once* where other jobs show the
place they write to; finished, they go with the finished jobs. You pause, resume and cancel them
like any other job, also with *Pause all* and *Cancel all*. They wait for nobody, so they cannot
be moved up or down, put into another list or saved with a list: those menu entries are dimmed
for them. Settings page *Transfers*, tab *Queue*, *Show jobs that run at once in the queue* (on), switches the
group off: the window then lists only the jobs queued with F2, while the bar under the panels
still shows every job and its last line says *N more in the background*.

The queue window is a window of its own: move it, resize it, leave it open and work on in the main
window - its keys go to the panels while the queue window does not have the keyboard. It stays
above the main window, minimizes with it and opens where you left it. **Ctrl+Shift+Q** brings it
to the front; **Escape**, **F10** or its X close it, and the queue runs on. When a job asks a
question while the queue window has the keyboard, the main window comes to the front, where the
question is. Settings page
*Transfers*, *Queue in a window of its own*, switches this off: the queue then opens over the main
window as before.

**One job per file or folder:** copying, moving or deleting several selected files and folders
makes each of them a job of its own, side by side and in the order selected (in the queue with
F2), so each can be paused, moved, cancelled or removed on its own. They still belong together: an answer
*for all* (*Overwrite all*, *Skip all*, ...) holds for every one of them, *Cancel* in a question or
in the progress window stops all of them, and the progress window stays open from the first to
the last. Settings page *Transfers*, tab *Queue*, *One queue job per file or folder*, switches this off: the
whole selection is then one job, as before.

**Several jobs at once:** select jobs as in the Explorer - a click selects one,
**Ctrl+click** adds or takes away one, **Shift+click** selects the range from the job clicked
last; **Space** or **Insert** selects or unselects the job under the cursor and moves on,
**Shift+Up** / **Shift+Down** extend the selection, **Ctrl+A** selects all. The selected jobs are
shown in the selection colour, and the line under the list says how many there are. The keys and
buttons below work on all of them: they move up, down, to the front or to the end together and
keep their order, *Move to list* puts them into another list, *Pause* and *Resume* pause or
resume all of them - *Resume* shows while one of them is paused, and the resumed jobs then run one
after the other -, and **Delete** takes them off the queue. Waiting and finished jobs simply go; if one of them is already running, paused or partly
done, rCommander asks once, then cancels it exactly as a single cancel does. Jobs of one copy or
move (see below) can be moved or removed one by one - the others stay together.

A **right click** on a job, **Shift+F10** or the context-menu key open the queue's menu for the
selection: *Move up*, *Move down*, *Move to the front*, *Move to the end*, *Move to* another list,
*Move to a new list...* (asks for the name; the new list waits until you start it), *Remove*,
*Select all*, *Clear this list* and *Clear all lists*. Clearing takes every job off, finished or
not; when some have not finished, one question says how many, and running ones are cancelled.

| Key | Action |
| --- | --- |
| Up / Down | Move the cursor; the selection stays |
| Shift+Up / Shift+Down | Extend the selection |
| Space / Insert | Select or unselect the job and go to the next |
| Ctrl+A | Select all jobs of the list |
| Ctrl+Up / Ctrl+Down | Move the selected waiting jobs up or down |
| Ctrl+Home / Ctrl+End | Move the selected waiting jobs to the front (they start next) or to the end |
| P | Resume the selected paused jobs (also an *Interrupted* transfer), or pause the selected jobs when none is paused |
| Delete | Take the selected jobs off; asks first when one of them is running or partly done (the file being written is removed) |
| Enter | Answer the job's question, such as a conflict |
| Shift+F10, context-menu key | The queue's menu |
| Escape | Close the menu, or the window; the jobs go on |

A transfer whose connection broke and whose retries are used up waits as *Interrupted - resume
or cancel*; such jobs are kept when rCommander quits and come back paused after the next start
(see [resume](connections#transfers)). The buttons do the same, plus one button for the whole
queue - *Pause all* while a job runs or waits, *Resume all* once everything is paused - and
*Remove finished*.

**Queue lists:** besides the default list you can keep named lists - *New*, *Rename*, *Delete*
(its jobs move to the default list), *Start* / *Stop*, *Move to list*. A new or loaded list waits
until you start it; lists that write to the same drive or server share its turn and limits.
*Save* keeps a list's copies and moves (sources, target, options - never a password) and *Load*
brings it back, waiting; *Delete saved list* asks first, and *Load at start* (set when saving)
loads it after the next start - a notice says how many. A running job keeps
its place; a paused waiting job lets the ones behind it go first.

## Drag and drop and the clipboard

- **Between the panels:** drag files onto the other panel and the copy dialog (F5) opens for
  them; hold Shift when you let go for the move dialog (F6). A selected entry drags the whole
  selection, an unselected one only itself.
- **Out of rCommander** (Windows): drag files to the Explorer, the desktop, a mail or a browser's
  upload; the program you drop on decides whether it copies or moves. The drag shows Windows'
  drag image and cursor from the start, and you can switch windows with Alt+Tab while dragging
  and drop there. Over rCommander's own window the cursor always shows
  copy; Shift when you let go still opens the move dialog.
- **Into rCommander:** files dropped from the Explorer onto a panel are copied into its folder,
  moved with Shift, through the background queue with progress and conflict questions.
- **Ctrl+C / Ctrl+X** put the selected files on the clipboard as the Explorer does; **Ctrl+V**
  pastes files copied or cut in the Explorer into the active panel.
- **Files on a server or in an archive** are downloaded to a temporary folder first (a question
  above 256 MiB) and then leave as local files; the other panel must show a local folder for that.
  Ctrl+X does not work for them. The temporary copies are deleted when rCommander closes.
- Dropped or pasted paths that are not plain full paths (with `.` or `..` parts, devices,
  streams) are refused.

## Command line

The command line under the panels shows the active panel's folder as its prompt. **Letters you
type over a panel go into it**.

- **Enter** runs the line in the active panel's folder. `cd <folder>`, `cd ..`, `cd..`, `chdir`,
  `cd /d <path>` and a drive such as `d:` move the panel without starting anything (`d:` opens
  the other panel's folder when that panel is on `D:`, see [Drive bar](#drive-bar));
  `cd %LOCALAPPDATA%\Temp` fills in the folder variables as the path bar does. Any other line
  opens a console window (on Windows through `cmd`); **Shift+Enter** keeps that window open
  afterwards. **Esc** clears the line.
- **`*` in front of the line** starts it as administrator on Windows (`*cmd` opens an
  administrator console in the panel's folder) after Windows' own question; on Linux and macOS it
  starts nothing. See [User commands and the Start menu](commands#starting-as-administrator).
- **Ctrl+Enter** adds the name under the cursor, **Ctrl+Shift+Enter** its full path, **Ctrl+P** the
  panel's folder - each in quotes when it needs them.
- **History:** the last 30 lines are kept across restarts. Up and Down walk them while the line has
  the keyboard (after a click into it, or typing); **Alt+F8** lists them.
- The command line works in local folders; in an archive it is switched off and says so. On a
  [server panel](#server-panels) Enter opens *Run a command on <name>* with the line, to run it
  on the server (see [Connections](connections#running-a-command)); `cd` still moves the panel.

## Quick search and filter

- **Quick search:** Ctrl+Alt with letters (AltGr on a German keyboard works as well, for letters
  AltGr types nothing for) jumps to the first name that starts with them; Down and
  Up go to the next and previous match, Esc or any other key ends the search. `*` and `?` work as
  wildcards. Settings, page *Folders*, tab *Search and filters*, *Quick search starts with* can make it Alt with letters,
  or letters alone (then the command line takes text only after a click into it); two more
  switches match anywhere in a name and tell upper from lower case. With *Quick search hides what
  does not match* on, the quick search shows only the files and folders it finds, as the filter
  below does: Enter keeps that, Escape shows everything again.
- **Filter:** **Ctrl+S** filters the panel as you type: only matching entries show, the filter
  stays after Enter and shows in the path bar (*Filter: \*.txt*), and it goes when you leave the
  folder or press Esc. Entries it hides are unselected. **Ctrl+Shift+S** applies the last filter
  again.

### File filters

File filters show only some files and keep doing so in every folder:

| Key | Menu **View** | Shows |
| --- | --- | --- |
| Ctrl+F10 | *All files* | Every file again; also lifts the quick filter |
| Ctrl+F11 | *Programs* | Programs only: the extensions of *Programs (Ctrl+F11)* (Settings, page *Folders*, tab *Search and filters*; `exe com bat cmd pif` at first), and outside Windows also files with an execute bit |
| Ctrl+F12 | *User-defined filter...* | The files a mask matches, chosen in the *File filter* dialog |

A file filter hides files only, never folders, stays when you change folders and shows in the
path bar. Each tab keeps its own; off *Keep the file filter separately for each tab* (Settings,
page *Folders*, tab *Start and tabs*), the tabs of a panel share one. The tab keeps its filter across a restart.

The *File filter* dialog (Ctrl+F12) takes a mask - Up and Down bring back the masks you used
before - and lists your saved filters below it: a click or the arrows load one into the fields, a
double-click applies it at once. Give a name and press *Save* to keep the mask, *Rename* to rename
the chosen filter, *Delete* to remove it. *OK* shows the panel's files through the mask.

### Ignore list

The ignore list hides names and folders you never want to see - `Thumbs.db`, `*.bak`,
`%USERPROFILE%\AppData` - everywhere at once. Settings, page *Folders*, tab *Search and filters*: *Use the ignore list*
(off) and *Ignore list*, one entry per line; *Add selected* below it adds the active panel's
selected entries, or the one under the cursor (on this computer as a full path, elsewhere by
name):

- a name or a mask (`*.bak`) hides it in every folder;
- a path (`%USERPROFILE%\AppData`) hides that folder on this computer; `\Path` without a drive
  hides it on every drive;
- a `\` at the end applies to folders only.

**View > Ignore list** switches it on and off. While it is on, the entries never show in the file
lists, the flat views, the search and the folder sizes, and copies and moves leave them where
they are. Deleting a folder deletes what it holds, the ignored entries too; the delete question
(F8) says how many of them there are.

## Branch view

- **Ctrl+B** shows every file below the panel's folder in one flat list, each named by its path
  relative to the folder (`sub\file.txt`); folders are left out. **Ctrl+Shift+B** does the same for
  the selected folders and files only.
- The list fills in the background, follows the panel's sort order and hidden-files switch, and
  stops at 100,000 files.
- Copy, move, delete and open act on the real files.
- **Ctrl+B again** leaves the branch view into the folder of the entry under the cursor; **Ctrl+R**
  (or F2) returns to the folder the view was made from, read again; going to another folder ends it
  too.

The search dialog's *Feed to listbox* shows its hits the same way; see [Tools](tools#find-files).

## File icons

Every row shows an icon before its name. On Windows these are the icons Explorer shows -
per file type, and per file for programs, shortcuts and folders with their own icon. Generic file
and folder symbols stand in until they are loaded, and inside archives and on other systems.
Settings, page *File lists*, tab *Rows*, *File icons*: *Native*, *Generic* or *Off*.

## Context menu

A **right click** on a file, **Shift+F10** or the context-menu key opens the menu for the
selection - or, if the clicked entry is not selected, for that entry alone. On Windows in a local
folder it is Explorer's menu, with every shell extension, *Send to* and *Open with*, and
rCommander's own *Copy to...*, *Rename* and *rCommander properties* on top. A right click beside
the rows or on `..` opens the folder's menu (*New*, *Paste*). In archives, on other systems, and
where Windows has no menu for a path, rCommander shows its own: *Open*, *View*, *Edit*, *Copy
to...*, *Move to...*, *Rename*, *Delete*, *Properties*, *New folder*, *Refresh*.

When a file has an [internal association](#internal-associations), its commands head either menu,
each marked *(internal)*, such as *open (internal)* or *view (internal)*.

Both menus have **Copy name** and **Copy full path** for the clicked entry or the selection, one
line each. The full path is the one the panel shows: inside an archive the archive's path followed
by the path inside, on a server `sftp://<connection name>/<path>` or `ftp://<connection
name>/<path>`. Ctrl+Shift+C copies the full paths too.

## Properties, attributes and links

| Key | Action |
| --- | --- |
| Alt+Enter | *Properties* of the entry under the cursor or of the selection, with *Attributes* to change |
| Space | Select, and on a folder count its size into the size column |
| Alt+Shift+Enter | Count the sizes of all folders in the panel |
| Ctrl+L | *Occupied space* of the selection |
| Ctrl+Shift+F5 | *Create link* |
| Ctrl+Z | Edit the *Comment* of the entry under the cursor |
| Ctrl+Shift+C | Copy the full paths of the selection to the clipboard, one per line |

- **Properties** shows type and link target, size and *Size on disk*, *Created*, *Modified*,
  *Accessed*, the owner and mode on Linux and macOS, and the comment; several entries are summed.
  *Count sizes* counts folders.
- **Attributes** are changed in the same dialog:
  *Read-only*, *Hidden*, *System*, *Archive*, the Unix *Mode (octal)* and the times (*Now* fills
  in the current time). *Process subfolders* applies them down the folders, to *Files*,
  *Folders* or both.
- **Create link** makes a *Shortcut* (`.lnk`), a *Symbolic link*, a *Hard link* or a *Junction*.
  Kinds the file system cannot make are greyed out; a symbolic link needs Windows' Developer Mode
  or administrator rights, and the dialog says so and suggests a junction.
- **Folder sizes** are counted in the background; Esc stops. Hard links count once. With
  Alt+Shift+Enter in a folder of thousands of subfolders the sizes appear in quick batches.
  Sorted by size, counted folders take their place by their size as soon as their count
  lands; a folder not counted yet sorts as smaller than every counted one.
- **Comments** are kept in the folder's `descript.ion`, the file other file managers keep
  comments in too, so they all see the same comments. An empty comment removes it. Changing a comment changes only its own line:
  the file keeps its encoding (UTF-8, UTF-16 or an older code page such as OEM 850) and every
  other comment stays exactly as it was. A comment with a character the file's encoding has no
  place for - Cyrillic in a file from a Western code page, say - is refused with a message
  instead of the file being converted; a file of plain ASCII becomes UTF-8 for it.
- **Photos:** for a JPEG, PNG or WebP file with EXIF data, *Properties*
  also shows *Camera*, *Lens*, *Taken*, *Exposure*, *Dimensions* and *Position*. Only the EXIF
  block is read, never the whole picture.

All keys are listed in [Keyboard shortcuts](keyboard-shortcuts).

## Server panels

An SSH server opens in a panel over SFTP, an FTP or FTPS server over FTP - from the drive bar,
from the connection manager (Enter or *Open in panel*), from a quick connection (Ctrl+N, SSH only)
or typed into the path bar (see [Connections](connections#opening-a-server)). The panel then
works as on a local drive:

- **The path bar** reads `sftp://<connection name>/<path>` or `ftp://<connection name>/<path>`; Enter, Backspace, the `..` row,
  sorting, quick search, the filter and the views work as locally.
- **A *Rights* column** shows each entry's Unix rights as `ls -l` prints them, for example
  `drwxr-xr-x` or `-rw-r--r--` (on FTP when the server lists them). The *Owner* column, once
  switched on (see [Views](#views)), shows user and group as the SFTP server names them.
- **A very large folder shows its first entries at once**, as a local one does: while the rest
  arrives the status line reads *Reading the folder: … entries so far*, and new entries take their place in the sort
  order; the cursor and your selection stay where they are. Going to another folder stops the
  reading. If the connection breaks meanwhile, the entries that arrived stay and the status line
  says why.
- **Links** show as links; a link to a folder can be entered.
- **Copy and move (F5, F6)** between this machine and a server, both ways, and between two
  servers ([transfers](connections#transfers)). A file goes to a server under a temporary name (`<name>.rcpart`) and gets its own name
  only when it is complete, so a cancel or a lost connection never leaves half a file under that
  name, and a file it overwrites stays until the new one is there. A file someone else puts under that name
  during the transfer is never replaced: the copy says the target exists. A name too long for the
  added `.rcpart` gets a shortened temporary name. A move removes a source file
  only after its copy has the right size on the target. Two transfers per server run at once,
  four in all; the rest wait in the [queue](#queue-window) (settings page *Transfers*, tab *Queue*). A broken
  connection is retried and the file continues from its `.rcpart` part
  ([resume](connections#transfers)). A target with a drive or a share (`D:\`, `\\nas\share`)
  typed or offered in the dialog of a server panel is a place on this machine.
- **New folder (F7), rename and delete** work on the server through the background queue.
- **Ctrl+Ö / Ctrl+;** opens a [terminal on an SSH server](terminal#ssh-terminals), in the panel's
  folder.
- **The command line** runs a line on an SSH server in the *Run a command* dialog.
- **Ctrl+Shift+F** closes the server connection.
- **When the server fails** - no rights, a lost connection, no answer in time - the panel shows
  the message instead of the list; the next step connects again. Names a server must not send
  (with `/`, `\`, a control character, a drive such as `C:`, or `..`) are left out.

## Planned

- FTP's ASCII mode.
