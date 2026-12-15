# Themes

A theme is a complete set of rCommander's colours: the window, panels and dialogs, headers,
lines, text, the accent, cursor and marked rows, the lists, the function-key buttons, the
coloured text of the viewer plugins, and the terminal's sixteen colours with its text and
background. Every theme is either light or dark.

## Choosing a theme

![The Themes tab of the settings with the theme of the light and the dark mode and the list of built-in and own themes](images/screenshots/settings-themes.png)

**Settings > Appearance > Themes** names one theme for the light mode and one for the dark mode.
**Settings > Appearance > Theme** (System, Light, Dark) still decides which mode is in use:
*System* follows Windows (or macOS) when it switches between light and dark, also while
rCommander runs. A change takes effect at once, open terminals included; their text stays.

Faster still: the command palette (Ctrl+Shift+P) has a row per theme and mode, such as
*Theme (dark): Nord*, your own themes included; the themes in use are marked, and choosing a row
switches at once. **Settings > Keyboard > Shortcuts > Add key for a theme...** puts a theme on a
key of its own: choose the theme (each named with its mode), *Record key*, then press the key. Such a key is changed, removed and
reset like any other and works in the file list. When its theme is deleted, the row stays,
marked *Theme deleted*, and the key says so instead of switching.

Built-in themes, each in a light and a dark version:

| Theme | Look |
| --- | --- |
| **Fluent** | The default: the Windows 11 look, with your system's accent colour. |
| **Mac** | macOS only: the Mac's greys and your accent colour (chosen by itself while the Mac look is on). |
| **Classic** | The classic look: a white list and a blue cursor. |
| **High contrast** | Black and white with strong colours, for reading at a glance. |
| **Solarized** | Ethan Schoonover's Solarized palette. |
| **Nord** | Arctic Ice Studio's Nord palette. |
| **Gruvbox** | Warm and earthy: browns, orange and ochre. |
| **Dracula** | Dark violet with pink and cyan; the light version is Alucard. |
| **Catppuccin** | Soft pastels: Latte for light, Mocha for dark. |
| **Tokyo Night** | Deep indigo with neon blue and violet. |
| **Everforest** | Muted forest greens and beige, easy on the eyes. |
| **Rosé Pine** | Dusty rose and plum; the light version is Dawn. |
| **Kanagawa** | Japanese ink: indigo, autumn red and gold; the light version is Lotus. |
| **Ayu** | Clear, with orange and yellow accents; the dark version is almost black. |
| **Slate** | rCommander's own: mid-grey lists on a darker window, or white lists on pale grey, with a strong blue cursor. |

Every built-in theme keeps text and its background at a contrast of at least 4.5:1. The colours
of errors, warnings and success messages are fitted to every theme, your own ones too, so they
read at 4.5:1 on its window, lists and headers; text fields, lists and checkboxes have a border
you can see. A built-in theme cannot be changed: **Duplicate** makes an own copy that you can
edit.

**Windows' high contrast** (Windows): while a contrast theme is on in Windows, rCommander draws
the whole window in that theme's colours instead of yours, and your themes come back when it is
off; see [Accessibility](accessibility).

### Using a theme from the list

Each row of the theme list shows small tags for where the theme is used: *Light mode*,
*Dark mode* and, on Windows, *WSL: <distribution>*. More than three show as *+n*; the pointer on
the tags shows them all. The tags follow your choices at once, before you press **OK**.

Right-click a theme - or move to the list with Tab and press **Shift+F10** or the menu key - for
its menu:

- **Use for the light mode** or **Use for the dark mode** (a theme fits only its own mode) and, on
  Windows, **Use for <distribution> (WSL)** for each WSL distribution of the drive bar. A check
  mark shows where the theme is used already. Choosing an entry does what the matching choice
  above or in the *WSL distributions* section does; **OK** or **Apply** keeps it.
- **Edit...**, **Duplicate**, **Rename** and **Delete**, as the buttons under the list (greyed out
  where the button would be).

In the menu the arrow keys, Home and End move, a letter jumps to the entry that starts with it,
Enter or Space choose, and Escape closes the menu without closing the settings.

## Own themes

The list under the two choices shows every theme, built in and own. For an own theme:

- **New** makes a theme with Fluent's colours, in the mode of the marked theme, and opens it in
  the editor.
- **Duplicate** copies the marked theme, built in or own, as *<name> (copy)*.
- **Rename** gives it another name; **Delete** removes it. A theme a mode is drawing with cannot
  be deleted: choose another theme for that mode first.
- **Edit...** opens the editor.

### The editor

The colours are grouped: *Window and surfaces*, *Text*, *Accent and selection*, *Lists*,
*Controls*, *Coloured text (syntax)* and *Terminal*. Each colour has a swatch, a colour picker,
its `#rrggbb` value and *Reset* (back to the value the theme started from). The accent can be a
colour of its own or *The system's accent colour*. The terminal group shows a sample prompt with
all sixteen colours.

While you edit, the whole window shows the theme. **Cancel** brings back the colours of before,
**Save** keeps the theme. Below a pair that is hard to read - text on its background, the cursor
text on the cursor, marked names, the terminal's text - a warning names the contrast below 4.5:1;
you can still save.

Your own colours from earlier versions (the *Colours* tab) became the themes *Custom (light)* and
*Custom (dark)*, chosen for their mode. Colours imported from Total Commander land there too.
The colours by file type stay on their own, below the themes in the same tab (see
[Panels](panels)): they apply under every theme.

## A theme per connection

A server's panel and its SSH terminal can have a theme of their own, so that production and test
machines look different: the fields *Theme (light)* and *Theme (dark)* of a connection in the
connection manager (Ctrl+F). See [Connections](connections#the-connection-manager).

## A theme per WSL distribution

![Two panels: on the left a local folder in the window's dark theme, on the right a WSL distribution's /usr folder in the Solarized dark theme it is given](images/screenshots/wsl-theme.png)

On Windows, **Settings > Appearance > Themes** has a section *WSL distributions*: each
distribution of the drive bar gets a *light* and a *dark* theme, or *Default* for the window's.
A panel on the distribution (`\\wsl.localhost\<distro>\...` or `\\wsl$\<distro>\...`), its tab and
the distribution's WSL terminal draw with it; the other panel, menus and dialogs keep the
window's theme. A change recolours open terminals.

The switch **Themes of connections and WSL distributions** (tab *Theme and window*) turns both
off: then everything draws in the window's theme, and the choices are kept. The choices travel
with the settings export; a theme the importing machine lacks is left out, and the import says
so.

## Sharing a theme

Under **File** give the full path of a `.rctheme` file:

- **Export** writes the marked theme into it (`.rctheme` is added when the name has none).
- **Import** reads a theme from it. A file over 64 KiB, an unknown format or a colour that is not
  `#rrggbb` is refused; colours this version does not know are left out, and the message names
  them. When one of your themes already has that name, you choose: *Replace it*, *Import under another
  name* or *Cancel*.

Your own themes also travel with **Configuration > Export settings and connections...** (see
[Backup and restore](backup#export-and-import-settings-and-connections)).

## Assistants (MCP)

An assistant can list the themes (`theme_list`) and choose one for a mode (`theme_select`).
Making, changing, deleting, importing and exporting themes stay in the window.
