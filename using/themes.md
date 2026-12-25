# Themes

A theme sets all colours of rCommander: the window, the file lists, the buttons, coloured text and the terminal. Each
theme is either light or dark. rCommander uses one for its light mode and one for its dark mode.

## Choosing a theme

1. Open **Settings > Appearance > Themes**.
2. Choose a theme for the light mode and one for the dark mode.
3. Click **OK**. Open terminals change too, and their text stays.

![The Themes tab of the settings with the theme of the light and the dark mode and the list of built-in and own themes](images/screenshots/settings-themes.png)

**Settings > Appearance > Window > Theme** decides which mode is in use: *System*, *Light* or *Dark*. *System* follows
Windows or macOS, also while rCommander runs.

**Faster ways:**

- **Command palette:** press **Ctrl+Shift+P** and type *theme*. Each theme has a row such as *Theme (dark): Nord*,
  and the ones in use are marked.
- **A key of its own:** go to **Settings > Keyboard > Shortcuts** and click **Add key for a theme...**. Choose the theme,
  click **Record key** and press the key. It works in the file list. If you delete the theme, the row says *Theme deleted*
  and the key only tells you so.

### The built-in themes

Each theme has a light and a dark version.

| Theme | Look |
| --- | --- |
| **Fluent** | The default: like Windows 11, with your system's accent colour |
| **Mac** | macOS only: the Mac's greys and your accent colour. Used by itself while the Mac look is on |
| **Classic** | A white list and a blue cursor |
| **High contrast** | Black and white with strong colours |
| **Solarized** | Ethan Schoonover's palette |
| **Nord** | Arctic Ice Studio's palette |
| **Gruvbox** | Warm and earthy: browns, orange and ochre |
| **Dracula** | Dark violet with pink and cyan. The light version is Alucard |
| **Catppuccin** | Soft pastels: Latte for light, Mocha for dark |
| **Tokyo Night** | Deep indigo with neon blue and violet |
| **Everforest** | Muted forest greens and beige |
| **Rosé Pine** | Dusty rose and plum. The light version is Dawn |
| **Kanagawa** | Japanese ink: indigo, autumn red and gold. The light version is Lotus |
| **Ayu** | Clear, with orange and yellow. The dark version is almost black |
| **Slate** | Mid-grey lists on a darker window, or white lists on pale grey, with a strong blue cursor |

You cannot change a built-in theme, but you can [change a copy](#own-themes). Their text has a contrast of at least 4.5:1.
Errors, warnings and success messages reach this in your own themes too.

**The Mac look** also uses the fonts San Francisco and Menlo and a transparent title bar. The accent colour comes from
macOS's System Settings. Switch it off under **Settings > Appearance > Window > Mac look on macOS**: rCommander then looks
as on Windows and Linux, with the normal title bar. The menus stay at the top of the screen either way.

While a contrast theme is on in Windows, rCommander uses its colours instead of yours. See
[Accessibility](accessibility#seeing-the-window).

### Using a theme from the list

Small tags in the list show where a theme is used: *Light mode*, *Dark mode* or *WSL: ...* with the distribution. Point at
*+n* to see them all.

Right-click a theme, or press **Shift+F10** or the Menu key in the list:

- **Use for the light mode** or **Use for the dark mode**. A theme fits only its own mode.
- **Use for ... (WSL)** on Windows, for each of your WSL distributions.
- **Edit...**, **Duplicate**, **Rename** and **Delete...**, like the buttons under the list.

A check mark shows where the theme is used. **OK** or **Apply** keeps your choice. **Escape** closes only the menu.

## Own themes

1. In **Settings > Appearance > Themes**, select a theme you like and click **Duplicate**. The copy, *... (copy)*,
   opens in the editor.
2. Change its colours. The whole window shows them while you work.
3. Click **Save**, or **Cancel** to get the old colours back.

**New** starts with Fluent's colours instead, light or dark like the selected theme. **Rename** and **Delete...** work only on
your own themes. **Delete...** asks first and shows where the theme is used. Those places then use the theme of the window.
You cannot undo it; to keep a copy, export the theme first. A theme that a mode uses cannot be deleted. Choose another one for that mode
first.

Colours that you [import from Total Commander](connections#import-from-total-commander) become the themes *Custom (light)*
and *Custom (dark)*. The colours by file type are below the themes in the same tab. They apply with every theme.

### The editor

The colours are in groups: *Window and surfaces*, *Text*, *Accent and selection*, *Lists*, *Controls*, *Coloured text
(syntax)* and *Terminal*.

Set a colour with the colour picker or as a value such as `#1e90ff`. **Reset** brings back the colour the theme had when
you opened the editor. The accent can also be *The system's accent colour*. As text, the accent is made darker or
lighter until it is readable. For the terminal you see a sample with all sixteen colours.

If text is hard to read, a warning appears at the end, above **Save**. That means a contrast below 4.5:1. You can save anyway.

## A theme per connection

Give a server its own colours, so that you never mix up test and production. The fields *Theme (light)* and *Theme (dark)*
are in the [connection manager](connections#the-connection-manager) (**Ctrl+F**). The server's panel and its SSH terminal
use them.

## A theme per WSL distribution

![Two panels: on the left a local folder in the window's dark theme, on the right a WSL distribution's /usr folder in the Solarized dark theme it is given](images/screenshots/wsl-theme.png)

On Windows, the section *WSL distributions* in **Settings > Appearance > Themes** gives each distribution a light and a dark
theme. *Default* uses the window's. The theme colours the panel that shows the distribution
(`\\wsl.localhost\<distro>\...` or `\\wsl$\<distro>\...`), its tab and its WSL terminal. Everything else keeps the window's
theme.

**Settings > Appearance > Window > Themes of connections and WSL distributions** switches both kinds off. Your choices are
kept.

## Sharing a theme

Enter the full path of a `.rctheme` file under *File*, then:

- **Export** writes the selected theme into it, and adds `.rctheme` if it is missing. If a file with this name
  exists, rCommander asks before it overwrites it.
- **Import** reads a theme from it. If you already have a theme with this name, choose **Replace it**, **Import under another
  name** or **Cancel**.

A file is refused if it is larger than 64 KiB, has an unknown format or a colour that is not `#rrggbb`. Colours that your
version does not know are left out, and the message names them.

Your themes and your choices for WSL are also part of a
[settings export](backup#export-and-import-settings-and-connections). If a theme is missing on the other computer, the
import says so and leaves the choice out.

## Assistants (MCP)

An AI assistant can list the themes and choose one for a mode. Everything else about themes is yours, in the window.
