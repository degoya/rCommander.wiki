# Accessibility

You can use all of rCommander with the keyboard. On Windows it also follows the system's high contrast and text size.

> **rCommander does not work with a screen reader today.** Narrator, NVDA or JAWS can read only the
> [Windows menu bar](#screen-readers).

## Limits at a glance

| What | Works? |
| --- | --- |
| Keyboard for every action | Yes, with [few exceptions](#keyboard) |
| A visible frame on the control you are using | Yes |
| High contrast of Windows | Yes, also when you switch it on later |
| Text size of Windows | Yes, everything grows together |
| Selected files marked by more than colour | [No](#marked-files-colour-only) |
| Screen readers | [No](#screen-readers), only the Windows menu bar |

## Keyboard

Every command has a key, a row in the command palette or a place in a dialog. To find one, press **Ctrl+Shift+P** and
type part of its name. All keys are in [Keyboard shortcuts](keyboard-shortcuts).

Two things are missing in the window: a view of the error log, and the session settings of a connection (login order,
keep-alive, closing when idle). They are reachable only through the [MCP server](mcp). The full list is under
[Commands without a key](keyboard-shortcuts#commands-without-a-key).

### Keys in dialogs

| Key | What it does |
| --- | --- |
| **Tab**, **Shift+Tab** | Next or previous control. A frame shows where you are |
| **Enter** | Presses the framed button, or else the main button |
| **Space** | Presses a button or ticks a checkbox |
| Arrow keys | Choose in a list or a group |
| **Escape**, **F10** | Cancel |
| **Alt** with an underlined letter | Presses that button, ticks that checkbox or goes to that field |

### Access keys

Access keys are the underlined letters in dialogs. Hold **Alt** to see them. While a button or a checkbox has the frame,
the letter alone is enough.

To see the letters all the time, switch on **Settings > Keyboard > Keys > Always underline access keys**.

### The menu bar

**Alt** with the underlined letter opens a menu, for example **Alt+F** for *File*. The arrow keys, **Enter** and **Escape**
work in it. **Alt** alone and **F10** do not open the menu bar.

In a terminal, Alt with a letter goes to the shell. If you set the
[quick search](settings#folders--search-and-filters) to *Alt with letters*, it takes these keys in the file
list. The command palette works everywhere.

### F10

**F10** closes a dialog like Escape. **Without a dialog, it quits rCommander.** You are asked
first only if jobs are still in the queue or changes are not saved. In a terminal, F10 goes to the shell.

If you press it by accident, change **Settings > Keyboard > Keys > F10** to *Closes dialogs only* or *Does nothing*.

### The question of an AI assistant

When an [AI assistant](mcp#the-question-in-the-window) wants to do something, a question comes to the front.
It protects you from a key you were just typing:

1. **In the first second, only Escape works.** It means **Deny**. The mouse works at once.
2. After that, press **Tab** to go from **Deny** to **Allow** and the other buttons.
3. Press **Enter** or **Space** on the button you want.

Each new question waits for a second again. Without an answer, the call is declined after two minutes.

## Seeing the window

- **The cursor:** in the active panel, its row is filled with the accent colour and has a bar on the left. In the other
  panel it is paler. If that is too faint, switch on **Settings > File lists > Rows > Outline the inactive panel's cursor**.
  The [theme editor](themes#the-editor) sets the colour of this frame as *Outline of the inactive cursor*.
- **Fields:** text fields, lists and checkboxes always have a visible border. Each text field has a caption that stays while
  you type. The pale text in an empty field is only an example.
- **Buttons:** in dialogs, an icon stands before the label, such as *OK* or *Copy*. **Settings > Appearance > Window** can
  leave these icons out. Buttons that have only an icon keep it, and so does the button bar.
- **Contrast:** in every built-in theme, text, selected names, errors and warnings have a contrast of at least 4.5:1 (WCAG
  AA). The theme editor warns you if your own theme has less. The theme **High contrast** uses black and white. See
  [Themes](themes).

### High contrast of Windows

Switch on a contrast theme in the Windows settings under *Accessibility > Contrast themes*, for example *Aquatic*,
*Desert*, *Dusk* or *Night sky*. Within two seconds, all of rCommander uses its colours:

- The cursor row has the highlight colour. Selected names and links have the link colour.
- A colour that would be too weak is made darker or lighter.
- When you switch it off, your own themes come back.

While it is on, the theme editor cannot show you a preview.

### Text size of Windows

The text size in the Windows settings under *Accessibility > Text size* (100 to 225 %) makes everything larger: text, rows,
buttons and dialogs. Nothing is cut off, and you do not have to restart.

On Linux and macOS, rCommander follows the scaling of the display.

## Marked files: colour only

**Only the colour of the name shows that a file is selected.** There is no checkbox or sign beside it. We chose this on
purpose, although the WCAG guideline advises against colour as the only cue.

If you find it hard to see:

- Read the panel's status line. It says how many files and folders are selected, and their size.
- Choose a stronger colour for *Marked names* in [your own theme](themes#own-themes).

## Screen readers

rCommander does **not** work with a screen reader today. It tells the system nothing about its lists, buttons and dialogs. A
screen reader finds one window with a title and nothing in it.

The only exception is the **Windows menu bar**. rCommander normally draws its own menu bar, which a screen reader cannot
read. If a screen reader is running when rCommander starts, it uses the Windows menu instead. This does not happen if you
have already chosen a style yourself. To choose it, set **Settings > Appearance > Bars > Menu bar style** to *Windows menu*.
The change shows at once. The Windows menu knows only a light and a dark grey look, not the colours of your theme.

The toolkit that draws rCommander's window does not support screen readers yet. rCommander will follow as soon as a
released version of it does.
