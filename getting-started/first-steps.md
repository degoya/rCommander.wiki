# First steps

> **Pre-alpha.** Parts marked *planned* describe how rCommander is meant to work; the rest is in
> the current build.

## The window

- **Two panels** side by side. One is *active* (highlighted); Tab switches. Commands act on the
  active panel, and copy or move go from the active panel to the other one.
- **The drive bar** above each panel (or one above both): drive letters, WSL distributions and
  your saved servers; a click on an SSH server shows its files.
- **The path bar** above each list: click a part of the path to go there.
- **The menu bar** at the top: *File*, *Mark*, *Commands*, *Net*, *View*,
  *Configuration*, *Start* and *Help*, each entry with its key beside it. **Alt** highlights the bar and
  Alt with the underlined letter opens a menu (Alt+F opens *File*); the arrows, Enter and Escape
  work in it as in any Windows program. *Configuration* has the settings and **Database...** for
  [backup and restore](backup), *Net* the connections, *Start* your own
  [Start menu](commands). Alt with a letter belongs to the
  quick search when you set it to Alt+letters, and to the shell while a panel shows a terminal.
  rCommander draws the bar and its menus itself, in the theme's colours, on Windows and on Linux
  alike. On Windows, Settings > Appearance > Bars > *Menu bar style* > *Windows menu* brings back the
  Windows menu instead, which knows only light and one dark grey; Alt alone highlights that one,
  while with the drawn bar Alt alone does nothing. The Explorer's context menu stays a Windows
  menu, dark with the dark theme (Windows 10 1903 or later). While a screen reader runs and you
  never chose a style, the Windows menu is used, since it is the part of the window a screen
  reader can read; see [Accessibility](accessibility). Settings > Appearance > Bars > *Menu bar*
  hides the bar.
- **The button bar** under the menu bar: buttons that start programs, rCommander's commands or
  your own. See [Button bar](button-bar); the *View* menu shows or
  hides it and the other bars - the drive buttons, the command line, the status bar.
