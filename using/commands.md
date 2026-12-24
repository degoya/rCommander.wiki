# User commands and the Start menu

A user command is a command you make yourself. It can open the selected files in your favourite program, or run several
of rCommander's commands in a row. You start it with a key, from the command palette, from the **Start** menu or from a
button on the [button bar](button-bar). An [internal association](panels#internal-associations) can use it too.

## Make a command in four steps

This example opens the file under the cursor in Notepad:

1. Choose **Configuration > User commands...** and press **Insert** or click **New**.
2. As *Name* enter `em_notepad`, as *Command* `notepad.exe` and as *Parameters* `"%P%N"`. This stands for the folder and
   the name of the file.
3. As *Tooltip* enter *Open in Notepad*, and click **Save**.
4. Put the cursor on a file and press **Ctrl+Shift+P**. Type *notepad* and press **Enter**.

For a key, click **Add key...** in the form.

## The window

**Configuration > User commands...** and **Start > Change Start menu...** open the same window with two tabs.
**Ctrl+Tab** switches between them. The command palette finds both too.

### User commands

Your commands are on the left. The filter finds them by name, tooltip or command. On the right is the form of the
command under the cursor.

| Key | What it does |
| --- | --- |
| **Insert** | New command |
| **Enter** | Save the form |
| **Delete** in the list, or **F8** | Delete, after a question |

| Field | What to enter |
| --- | --- |
| *Name* | `em_` and up to 40 characters from `a-z`, `0-9` and `_`. A key belongs to this name |
| *Kind* and *Command* | What to run, [see below](#what-a-command-can-run) |
| *Parameters* | What the program gets, such as the selected files. See [Parameters](#parameters) |
| *Start folder* | Where the program starts. Empty means the panel's folder |
| *Window* | *Normal*, *Minimized* or *Maximized* |
| *Run as administrator* | [Windows only](#starting-as-administrator) |
| *Tooltip* | The text in the palette and the menus. Empty shows the name |
| *Symbol* | The picture on a button: a `.png` or `.ico` file, on Windows also an `.exe` or `.dll` with the number of the icon. **Choose symbol...** offers [rCommander's own](button-bar#choosing-a-symbol) |
| *Key* | The key that runs it. **Add key...** sets one |

rCommander keeps up to 512 user commands.

### Unsaved changes

If you changed something and did not save it, the window asks *The changes in this window are not saved. Save them?* It
asks when you close it, when you go to another entry, and when you quit rCommander. If nothing changed, it does not ask.

- **Save**, or **Enter**, saves and goes on. If saving fails, the window stays open with your changes and says why.
- **Discard** drops the changes and goes on.
- **Cancel**, or **Escape**, keeps the window and your changes.

You can use the filter while you edit; it only shortens the list. The windows for button bars, workspaces, internal
associations and login scripts ask in the same way.

### What a command can run

- **Program**: the path of a program, or just its name if your system finds it on the search path. Before you use
  `cmd /c` or `sh -c` here, read [How a program starts](#how-a-program-starts).
- **Internal commands**: up to 16 of rCommander's own commands, separated by commas. They run one after the other. Use
  the names in [Keyboard shortcuts](keyboard-shortcuts), such as `view_brief`, or Total Commander's `cm_`
  names.
- **User command**: the name of another `em_...` command. They can call each other up to 8 levels deep, but not in a
  circle.

### The Start menu

The **Start** menu is in the menu bar after *Configuration*. Fill it with your own entries on the tab **Start menu**.
A row is one of these:

- **Entry**: a *Title* and a command, with the same fields as above
- **Submenu**: a title, with more rows below it
- **Separator**: a line

Put `&` before a letter of the title to make it the access key.

| Key | What it does |
| --- | --- |
| **Insert** | Add a row after the cursor |
| **Enter** | Save the form |
| **Delete**, **F8** | Delete after a question, **a submenu with everything in it** |
| **Ctrl+Up**, **Ctrl+Down** | Move the row |
| **Ctrl+Right**, **Ctrl+Left** | Move it into the submenu above, or out of its submenu |

The menu holds up to 512 rows and 8 levels. The menu bar that rCommander draws shows a submenu as a heading with
indented entries. The Windows menu opens real submenus.

## Parameters

Placeholders in *Parameters* stand for the files in the panels:

| Placeholder | Stands for |
| --- | --- |
| `%P` | The active panel's folder, with the separator at its end |
| `%N` | The name under the cursor |
| `%O`, `%E` | This name without its extension, and the extension without the dot |
| `%S` | All selected names. Without a selection, the name under the cursor |
| `%P%S` | The same names, each with its folder in front |
| `%T` | The other panel's folder, with the separator |
| `%M` | The name under the cursor in the other panel |
| `%R`, `%T%R` | Like `%S` and `%P%S`, for the other panel |
| `%L`, `%F` | A list file with the full paths (`%L`) or the names (`%F`) of the same files as `%S`, in the system's code page |
| `%UL`, `%UF` | The same in UTF-8 |
| `%WL`, `%WF` | The same in UTF-16 |
| `%Y` | `%S`, `%R` and the list files stay empty if nothing is selected |
| `%Q` | `%S` and `%R` get no quotes |
| `%%` | A percent sign |

**Quotes:** write `"%P%N"` with quotes, but `%P%S` without. On Windows, `%S` and `%R` put quotes around each name that has
a space or one of `& , ; = ( ) ^`.

**List files:** if a name does not fit the system's code page, `%L` and `%F` start nothing. Use `%UL` or `%UF` then. Only
you can read the list files. rCommander deletes them when it ends or at its next start.

**Change the parameters each time:** put `?` in front of them. A small window shows them before the start. Edit them and
click **Run**.

**Only local folders work.** In an archive or on a server, a command with a placeholder does not start. The status line
says why.

**Variables:** in *Command* and *Start folder*, but not in *Parameters*, you can use `%COMMANDER_PATH%`, rCommander's own
folder. The usual folder variables of Windows work there too, such as `%USERPROFILE%`, `%APPDATA%`, `%ProgramFiles%`,
`%SystemRoot%` and `%TEMP%`. Any other variable stays as written.

## How a program starts

> **Take care with `cmd /c` and `sh -c`.** Such a shell reads file names as part of the command. A file with a strange
> name could then run something. On Linux and macOS, put the names after the script:
> `sh -c 'wc -l "$@"' sh %S` is safe with any name.

- Without such a shell, a file name is always just a name, even with `&` or `;` in it.
- rCommander never looks for a program in the panel's folder. A `notepad.exe` that lies there does not start by accident.
- On Windows, a batch file (`.bat`, `.cmd`) does not start if a name or folder contains one of `% ^ & | < > "`.
- A console program gets its console window.

## Keys and the palette

Every user command and every Start menu entry can have a key. Set it with **Add key...** in the form, or under
**Settings > Keyboard > Shortcuts**:

1. Click **Add key for a user command...** or **Add key for a Start menu entry...** and choose it.
2. Click **Record key** and press the key.

In the command palette, look for *Command: ...* and *Start: ...*.

## Starting as administrator

This works on Windows only. Windows always asks you first, and nothing can skip its question. If you say no, nothing
starts and the status line says so.

- **In the command line**, put `*` in front. `*cmd` opens an administrator console in the panel's folder. **Shift+Enter**
  keeps the console open afterwards.
- **In a user command, a button or a Start menu entry**, tick **Run as administrator**.

In the command line, `cmd` is always the one from Windows' `System32` folder.

An administrator program does not see the letters of your network drives. So it starts in the network path instead, and
placeholders such as `%P` give that path too.

On Linux and macOS nothing starts, and you see *Starting as administrator works on Windows only*. rCommander never
starts the program without the rights you asked for.

## Importing from Total Commander

**Settings > Import/Export > Import from Total Commander...** also reads *User commands (usercmd.ini)* and the *Start
menu ([user] in wincmd.ini)*. The preview shows what you get.

> **A command of yours with the same name is replaced.** The preview marks it as *Changed*. Untick it there to keep yours.

- Programs come with their parameters, start folder, window and *Run as administrator*. User commands also keep their
  tooltip and symbol.
- `%COMMANDER_PATH%` now means rCommander's folder. Check the commands that use it.
- Entries that only change the folder (`cd`) are left out.
- `cm_` names become rCommander's commands. The preview names those that rCommander does not know; they stay as written.
- The Start menu goes into a submenu *Imported from Total Commander*.
- The keys of its entries are not imported. Set them under **Settings > Keyboard > Shortcuts**.

See also [Import from Total Commander](connections#import-from-total-commander).

## For AI assistants

An assistant can list your commands and run one after you say yes. It cannot run one as administrator, one with `?` or one
with parameters of its own. It cannot change or import any. See [MCP server](mcp).
