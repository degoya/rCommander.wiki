# First steps

This page takes you once through rCommander, in about the order you will need things:

1. [Open a folder](#moving-around)
2. [Copy a file](#selecting-and-copying)
3. [Connect to a server](#servers)
4. [Show a terminal](#a-terminal-instead-of-files)
5. [Find help](#the-command-palette)

Not installed yet? See [Installation](installation). On a Mac, Cmd does what Ctrl does here.

## The window

![Two panels: on the left the active one with a blue frame and the cursor on the folder Documents, on the right a folder with two selected files, and below them the command line and the buttons F3 to F8](images/screenshots/panels-dark.png)

- **Two panels** show two folders. The one with the coloured frame is *active*: your keys work there. **Tab**
  switches to the other one.
- **The menu bar** at the top holds the commands, each with its key.
- **The button bar** below it starts programs and commands. You can
  [fill it yourself](button-bar).
- **The drive bar** shows your drives, your servers and WSL distributions, which are Linux systems inside Windows.
- **The tabs** above a panel keep several folders open. **Ctrl+T** opens a new one, **Ctrl+W** closes it and
  **Ctrl+Tab** goes to the next.
- **The path bar** above each list shows where you are. Click a part of the path to go there.
- **The command line** below the panels runs a command in the active panel's folder. Letters you type go
  there.
- **The buttons F3 to F8** at the bottom show what these keys do. They change while you hold Shift, Ctrl or
  Alt, and you can click them.
- **The status bar** below them shows news, such as a finished backup.

You can hide most of these bars under **Settings > Appearance > Bars**, and the button bar in the **View** menu too.

## Moving around

1. Press **Alt+F1** to choose a drive for the left panel, or **Alt+F2** for the right one. You can also click
   it in the drive bar.
2. Move the cursor, the highlighted row, with the arrow keys.
3. Press **Enter** to open a folder or an archive, or double-click it.
4. Press **Backspace** to go up one folder.

These keys save time in long lists:

| Key | What it does |
| --- | --- |
| Page Up, Page Down, Home, End | Jump through the list |
| Ctrl+Alt with letters | Jump to the first name that starts with them |
| Ctrl+S | Show only the names that match what you type |
| Ctrl+D | The [directory hotlist](panels#directory-hotlist), your favourite folders |
| Alt+Left, Alt+Right | Back and forward through the folders you visited |
| Ctrl+F1, Ctrl+F2 | Names only, or all columns |
| Ctrl+F3 to Ctrl+F6 | Sort by name, extension, date or size |
| Ctrl+Shift+A | List the panel's tabs |
| Shift+F10 or the Menu key | Context menu of the file under the cursor |

## Selecting and copying

1. Open the source folder in one panel and the target folder in the other.
2. In the source panel, press **Ins** or **Space** on each file you want. Without a selection, the file under
   the cursor is taken.
3. Press **F5** to copy or **F6** to move. The dialog shows the target, and you can change it.
4. Press **Enter**. If a file is already there, rCommander shows both and asks what to do.

To go on working during a long copy, click **Background**. **Ctrl+Shift+Q** shows the queue. You can also drag
files between the panels, and to or from the Explorer.

> **Shift+F8 and Shift+Del delete permanently.** F8 and Del move files to the recycle bin after a question. Servers,
> network drives, WSL folders and phones have none, and on Linux rCommander uses none. F8 and Del delete nothing
> there, and the question says so. See [Deleting](panels#deleting).

**F7** makes a new folder. **Num +** and **Num -** select or unselect by a pattern such as `*.txt`, and
**Num \*** inverts the selection. *Num* is the number pad. Without one, use the **Mark** menu. More is in
[Panels](panels#file-operations).

## Servers

1. Press **Ctrl+F** and click **New connection**.
2. Fill in *Name*, *Host* (the server's address) and *User*, and choose how to log in. For an FTP server, also
   change *Protocol*.
3. Click **Save**. For your first stored password, you choose a master password.
   **It cannot be recovered**, so remember it well.
4. Click **Open in panel**. The server's files appear in the active panel. For an FTP server, double-click it
   in the list instead.

The first time you open an SSH server, rCommander shows its *Fingerprint*, a short code that identifies it.
Choose **Trust and save** only if it matches the one from your provider or administrator. Then open the server
again.

For an SSH server you need only once, press **Ctrl+N**. Everything else is in [Connections](connections).

## A terminal instead of files

1. Press **Ctrl** with the key right of L: **Ctrl+Ö** or, on a US keyboard, **Ctrl+;**. The active panel becomes a
   terminal in its folder.
2. Type your commands. Almost every key now goes to the shell, the program that runs them.
3. Press the same key to get your files back. The terminal keeps running.

**Ctrl+Shift+Ö** (**Ctrl+Shift+;**) lets you choose the shell, for example PowerShell, cmd or WSL. For a shell
on a server, click **Terminal** in the connection manager. More is in [Terminal](terminal).

## The command palette

The command palette finds every command, also those without a key:

1. Press **Ctrl+Shift+P**.
2. Type part of a name or a key.
3. Choose with the arrow keys and press **Enter**.

It finds the pages of the settings too, such as *Settings: Appearance > Bars*. All keys are listed in
[Keyboard shortcuts](keyboard-shortcuts). This handbook is linked under **Settings > About**.

## Menus and dialogs by keyboard

- **Alt with an underlined letter** opens a menu, for example **Alt+F** for *File*. The arrow keys, Enter and
  Esc work inside. While a terminal is shown, Alt with a letter goes to the shell. The quick search can take it
  too, if you [set it so](settings#folders--search-and-filters).
- **Tab** and **Shift+Tab** go through a dialog. A frame shows where you are. The arrows choose in a list, and
  **Space** ticks a checkbox or presses a button.
- **Enter** presses the framed button, or else the dialog's main button.
- **Esc** cancels, like the **X** at the top right. A question inside the dialog is answered first, a running
  search stops first, and a running copy goes to the background.
- **Hold Alt** in a dialog to see underlined letters. Alt with the letter presses that button, ticks that
  checkbox or goes to that field. On a button or checkbox, the letter alone is enough. On very long settings
  pages the last rows have no letter.
- **F10** closes a dialog like Esc. Without a dialog it quits rCommander. If jobs are still running, you are
  asked first. Copies and moves usually come back paused at the next start; other jobs end. In a terminal, F10 goes
  to the shell.

You can change F10 and show the letters all the time under **Settings > Keyboard > Keys**. The question before
quitting is under **Settings > Transfers > Copying**. More is in [Accessibility](accessibility), also
about screen readers and the choice between two menu bars on Windows.

## Settings

Open **Configuration > Settings...**. To find a setting, press **Ctrl+F** and type a word from its name, its
help or its choices. Enter opens the first hit, and Esc ends the search.

Most changes take effect at once. A setting that needs a restart says so. **OK** and **Apply** keep your
changes, **Cancel** and Esc drop them. **Ctrl+Tab** goes to the next tab of a page and **Ctrl+Shift+Tab** to the
previous one. A page opens on the tab you used last.

| Page | What you set |
| --- | --- |
| [Appearance](settings#appearance) | Language, light or dark, bars, fonts and [themes](themes) |
| [File lists](settings#file-lists) | Rows, columns, layout and thumbnails |
| [Viewer](settings#viewer) | How the built-in viewer shows files |
| [Folders](settings#folders) | Start folders, selecting, quick search, drives |
| [Keyboard](settings#keyboard) | F10, underlined letters and [every key](#change-a-key) |
| [Terminal](settings#terminal) | Shell, copy and paste, SSH |
| [Vault](settings#vault) | When your stored passwords are locked again |
| Host keys | The [servers you trust](connections#managing-trusted-keys-and-certificates) |
| Retention | [How long logs and histories are kept](database#what-is-kept-and-for-how-long) |
| [MCP server](settings#mcp-server) | What [AI assistants](mcp) may do |
| [Programs](settings#programs) | Your own viewer and editor, programs by file type, the [virus check](virus-check) |
| [Transfers](settings#transfers) | Copying, the queue and lost connections |
| [Plugins](settings#plugins) | Install and set up [plugins](plugins) |
| [Import/Export](settings#importexport) | [Take your settings along](backup#export-and-import-settings-and-connections), or [import from Total Commander](connections#import-from-total-commander) |
| [Updates](settings#updates) | When rCommander [looks for new versions](updates) |
| About | Version, data folder, links and licences. **Copy version info** helps with a bug report |

### Change a key

1. Open **Settings > Keyboard > Shortcuts** and search by name or by key.
2. Select the row and click **Change key**, or **Add key** for a second one.
3. Press the new key. If it is already in use, rCommander asks before it moves.
4. Click **OK** or **Apply**. Only then does the new key work.

**Remove key** takes a key away, **Reset** brings back the standard one, and **Reset all** does so for every
row. Changed rows are marked. Some keys are locked because the window needs them, such as Tab and Esc. Hover
over one to see why.

A punctuation key or an umlaut stays on the same physical key when you switch the keyboard layout. A terminal
that is already open keeps its old keys until you open it again. Your keys survive updates and are part of the
settings export.

## Start with a folder

You can name one or two folders when you start rCommander from a command line:

```
rcommander "D:\Photos"
rcommander C:\Work Z:\Backup
```

If the command is not found, type the full path of the program, or start it from its own folder.

One folder opens in the active panel, two open left and right. If you name a file, its folder opens with the
cursor on the file. Your other tabs come back as usual.

A `file://` address works too. Write `./mcp` or `-- mcp` for a folder that is named like a subcommand (`mcp`,
`backup`, `plugin`) or `help`. The restart after an update shows the folders you were in last, not these.

On Windows you can also use the mouse:

- **A shortcut to a folder:** create a shortcut to `rcommander.exe` and add the folder to its *Target*:
  `"C:\Program Files\rCommander\rcommander.exe" "D:\Photos"`. The quotes are needed if a path has a space.
- **Send to:** press Win+R, type `shell:sendto` and put a shortcut to `rcommander.exe` into that folder. *Send
  to* in the Explorer's context menu then opens a folder or file in rCommander.
