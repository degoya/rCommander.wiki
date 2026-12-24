# Button bar

The button bar is the row of icons under the menu bar. One click starts a program with your selected files, runs a
command, or opens a menu with more buttons. You can change every button. A second, vertical bar can stand between the two
panels.

![The button bar under the menu bar as a row of icons, the keyboard on the first one: Reread, Brief and Full view, Invert selection, Pack, Unpack, Find files, Quick View, Multi-rename, Synchronize folders and the terminal](images/screenshots/button-bar.png)

rCommander starts with the bar *Default* that you see here.

## Add a button

The quickest way is to drag a program or a file onto the bar and hold **Shift** while you drop it. It becomes a button
that starts it.

To set up a button yourself:

1. Right-click the button after which the new one should stand, and choose **Insert button...**.
2. Enter what it runs: a program with its parameters, or the name of a command.
3. Choose a symbol with **Choose symbol...** and enter a *Tooltip*.
4. Click **Save**.

## Using the buttons

- **Click** a button to run it for the active panel. Point at it to see its name.
- **▾** on a button means that it opens a sub-bar, a menu with more buttons. Click beside the menu to close it.
- **»** at the end of the bar holds the buttons that do not fit.

**With the keyboard**, press **Alt+Shift+F11** for the button bar or **Alt+Shift+F12** for the vertical one:

| Key | What it does |
| --- | --- |
| Arrows along the bar, **Home**, **End** | Choose a button |
| **Enter** | Run it |
| **Space**, or **Down** (**Right** in the vertical bar) | Open its sub-bar, or run it |
| **Shift+F10** or the Menu key | Open [the bar's menu](#the-bars-menu) |
| **Escape**, **Tab** | Back to the panel |

In a sub-bar, **Up** and **Down** choose and **Enter** or **Right** runs or opens. **Left** or **Escape** goes back.

## The bar's menu

Right-click a button or the bar beside the buttons:

| Entry | What it does |
| --- | --- |
| *Change...* | Edit this button |
| *Delete* | Remove this button from the bar, **without a question** |
| *Insert button...* | Add a button after this one |
| *Edit bar...* | Edit the whole bar |
| *Symbol size* | 16, 24, 32 or 48 pixels. *Other...* opens the settings for any size from 16 to 48 |
| *Flat buttons* | Buttons without a frame, for both bars |
| *Hide button bar*, *Hide vertical button bar* | Hide the bar. The **View** menu brings it back |

The first three entries appear only on a button. The arrow keys, **Home**, **End**, letters, **Enter**, **Space** and
**Escape** work as in every menu.

## Dropping files on a button

Drop files from a panel or from the Explorer on a button that starts a program. The program gets them after its own
parameters, each file as one parameter. Files on a server or in an archive are left out, and the status line says so. A button for one of
rCommander's commands takes no files.

With **Shift**, the file becomes a new button instead. It goes after the button you drop it on, or to the end of the bar.
If you drop several files, only the first one counts.

## Changing the bars

**Configuration > Button bar...** opens the window for all bars. *Change...* in the bar's menu and *Button bars* in the
command palette lead there too.

1. Choose the *Bar* at the top, or make one with **New**.
2. Use **Add button**, **Add separator** and **Remove**. **Ctrl+Up** and **Ctrl+Down** move an item.
3. Click an item and fill in its form.
4. Click **Save**.

A button does one of two things:

- **Runs a command.** The fields are those of a [user command](commands#user-commands): a program with its parameters
  ([how it starts](commands#how-a-program-starts)), one of rCommander's commands such as `view_brief` or `cm_SrcFull`, or your own `em_...` command.
- **Opens a sub-bar.** Choose another of your bars.

The *Tooltip* is shown when you point at the button. If it is empty, a button for a user command shows that command's
tooltip.

If the window is already open, *Insert button...* keeps the changes you have not saved. For another bar, save first.
If you close the window or choose another bar with unsaved changes, rCommander [asks first](commands#unsaved-changes).

**Use as button bar** and **Use as vertical bar** choose where a bar is shown.

**Delete bar** does not delete a bar that another bar opens. Change that button first. Sub-bars can be four levels deep,
and none may open a bar above it. rCommander keeps up to 64 bars with 128 buttons each.

### The symbol of a button

rCommander shows the first of these that exists:

1. the symbol you chose: one of rCommander's own, or a `.png` or `.ico` file. On Windows it can also be an `.exe` or
   `.dll` with the number of the icon
2. the symbol of the user command that the button runs
3. the matching icon of rCommander's command
4. on Windows, the icon of the program
5. the tooltip or name as text

### Choosing a symbol

**Choose symbol...** offers 467 symbols in nine groups, in the text colour of your theme. You find it here and in the form
of a [user command](commands#user-commands).

- Type a name or an English word, such as *folder*, *trash* or *upload*. Or choose a group on the left. *Recently used*
  shows the symbols that you already use.
- Click a symbol to see it large, with its name. Click **OK** or double-click to take it.
- With the keyboard, the arrows, **Home**, **End**, **Page Up** and **Page Down** move in the grid. **Tab** goes to the
  groups and buttons. **Enter** takes the symbol, and **Escape** goes back without a change.

If a later version no longer has your symbol, the button shows its name until you choose another.

## Importing Total Commander's bars

1. In the window of the bars, click **Import .bar...**, enter the file and click **Read**.
2. Look at the preview. It shows what each button becomes, or why it is left out, such as a folder change. Sub-bars are read too.
3. Click **Import**. Nothing is saved before that.

A `cm_` command that rCommander does not know is named in the preview. If a bar with this name exists, the new one gets a
number. Symbols stay the files they were.

In the path of a symbol or a sub-bar, `%COMMANDER_PATH%` means the folder of the file you import. In a program's path it
means rCommander's own folder, so check those buttons.

## Showing and hiding the bars

- **The button bars:** use the **View** menu or the bar's own menu. The command palette has *Show/hide the button bar* and
  *Show/hide the vertical button bar*.
- **The other bars**, such as the drive buttons and the command line: use the command palette, or **Settings > Appearance >
  Bars**.

The two button bars have no key for this. If you want one, make a [user command](commands#user-commands) with
`cm_VisButtonBar` or `cm_VisButtonBar2` and give it a key.

### Size and look

**Settings > Appearance > Bars** has the size of the symbols, the room around them and flat buttons. All three apply to both
bars at once. The [settings reference](settings#appearance--bars) lists the values.

A button is as large as its symbol plus the room on each side. A flat button shows its frame only under the pointer or
the keyboard. The gaps in the bar are separators.

## For AI assistants

An assistant can read your bars, change their look, and run a button after you say yes. It cannot run a button as
administrator or one that asks for its parameters. It cannot change or import a bar. See
[MCP server](mcp).
