# Tools

> **Pre-alpha.** Everything on this page is in the current build; most of it still waits for its
> acceptance on Windows.

**Windows of their own.** *Find files*, *Multi-rename*, *Compare*/*Synchronize directories*,
the checksum results and each Lister open as windows of their own: move them, resize them, and
they open where you left them. Beside *Find files*, the compare window, the checksum results and
Lister you work on in the main window - its keys go to the panels while the other window does not
have the keyboard; asking again (Alt+F7, a new comparison) brings the window to the front. When a
copy or move asks a question (a file exists, a file cannot be read) while one of these windows has
the keyboard, the main window comes to the front, where the question is. *Multi-rename* keeps the main window waiting until it closes. The smaller
dialogs are windows of their own too, and keep the main window waiting
until they close: copy, move, new folder and delete (F5 to F8), the overwrite and error
questions and the progress window, backup, restore, export and import, properties, quick
connect, connecting and disconnecting network drives, pack and unpack, creating checksums, split
and combine, the directory hotlist and *Run command*. The small questions - an AI agent's call
(starting on *Deny*), a host key, a certificate, an archive password, quitting while jobs run -
open in a window above the one they belong to, one at a time. The X of the title bar and Alt+F4 do what Escape does
there. Settings page *Appearance*, tab *Window*, *Dialogs in windows of their own*, switches this off: they
then open over the main window.

## Find files

**Alt+F7** opens *Find files*, starting in the active
panel's folder.

- **General:** *Search for* - masks such as `*.txt;*.md`, exclusions after `|`, or a *Regular
  expression*; *Case sensitive*; *Search in* one or more folders separated by `;`; *Search depth* (empty for all
  levels). *Find text* searches inside files, with *Whole words*, *Regular expression*, *Not
  containing* and *Skip binary files*; the encodings UTF-8, UTF-16 LE, UTF-16 BE and ANSI
  (Windows-1252) can be ticked, none ticked means automatic - as the viewer reads a file: a byte
  order mark, UTF-16 without one, UTF-8, else ANSI. *Recent* holds the masks you searched
  before.
- **Advanced:** size (*Size at least*, *at most*, in bytes or with k, M, G), age (*Not older than*
  so many days, or *Modified from* ... *to* as YYYY-MM-DD), *Find* files, folders or both, the
  attributes *Hidden*, *Read-only*, *System* and *Archive* (*Either*, *Set*, *Not set*), *Follow
  links to folders*, *Skip hidden files and folders*.
- **Plugin field** (Advanced tab): a field of an enabled [content plugin](plugins#columns-from-plugins), a
  comparison and a value, such as *Image facts: Width* `>=` 1920. Numbers, dates and times take `=`,
  `!=`, `<`, `<=`, `>` and `>=`; texts `=`, `!=` and *contains*, upper and lower case alike; yes/no and
  choices `=` and `!=`. Write a date as YYYY-MM-DD and a time as HH:MM or HH:MM:SS; for a date with a
  time, a day alone means the whole day. Only files on this computer's drives and in WSL are read,
  never ones kept only in the cloud, and a file without a value is never found. Name, size and date
  are checked first, so set them to make the search faster.
- **Find duplicate files** (Advanced tab) finds files that exist more than once below the
  folders searched, by *Same name*, *Same size* and *Same contents* in any combination. Contents
  are compared only among files of one size, first by their first 64 KiB, then whole; a hard link
  is not counted as a copy. The hits come in groups, a line before each; *Feed to listbox* hands
  the panel the files with their groups. Key and credential files are never read.
- **Search archives** (General tab) enters zip, 7z and tar files (plain or compressed with gzip,
  xz, bzip2 or zstd) and the archives an installed packer [plugin](plugins) reads as if they were folders, one level below the folder that holds them; masks,
  text, filters and depth work inside them as outside. It searches archives on this computer's
  own drives and in WSL only - on a server or a device the box is off and its tooltip says why.
  An archive inside an archive is not opened; an encrypted entry, or an archive the archive
  limits stop (see [Archives](archives#safety)), is skipped while the search goes on. A hit shows
  as `backup.zip › docs\notes.txt`. *Find files starts with Search archives ticked* (Settings,
  page *Folders*, tab *Search and filters*) sets the box's start.
- **Everything** (General tab, Windows): where [Everything](https://www.voidtools.com) 1.4 or
  later runs, tick *Everything*, or type `ev:` before the masks, and the candidates come from
  Everything's index instead of a walk through the folders. Exclusions, filters, depth, hidden
  files and the text search stay rCommander's: every candidate is checked as in a normal search,
  so the hits are the same, only sooner. A regular expression, *Search archives* or a folder
  outside the drives walks the folders as before; so does a search when Everything does not
  answer within 10 seconds. *Find files offers Everything* (Settings, page *Folders*, tab *Search and filters*) hides the
  box.
- **Enter** (*Start search*) runs the search in the background; hits appear while it runs, and
  **Stop** or Esc ends it.
- **Go to file** (or a double-click on a hit) shows the hit's folder in the panel with the cursor
  on it. **F3** and **F4** view or edit the hit.
- **Feed to listbox** shows every hit flat in the panel, like the [branch view](panels#branch-view):
  copy, move, delete and open act on the real files.
- **Hits inside archives:** *Go to file* opens the archive at the hit, F3 and F4 view or edit a
  read-only copy. *Feed to listbox* shows the hits themselves when all of them lie in one
  archive; otherwise each archive with hits stands in the list once, beside the other hits.
- Closing keeps the form and the hits; Alt+F7 shows them again.
- Protected files (keys, credentials) are never searched inside.
- An assistant can search archives over [MCP](mcp) (`files_search` with
  `archives`), but never through Everything, and find duplicates and select among them
  (`files_find_duplicates`, `panel_select_duplicates`).

### Selecting duplicates

**Num+** over a fed list of duplicates opens *Select duplicate files* to
mark the copies you want to delete or move:

- **Files** tab: a *Rule* - *By name or mask* (*Select files matching the mask*, *Unselect files
  matching the mask*), *By date in each group* (*All older files*, *All newer files*, *Just the
  oldest file*, *Just the newest file*) or *By size in each group* (*All larger than the smallest
  file*, *All smaller than the largest file*, *Just the largest file*, *Just the smallest file*).
- **Select by folder** tab: the folders the duplicates lie in, each to *Select* or *Remove* by a
  *Pattern*, with *Also select all subfolders* and *Apply this pattern only to the direct parent
  directory*; *All*, *None* and *Reverse*.
- *Leave at least one file in each group unselected* keeps one per group - the *Newest*,
  *Oldest*, *Largest*, *Smallest*, *First in the list* or *Last in the list* - so a group is
  never selected whole.
- *Apply* marks and keeps the dialog open, *OK* marks and closes it.

## Disk usage (Ctrl+Shift+L)

**Ctrl+Shift+L** (**Commands > Disk usage...**) shows where the space below the panel's folder
goes: its subfolders largest first, with *Size*, *Share*, *Files* and *Folders*, and a row
*(files in this folder)*. The sums fill in as the folders are read, every fifth of a second;
**Escape** or *Stop* stops reading, and the sums then count what was read.

- **Enter** goes into a folder, **Backspace** (*Up*) back up, **Ctrl+Enter** (*Show in panel*)
  opens the folder in the panel, **Ctrl+R** (*Read again*) reads it all again.
- The tab *Largest files* lists the largest files found; *Feed to listbox* hands them to the panel
  as a flat list.
- *Disk usage shows* (Settings, page *Folders*, tab *Drives*): the bytes of the files, or the space they occupy
  on the volume where the file system says (a dash elsewhere). *Largest files listed*: 10 to
  1000.
- Folders that cannot be read are counted and named; reading stops at 1,000,000 folders.

An assistant gets the same sums over [MCP](mcp) (`files_disk_usage`).

## Lister (F3)

**F3** opens the file under the cursor in Lister, rCommander's viewer - or in your own viewer if you
set one in Settings, page *Programs*, tab *Programs*, *Viewer (F3)*. Lister reads the file a page at a time, so a
file of any size opens at once.

Each Lister is a window of its own, titled *Lister - [path]*: open several
side by side, move one behind the main window, work on in the panels beside it. A new Lister opens
where the last one is or was. **Esc**, **F10** or the window's X close that Lister only. With
*Dialogs in windows of their own* off, Lister covers the main window instead, one over the
other, and Esc closes the top one.

| Key | Action |
| --- | --- |
| 1 / 2 / 3 / 4 | Text, binary (80 columns), hex, image |
| 5 | Markdown file: the preview or the text |
| A / S / 6 / 8 | ANSI (Windows-1252), ASCII (DOS, CP437), UTF-16 LE, UTF-8 |
| E | Next encoding (also UTF-16 BE, Latin-1 and CP437) |
| W | Line wrap on or off |
| T | Tab width 8, 4 or 2 |
| N / P | Next / previous file of the panel; after F3 with files marked, of the marked files only (switch: *N and P step through the marked files*, Settings, page *Viewer*, tab *Display*); after Shift+F3 none |
| F2 | Read the file again |
| F7, Ctrl+F | Search: text with or without *Match case*, or *Hex bytes* such as `4F 6B 0A`, forward or *Backward* |
| F3 / Shift+F3 | Next / previous match |
| Ctrl+G | Go to an offset: `0x1F`, `$1F`, `1Fh` or decimal |
| Arrows, PgUp, PgDn, Space, Home, End | Scroll |
| Ctrl+A, Ctrl+C | Select the whole text (not just the page shown), copy the selection |
| Ctrl++ / Ctrl+- (also Ctrl+Num+ / Ctrl+Num-), Ctrl+wheel | Text a step larger / smaller |
| Ctrl+0 | Text back to the viewer font size |
| Esc | Close (a running search or an open bar first) |

- The status line shows mode, encoding, line endings and the position in the file. A search runs
  over the whole file with its progress in the status line; Esc stops it. A file is read only
  where it is shown, also on a server: on FTP the end or the middle of a large file opens at once,
  and a search backwards reads ahead in growing pieces over one connection each, so a match near
  the start of a 256 MiB file is found in seconds.
- Select text with the mouse. **Ctrl+A** selects the whole text of the file, not only the page
  you see; it stays selected while you scroll, and **Ctrl+C** then copies all of it, up to 4 MiB
  (a larger file says so - select a part with the mouse). A click or a search match selects in
  the page again. In the binary and hex views Ctrl+A and Ctrl+C take the page shown.
- **Text size**: **Ctrl++** and **Ctrl+-**, or **Ctrl** with the mouse wheel, make the text a
  step larger or smaller, from 6 to 72 points, in the text, binary, hex, DOS and Markdown views;
  **Ctrl+0** goes back to the viewer font size. The status line names the new size, and the line
  at the top stays at the top. The size stays with that Lister, also for the files **N** and **P**
  step to; the next Lister opens at the viewer font size again. Settings, page *Viewer*, tab *Display*: *A
  changed text size* - *Is saved as the viewer font size* stores every change there instead, so
  every viewer opens at it (Ctrl+0 then stores the default 13); *Ctrl+wheel, Ctrl++ and Ctrl+-
  change the viewer's text size* off turns the keys off.
- **Images** (PNG, JPEG, GIF, WebP, BMP, ICO) show fit to the window or zoomed: Num+, `+` or `=`
  larger, Num- or `-` smaller - with Ctrl, or Ctrl and the mouse wheel, too, Ctrl+0 fits again -
  **F** fit or 100 %, **R** and **Shift+R** turn a quarter right or left (not
  saved). A picture with more than 32 million pixels - a long scan, a panorama - is shown scaled
  down to that many, its own size still in the status line and for the zoom (Settings, page *Viewer*, tab *Display*: *Largest picture shown at full detail*). Only files above 256 MiB, 256 million
  pixels or 32768 pixels a side are refused, and a damaged one says so.
- **Photo EXIF:** a JPEG, PNG or WebP photo with EXIF data offers it as a second view - **7**
  switches between the picture and a tree of the groups *Image*, *Photo*, *GPS*,
  *Interoperability* and *Thumbnail* with their fields. Only the EXIF block is read. *Show a
  photo's EXIF beside the picture* (Settings, page *Viewer*, tab *Display*) turns it off.
- **Certificates and keys:** a certificate, certificate request or key file - `.pem`, `.crt`,
  `.cer`, `.csr`, `.key`, `.pub`, `.der`, a PEM bundle such as `fullchain.pem`, OpenSSH keys
  (`id_ed25519`, `id_rsa.pub`) and `authorized_keys` - opens as its checks and its objects: the
  text first, **7** switches to the same as a tree.
  - **Checks**, one line each as OK, INFO, WARN or ERROR: expired or not yet valid, expires soon,
    how the certificates in the file chain together (issuer found, wrong order, self-signed
    root, issuer missing), whether a private key belongs to a certificate in the same file, weak
    keys (RSA below 2048 bits, DSA) and weak signatures (SHA-1, MD5). Signatures themselves are
    not verified, and the checks say so.
  - **Each object**: for a certificate its subject, issuer, serial, validity and days left,
    alternative names, key usage, basic constraints, key, signature algorithm, SHA-1 and SHA-256
    fingerprints and key identifiers; for a request its subject, key and requested extensions;
    for a key its type, size, whether it is encrypted, and its fingerprints.
  - **Private keys stay private**: a private key is shown only by its type, size, encryption and
    the fingerprint of its public half - never its contents. An encrypted key is never decrypted
    and no password is asked for. PKCS#12 files (`.p12`, `.pfx`) are named as not supported;
    files above 4 MiB open as they are.
  - Settings, page *Viewer*, tab *Formats*: *Show certificates and keys with their checks*
    off opens such files as they are; *Warn this many days before a certificate expires* (30 by
    default, 0 never warns).
- **Viewer plugins** colour many more formats - JSON, XML, YAML, CSV, configuration files,
  scripts, SQL, Dockerfiles, Makefiles, server configuration, diffs, logs, web code, SVG and
  C-like languages from C to Rust - and show the text of Word, Excel, PowerPoint and PDF
  documents and the facts of audio and video files, chosen by the file's extension or its whole
  name; **7** switches between a plugin's views. See [Plugins](plugins#the-bundled-viewers).
- **.nfo and .diz** open in the DOS character set (code page 437) without wrapping, so their
  box-drawing art stays whole; **S** switches any text to DOS, **A** back to ANSI (Settings, page *Viewer*, tab *Formats*: *Open as DOS text (code page 437)* lists the extensions). DOS text draws its lines
  exactly as tall as the font's full block, so the block characters of the art join without gaps;
  *Let the blocks of DOS art touch* switches that off.
- **Markdown** (`.md`, `.markdown`) shows as a preview: headings, emphasis, lists, quotes, code
  blocks and `inline code` in a monospaced font - the viewer's when it is one, else the
  theme's - tables and links, light and dark as the window is. **5** switches
  between the preview and the text; 1 to 4, a search or an
  encoding key show the text. Settings, page *Viewer*, tab *Display*, *Show Markdown files as a preview* off
  opens such files as text, and 5 still shows the preview.
  - A code block tagged with a common language - ` ```rust `, ` ```json `, ` ```yaml `,
    ` ```toml `, ` ```ini `, ` ```sh `, ` ```python `, ` ```js ` / ` ```ts `, ` ```sql `,
    ` ```c ` / ` ```cpp `, ` ```powershell `, ` ```xml ` / ` ```html `, ` ```diff ` - shows its
    keywords, strings, numbers and comments in the theme's colours. A block without a tag, with
    another one, or over 64 KiB stays plain. Settings, page *Viewer*, tab *Display*: *Colour
    code blocks in the Markdown preview* off leaves every block plain (for files opened
    afterwards).
  - Select in the preview as in a browser: drag with the mouse, also across paragraphs, lists,
    tables and code; **Shift**+click extends, a double click takes a word, a triple click a line.
    **Ctrl+A** selects the whole document, also what is scrolled out of sight, **Ctrl+C** copies
    the selection as plain text. Settings, page *Viewer*, tab *Display*, *Select and copy in the Markdown preview* off turns this off for the files
    opened afterwards.
  - The file is never trusted: images are not loaded, only their alt text shows; HTML in the
    file is shown as text, never run; a link opens only on a click and only when it is `http`,
    `https` or `mailto`, in your browser or mail program. Any other link (`file:`,
    `javascript:`, a relative one) never opens - the status line says so; hover a paragraph to
    see where its links lead.
  - A file over 4 MiB opens as text, and the status line says why.

## Quick View (Ctrl+Q)

**Ctrl+Q** turns the other panel into a preview of the entry under the cursor, and back. It
follows the cursor: a file shows as in Lister - a Markdown file as its preview - a folder as its
number of files and folders and the size of its files. **Tab** into the Quick View gives it
Lister's keys; **Ctrl++**, **Ctrl+-** and **Ctrl+0** size its text there, and the size stays
as the cursor moves on.

In a folder on this computer Quick View shows each entry at once. On a server, on a device or
inside an archive it shows an entry once the cursor has rested on it for a moment, so holding an
arrow key through a long folder reads only the entry you stop at; an entry you left before it
was read is no longer waited for. *Quick View waits on servers (milliseconds)* in Settings >
Viewer > Display sets the wait (300 by default, 0 for none).

Quick View can also stand docked in a column right of the panels, beside both: see
[Favorites and preview columns](panels#favorites-and-preview-columns).

## Multi-rename

![The multi-rename dialog for the six marked photos IMG_2041.jpg to IMG_2046.jpg: the name and extension masks, search and replace, case and counter, and the preview of the old and new names](images/screenshots/multi-rename.png)

**Ctrl+M** opens the multi-rename tool on the selected files, or on the file under
the cursor. It renames nothing until you press *Start*; Escape closes it without a change.

- **Rename mask** (Alt+N) and **Extension** (Alt+X) take the placeholders below; the buttons
  beside them and *More placeholders* add one at the end of the mask you typed in last. A mistake
  in a mask shows under it with its position.
- **Search for** (Alt+S) and **Replace with** (Alt+R): several terms separated by `|`, with
  *^ Case*, *1x* (only the first hit), *[E]* (also in the extension), *RegEx* and *Subst.*
  Without *RegEx*, `*` matches any text and `?` one character; in *Replace with* the first `*`
  or `?` puts back what the first one of the search matched, the second the second, and so on
  (with one search term only).
- **Upper/lower case** (Alt+C) for the whole new name - also *First Letter Of Each Word, Title
  Words (of, the...) Lower*; *Counter* (Alt+T) with start, step and digits for `[C]`.
- **The preview** lists old name, new name and conflict for every file and follows each input.
  While there is a conflict, *Start* stays off. Ctrl+Up and Ctrl+Down move a file, Alt+O sorts by
  the old name - the order is what the counter counts.
- **A `\` in the new name** moves the file into a subfolder of its folder, made when it is
  missing (`photos\[N]`). A name that leaves the folder - `..\x`, `C:\x`, `\\server\x`, an empty
  part such as `a\\b` - is a conflict, never a rename.
- **Presets**: type a name and *Save* (F2); *Rename* and *Delete* manage them, *<Default>*
  (Alt+D) resets every field, *Last used* brings back the last rule. Presets survive a restart.
- **Write a log** (Alt+L) writes each `old → new` pair carried out to a file you name (or pick
  with **Browse...**).
- **Undo** (Alt+U) reverses the last multi-rename; pressed again, the step before it, and so on.
- **More...** (Alt+M, or Shift+F10) has:
  - *Names from file...* and *Names from clipboard*: the n-th line becomes the n-th file's new
    name (UTF-8, UTF-16 or ANSI; at most 10,000 names, 1 MiB). The masks are locked meanwhile -
    *Masks again* gives them back -, every name is checked like any new name, and a file without
    a line is a conflict.
  - *Edit names...*: the new names open in your editor (Settings, page *Programs*, tab *Programs*). Save them
    there, then press *Take names* in the dialog (or *Cancel*).
  - *Next step* (**F5**): after a rename without errors, the new names become the old ones and
    the rule goes back to *<Default>*, so a second rule works on the result of the first. Each
    step is its own rename and its own *Undo*.

An AI assistant can do the same over [MCP](mcp): preview, run, undo, and keep
presets.

Placeholders (upper and lower case matter):

| Placeholder | Stands for |
| --- | --- |
| `[N]` | The name without the extension |
| `[E]` | The extension |
| `[A]` | The name with the extension |
| `[P]`, `[G]` | The parent folder's name, the grandparent's |
| `[N1]` | One character (the first); `[N-1]` the last |
| `[N2-5]`, `[N2-]` | Characters 2 to 5, 2 to the end |
| `[N2,5]` | Five characters from the second |
| `[N-8,5]`, `[N-8-5]`, `[N2--5]`, `[N-5-]` | Counted from the end: five from the 8th-last, the 8th-last to the 5th-last, 2 to the 5th-last, the 5th-last to the end |
| `[C]` | The counter with the rule's start, step and digits |
| `[C10+5:3]` | A counter of its own: start 10, step 5, 3 digits (each part optional); `:a` as many digits as the last number needs |
| `[Y]`, `[y]`, `[M]`, `[D]` | Year, two-digit year, month, day of the modification time |
| `[h]`, `[H]`, `[m]`, `[s]`, `[i]`, `[i1]` | Hour (24), hour (12), minute, second, am/pm, a/p |
| `[YMD]`, `[hms]` | Several date parts in one bracket |
| `[B0]` ... `[B9]` | The parent folder, the grandparent, and so on up |
| `[B+0]` ... `[B+9]` | The path from the root: the drive (on a network path the server), the first folder, the second; a range after `_`, such as `[B+1_2-5]` |
| `[C+1/100]` | A counter in steps of a hundredth, its whole part: `[C+1/100]\[N]` puts every 100 files into a subfolder of their own |
| `[Caa+1]`, `[CAAA]` | A counter in letters, starting at `aa` (`AAA` in upper case); after `zz` comes `aaa` |
| `[d]`, `[t]` | The date and the time in your system's format, `/` written as `-` and `:` as `.` (Linux and macOS: `YYYY-MM-DD` and `hh.mm.ss`) |
| `[T1]`, `[T2]`, `[T3]` | The date fields after it read the modification time (`[T1]`, the default), the time the dialog was opened (`[T2]`) or the time the options last changed (`[T3]`); an offset such as `[T1+60m]` adds (`s`, `m`, `h`, `D`, `M`, `Y`) |
| `[S]` | The size in bytes (a folder's is 0) |
| `[X]`, `[X+]` | The text on the clipboard (`* ? : \| " < >` as `_`); `[X]` is an error with an empty clipboard, `[X+]` puts nothing in then |
| `[I]` or `[I1]`, `[I0]` | From here on a folder's name has no extension (`[N]` is the whole name, `[E]` empty); `[I0]` ends it |
| `[U]`, `[L]`, `[F]`, `[n]` | From here on upper case, lower case, each word capitalised, unchanged |
| `[f]` | From here on each word capitalised, but English title words (`a`, `of`, `the`, ...) lower case except at the start and the end |
| `[=image.width.px]` | What an enabled content plugin reads from the file, see below |
| `[[]`, `[]]` | A literal `[` or `]` |

The ranges work on `[E]`, `[A]`, `[P]` and `[G]` too, and after `_` on `[B...]`. `[T...]` and
`[I]` carry from the name mask into the extension mask. Anything else in brackets is an error that
names its position - also `[T4]` (EXIF time), which rCommander does not have.

**Plugin fields:** with a [content plugin](plugins#columns-from-plugins) enabled, *Plugin fields* lists what
it can read from the files; `[=image.width.px]` puts a picture's width into the name. The unit (`px`) may be
left out, and `[=image.width.px:1-2]` takes the first two characters. The preview fills in while the
files are read. Characters a name cannot hold become `_`. A file without a value, or whose value is
still being read, is a conflict, so nothing is renamed until that is resolved. *Start* renames
exactly to the names you saw; if a file changed since, nothing is renamed and the preview is made anew.

- **Preview first:** every new name, and every conflict - two entries getting the same name, a
  name already taken, a name Windows refuses. A plan with a conflict renames nothing.
- **Swaps and rings** (`a` → `b` → `a`) and case-only changes (`readme.TXT` → `README.txt`) work,
  through temporary names. A name another program takes in the moment before a rename is never
  overwritten.
- **A rename that fails halfway** through a swap or a ring is undone at once: every name is as
  before, and the message names the first error. With *Undo a failed multi-rename* (Settings,
  page *Transfers*, tab *Copying*, on) switched off, or when undoing fails too, it stops there and lists each
  file left under a temporary name with the name it was to get; **Undo** puts them back.
- **Undo** reverses the latest multi-rename as far as it got, also after a cancel or a crash, and
  refuses as a whole when an entry has changed since.
- Key and credential files are never renamed this way.

## Compare files by content

**Ctrl+Shift+F3** compares two files side by side: the two selected files of the active panel,
or the files under the cursors of both panels. Changed, inserted and deleted lines are tinted;
**Alt+Down** and **Alt+Up** jump to the next and previous difference. *Ignore white space*,
*Ignore case* and *Ignore line endings* compare again. Text is read as the viewer reads it
(UTF-8, UTF-16 with or without a byte order mark, else ANSI with €, quotes and dashes). A binary
file, or one too large to compare
line by line, is compared byte by byte: both sizes and the first differing byte.

The conflict question of a copy (*When a target exists*) has a *Compare* button that opens the
two files the same way; the question waits underneath.

### Comparing by structure

With a **compare plugin** installed (see [Plugins](plugins)), structured data - such as JSON or
CSV - can be compared by what it means rather than line by line, such as records matched by a
key instead of by their place in the file. When an enabled compare plugin
claims both files, *Structure view* appears in the compare window: a table of the changes with
their path, column, kind and old and new value, filtered by kind - *Added*, *Removed*, *Changed*,
*Moved*, each with its count. **Enter** or a click shows a change in the text view at its line.
If the data is the same, the window says only order or formatting differ.

Each file is handed to the plugin whole, up to *Largest file a compare plugin is handed (MiB)*
(Settings, page *Plugins*, tab *Advanced*; 16 MiB, 1 to 256); larger files, and a plugin that fails, are compared
line by line with a note why. At most 10,000 changes are listed. Key and credential files never
go to a plugin. Without a compare plugin, or without its licence, the window compares lines as
before. An assistant asks for the same over MCP (`files_compare` with `mode` `structure`).

### Editing in the compare window

The compare window can change the files - line by line:

| Key | Action |
| --- | --- |
| F6, Alt+M | *Edit mode* on or off; a cursor marks a row and a side |
| Up, Down | Move the cursor |
| Ctrl+Left / Ctrl+Right | Left / right side |
| Enter | Edit the line under the cursor in a field |
| Insert / Delete | Add a line / delete the line |
| Alt+Right / Alt+Left, *Copy ->* / *Copy <-* | Copy the block of differences under the cursor to the right / left side |
| Ctrl+Z, Alt+Backspace (*Undo*) | Undo, up to 1000 steps |
| Ctrl+Y | Redo |
| Ctrl+S (*Save*) | Save the changed sides |

Saving writes each file back in its own encoding, byte order mark and line endings; a local file
is written under a temporary name beside it first and takes its name only when it is complete.
If a file changed on disk since it was compared, *Overwrite*, *Reload* or *Cancel* is asked.
Closing the window, comparing again, quitting rCommander or installing an update with unsaved
changes asks *Save*, *Discard* or *Cancel*; a line you are still typing counts as a change.

A side stays read-only - with a note saying why - when it lies inside an archive, is larger than
4 MiB, or would not be written back byte for byte as it was read. Free editing across several
lines and binary files are not edited.

### An external compare program

Choose your program under *Compare tool* (Settings, page *Programs*, tab *Programs*): Beyond Compare, Araxis Merge
or WinMerge on Windows; FileMerge, Kaleidoscope, Beyond Compare or Araxis Merge on macOS; Beyond
Compare on Linux. rCommander looks for it where its installer puts it, when a compare starts; if it
is not there you get a message, never another program. On Windows it must be installed for all
users. For any other program, or one in another folder, leave *Custom* and set *External compare
program* - Meld or KDiff3, for example. With either, Ctrl+Shift+F3, **Commands > Compare by content...**, the
*Compare* button of the overwrite question and a row of *Synchronize directories* start it with
the two files instead of the compare window. *Arguments of the compare program* is `"%1" "%2"`
at first: `%1` is the left file, `%2` the right one, double quotes keep spaces in one argument,
and no shell reads them. Hold **Shift** while you click the menu entry, the *Compare* button or a
sync row to get the compare window anyway. Files on a server or in an archive go to the program
as read-only copies; what you change there is not written back, and the status line says so.

An assistant can copy blocks of differences from one file to the other over
[MCP](mcp) (`files_compare_apply`, after `files_compare`); the call checks that
neither file changed since. It never starts the external compare program.

## Compare directories (Shift+F2)

**Shift+F2** compares the files of the two panels' folders by name, size and time (two seconds
apart still count as equal) and selects in each panel the files the other side lacks, has older,
or has in another size. Subfolders are not compared; for that, synchronize. With *Num+, Num- and
Shift+F2 select folders too* on (Settings, page *Folders*, tab *Selection and mouse*) it also selects the folders only one
side has.

## Synchronize directories

**Alt+Shift+F2** opens *Synchronize directories* for the folders of the two panels.

- **Mode:** *Both ways*, *Left to right*, *Right to left*, or asymmetric: *Make right like left*
  and *Make left like right*, the only modes that delete.
- **Options:** *Subdirectories*, *By content*, *Ignore date*, *Ignore 1 hour (daylight saving)*,
  a time tolerance in seconds (2 by default, for FAT), and *Files* masks such as
  `*.rs *.toml | *.bak target\`.
- **By plugin field** (only with a [content plugin](plugins#columns-from-plugins) enabled, off for every new
  run): files with the same value count as equal, even when size or date differ. A pair that differs
  only in the value is shown as different, but nothing is proposed for it in any mode. A pair without
  a value on one side is compared as before and marked `*`; the status line counts both kinds.
- **Compare** (Enter) runs in the background; *Stop* or Escape cancels it. The list shows each
  row with its action (→, ←, delete, = or ≠) and filters *Differences*, *All*, *Equal*, *Left
  only*, *Right only*. A click on the action, or Space, changes it; F3 or a double click compares
  a pair of files by content.
- **Synchronize...** asks first: the copies each way, the deletes (which you can untick), *Delete
  permanently* (otherwise into the recycle bin) and *Ask before replacing a file*. The jobs then
  run in the background queue with its progress window and questions.

Links to folders and devices are not compared, so no loop can arise. What stands under the same name
on the other side is left alone too and counts as skipped: a mirror does not delete it.

## Checksums

**Ctrl+Shift+F9** creates checksum files for the selection (folders with every file in them):
choose the checksum - CRC32 (`.sfv`), MD5, SHA-1, SHA-256, SHA-512 or BLAKE3 - and either one
checksum file for each file or one file for all. The files use the same format as `sha256sum`
and `md5sum`, so other tools read them. The result lists each file with its checksum, in a window
of its own beside the main window; checks that finish while it is open join the list.

**Ctrl+Shift+F10** on one or more checksum files checks the files they list; the result names
every line *OK*, different, missing or unreadable, the problems first. A name in a checksum file
that points outside its folder is reported, never opened.

**Enter** or a double click on a checksum file - `.sfv`, `.md5`, `.sha`, `.sha1`, `.sha256`,
`.sha512`, `.b3` or `.blake3` - checks it the same way, just that one file, whatever else is
selected. Its context menu has *Verify checksums* too. Settings, page *Folders*, tab *Selection and mouse*, *Enter verifies
checksum files* turns this off: Enter then opens the file in its program.

## Split and combine

**Ctrl+Shift+F11** splits the file under the cursor into parts `name.001`, `name.002`, ... in the
other panel's folder, with a `.crc` file as Total Commander writes it. Type a part size (bytes,
or with KB, MB, GB) or choose 100 MB, 1 GB, 4 GB minus one byte (FAT32) or 4.7 GB (DVD); the
dialog shows how many parts that makes. The target folder can be typed or picked with
**Browse...**, in split and in combine.

**Ctrl+Shift+F12** on the `.001` part or the `.crc` file combines the parts again. Every part must
be there; with a `.crc` file the result is checked, and a file that does not match is removed.

Checksums, split and combine run as jobs of the background queue: pause, background and cancel as
for a copy. A cancelled split or combine removes what it had written; nothing is ever
overwritten. The four sit on Ctrl+Shift+F9 to F12.
