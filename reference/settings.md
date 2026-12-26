# Settings

Every setting of rCommander, with its values and its default. You do not need this page for everyday
work: the settings window explains each setting too. Open it with **Configuration > Settings...**.

## How to read this page

The page follows the window: a heading such as **Appearance > Fonts** is the page *Appearance* with its
tab *Fonts*. To find a setting, press Ctrl+F in your browser and type a word of its name.

- **Setting** is the name in the window.
- **Key** is the internal name. It stands in an exported settings file, and an
  [AI assistant](mcp) uses it.
- **Values** says what you can enter or choose, **Default** what holds until you change it.
- **Description** is the help text of the window. Words such as "below" or "this page" mean the window.

Two marks stand at the end of a description:

- **Protected**: only you can change this setting, in the window. An AI assistant cannot. So it can never
  give itself more rights, or choose which programs and code run.
- **Restart**: the change works after the next start of rCommander.

## All pages

| Page | Tabs |
| --- | --- |
| [Appearance](#appearance) | [Window](#appearance--window), [Bars](#appearance--bars), [Fonts](#appearance--fonts), [Themes](#appearance--themes) |
| [File lists](#file-lists) | [Rows](#file-lists--rows), [Columns](#file-lists--columns), [Layout](#file-lists--layout), [Thumbnails](#file-lists--thumbnails) |
| [Viewer](#viewer) | [Display](#viewer--display), [Formats](#viewer--formats) |
| [Folders](#folders) | [Start and tabs](#folders--start-and-tabs), [Selection and mouse](#folders--selection-and-mouse), [Search and filters](#folders--search-and-filters), [Drives](#folders--drives), [Refresh](#folders--refresh), [Advanced](#folders--advanced) |
| [Keyboard](#keyboard) | [Keys](#keyboard--keys), [Shortcuts](#keyboard--shortcuts) |
| [Terminal](#terminal) | [Shell](#terminal--shell), [Copy and paste](#terminal--copy-and-paste), [SSH](#terminal--ssh) |
| [Vault](#vault) |  |
| [MCP server](#mcp-server) | [Server](#mcp-server--server), [Approvals](#mcp-server--approvals), [Log](#mcp-server--log) |
| [Programs](#programs) | [Programs](#programs--programs), [Associations](#programs--associations), [Server files](#programs--server-files), [Virus check](#programs--virus-check) |
| [Transfers](#transfers) | [Copying](#transfers--copying), [Queue](#transfers--queue), [Servers](#transfers--servers), [Advanced](#transfers--advanced) |
| [Plugins](#plugins) | [Installed](#plugins--installed), [Settings](#plugins--settings), [Advanced](#plugins--advanced) |
| [Import/Export](#importexport) |  |
| [Updates](#updates) |  |

The page *Retention* is not listed here. It holds the limits, in rows and days, of the tables that
grow with use. See [Database](database#what-is-kept-and-for-how-long).

## Appearance

### Appearance > Window

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| Language | `appearance.language` | One of Automatic (`auto`), English (`en`), Deutsch (`de`), Français (`fr`), Español (`es`) | Automatic | The language of menus, dialogs and messages. Automatic uses the language of Windows when rCommander has it, English otherwise. **Restart.** |
| Theme | `appearance.theme` | One of System (`system`), Light (`light`), Dark (`dark`) | System | Light or dark; System follows Windows, also when it changes while rCommander runs. Each mode uses its own theme (Themes tab). |
| Themes of connections and WSL distributions | `appearance.connection_themes` | On or off | On | On: a connection or WSL distribution can have a theme of its own, for its panel and its terminal. Off: all use the window's theme. Your choices are kept. |
| Dialogs in windows of their own | `appearance.dialog_windows` | On or off | On | On: dialogs open in windows that you can move and resize, each where you left it. Some keep the main window waiting. Off: they open over the main window. |
| Icons on the dialogs' buttons | `appearance.button_icons` | On or off | On | On: the buttons of a dialog show an icon before their label. Off: only the label. The button bar and buttons without a label always keep their icons. |
| Mac look on macOS | `appearance.macos_look` | On or off | On | On: the greys, fonts and transparent title bar of macOS, with your accent colour. Off: the look rCommander has on Windows and Linux. **Restart.** |
| Ask to restart when the graphics are lost | `appearance.gpu_loss_notice` | On or off | On | On: if the graphics device is lost, as after a driver reset or standby, rCommander asks whether to restart. Off: the window stays as is until you close it. |

### Appearance > Bars

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| Menu bar | `appearance.menu_bar` | On or off | On | The menu bar at the top of the window. Alt with a menu's underlined letter opens it. Without the bar, your keys and the command palette (Ctrl+Shift+P) still work. |
| Menu bar style | `appearance.menu_bar_style` | One of In the theme's colours (`drawn`), Windows menu (`native`) | In the theme's colours | rCommander draws the menu bar in the theme's colours, or Windows does, in light or dark grey only. A screen reader can read only the Windows menu. |
| Show the function-key bar | `appearance.function_key_bar` | On or off | On | The row of F3 to F8 at the bottom of the window; the keys work either way. |
| Show the button bar | `appearance.button_bar` | On or off | On | The bar of buttons under the menu bar; Configuration \> Button bar... changes its buttons. |
| Show the vertical button bar | `appearance.vertical_button_bar` | On or off | Off | A second bar of buttons, vertical, between the two panels. |
| Bar above the panels | `buttonbar.horizontal` | A whole number from 0 to 2147483647 | 0 | The id of the bar the button bar shows; 0 shows the first. Use as button bar in the button bars' window sets it. |
| Bar between the panels | `buttonbar.vertical` | A whole number from 0 to 2147483647 | 0 | The id of the bar the vertical button bar shows; 0 shows the first. |
| Size of the button symbols | `buttonbar.icon_size` | A whole number from 16 to 48 | 24 | The side of a button's symbol, in pixels: 16 to 48. |
| Room around the button symbols | `buttonbar.button_padding` | A whole number from 0 to 12 | 5 | The space between a button's symbol and its frame, in pixels on each side: 0 to 12. More space makes the button larger, not its symbol. |
| Flat buttons | `buttonbar.flat` | On or off | Off | The buttons of both bars without frame and fill; the pointer and the keyboard still show the button they are on. |
| Show the drive buttons | `appearance.drive_bar` | On or off | On | The bar of drive buttons above the panels; the drive line under it stays. |
| Show the command line | `appearance.command_line` | On or off | On | The command line under the panels. |
| Show the status bar | `appearance.status_bar` | On or off | On | The line at the bottom of the window with the MCP server, the jobs and the news. |

### Appearance > Fonts

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| File list font | `appearance.list_font` | The name of an installed font | *empty* | The font of both file lists, their tabs and the path line; a monospaced one lines up names, sizes and dates. Default is the interface font. |
| File list font size | `appearance.list_font_size` | A whole number from 8 to 24 | 13 | In points, 8 to 24; the rows grow and shrink with it. |
| Terminal font | `terminal.font` | The name of an installed font | *empty* | The font of the terminals in the panels. Default is Cascadia Mono. |
| Terminal font size | `terminal.font_size` | A whole number from 8 to 24 | 13 | In points, 8 to 24. |
| Viewer font | `viewer.font` | The name of an installed font | *empty* | The font of the viewer's text and hex views (F3, Quick View). Default is Cascadia Mono. |
| Viewer font size | `viewer.font_size` | A whole number from 6 to 72 | 13 | In points, 6 to 72. Ctrl+wheel, Ctrl++ and Ctrl+- in the viewer change it for one window, or store it here when the setting below says so. |

### Appearance > Themes

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| Theme of the light mode | `appearance.theme_light` | The id of a colour theme, built in (such as `fluent-dark`, `nord-light`) or the person's own; one of the other mode or none at all draws with Fluent | `fluent-light` | The colours rCommander uses in light mode, the terminals' included. |
| Theme of the dark mode | `appearance.theme_dark` | The id of a colour theme, built in (such as `fluent-dark`, `nord-light`) or the person's own; one of the other mode or none at all draws with Fluent | `fluent-dark` | The colours rCommander uses in dark mode, the terminals' included. |
| Light: Text | `appearance.colours.light.text` | A colour `#rrggbb`; empty for the look's own | *empty* | The names and the other text of the file lists, the tree and the panels. Empty: the theme's colour. |
| Light: Background | `appearance.colours.light.background` | A colour `#rrggbb`; empty for the look's own | *empty* | The fill of the file lists, the tree and the panels. Empty: the theme's colour. |
| Light: Second background | `appearance.colours.light.stripe` | A colour `#rrggbb`; empty for the look's own | *empty* | Every other row, while Alternate row colours (File lists) is on. Empty: the theme's tint. |
| Light: Cursor | `appearance.colours.light.cursor` | A colour `#rrggbb`; empty for the look's own | *empty* | The cursor's row in the panel that has the keyboard. Empty: a tint of the accent. |
| Light: Cursor in the other panel | `appearance.colours.light.cursor_inactive` | A colour `#rrggbb`; empty for the look's own | *empty* | The cursor's row in the other panel. Empty: the theme's grey. |
| Light: Cursor text | `appearance.colours.light.cursor_text` | A colour `#rrggbb`; empty for the look's own | *empty* | The text of the cursor's row. Empty: the text colour. |
| Light: Marked names | `appearance.colours.light.marked` | A colour `#rrggbb`; empty for the look's own | *empty* | The colour of the names of marked entries. Empty: the accent. |
| Light: Accent | `appearance.colours.light.accent` | A colour `#rrggbb`; empty for the look's own | *empty* | Replaces Windows' accent colour in the active panel's frame, the buttons and the cursor's tint. Empty: Windows' own. |
| Dark: Text | `appearance.colours.dark.text` | A colour `#rrggbb`; empty for the look's own | *empty* | The names and the other text of the file lists, the tree and the panels. Empty: the theme's colour. |
| Dark: Background | `appearance.colours.dark.background` | A colour `#rrggbb`; empty for the look's own | *empty* | The fill of the file lists, the tree and the panels. Empty: the theme's colour. |
| Dark: Second background | `appearance.colours.dark.stripe` | A colour `#rrggbb`; empty for the look's own | *empty* | Every other row, while Alternate row colours (File lists) is on. Empty: the theme's tint. |
| Dark: Cursor | `appearance.colours.dark.cursor` | A colour `#rrggbb`; empty for the look's own | *empty* | The cursor's row in the panel that has the keyboard. Empty: a tint of the accent. |
| Dark: Cursor in the other panel | `appearance.colours.dark.cursor_inactive` | A colour `#rrggbb`; empty for the look's own | *empty* | The cursor's row in the other panel. Empty: the theme's grey. |
| Dark: Cursor text | `appearance.colours.dark.cursor_text` | A colour `#rrggbb`; empty for the look's own | *empty* | The text of the cursor's row. Empty: the text colour. |
| Dark: Marked names | `appearance.colours.dark.marked` | A colour `#rrggbb`; empty for the look's own | *empty* | The colour of the names of marked entries. Empty: the accent. |
| Dark: Accent | `appearance.colours.dark.accent` | A colour `#rrggbb`; empty for the look's own | *empty* | Replaces Windows' accent colour in the active panel's frame, the buttons and the cursor's tint. Empty: Windows' own. |
| Colours by file type | `appearance.colour_rules` | Rules, one per line: a mask as for Num+, a tab, a colour `#rrggbb`, and a dark colour after another tab | *empty* | A name takes the colour of the first rule whose mask it matches, such as \*.exe;\*.bat, or \*\\ for folders. An empty dark colour means the light one. |
| Themes of the WSL distributions | `appearance.wsl_themes` | Lines, one per WSL distribution: its name, a tab, a light theme's id and a dark theme's id after another tab, either empty for the window's | *empty* | A light and a dark theme for each WSL distribution: a panel on its share and its WSL terminal use it. |

## File lists

### File lists > Rows

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| Alternate row colours | `appearance.alternate_rows` | On or off | On | Tints every other row of the file lists and tables, so the eye keeps its line. |
| Outline the inactive panel's cursor | `appearance.inactive_cursor_outline` | On or off | Off | Draws a thin frame around the cursor row of the inactive panel, so that you see it better. The theme editor sets its colour. |
| File icons | `appearance.file_icons` | One of Native (`native`), Generic (`generic`), Off (`off`) | Native | Native shows the icons Explorer shows (on Windows; elsewhere the generic ones); Generic a file and a folder symbol; Off no icons. |
| Shorten long file names | `appearance.name_cut` | One of At the end (`end`), In the middle (`middle`) | At the end | Where a file or folder name too long for its column is cut: at the end or in the middle. A tooltip shows the whole name. |
| Tooltip delay for long names (ms) | `appearance.name_tip_delay` | A whole number from 0 to 5000 | 500 | How long the pointer rests on a shortened file or folder name before the whole name shows. 0 shows it at once. |
| Mark hidden and system files with ! | `appearance.mark_hidden` | On or off | On | When hidden files are shown, the icon of a hidden or system file or folder is faded with a ! over it. |
| Extra row height (pt) | `appearance.row_spacing` | A whole number from 0 to 12 | 0 | Adds points to the height of every row of the file lists, 0 to 12. 0 leaves the rows as the font makes them. |
| Git status in the file lists | `panels.git_status` | One of Off (`off`), Local drives (`local`), Also network drives (`local_network`) | Off | Where rCommander runs git to mark changed files and show the branch. Needs git 2.36 or newer. Filters such as Git LFS do not run. An agent cannot enable this. **Protected.** |
| Dim the files git ignores | `panels.git_ignored` | On or off | On | On: entries a .gitignore excludes are drawn dimmed. Off: git is not asked for them, which is quicker in large repositories. |
| Git branch in the status line | `panels.git_branch` | On or off | On | On: a panel's status line shows the repository's branch with the commits ahead of and behind its upstream, or HEAD and the commit when it is detached. |
| Sort names | `sort.names` | One of Like Windows (`windows`), Like Linux (byte order) (`linux`), By the panel's target (`by_target`) | Like Windows | Like Windows: upper and lower case count alike. Like Linux: capitals first, as ls does. By the panel's target: like Linux on servers and in WSL, else like Windows. |
| Sort numbers by their value | `sort.numbers_by_value` | On or off | On | On: file2 comes before file10, as in Windows Explorer. Off: digits compare as characters, file10 before file2. |
| Always sort folders by name | `sort.folders_by_name` | On or off | Off | On: folders stay in order from A to Z, however the files are sorted. Off: folders follow the chosen sorting too, for example the newest first. |

### File lists > Columns

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| Extension column width | `columns.ext_width` | A whole number from 24 to 640 | 56 | In pixels at the default font size, 24 to 640, for both file lists. Drag the gap left of a column's title to change it; a double-click sets the default. |
| Size column width | `columns.size_width` | A whole number from 40 to 640 | 96 | In pixels at the default font size, 40 to 640; both file lists, scaled with their font. |
| Packed size column width | `columns.packed_width` | A whole number from 40 to 640 | 96 | Inside an archive; in pixels at the default font size, 40 to 640. |
| Date column width | `columns.date_width` | A whole number from 48 to 640 | 128 | In pixels at the default font size, 48 to 640; both file lists, scaled with their font. |
| Rights column width | `columns.rights_width` | A whole number from 40 to 640 | 84 | On a server; in pixels at the default font size, 40 to 640. |
| Owner column width | `columns.owner_width` | A whole number from 40 to 640 | 120 | In pixels at the default font size, 40 to 640; both file lists, scaled with their font. |
| Owner column | `columns.owner` | On or off | Off | Shows user and group in the file lists where they are known: on an SFTP server, and local folders on Linux and macOS. |
| Switch to a column set by folder | `columns.auto_switch` | On or off | On | A panel shows the first column set whose folder mask matches its folder. A view you chose by hand stays until the panel enters a folder of another set. |
| Where no folder mask matches | `columns.auto_default` | One of Unchanged (`unchanged`), Full view (`full`), Brief view (`brief`) | Unchanged | What a panel shows in a folder no column set's mask matches: the view stays unchanged, or the full or the brief view. |

### File lists > Layout

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| Left panel's share | `panels.split_permille` | A whole number from 100 to 900 | 500 | Of the width of both panels, in tenths of a percent, 100 to 900; 500 is half. Drag the gap between the panels to change it, double-click it for half. |
| Separate tree | `panels.separate_tree` | One of Off (`off`), One for both panels (`one`), One beside each panel (`two`) | Off | A folder tree beside the panels: one for the active panel, or one for each. Ctrl+Shift+F8 switches, Shift+Tab moves the keyboard between a file list and its tree. |
| Separate tree's width | `panels.tree_width` | A whole number from 120 to 800 | 220 | In pixels at the default list font size, 120 to 800. Drag the tree's right edge to change it, double-click it for the default. |
| Favorites column | `panels.favorites_column` | On or off | Off | Shows drives, devices, WSL and servers in a column on the left at start. A click opens one in the active panel. The View menu switches it for the session. |
| Standard folders in the favorites column and the drive menu | `panels.favorites_places` | On or off | Off | Lists Home, Desktop, Documents, Downloads and the other standard folders above the drives. They show in the favorites column and in the drive menu (Alt+F1, Alt+F2). |
| Sections in the favorites column | `panels.favorites_sections` | On or off | Off | Lists the favorites column as Favorites, Devices, Connections and Shares, with plain names for volumes and a share's free space. The drive menu (Alt+F1, Alt+F2) keeps its groups. |
| Preview column | `panels.preview_column` | On or off | Off | Shows Quick View in a column right of the panels from the start; it follows the active panel. Ctrl+Q still shows Quick View in the other panel. |
| Inspector in the preview column | `panels.preview_inspector` | On or off | Off | Shows name, kind, size, location, dates, owner and mode of the entry under the cursor below the preview. Nothing more is read than the panel already lists. |
| Volume name in the drive line | `panels.drive_line_volume` | On or off | On | Shows the drive's volume name in brackets after the drive; for a server or a WSL distribution, its name. |
| Root and up buttons in the drive line | `panels.drive_line_buttons` | On or off | On | Ends each panel's drive line with \\ (to the drive's root) and .. (one folder up). |
| Breadcrumb path bar | `panels.path_breadcrumbs` | On or off | Off | Shows the path as folder buttons, with item count and free space below. A click goes to the folder; a click beside the buttons lets you type a path. |
| Tree: Enter opens the folder in the panel | `tree.open_on_enter` | On or off | Off | Off, a panel shows the folder under a tree's cursor once the cursor rests for a moment; on, only after Enter or a double-click. |

### File lists > Thumbnails

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| Tile size | `thumbnails.size` | A whole number from 32 to 512 | 96 | The side of a thumbnail in pixels, 32 to 512 (96 by default). Ctrl and the mouse wheel over the thumbnails change it in steps. |
| Keep thumbnails on disk | `thumbnails.disk_cache` | On or off | On | Thumbnails of local files are kept in your cache folder, so a folder shows them at once the next time. Files on servers, devices and in archives never go there. |
| Disk cache size (MiB) | `thumbnails.cache_mb` | A whole number from 16 to 4096 | 256 | 16 to 4096. At the start, when the cache is larger, the thumbnails used longest ago are removed. |
| Thumbnails on servers, devices and in archives | `thumbnails.remote` | On or off | Off | Off: files on servers, phones and in archives show only their icon. On: pictures up to 32 MiB are read whole; their thumbnails stay in memory only. |
| Explorer's thumbnails for other files | `thumbnails.explorer` | On or off | Off | PDFs, videos and documents get Explorer's thumbnail. For this, thumbnail handlers of other programs run inside rCommander on every file you look at. Off: these files show their icon. |

## Viewer

### Viewer > Display

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| Show Markdown files as a preview | `viewer.markdown_preview` | On or off | On | On: Lister (F3) and Quick View (Ctrl+Q) show .md files formatted. Off: as text. 5 switches between the two. Images are never loaded, and links open only on a click. |
| Select and copy in the Markdown preview | `viewer.markdown_select` | On or off | On | Select text in the preview with the mouse or Ctrl+A, and copy it as plain text with Ctrl+C. Applies to files opened afterwards. |
| Colour code blocks in the Markdown preview | `viewer.markdown_code_highlight` | On or off | On | Code blocks that name a common language, such as \`\`\`json or \`\`\`python, are coloured, as in an editor. Other blocks stay plain. Applies to files opened afterwards. |
| Ctrl+wheel, Ctrl++ and Ctrl+- change the viewer's text size | `viewer.text_zoom` | On or off | On | On: these keys make the text larger or smaller (6 to 72 points) or zoom a picture. Ctrl+0 goes back to the normal size. Off: Ctrl+wheel scrolls. |
| A changed text size | `viewer.text_zoom_keep` | One of Applies to this viewer window only (`window`), Is saved as the viewer font size (`setting`) | Applies to this viewer window only | A changed size counts only for this viewer window, or it becomes the viewer font size for all. Then Ctrl+0 also sets that back to 13. |
| Show a photo's EXIF beside the picture | `viewer.exif` | On or off | On | On: for a JPEG, PNG or WebP photo, 7 switches between the picture and its EXIF: camera, exposure, date and position. Off: a photo shows the picture alone. |
| Largest picture shown at full detail (megapixels) | `viewer.picture_megapixels` | A whole number from 4 to 256 | 32 | A larger picture is scaled down to this many megapixels, so that huge photos and scans do not fill the memory. A higher value is sharper when you zoom in. |
| N and P step through the marked files | `viewer.step_through_selection` | On or off | On | F3 with marked files: Lister steps only through those; Shift+F3 shows the file under the cursor alone. |
| Follow growing text files | `viewer.follow` | On or off | On | On: Shift+F or Follow in the viewer shows new lines as a log file grows, also on SFTP and FTP servers. Off: the viewer does not offer it. |
| Quick View waits on servers (milliseconds) | `viewer.quick_view_pause_ms` | A whole number from 0 to 2000 | 300 | How long the cursor must rest on an entry on a server, on a device or in an archive before Quick View reads it. 0 reads at every step. |

### Viewer > Formats

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| Open as DOS text (code page 437) | `viewer.dos_extensions` | File extensions without dots, separated by spaces | `nfo diz` | File extensions without dots, separated by spaces. Such files open in the DOS character set, so that their drawings look right. In the viewer, S switches to DOS, A back. |
| Let the blocks of DOS art touch | `viewer.dos_tight_lines` | On or off | On | On: the lines of DOS text, such as an .nfo file, are as high as a block character, so its drawings have no gaps. Off: as in any text. |
| Show certificates and keys with their checks | `viewer.certificates` | On or off | On | On: a certificate or key file (PEM, DER, OpenSSH) shows checks such as validity, chain and weak keys. A private key is never decrypted. Off: just the file. |
| Warn this many days before a certificate expires | `viewer.cert_expiry_warning_days` | A whole number from 0 to 365 | 30 | A certificate that expires in fewer days is a warning in the certificate view's checks; 0 never warns. |

## Folders

### Folders > Start and tabs

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| Left panel starts in | `folders.left_start` | An absolute path | *empty* | An absolute folder; empty for the home folder. A folder that is missing at the start counts as empty. **Restart.** |
| Right panel starts in | `folders.right_start` | An absolute path | *empty* | An absolute folder; empty for the home folder. A folder that is missing at the start counts as empty. **Restart.** |
| Calling up a workspace | `workspaces.apply_mode` | One of Replace all tabs (`replace_all`), Replace the tabs, keep locked ones (`replace_keep_locked`), Add the tabs (`add`) | Replace all tabs | What happens to a panel's open tabs when you call up a workspace. All close, only unlocked ones close, or all stay and the workspace's tabs are added. |
| Workspace at the start | `workspaces.on_start` | A short name: letters, digits, `.`, `_` and `-` | *empty* | The workspace that opens when rCommander starts. None: you get the tabs of the last time. A start folder set with RC\_START\_DIR comes first. **Restart.** |
| Keep the file filter separately for each tab | `tabs.filter_per_tab` | On or off | On | On, each tab keeps the file filter of Ctrl+F10, Ctrl+F11 and Ctrl+F12; off, the tabs of a panel share one. |
| Ask before closing all tabs | `tabs.confirm_close_all` | On or off | On | Close all tabs, from a tab's menu or the Commands menu, asks whether the locked tabs close too; off, it closes the unlocked ones at once. |
| Drag tabs to reorder them | `tabs.drag_reorder` | On or off | On | On: drag a tab along its bar to move it. Off: a click only shows the tab. Ctrl+Up and Ctrl+Down in the list of tabs (Ctrl+Shift+A) always move it. |
| Most visited folders in the history list | `history.frequent_shown` | A whole number from 0 to 50 | 10 | How many of the most visited folders Alt+Down lists below the folder history; the counts halve every 30 days. 0 shows none and counts nothing. |

### Folders > Selection and mouse

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| Num+, Num- and Shift+F2 select folders too | `selection.include_folders` | On or off | Off | On: Num+ and Num- also take folders whose names match the mask, and Shift+F2 those that only one side has. A mask ending in \\ always means folders only. |
| Space moves the cursor to the next entry | `selection.space_moves_down` | On or off | On | On: Space selects the entry and moves on to the next one, as Insert does. Off: the cursor stays. A folder's size is counted either way. |
| A click clears the selection (as in Explorer) | `mouse.click_clears_marks` | On or off | Off | On: a click in a file list also unselects everything. Off: it only moves the cursor, and the selection stays. Ctrl+click and Shift+click select either way. |
| Clicking twice slowly on a name renames it | `mouse.click_twice_renames` | On or off | On | On: a second, slower click on the name under the cursor edits it, as Shift+F6 does. A double-click still opens the file. Off: a click only moves the cursor. |
| Enter opens archives | `archive.enter_opens` | On or off | On | On: Enter shows a .zip, .7z or .tar file in the panel, a .rar if UnRAR is found. Off: the system opens it. Ctrl+PageDown always shows it in the panel. |
| Enter verifies checksum files | `checksum.enter_verifies` | On or off | On | On: Enter or a double-click on a checksum file, such as .sfv, .md5 or .sha256, checks the files it lists. Off: the system opens it. Ctrl+Shift+F10 always checks it. |

### Folders > Search and filters

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| Quick search starts with | `quick_search.keys` | One of Ctrl+Alt with letters (`ctrl_alt`), Alt with letters (`alt`), Letters alone (`letters`) | Ctrl+Alt with letters | What starts the search in a file list. With letters alone, the command line takes text only after a click into it. |
| Quick search matches anywhere in a name | `quick_search.anywhere` | On or off | Off | Off: a name must start with the typed text. \* and ? work as wildcards either way. |
| Quick search tells upper from lower case | `quick_search.case_sensitive` | On or off | Off | Off: report and Report match alike. |
| Quick search hides what does not match | `quick_search.filters` | On or off | Off | On: only the files and folders that match are shown. Enter keeps it that way, Escape shows everything again. Off: only the cursor moves to the match. |
| Find files starts with Search archives ticked | `search.archives_default` | On or off | Off | On: Alt+F7 opens with Search archives ticked, so that local zip, 7z and tar files are searched like folders. You can change it for each search. |
| Find files offers Everything | `search.everything` | On or off | On | On: where Everything (voidtools, 1.4 or later) runs, Find files offers to take its candidates from Everything's index, also with ev: before the masks. Windows only. |
| Programs (Ctrl+F11) | `filters.programs` | File extensions without dots, separated by spaces | `exe com bat cmd pif` | The extensions Ctrl+F11 shows as programs, separated by spaces. Outside Windows a file with an execute bit is a program too. |
| Use the ignore list | `ignore_list.enabled` | On or off | Off | On: entries of the ignore list never show, and copies and moves leave them behind. Deleting a folder deletes them too; the question says how many it holds. |
| Ignore list | `ignore_list.entries` | Lines, one entry each: a name or a mask (`*.bak`), a path (`%USERPROFILE%\AppData`), `\Path` on every drive, a `\` at the end for folders only; at most 1000 lines | *empty* | One per line: a name or mask such as \*.bak, a folder such as %USERPROFILE%\\AppData, or \\Path for that folder on every drive. A \\ at the end means folders only. |

### Folders > Drives

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| A drive change goes to the other panel's folder | `drives.follow_other_panel` | On or off | On | On: changing to the drive the other panel shows opens the other panel's folder. Off: this panel's last folder on that drive opens, or else its root. |
| A drive letter in the command line (such as d:) follows the other panel on the same drive too | `drives.follow_on_own_drive` | On or off | On | On: d: in the command line opens the other panel's folder, even if this panel is already on that drive. Works only while the setting above is on. |
| Show portable devices in the drive bar | `drives.portable_devices` | On or off | On | On: phones, tablets and cameras on USB (MTP) appear in the drive bar. You can copy both ways, delete and create folders. Off: the system is not asked for them. |
| Show open connections in the drive bar | `drive_bar.show_connections` | On or off | On | On: every open SFTP, FTP or FTPS connection has its own button in the drive bar, quick connections too. Off: only the servers marked for the drive bar have one. |
| Say when a transfer to a portable device is running | `panels.device_transfer_hint` | On or off | On | On: while files go to a phone, tablet or camera, its panel shows the progress and says that the device is busy. Off: no hint, and the panel simply waits. |
| Disk usage shows | `disk_usage.size` | One of Bytes of the files (`bytes`), Space occupied on the volume (`allocated`) | Bytes of the files | What the disk-usage window (Ctrl+Shift+L) shows and sorts by: the bytes of the files, or what they occupy on the volume where the file system tells it (a dash elsewhere). |
| Largest files listed | `disk_usage.largest_files` | A whole number from 10 to 1000 | 100 | How many of the largest files the disk-usage window keeps on its second tab (10 to 1000). |

### Folders > Refresh

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| Read the panels again on return to the window | `panels.refresh_on_focus` | On or off | On | On: when you come back from another program, panels with local and WSL folders are read again, so that new files appear. Servers and archives never are. |
| On return, also network drives and shares | `panels.refresh_on_focus_network` | On or off | Off | On: panels on network drives and shares (\\\\server\\share) are read again too. A slow server is then asked at every return. Works only while the setting above is on. |
| Read the panels again when their folder changes | `panels.watch` | On or off | Off | On: a file created, deleted or renamed in a folder you see appears within about a second. Only folders on this machine are watched, not archives, servers or search results. |
| Also when size, date or attributes change | `panels.watch_changes` | On or off | Off | On: a file that only grows or gets a new date also reads the panel again. A download in progress then reads it over and over. |
| Watch network drives and shares too | `panels.watch_network` | On or off | Off | On: folders on network drives and shares are watched too. Some servers then keep a connection open for each folder, or stop reporting without notice. |
| Drives never watched | `panels.watch_exclude` | Drive letters such as `DE`; a backslash stands for every network share (UNC path); empty for none | *empty* | Drive letters such as DE, and a backslash (\\) for every network path (\\\\server\\share). Empty: every drive is watched. |
| Read while another program is in front | `panels.watch_background` | On or off | On | On: changes are shown while you work in another program. Off: a change is only noted, and the panel is read once when you come back. |
| Read the panels again when a terminal command ends | `terminal.refresh_panels_on_prompt` | On or off | On | On: when a command in a local or WSL terminal ends, panels with local folders are read again. New files then appear. Needs the shell integration. Not for SSH terminals. |

### Folders > Advanced

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| Archive decoder memory (MiB) | `archive.decoder_memory_mib` | A whole number from 16 to 4096 | 256 | The most memory that unpacking an .xz or .7z file may set aside. An archive that asks for more is refused. Raise it only for an archive you trust. |
| Check a changed archive | `archive.verify_after_update` | On or off | On | On: a changed archive is read back before it replaces the old one; if that fails, the old one stays. Off: no check, which saves time with large archives. |

## Keyboard

### Keyboard > Keys

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| F10 | `keys.f10` | One of Closes dialogs, quits without one (`close_and_quit`), Closes dialogs only (`close_dialogs`), Does nothing (`off`) | Closes dialogs, quits without one | With a dialog open, F10 closes it as Esc does; with none open it quits rCommander. In a terminal panel F10 belongs to the shell. |
| Always underline access keys | `keys.underline_access_keys` | On or off | Off | On: the underlined letters in dialogs always show. Off: they show while you hold Alt, as in Windows. Alt with the letter presses the button either way. |
| Show keys in context menus | `keys.context_menu_shortcuts` | On or off | On | On: the menus that rCommander draws for tabs, the file list and the queue show each entry's key on the right. Off: only the names of the entries. |
| The connection manager opens in its list, on the connection used last | `connections.focus_list` | On or off | On | On: after Ctrl+F, the arrow keys and Enter choose a connection at once, and letters go into the filter. Off: the keyboard starts in the filter field. |
| Cmd works as Ctrl on macOS | `keys.macos_cmd_as_ctrl` | On or off | On | On: Cmd does what Ctrl does, for example Cmd+R refreshes; Ctrl still works. Off: keys with Cmd are left to the system. Keys show with the matching symbol. |

### Keyboard > Shortcuts

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| Shortcuts | `keys.overrides` | Pairs `key=command`, separated by spaces; `key=` takes a standard key away | *empty* | Your changes to the standard keys, as the Shortcuts tab writes them: Ctrl+K=copy gives Ctrl+K the copy, F5= takes F5 away, Ctrl+1=theme:dark:nord-dark switches to the dark Nord theme. The standard keys: [Keyboard shortcuts](keyboard-shortcuts). **Protected.** |

## Terminal

### Terminal > Shell

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| Default shell | `terminal.default_shell` | A short name: letters, digits, `.`, `_` and `-` | *empty* | The shell a new terminal session runs; when it is not installed, the first shell found. |
| Terminal follows the panel | `terminal.follow_panel` | On or off | On | The shell changes to the panel's folder when you switch to the terminal or change the folder. It does so only at an empty prompt, never in a running program. |
| Panel follows the terminal | `terminal.panel_follows` | On or off | On | Switching back to the files shows the folder the shell was last in. |
| Shell integration | `terminal.shell_integration` | On or off | On | Shells (PowerShell, bash, zsh, cmd) tell rCommander their folder and their prompt. Without this, terminal and panel do not follow each other. Applies to shells started from now on. |
| End programs started in a terminal with it | `terminal.end_programs_on_close` | On or off | On | On: closing a terminal, or rCommander, also ends what you started in it, such as ssh or a build. Off: only the shell ends, and those programs keep running unseen. |
| Search in a terminal's output | `terminal.search` | On or off | On | On: Ctrl+Shift+G finds text in the terminal, on the screen and in the lines above it. Off: the key goes to the program. |

### Terminal > Copy and paste

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| Ctrl+C copies selected text | `terminal.copy_ctrl_c` | On or off | On | On: Ctrl+C copies the text selected in a terminal; with nothing selected, it interrupts the running program. Off: it always interrupts. Ctrl+Shift+C copies either way. |
| Right click copies selected text | `terminal.copy_right_click` | On or off | On | On, a right click copies the text selected in a terminal and clears the selection; with nothing selected it pastes (Windows). Off, a right click always pastes. |
| Copy text as soon as it is selected | `terminal.copy_on_select` | On or off | Off | On, letting go of the mouse after selecting text in a terminal copies it at once. Off, selected text is copied with Ctrl+C, Ctrl+Shift+C or a right click. |
| Ctrl+V pastes text | `terminal.paste_ctrl_v` | On or off | On | On: Ctrl+V pastes text into a terminal; without text on the clipboard it goes to the program, which may paste an image itself. Off: it always goes to the program. |
| Right click pastes | `terminal.paste_right_click` | On or off | On | On: a right click pastes when it copies nothing (Windows). Off: it never pastes. Programs that take the mouse, such as tmux, get the click unless you hold Shift. |
| Ctrl+Alt+V pastes an image as a file path | `terminal.paste_image` | On or off | On | On: Ctrl+Alt+V saves the clipboard's image as a PNG and pastes its path, for programs such as Claude Code. In SSH terminals it is uploaded without asking. Off: pastes nothing. |
| Programs may copy to the clipboard | `terminal.osc52_copy` | On or off | On | On: programs in local and WSL terminals, such as Claude Code, may put text on the clipboard (OSC 52), never read it. For servers, the setting below counts too. |
| Programs on a server may copy to the clipboard | `terminal.osc52_remote` | On or off | Off | On: a program on a server may put text on your clipboard unasked (OSC 52), but never read it. Off: only programs in local and WSL terminals may. |
| Shift with the mouse selects text | `terminal.shift_selects` | On or off | On | On: Shift with the mouse selects text even when a program such as Claude Code or vim takes the mouse. Off: such a program always gets the mouse. |

### Terminal > SSH

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| Warn when a login script types a secret without a password prompt | `login_scripts.warn_secret_prompt` | On or off | On | The editor marks a Send secret step that does not follow a wait for a password prompt. The secret could end up in a shell and its history. |
| Answer one-time code questions at the SSH login | `connections.totp_autofill` | On or off | On | On: if a connection has a one-time code seed, rCommander answers the server's question for a verification code. Off: the question stays unanswered, as without a seed. **Protected.** |
| Most agent keys offered per login | `ssh.agent_max_keys` | A whole number from 1 to 20 | 5 | How many keys of your SSH agents a login offers, after the connection's own key. The server counts each one as a try and learns all of them (1-20). **Protected.** |
| Use OpenSSH certificates at the SSH login | `ssh.certificates` | On or off | On | On: a certificate that your CA signed for a key is offered before the key itself. Off: keys log in without certificates, and those of the agents are ignored. **Protected.** |
| Allow port forwards from other computers | `ssh.forwards_lan` | On or off | Off | Lets a port forward listen on an address that other computers can reach, such as 0.0.0.0. The firewall then asks. Off: such a forward does not start. **Protected.** |
| Reconnect port forwards after a lost session | `ssh.forward_reconnect` | On or off | On | On, the next connection through a forward connects its session again; off, a lost session stops its forwards. |
| Show running port forwards in the status bar | `ssh.forwards_in_status_bar` | On or off | On | Shows "Forwards: n" while any are running; the tooltip lists each one. |

## Vault

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| Lock the vault after minutes without use | `vault.idle_lock_minutes` | A whole number from 0 to 1440 | 15 | 0 never locks. Once locked, stored secrets need the master password again. **Protected.** |
| Lock the vault at the latest after hours unlocked | `vault.max_unlocked_hours` | A whole number from 0 to 168 | 8 | Counted from the unlock, however often it is used. 0 sets no limit. **Protected.** |
| Lock the vault when Windows locks or goes to sleep | `vault.lock_on_session_lock` | On or off | On | Win+L, the lock screen, sleep and hibernation lock the vault. **Protected.** |
| Offer the Windows Credential Manager as a secret source | `vault.wincred_source` | On or off | On | A connection can take its password from a generic entry of the Windows Credential Manager, read at every connect. Only on Windows; rCommander never changes the entries. **Protected.** |
| Let connections use shared credentials | `vault.shared_credentials` | On or off | On | Store a user, password and key once and use them in many connections. Off: every connection uses its own again, and the connection manager offers no shared ones. **Protected.** |
| Keep the checkout reason for later connects | `vault.checkout_keep_reason` | On or off | On | A reason given for a PAM system's checkout goes with the connection's later checkouts until rCommander ends. Off, every checkout asks for a new one. **Protected.** |

## MCP server

### MCP server > Server

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| MCP server on | `mcp.http.enabled` | On or off | On | Off: no agent reaches rCommander. What an agent reads goes to its AI provider, which may process it in another country. The tab Approvals sets what it may read. **Protected.** |
| Port | `mcp.http.port` | A whole number from 0 to 65535 | 0 | The port on 127.0.0.1; 0 picks a free one. The server restarts on the new port at once. **Protected.** |
| New token at every start | `mcp.token.rotate_on_start` | On or off | Off | On: each start makes a new token, and a copied one stops working. rcommander mcp finds the new one itself. Off: the token stays until you make another. **Protected.** **Restart.** |
| Allow Code Mode (programs that call reading tools) | `mcp.code_mode` | On or off | Off | On: an agent may send a short JavaScript program that calls reading tools for it. The program cannot write, delete or start anything. Off: agents do not see this mode. **Protected.** |

### MCP server > Approvals

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| Allow confirmation codes without a window | `mcp.ask.headless_code` | On or off | Off | Off: while rCommander is not running, every tool that asks is refused. On: the agent gets a one-time code and should ask you, but nothing proves that you saw it. **Protected.** |
| Minutes an executing call stays allowed | `mcp.ask.exec_session_minutes` | A whole number from 0 to 480 | 30 | How long "Allow here" lets an agent run any command in one terminal or on one server without asking. 0 hides it; a click in the status bar revokes it. **Protected.** |
| Ask before reading or writing outside the panels' folders | `mcp.ask.outside_panels` | On or off | Off | On: you are asked before an agent reads or writes outside the two folders the panels show. Off: only its rights count. Key, credential and start-up files stay refused. **Protected.** |

### MCP server > Log

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| Record the agents' calls | `mcp.audit_log` | On or off | On | On, every tool call an agent makes is kept in the list below with what rCommander decided, its arguments masked. Off, nothing is recorded. **Protected.** |

## Programs

### Programs > Programs

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| Viewer (F3) | `files.viewer` | An absolute path | *empty* | An external program for F3. Empty: rCommander's own viewer. **Protected.** |
| Editor (F4) | `files.editor` | An absolute path | *empty* | The program F4 and Shift+F4 open a file with. Empty: Notepad. **Protected.** |
| Compare tool | `compare.external_preset` | One of Custom (the program below) (`custom`), FileMerge (Xcode) (`file_merge`), Kaleidoscope (`kaleidoscope`), Beyond Compare (`beyond_compare`), Araxis Merge (`araxis_merge`), WinMerge (`winmerge`) | Custom (the program below) | The program that compares two files, for example with Ctrl+Shift+F3. Custom: the program and arguments below. Any other must be in its usual place, or you get an error. **Protected.** |
| External compare program | `compare.external_tool` | An absolute path | *empty* | The program for Custom above, such as WinMerge, Beyond Compare, Meld, KDiff3 or opendiff. Empty: rCommander's own compare window. Shift held at the click opens that window anyway. **Protected.** |
| Arguments of the compare program | `compare.external_args` | A program's arguments: words, double quotes round one with spaces; `%1` is the left file, `%2` the right one | `"%1" "%2"` | %1 is the left file, %2 the right one. Double quotes keep a name with spaces together. Files on a server or in an archive are passed as read-only copies. **Protected.** |
| Git program | `panels.git_program` | An absolute path | *empty* | The git that marks the file lists. Empty: the first git in PATH, then Git for Windows. In WSL, the distribution's own git runs. An agent cannot change this. **Protected.** |
| UnRAR program | `archive.unrar_path` | An absolute path | *empty* | The program that opens RAR archives as read-only folders. Empty: rCommander looks for UnRAR in WinRAR's folder and in PATH. It ships none. An agent cannot change this. **Protected.** |

### Programs > Associations

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| Internal associations | `files.associations` | The internal associations as a JSON list of rules, edited in the window *Internal associations...*; empty for none | *empty* | Commands by file type that Enter and the context menu run ahead of the system's association; F3 and F4 do not use them. **Protected.** |
| Use the internal associations | `files.associations_enabled` | On or off | On | Off: Enter and the context menu use the system's association alone. **Protected.** |
| Load extra commands from all matching types | `files.associations_all_matches` | On or off | Off | The context menu offers the named commands of every rule whose mask matches, not only the first's. **Protected.** |

### Programs > Server files

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| After a server file opened for editing is saved | `remote_edit.upload` | One of Ask (`ask`), Upload without asking (`auto`) | Ask | What happens when you save a server file opened with F4, Enter or an external viewer. rCommander asks whether to upload it, or uploads it at once. **Protected.** |
| Check the server's file before an upload | `remote_edit.check_server_changes` | On or off | On | Before an upload, rCommander looks at the file on the server. If it has changed or is gone since you opened it, you are asked first. **Protected.** |
| Enter opens programs on a server | `remote_edit.open_programs` | On or off | Off | Off: Enter refuses a server file that would run as a program; copy it first (F5). On Windows, every fetched copy is marked as coming from the internet either way. **Protected.** |

### Programs > Virus check

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| Virus check | `scan.enabled` | On or off | Off | Adds "Check for viruses" to the menus. This computer's scanner then checks the files you choose: your virus protection on Windows, ClamAV elsewhere. An agent cannot change this. **Protected.** |
| Largest file for the virus check (MiB) | `scan.max_file_mib` | A whole number from 1 to 1024 | 100 | A larger file is reported as not checked. While it is checked, a file is in memory as a whole. The scanner may have a lower limit of its own. **Protected.** |
| ClamAV address | `scan.clamd_address` | A socket's absolute path (`/run/clamav/clamd.ctl`) or a port of this computer (`127.0.0.1:3310`, `[::1]:3310`); empty to look for it | *empty* | Where ClamAV's service clamd listens: a socket such as /run/clamav/clamd.ctl, or 127.0.0.1:3310. Empty: rCommander finds it. Every checked file goes there; other computers are refused. An agent cannot change this. **Protected.** |
| Check for viruses after unpacking | `scan.after_extract` | On or off | Off | On: unpacked files are checked, except on servers and portable devices. Do not open them before the result is there. Works only while the virus check is on. **Protected.** |
| Check for viruses after copying from a server | `scan.after_download` | On or off | Off | On: files copied here from a server or plugin drive are checked, not from network shares or phones. Do not open them before the result. Needs the virus check. **Protected.** |

## Transfers

### Transfers > Copying

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| Delete permanently where there is no recycle bin | `delete.permanent_without_trash` | On or off | Off | Servers, network shares and WSL folders have no recycle bin. On: F8 and Delete ask there to delete permanently. Off: they delete nothing there; only Shift+Delete does, permanently. |
| Links to folders | `ops.copy_links` | One of Copy the folder's contents (`contents`), Copy the link (`link`), Skip (`skip`) | Copy the folder's contents | What F5 and F6 to another drive or server do with a link to a folder, also a junction. A move never deletes the folder that the link leads to. |
| Ask before quitting while transfers run | `app.confirm_quit_with_transfers` | On or off | On | Quitting, also with F10 or Alt+F4, asks first while jobs run or wait. Most copies and moves come back paused at the next start; other jobs end. |
| Undo a failed multi-rename | `rename.undo_on_failure` | On or off | On | On: if a rename fails halfway, all names are put back at once. Off: files may keep a temporary name; the message lists them, and Undo puts them back. |
| Shift+F6 on several selected items opens a dialog | `rename.selection_dialog` | On or off | On | On: Shift+F6 on several selected items opens a dialog with a mask; \*.old, for example, renames them all. Off: it renames only the item under the cursor. |
| F7 offers the name under the cursor | `mkdir.prefill_cursor_name` | On or off | On | When on, the new folder dialog starts with the name of the file or folder under the cursor, selected, so typing replaces it. When off, it starts empty. |
| F7 leaves out a file's extension | `mkdir.prefill_without_extension` | On or off | On | On: for README.md, F7 offers the name README. A folder's name is offered whole. Takes effect only while F7 offers the name under the cursor. |

### Transfers > Queue

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| One queue job per file or folder | `queue.one_job_per_item` | On or off | On | On: each selected file or folder becomes a job of its own, which you can pause, move or cancel alone. Off: the whole selection is one job. |
| Queue in a window of its own | `queue.window_own` | On or off | On | On: Ctrl+Shift+Q opens the queue in a window that can stay open while you work on. Off: it opens over the main window. |
| Jobs listed under the panels | `queue.strip_rows` | A whole number from 1 to 50 | 5 | How many jobs the background bar under the panels lists, in the order of the queue window (Ctrl+Shift+Q), which shows them all. |
| Show jobs that run at once in the queue | `queue.show_at_once` | On or off | On | On: the queue window also lists the jobs you confirmed with OK, which run at once, in a group at the top. Off: it lists only the queued jobs. |
| Show the speed of all running jobs together | `queue.total_speed` | On or off | On | On: when several jobs run, the queue window shows how many and their combined speed. Off: it shows only the speed of the selected job. |
| Leave out the lane column while all jobs share one lane | `queue.hide_single_lane` | On or off | On | The lane column says what a job waits for, such as Local or a server. On: it is left out while all jobs share one lane. Off: it always shows. |
| Packing, checksums, sync and multi-rename run at once | `queue.tools_at_once` | On or off | On | On: packing, unpacking, checksums, splitting, combining, synchronizing and multi-rename start at once, even beside a running copy. Off: they wait in the queue behind the jobs before them. |
| Transfers at once in all | `transfers.max_running` | A whole number from 1 to 16 | 4 | How many copies and moves run at the same time altogether; a drive on this machine always takes one at a time. |
| Transfers at once per server | `transfers.per_connection` | A whole number from 1 to 8 | 2 | How many copies and moves to or from one server run at the same time; the others wait in the queue. |
| Speed limit for servers (KiB/s) | `transfers.speed_limit_kib` | A whole number from 0 to 1048576 | 0 | What all transfers with servers together move per second at most. 0 is no limit, 32 the smallest one. Holds at once; local copies are never slowed. |

### Transfers > Servers

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| Look up FTP links when listing | `ftp.resolve_links_in_listing` | On or off | Off | On: each listing asks the server where its links lead, which takes longer. Off: rCommander asks only when you enter, open or copy a link. Applies to new connections. |
| Ask before a password goes over plain FTP | `ftp.ask_plaintext` | On or off | On | On: rCommander asks before it sends your user name and password unencrypted to an FTP server without TLS. Off: it logs in at once and only warns afterwards. **Protected.** |
| Upper and lower case on SFTP servers | `sftp.case_sensitivity` | One of Detect for each server (`auto`), Different names (Linux, Unix) (`sensitive`), One name (Windows, macOS) (`insensitive`) | Detect for each server | Whether a server takes Data and data for one name, as on Windows and macOS. Detect: rCommander finds out by itself and writes nothing. Applies to new connections. |
| Rights of a completed SFTP upload | `sftp.upload_rights` | One of Everyone may read (rw-r--r--, 644) (`644`), The group may write too (rw-rw-r--, 664) (`664`), Only you (rw-------, 600) (`600`) | Everyone may read (rw-r--r--, 644) | The rights a file gets once its upload is complete; until then, only you can read it. A file overwritten in place keeps its own. Applies to new connections. |
| Copy directly on the SSH server | `transfers.copy_on_server` | On or off | On | Copies within one SSH server are made by the server, if it can. The contents do not cross your line. Off, they go through this computer. |
| Inventory sync every (minutes) | `inventory.refresh_minutes` | A whole number from 0 to 10080 | 60 | How often each server inventory synced before is synced again; 0 syncs only when you ask (0-10080). |

### Transfers > Advanced

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| Copy buffer (KiB) | `transfers.buffer_kib` | A whole number from 16 to 16384 | 256 | How much of a file one read and one write move, for copies and moves on this machine and to and from servers. Takes effect from the next copy. |
| Retries after a lost connection | `transfers.retry_count` | A whole number from 0 to 10 | 3 | How often a transfer tries again when the connection breaks; it continues where it stopped. After that, the job pauses until you choose Resume. 0 pauses at once. |
| First wait before a retry (seconds) | `transfers.retry_delay_secs` | A whole number from 1 to 300 | 5 | How long a transfer waits before its first retry after a lost connection; each further wait is twice as long. |

## Plugins

### Plugins > Installed

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| Run plugins | `plugins.enabled` | On or off | On | Off: no plugin runs, and the built-in viewer shows every file. The plugins stay installed and keep their own switches. **Protected.** |

### Plugins > Settings

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| Load the viewer plugins after the start | `plugins.preload_viewers` | On or off | On | On: the viewer plugins load in the background after the start, so the first file opens without a wait. Off: they load when you open the first file. **Protected.** |
| Show a viewer plugin's text in colour | `plugins.viewer_token_colors` | On or off | On | On: a viewer plugin's text shows keys, strings, numbers and comments in the theme's colours, as an editor does. Off: plain text. Hex and binary views are never coloured. **Protected.** |
| Extensions given to a plugin | `plugins.associations` | Pairs `extension=plugin id`, separated by spaces | *empty* | Pairs such as csv=\<plugin id\>, separated by spaces: this plugin then opens such files first. cpio=no-packer keeps packer plugins away. Built-in archive formats stay built in. **Protected.** |
| Latest calls listed per plugin | `plugins.recent_calls_shown` | A whole number from 0 to 100 | 10 | How many of its latest calls a plugin's details list, and the MCP tool plugins\_list answers with. 0 leaves the list out; the summary stays. **Protected.** |

### Plugins > Advanced

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| Failures before a plugin is suspended | `plugins.crash_limit` | A whole number from 1 to 10 | 3 | A plugin that crashes, hangs or runs out of memory this many times within five minutes is suspended until you resume it on this page (1-10). **Protected.** |
| Largest text a viewer plugin may write (MiB) | `plugins.viewer_output_limit_mib` | A whole number from 1 to 4096 | 256 | A viewer plugin's text output stops at this size (1-4096 MiB); the viewer shows what came so far. **Protected.** |
| Largest file a compare plugin is handed (MiB) | `plugins.compare_limit_mib` | A whole number from 1 to 256 | 16 | Two files are compared by structure (JSON, CSV) only up to this size each (1-256 MiB); larger ones are compared line by line, and the compare window says why. **Protected.** |
| Development mode: accept unsigned plugins | `plugins.development_mode` | On or off | Off | For plugin authors: unsigned packages can be installed and run. Otherwise leave it off: only a signature tells you who made a plugin. **Protected.** |

A plugin's own settings are declared in its manifest and stored as `plugin.<id>.<key>`,
protected like these; they are changed on the tab *Installed* with the plugin selected. The
bundled viewers' settings are described in [Plugins](plugins#the-bundled-viewers).

## Import/Export

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| Export the settings | `exchange.export.settings` | On or off | On | Whether the next export starts with the settings ticked: every setting of this dialog, the protected ones too. The MCP token, the vault and the window positions are never exported. |
| Export the connections | `exchange.export.connections` | On or off | On | Whether the next export starts with the connections ticked: folders, hosts, users, key paths and login scripts. Passwords and keys go along only if you tick them in the export. |
| Export the trusted host keys and certificates | `exchange.export.trust` | On or off | On | Whether the next export starts with the trusted SSH host keys and TLS certificates ticked. |
| Export the hotlist and tabs | `exchange.export.hotlist` | On or off | On | Whether the next export starts with the directory hotlist and the folder tabs ticked. Places on a server or inside an archive are not exported. |
| Encrypt exports | `exchange.export.encrypted` | On or off | On | Whether the next export starts encrypted with an export password of its own. Each export keeps the choice it was made with. **Protected.** |
| Automatic backups to keep | `backup.keep` | A whole number from 1 to 1000 | 10 | After each backup into the backup folder, the oldest backups with a generated name beyond this number are deleted. Backups you named yourself are never deleted. **Protected.** |

## Updates

| Setting | Key | Values | Default | Description |
| --- | --- | --- | --- | --- |
| Check for updates automatically | `update.check_enabled` | On or off | On | On: rCommander regularly asks github.com, or your mirror, for a new version. GitHub sees your IP address and your rCommander version, nothing else. Check now always works. **Protected.** |
| Hours between checks | `update.check_interval_hours` | A whole number from 1 to 168 | 24 | The first check comes a few minutes after the start, then one every this many hours (1 to 168). **Protected.** |
| Channel | `update.channel` | One of Stable (`stable`), Beta (`beta`) | Stable | Stable offers only finished versions, beta pre-releases too. Until you choose, the channel of your version applies. You are never offered an older version than yours. **Protected.** |
| Update source | `update.source` | An `https://` folder serving the update manifests; empty for the official releases | *empty* | Empty: the official releases on GitHub. Or a mirror: an https:// folder with the same files. They are checked with the key built into rCommander all the same. **Protected.** |
| Proxy for updates | `update.proxy` | Empty for the system's proxy, `direct`, or `http(s)://host:port` without a login | *empty* | Empty: the system's proxy. direct: none. Or http://host:port or https://host:port. A proxy that asks for a login is not supported; copy the download address instead. **Protected.** |
| Show what is new after an update | `update.whats_new_after_update` | On or off | On | The first start after an update says so once; What's new opens the changelog. **Protected.** |
| Install updates automatically | `update.auto_install` | One of Off (`off`), When quitting (`on_quit`), When idle (`when_idle`) | When quitting | When quitting: a new version is downloaded and installed as you quit. When idle: also restarts after the minutes below without input, jobs, terminals or dialogs. Off: you install it. **Protected.** |
| Minutes without input before an idle update | `update.idle_minutes` | A whole number from 5 to 240 | 30 | How long nothing may happen before "when idle" restarts into the update (5 to 240). **Protected.** |
| Days to keep the database copy after an update | `update.backup_retention_days` | A whole number from 0 to 3650 | 14 | The database is copied before every update. The newest copy is deleted after this many days, older ones after the next successful update. 0 keeps it forever. **Protected.** |

249 settings on 13 pages: 59 protected, 6 taking effect at the next start.

> Generated by `scripts/settings-reference.sh` from the program's own list of settings. Do not edit this
> page by hand.