- **The status bar** at the bottom: news such as a finished backup, and the MCP server's address.
- **Tabs** above each panel: Ctrl+T opens the folder in a new tab, Ctrl+W closes it, Ctrl+Tab
  steps through them. See [Panels](panels#tabs).
- **The command line** below the panels runs a command in the active panel's folder; typing
  letters goes there.
- **The F-key bar** at the bottom: F3 View, F4 Edit, F5 Copy, F6 Move, F7 New folder, F8 Delete.
  It changes with Shift, Ctrl and Alt and runs a key on a click.
- **Dialogs** have their title and a close **X** at the top right. The X and **Escape** cancel the
  dialog - Escape works even while you type in one of its fields. Where a question waits inside
  a dialog, the first Escape answers the question; a running search stops first; a copy in
  progress goes to the background.
- **F10** does what Escape does in a dialog. With no dialog open it quits rCommander; while copies
  or other jobs still run or wait it asks first (Cancel is the default; the queue continues at
  the next start); the window's X and Alt+F4 ask the same. In a terminal panel F10 belongs to the
  shell. Settings > Keyboard > Keys > *F10* narrows it to closing dialogs or switches it off;
  Settings > Transfers > Copying > *Ask before quitting while transfers run* switches the question
  off.
- **Everything in a dialog works by keyboard**, as in any Windows dialog: Tab and Shift+Tab go
  round every field, checkbox, list and button, and the one that has the keyboard shows a frame
  around it. Enter presses that button - from a field or a checkbox, the dialog's main button;
  Space presses a button or ticks a checkbox; the arrows choose in a list, a drop-down or a group
  of options. Hold **Alt** and one letter of most buttons, checkboxes and field captions is
  underlined: Alt with that letter presses the button, ticks the checkbox or puts the keyboard
  into the field (without typing the letter); the letter alone does the same once a button or
  checkbox has the frame. This holds in the file operation dialogs and questions, the progress
  and queue windows, properties, pack and unpack, checksums, find files, compare and synchronize,
  the database dialogs, the connection manager and its imports, the login-script editor, quick
  connect, network drives, the hotlist editor and the settings - every row of the settings pages
  too (a long page such as *Folders* has more rows than letters, so its last rows have none), and
  on the Shortcuts tab, where every key goes to the recording while one is recorded. The main button (Enter) and Cancel
  (Escape) have no letter. Settings > Keyboard > Keys > *Always underline
  access keys* keeps the underline visible. The question
  of an AI agent (MCP) starts on Deny, and only a click allows a call.

## Moving around

- Arrow keys, Page Up/Down, Home and End move the cursor; Enter opens a folder or an archive;
  Backspace goes up one level.
- Alt+F1 and Alt+F2 open the drive menu of the left and right panel.
- Ctrl+F1 and Ctrl+F2 switch between the brief and the full view; Ctrl+F3 to Ctrl+F6 sort by name,
  extension, date and size.
- Ctrl+Alt with letters jumps to the first matching name (quick search); Ctrl+S filters the list
  as you type.
- Ctrl+D opens the directory hotlist, Alt+Left and Alt+Right move through the folder history.
- Ctrl+Shift+A lists the panel's tabs (in a terminal: its sessions). Shift+F10 or the Menu key
  open the context menu of the file under the cursor, in the drive menu that of a drive. In every
  menu the arrows and Enter work, and a letter takes the entry that starts with it.

Any key can be changed under **Settings > Keyboard > Shortcuts** (see [Settings](#settings)).
All keys are listed in [Keyboard shortcuts](keyboard-shortcuts), and Ctrl+Shift+P
finds any action by name.

## Selecting and copying

Ins or Space selects the file under the cursor, Num `+` and Num `-` select or unselect by a mask
such as `*.txt`, Num `*` inverts. F5 copies the selection (or the file under the cursor) to the
other panel, F6 moves it; a dialog shows the target and lets you change it. A copy shows its
progress and can go to the background; a conflict shows both files and asks what to do, also for
all the rest. F7 makes a folder, F8 or Delete moves to the recycle bin after a question, Shift+F8
deletes permanently. F2 in the copy dialog queues the job instead; Ctrl+Shift+Q shows the queue.
Files can also be dragged between the panels and to or from the Explorer. Details:
[Panels](panels#file-operations).

## The command palette

**Ctrl+Shift+P** opens the command palette: type part of an action's name or a key, choose with
the arrows, Enter runs it as its key would. It also lists the actions that have no key, the
settings and the database dialog - the quickest way to find something without the mouse.

## A terminal instead of files

Any panel can show a terminal instead of the file list — PowerShell, cmd or a WSL shell, starting
in the panel's folder. Ctrl+Ö (Ctrl+; on a US keyboard) switches the active panel to a terminal
and back; Ctrl+Shift+Ö (Ctrl+Shift+;) asks which shell to start. See [Terminal](terminal).

## Servers

Ctrl+F opens the connection manager, where you keep your SSH and FTP servers in folders; the ones
you mark appear in the drive bar. Enter on an SSH server shows its files over SFTP in the active
panel, *Terminal* opens a shell on it, and Ctrl+N connects to a server that is not saved. See
[Connections](connections).

## Settings

Choose **Configuration > Settings...** in the menu bar (or *Settings* in the command palette, which also lists every page and tab, such as
*Settings: Appearance > Bars*).
The settings open in a window of their own, with a title
bar and a close X: move it, resize it, and it opens where you left it next time. It has its own
entry in Alt+Tab and the taskbar, and the main window waits while it is open. Several pages, with
**OK**, **Cancel** and **Apply**; Escape or the X cancel.

| Page | What you set |
| --- | --- |
| Appearance | Four tabs. *Window*: the *Language* - *Automatic* (Windows' language when rCommander has it, else English), English, Deutsch, Français or Español; it takes effect at the next start - and the theme - *Light*, *Dark* or *System*; *System* follows Windows' light or dark mode, also when you change it while rCommander runs; the accent colour is Windows' own unless a theme sets its own - and dialogs in windows of their own. *Bars*: the menu bar (on by default; every command keeps its key and its row in the command palette), the function-key bar, the button bars, the drive buttons, the command line and the status bar. *Fonts*: a font and a size (8-24) each for the file list, the terminal and the viewer, chosen from the installed fonts; *Monospaced fonts only* narrows the list, a sample line shows the choice, rows grow with the size, and a font that is no longer installed falls back to the default. *Themes*: a colour theme for the light and one for the dark mode, your own themes and their editor, `.rctheme` import and export - see [Themes](themes). |
| File lists | Four tabs. *Rows*: *Alternate row colours* (on by default), the file icons, how long names are shortened, the row height, the git marks and how names are sorted. *Columns*: the column sets, the column widths and the Owner column. *Layout*: the divider, the tree, the favorites and preview columns and the drive line. *Thumbnails*: the tiles' size and where their pictures come from. |
| Viewer | Two tabs. *Display*: the Markdown preview, pictures and the text size. *Formats*: .nfo art, certificates and keys. |
| Keyboard | Two tabs. *Keys*: what F10 does and whether the underlined menu letters always show. *Shortcuts*: every key of rCommander in a table - search by name or by key, **Change key** (press the new one), **Add key** for a second key, **Remove key**, **Reset** one row or **Reset all**. Changed rows are marked; a key already in use asks before it moves; a punctuation key, an umlaut or an accent key you press is kept by where it sits, so it stays on that key when you switch the keyboard layout; keys the window needs itself (Tab, Escape, Alt with a letter, Ctrl+C/X/V and a few more) are locked, the reason in a tooltip. Your keys survive updates and go with the settings export; menus, context menus, the palette and the function-key bar show them at once. A terminal that is already open keeps its old keys until it is opened again. |
| Folders | The folder each panel starts in (empty: your home folder), how quick search starts and matches, and *Num+, Num- and Shift+F2 select folders too* (off by default). |
| Terminal | The default shell of a new terminal, and whether panel and terminal follow each other's folder. |
| Programs | The viewer (F3; empty: rCommander's own Lister) and the editor (F4; empty: Notepad). |
| Transfers | The copy buffer, how many copies and moves run at once per server and in all, how often a transfer tries again after a lost connection, and how long it first waits. |
| Plugins | Three tabs: *Installed* - install, the list of plugins and the selected one's details and own settings - and *Settings* and *Advanced* for all plugins. **Configuration > Plugins...** opens it directly. See [Plugins](plugins). |
| Import | *Import from Total Commander...*: the directory hotlist, the folder tabs, the list colours and font, and the FTP, FTPS and SFTP connections, with a preview before anything is imported. See [Connections](connections#import-from-total-commander). |
| Vault | After how many minutes without your use the vault locks (0: never); the longest time it stays unlocked at all (default 8 hours, 0: no limit); and whether it locks when Windows locks (Win+L) or goes to sleep (on by default). |
| Retention | How many rows and days the error log keeps; see [Database](database). |
| MCP server | The server on or off, its port, the access token (copy, new token) and the rights of the tools per kind. See [MCP server](mcp). |
| About | Two tabs. *About*: the logo, version, commit, build time and platform, the *Data folder* (marked *(portable)* in [portable mode](installation#portable-mode)), the addresses - a click opens one in your browser, the button beside it copies it, the author and the licence, the copyright holder and the note that rCommander comes without any warranty and may be passed on and changed under the GPL, version 3 or later; **Show licence** opens rCommander's own licence text; **Copy version info** puts the version line on the clipboard for a bug report. *Licences*: every crate rCommander is built from with its licence, with a filter; *Show licence texts* shows the full texts of the crates the filter matches, rCommander's own first. Every package also holds them all in the file `THIRD-PARTY-LICENSES`. The command palette opens it as *About rCommander*. |

Most pages have tabs: **Ctrl+Tab** and **Ctrl+Shift+Tab** switch them, or the arrows once the row of tabs has the focus. Each page comes back on the tab you chose last, also after a restart.

**Finding a setting:** type into *Search settings* above the page list (**Ctrl+F**): a word of its name, its help or its choices. Click a hit, or press Enter for the first one, and its page and tab open with the setting framed. **Esc** ends the search.

A field that takes a file or folder (start folders, viewer, editor) has **Browse...** beside it, which opens Windows' own file or folder dialog; typing the path still works.

Most changes take effect at once, the theme and fonts included; a setting that needs a restart says so. The
settings of the pages *Vault* and *MCP server* can only be changed here, never by an AI assistant.

## Start with a folder

`rcommander <folder or file>` opens the window with that folder in the active panel; a file is shown
in its folder with the cursor on it. `rcommander <left> <right>` shows the first path in the left
panel and the second in the right one:

```
rcommander "D:\Photos"
rcommander C:\Work Z:\Backup
```

The other tabs come back as usual. A `file://` address works too. A path that is named like a
subcommand (`mcp`, `backup`, `plugin`) or `help` is written `./mcp` or after `--`. A restart after
an update shows the folders you were in, not the ones from the command line.

On Windows this makes rCommander a target of a shortcut or of **Send to**:

- **A shortcut to a folder**: create a shortcut to `rcommander.exe` and add the folder to its
  *Target*, in quotes when it holds a space: `"C:\Program Files\rCommander\rcommander.exe" "D:\Photos"`.
- **Send to**: press Win+R, type `shell:sendto`, and put a shortcut to `rcommander.exe` there. *Send
  to* in the Explorer's context menu then opens the folder or the file in rCommander.
