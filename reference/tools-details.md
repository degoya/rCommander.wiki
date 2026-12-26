# Tools in detail

Limits, options and special cases of the [Tools](tools). Defaults and ranges are in [Settings](settings).

**On this page:** [Limits](#limits-at-a-glance) - [Windows](#tool-windows) - [Find files](#find-files-in-detail) -
[Duplicates](#selecting-duplicates-in-detail) - [Disk usage](#disk-usage-in-detail) - [Lister](#lister-in-detail) -
[Quick View](#quick-view-in-detail) - [Multi-rename](#multi-rename-in-detail) - [Placeholders](#placeholders) -
[Comparing](#comparing-in-detail) - [Synchronizing](#synchronizing-in-detail) - [Checksums](#checksums-in-detail) -
[Splitting](#split-and-combine-in-detail)

## Limits at a glance

| What | Limit |
| --- | --- |
| Find files: hits | 100,000 |
| Disk usage: folders read | 1,000,000 |
| Lister: copying the whole text | 4 MiB |
| Lister: Markdown preview | 4 MiB; larger files open as text |
| Lister: colours in a code block | 64 KiB |
| Lister: certificate check | 4 MiB; larger files open as they are |
| Lister: pictures | 256 MiB, 256 million pixels, 32,768 pixels a side |
| Multi-rename: names from a list | 10,000 names, 1 MiB |
| Multi-rename: undo | The last 32 renames, for 30 days |
| Compare: line by line | 16 MiB and 1,000,000 lines a file; larger ones byte by byte |
| Compare: editing | 4 MiB a file, 1,000 undo steps |
| Compare by structure | 10,000 changes |
| Split | 999 parts |

## Tool windows

Find files, Multi-rename, the compare tools, checksum results and Lister are windows of their own. Each opens where the
last one was.

- You can go on working in the main window, except beside Multi-rename and small dialogs such as copy or pack.
- Asking for a tool again, for example with Alt+F7, brings its window to the front.
- Questions open above their window, one at a time. If a copy asks something, its question comes to the front.
- The question about an AI agent's call starts on *Deny*.
- The X and Alt+F4 do the same as Esc. The one exception is [a line you are typing](#editing-keys) in the compare window.

**Settings > Appearance > Window > Dialogs in windows of their own** switches this off. Everything then opens over the
main window, and Esc closes the top one. The setting covers:

| Windows | The main window meanwhile |
| --- | --- |
| Connection manager, login-script editor, workspaces, user commands, button bar | You can go on working |
| Find files, compare and synchronize, Lister, disk usage, results of checksums and of the virus check | You can go on working |
| Multi-rename, select duplicates, file filter, folder tree, hotlist, properties | Waits |
| Backup, restore, export and import, quick connect, network drives, *Run command* | Waits |
| Pack, unpack, creating checksums, start of the virus check | Waits |
| Copy, move, delete, new folder or file, with their questions and the progress window | Waits |
| Questions: an assistant's call, host keys and certificates, a plugin, the vault, an archive's password | Waits |
| Questions: quitting, an edited server file, a large download, the parameters of a command | Waits |
| The question of *Synchronize directories* | Only its own window waits |

The settings and the internal associations always have a window of their own. The queue has
[its own setting](panels-details#the-window).

Each window is as large as its form needs, at most as large as the screen. A long list in it scrolls.

## Find files in detail

### Names and masks

*Search for* takes [masks](panels-details#masks). A word without `*` or `?` is found anywhere in a name. An exclusion that
ends in `\` leaves out a whole folder: `*.txt | .git\`. *Regular expression* and *Case sensitive* apply to the name.

### Text in files

*Find text* has its own *Case sensitive* and *Regular expression*, and *Whole words*. *Not containing* finds the files
without the text. *Skip binary files* leaves out files that are not text.

Encodings to tick: UTF-8, UTF-16 LE, UTF-16 BE or ANSI (Windows-1252). With none ticked, the encoding of
each file is [recognised](#text-and-encodings).

Your own search also reads key and password files. For an AI assistant they are [protected](mcp#protected-files).

### The Advanced tab

- **Size:** in bytes, or with k, M or G.
- **Age:** *Not older than* in days, or *Modified from* and *to* as YYYY-MM-DD.
- **Kind:** *Find* files, folders or both.
- **Attributes:** *Hidden*, *Read-only*, *System* and *Archive* can be *Either*, *Set* or *Not set*.
- *Follow links to folders* and *Skip hidden files and folders*.

### Plugin fields

*Plugin field* searches by a fact that a [content plugin](plugins#columns-from-plugins) reads, such as
*Image facts: Width* `>=` 1920.

- **Numbers, dates and times:** `=` `!=` `<` `<=` `>` `>=`. Write YYYY-MM-DD, HH:MM or HH:MM:SS. A day alone means the
  whole day.
- **Text:** `=` `!=` *contains*. Upper and lower case count as the same.
- **Yes/no and choices:** `=` `!=`.

Only files on local drives and in WSL are read, and none kept only in the cloud. A file without a value is never found.
A name, size or date as well makes the search faster.

### Archives in a search

*Search archives* looks into zip, 7z and tar files (also with gzip, xz, bzip2 or zstd) and formats of
[packer plugins](plugins#packer-plugins). **RAR archives are not searched.**

- Masks, text and filters work inside too. An archive counts as one folder level.
- It works on local drives and in WSL. Elsewhere the box is off, and its tooltip says why.
- An archive in an archive, encrypted entries and archives beyond the [safety limits](archives#safety) are skipped.
- A hit reads like `C:\data\backup.zip › docs/notes.txt`. **Go to file** opens the archive there. F3 and F4 open a
  read-only copy.
- **Feed to listbox** shows the hits themselves if all lie in one archive. Otherwise it lists each archive once.

**Settings > Folders > Search and filters > Find files starts with Search archives ticked** ticks the box from the start.

### Everything

[Everything](https://www.voidtools.com) is a separate Windows program with an index of all files. If version 1.4 or later is
running, tick *Everything*, or type `ev:` before the masks. The hits are the same, only faster.

rCommander searches by itself for a regular expression, with *Search archives*, on shares and in WSL. It also does so if
Everything takes longer than 10 seconds or finds more than 100,000 entries.

**Settings > Folders > Search and filters > Find files offers Everything** hides the box.

### Duplicate files

Tick *Same size* or *Same contents*; *Same name* alone is refused. Only *Same contents* proves that files are the same,
but it takes longer.

The hits come in groups, and *Feed to listbox* keeps them. A hard link, a second name for one file, is no copy. Archives are
not searched for duplicates.

### Saved searches in detail

- **What is kept:** every condition of the other two tabs. *Not older than* counts from the day you search. A date stays
  that date.
- **Start folders** are kept only if you tick *Save the start folders too*. Otherwise the search starts in the panel's
  folder. A kept folder with a drive letter, such as `C:\Data`, is always the one on this computer. One without, such as
  `/data`, is looked up on the drive or server the panel shows.
- **Opening Find files again** starts in the panel's folder. Click the saved search again to get its own folders back.
- **Names** have up to 64 characters. Capital and small letters make no difference. For a name in use, rCommander asks
  before it replaces the search.
- **A missing plugin:** the window says so, and the search does not run without that condition.
- **Conditions without a field:** an assistant can save some that this window cannot show. It says so and leaves your
  fields as they are.
- **Limits:** 200 searches, 16 KiB each and 256 KiB together, with up to 64 start folders each. A settings export does
  not contain them.

## Selecting duplicates in detail

**Tab *Files*,** one rule at a time:

- **By name or mask:** select or unselect the files that match.
- **By date in each group:** all older, all newer, just the oldest or just the newest.
- **By size in each group:** all larger than the smallest, all smaller than the largest, just the largest or just the
  smallest.

**Tab *Select by folder*:** mark the folders, or use *All*, *None* and *Reverse*. A *Pattern* with *Select* or *Remove* marks
by name. It can apply to the last folder of the path only. *Also select all subfolders* goes further down.

**Which file stays** is decided by three lists in turn: *Newest*, *Oldest*, *Largest*, *Smallest*, *First in the list* or
*Last in the list*.

**The check before deleting** looks at every group you delete from. A copy counts only if it still has the size and time the
search saw. A second name of a deleted file (a hard link) does not count, and neither does a copy on a drive or server that
does not answer. It looks when you press F8, not when a waiting job starts. If you searched by name or size only, the files
of a group may differ inside: search by contents before you delete.

## Disk usage in detail

**Settings > Folders > Drives > Disk usage shows** chooses between the bytes of the files and the space on the drive. A
dash means that the drive does not tell. *Largest files listed* sets the length of that list.

Links are not followed, and a file with several hard links counts once. Folders that cannot be read are marked and
counted.

## Lister in detail

### Keys in Lister

| Key | Action |
| --- | --- |
| 1 / 2 / 3 / 4 | Text / binary, 80 columns / hex / image |
| 5 | Markdown: preview or text |
| 7 | Next view |
| A / S / 6 / 8 | ANSI / DOS / UTF-16 LE / UTF-8 |
| E | Next encoding; also UTF-16 BE and Latin-1 |
| W | Line wrap |
| T | Tab width 8, 4 or 2 |
| N / P | Next / previous file |
| F2 | Read again |
| F7, Ctrl+F | Search |
| Shift+F | Follow the file, on or off |
| F3 / Shift+F3 | Next / previous match |
| Ctrl+G | Go to a position: `0x1F`, `$1F`, `1Fh` or decimal |
| Arrows, PgUp, PgDn, Space, Home, End | Scroll |
| Ctrl++ / Ctrl+- (also Num), Ctrl+wheel | Larger / smaller text or picture |
| Ctrl+0 | Text size from the settings; fit the picture |
| `+`, `=`, Num+ / `-`, Num- | Picture larger / smaller |
| F | Picture: fit or 100 % |
| R / Shift+R | Turn the picture right / left, not saved |
| Esc | Stop a search, close the search bar, close Lister |

**N and P** stay within the selected files. **Settings > Viewer > Display > N and P step through the marked files** switches
that off. If you open one of several selected files with Shift+F3, they stay on it.

### Text and encodings

- **Encoding:** a byte order mark, a sign at the start of the file, decides. Without one Lister tries UTF-16, then UTF-8,
  then ANSI.
- **Status line:** mode, encoding, line endings and position.
- **Search:** *Match case*, *Hex bytes* such as `4F 6B`, and *Backward*. It covers the whole file. The status line shows the
  progress, and Esc stops it.
- **Large files:** only the part you see is read, also on servers.
- **Copying:** from a text over the limit, select a part with the mouse. In binary and hex, Ctrl+A takes only the page
  shown.

### Following a file

- **What is read:** only what was added, never the whole file. Lister looks every second, on servers every two seconds.
- **Selected text** also stops the view. Press **End** to go on.
- **The file was shortened or replaced**, as when logs are rotated: Lister shows the new file and says so.
- **The file is gone:** the text stays. Lister waits until the file is there again.
- **The connection is lost:** the text stays, and the status line says so. Lister never opens a connection and never asks
  for a password. Connect again in a panel, and following goes on by itself.
- **The server refuses the login:** following stops, and the status line gives the reason.
- **Coloured logs:** the colours go while you follow, and stay away until you open the file again.
- **Not possible** for pictures, previews, trees, certificates, archives and devices. An FTP server must be able to read
  from the middle of a file.

A new file goes unnoticed if its size and time are the same as before. It also does if it has the same text just before the
old end.

Switch it off with **Settings > Viewer > Display > Follow growing text files**.

### Text size

The size goes from 6 to 72 points and stays with this Lister, also with N and P. The status line shows it.

On **Settings > Viewer > Display**, *A changed text size* can save each change for every viewer. This changes the
setting *Viewer font size* itself, and Ctrl+0 then sets it back to 13.

*Ctrl+wheel, Ctrl++ and Ctrl+- change the viewer's text size* switches the keys off. Ctrl+wheel then scrolls. In Quick View, Ctrl+Num+ and Ctrl+Num- then select and unselect everything in the panel.

### Images

- Pictures over 32 million pixels are shown scaled down. The status line and the zoom use the real size. The limit is
  **Settings > Viewer > Display > Largest picture shown at full detail (megapixels)**.
- A damaged or too large picture gives a message.
- **7** shows the EXIF of JPEG, PNG and WebP: *Image*, *Photo*, *GPS*, *Interoperability* and *Thumbnail*. *Show a
  photo's EXIF beside the picture* switches it off. Only this part of the file is read for it.

### Certificates and keys

This works for `.pem`, `.crt`, `.cer`, `.csr`, `.key`, `.pub` and `.der` files, OpenSSH keys and `authorized_keys`. **7**
shows a tree.

**The checks** say OK, INFO, WARN or ERROR:

- Is a certificate expired, not valid yet or about to expire?
- Is the chain complete and in order?
- Does the private key belong to a certificate in the file?
- Is a key weak (RSA below 2048 bits, DSA) or a signature weak (SHA-1, MD5)?

**Signatures are not verified.** An OK does not prove that a certificate is genuine.

**The details** below name the subject, issuer, serial number, validity, days left, alternative names, usage and constraints.
They also name the key, signature algorithm, fingerprints and key identifiers. A request has its subject, key and requested extensions.

**Of a private key** you see only the type, size, encryption and public fingerprint. An encrypted key is never decrypted, and
no password is asked for. `.p12` and `.pfx` files are not supported.

**Settings > Viewer > Formats:** *Show certificates and keys with their checks* and *Warn this many days before a
certificate expires*; 0 never warns.

### DOS text

`.nfo` and `.diz` files open in the DOS character set (code page 437), unwrapped, so that their drawings stay whole. **S**
shows any text this way, **A** goes back to ANSI. A file that is clearly UTF-8 or UTF-16 keeps its encoding. Under
**Settings > Viewer > Formats** you set the extensions and *Let the blocks of DOS art touch*. With no
extensions, no file opens as DOS text by itself.

### Markdown

`.md` and `.markdown` files open as a preview. The keys 1 to 4, another encoding and a search show the text.

- **Selecting:** drag, or Shift+click to extend. A double-click takes a word, a triple click a line. Copies are plain
  text.
- **Code blocks** are coloured for Rust, JSON, YAML, TOML, INI, shell, Python, JavaScript, TypeScript, SQL, C, C++,
  PowerShell, XML, HTML and diff. A block that names no language, or another one, stays plain.
- **Links** open only on a click, and only `http`, `https` and `mailto`. Point at a paragraph to see its links.
- **Images** are not loaded, and HTML is shown as text.

**Settings > Viewer > Display** has switches for the preview, the selection and the colours. The last two apply to files
opened afterwards. With the preview off, 5 still shows it.

## Quick View in detail

Files on this computer show at once. On servers, devices and in archives it waits until the cursor rests.
**Settings > Viewer > Display > Quick View waits on servers (milliseconds)** sets the wait; 0 means none. A changed text
size stays while the cursor moves on.

## Multi-rename in detail

| Key | Field or action |
| --- | --- |
| Alt+N / Alt+X | *Rename mask* / *Extension* |
| Alt+S / Alt+R | *Search for* / *Replace with* |
| Alt+C / Alt+T | *Upper/lower case* / *Counter* |
| Alt+P / F2 | *Preset name* / *Save* |
| Alt+D | *\<Default\>*: reset all fields |
| Alt+L | *Write a log* |
| Alt+M, Shift+F10 | *More...* |
| Ctrl+Up / Ctrl+Down | Move the file in the list |
| Alt+O | Sort by the old name |

- **Counter:** it follows the order of the list.
- **Case:** applies to the whole new name. The choice with *Title Words* keeps `of`, `the` and the like lower case.
- **Log:** saves the old and new names to a file. Type its full path or use **Browse...**.
- **Presets** stay after a restart. *Rename* and *Delete* change the chosen one.

### Placeholders

Case matters. A mistake is shown below the mask, with its position.

| Name or folder | Stands for |
| --- | --- |
| `[N]`, `[E]`, `[A]` | Name, extension, both |
| `[P]`, `[G]` | The folder, the folder above it |
| `[B0]` to `[B9]` | Folders upwards: `[B0]` is `[P]`, `[B1]` is `[G]` |
| `[B+0]` to `[B+9]` | Folders from the top: drive or server, first folder, ... |
| `[I]` or `[I1]`, `[I0]` | From here on, `[N]` is the whole name of a folder; `[I0]` ends this |

Numbers pick characters. They work with `[N]`, `[E]`, `[A]`, `[P]` and `[G]`, and after a `_` with `[B...]`: `[B+1_2-5]`.

| Part | Takes |
| --- | --- |
| `[N1]`, `[N-1]` | First, last character |
| `[N2-5]`, `[N2-]` | Characters 2 to 5, 2 to the end |
| `[N2,5]` | Five characters from the second |
| `[N-8,5]` | Five characters from the 8th from the end |
| `[N-8-5]` | 8th to 5th from the end |
| `[N2--5]` | Second to the 5th from the end |
| `[N-5-]` | The last five |

| Counter | Counts |
| --- | --- |
| `[C]` | As set in the window |
| `[C10+5:3]` | From 10 in steps of 5 with 3 digits; each part is optional |
| `[C:a]` | With as many digits as needed |
| `[C+1/100]` | Up by one every 100 files: `[C+1/100]\[N]` fills subfolders with 100 files each |
| `[Caa+1]`, `[CAAA]` | In letters; `aaa` follows `zz` |

| Date and time | Stands for |
| --- | --- |
| `[Y]`, `[y]`, `[M]`, `[D]` | Year, two-digit year, month, day |
| `[h]`, `[H]`, `[m]`, `[s]` | Hour (24), hour (12), minute, second |
| `[i]`, `[i1]` | am/pm, a/p |
| `[YMD]`, `[hms]` | Several in one bracket |
| `[d]`, `[t]` | Date and time as your system writes them, with `-` for `/` and `.` for `:` |
| `[T1]`, `[T2]`, `[T3]` | What the date placeholders after it use: the last change, the opening of the window, or your last change to an option |
| `[T1+60m]` | Moved by 60 minutes; units `s`, `m`, `h`, `D`, `M`, `Y` |

| Case and others | Effect |
| --- | --- |
| `[U]`, `[L]` | From here on upper case, lower case |
| `[F]` | From here on a capital for each word |
| `[f]` | The same, but `of`, `the` and the like stay lower case, except first and last |
| `[n]` | Unchanged again |
| `[S]` | Size in bytes; 0 for a folder |
| `[X]`, `[X+]` | The clipboard; if it is empty, `[X]` is an error and `[X+]` adds nothing |
| `[=image.width.px]` | A [plugin field](#plugin-fields-in-a-name) |
| `[[]`, `[]]` | A bracket |

`[T...]` and `[I]` also apply to the extension mask. Anything else in brackets is an error, also `[T4]` (EXIF time).

### Plugin fields in a name

*Plugin fields* lists what your [content plugins](plugins#columns-from-plugins) read. The unit can be left out:
`[=image.width]`. `[=image.width.px:1-2]` takes two characters.

The preview fills in as the files are read. Until then, and without a value, a file is a conflict. Characters not
allowed in names become `_`, as with `[X]`.

### Search and replace

Separate several terms with `|`: search `ae|oe`, replace `a|o`. `*` stands for any text and `?` for one character. With a
single term, both in *Replace with* put back what they matched: `IMG_*` and `Photo *`.

| Option | Key | Effect |
| --- | --- | --- |
| *^ Case* | Alt+A | Case must match |
| *1x* | Alt+1 | First hit only |
| *[E]* | Alt+E | Also in the extension |
| *RegEx* | Alt+G | Regular expression; `$1` inserts its first group |
| *Subst.* | Alt+B | A match replaces the whole name |

### Lists of names

**More...** offers:

- *Names from file...* and *Names from clipboard*: line 1 names the first file, and so on. A missing line is a conflict. The
  text may be UTF-8, UTF-16 or ANSI. The masks are locked until *Back to masks*.
- *Edit names...* opens the list in your editor. Save there, then click **Use names** or *Cancel*.
- *Next step* (F5), after a rename: the new names become the old ones, and all fields are reset. Each step has its own
  *Undo*.

### New names with a folder

A `\` moves the file into a subfolder, which is created if needed: `photos\[N]`. Names that lead out of the folder, such as `..\x`
or `C:\x`, are a conflict.

### What stops a rename

One conflict stops everything: two equal new names, a name that exists, or a name Windows does not allow, on every
system. Swapping names, passing them round and changing only the case all work.

If a file has changed since the preview, nothing is renamed and the preview is made again. A name taken at the last
moment is never overwritten.

### When a rename fails

If a rename fails halfway, all names are put back and the message names the first error. **Settings > Transfers > Copying >
Undo a failed multi-rename** switches that off. Files may then keep a temporary name; the message lists them, and
**Undo** restores them.

*Undo* also works after a cancel or a crash. If a file has changed since, it changes nothing.

## Comparing in detail

The encoding is [recognised as in Lister](#text-and-encodings). When a copy meets an existing file, **Compare** shows both,
and the question waits.

### Comparing by structure in detail

*Structure view* lists path, column, kind, old and new value. Filter by *Added*, *Removed*, *Changed* and *Moved*, each with its
number. **Enter** or a click shows the place in the text. If only order or formatting differs, the window says so.

Files are compared line by line instead if the plugin is missing, or if they hold keys or passwords. The
same goes above **Settings > Plugins > Advanced > Largest file a compare plugin is handed (MiB)**.

### Editing keys

| Key | Action |
| --- | --- |
| F6, Alt+M | *Edit mode* |
| Up, Down | Move the cursor |
| Ctrl+Left / Ctrl+Right | Left / right side |
| Enter | Edit the line |
| Insert / Delete | Add / delete a line |
| Alt+Right / Alt+Left | *Copy ->* / *Copy \<-*: the block of differences |
| Ctrl+Z, Alt+Backspace / Ctrl+Y | Undo / redo |
| Ctrl+S | *Save* |

**While you type a line**, Enter keeps it, and so does leaving the *Edit mode* with its button. **Esc** closes the line
without changing it. The window's X asks about it.

### Saving

- Encoding, byte order mark and line endings stay as they were.
- Locally, a failed save leaves the old file whole. **On a server or through a link, the file is overwritten directly.**
- If the file changed on disk meanwhile, *Overwrite* drops that change and *Reload* drops yours.
- With unsaved changes you are asked before you close, compare again, quit or update. A line you are typing counts once
  its text differs.
- **Nobody asks when you sign out or shut the computer down.** On macOS the same holds for *Quit* in the Dock, and for
  Cmd+Q while **Settings > Appearance > Bars > Menu bar** is off. Save first.

**Read-only** are files in archives, over 4 MiB, or that could not be written back exactly. A note says why. Binary files
cannot be edited, and text only line by line.

### External compare programs

- **Windows:** Beyond Compare, Araxis Merge, WinMerge.
- **macOS:** FileMerge, Kaleidoscope, Beyond Compare, Araxis Merge.
- **Linux:** Beyond Compare.

They are looked for in their usual place, on Windows as installed for all users. If one is missing you get a message, and no
other is started. For Meld, KDiff3 or another folder use *Custom*.

*Arguments of the compare program* is `"%1" "%2"`: the left and the right file. Quotes keep names with spaces together. No
shell is involved.

It also opens from the *Compare* button of a copy's question and from *Synchronize directories*. **Shift**
with the click opens rCommander's own window there too.

## Synchronizing in detail

| Option | Effect |
| --- | --- |
| *Subdirectories* | Includes the folders below |
| *By content* | Reads files of equal size; the same contents are equal, whatever the date |
| *Ignore date* | Compares only size, and content if ticked |
| *Ignore 1 hour (daylight saving)* | Exactly one hour apart is the same time |
| *Time tolerance (s)* | 2 at first, because FAT drives are not more exact |
| *Files* | [Masks](panels-details#masks), such as `*.rs *.toml \| *.bak target\` |

**By plugin field** needs a [content plugin](plugins#columns-from-plugins) and is off for each new run. Files with the
same value count as equal. If only the value differs, you see `≠` and no action. Pairs without a value are compared as
usual and marked `*`. The status line counts them.

**The list:** → and ← copy, ✕ deletes, `=` is equal, `≠` is different. Filter by *Differences*, *All*, *Equal*, *Left only* or
*Right only*.

**No recycle bin:** servers, network drives, WSL folders and Linux have none. If a side with entries to delete has none,
nothing at all runs, no copies either. Leave the deletions out, or tick *Delete permanently, not into the recycle bin*.
**That cannot be undone.** The setting for F8 without a recycle bin does not apply here.

**What is not compared** stays as it is on both sides, in every mode. The status line counts it:

- links to folders, devices, and names that cannot be used here. If a folder on one side has such names, nothing that only
  the other side has there is deleted
- folders and files that could not be read, marked *unread*

**If something changes after the comparison**, it is not deleted. Before such a file is replaced, rCommander asks, even with
*Ask before replacing a file* off. The job lists what it left alone. Compare again to include it. After a restart, a
synchronization that goes on asks before each file it replaces.

> On FTP servers and drives of plugins, times can be too coarse. A change within the same minute that keeps the size can then
> go unnoticed.

## Checksums in detail

- **Enter** checks `.sfv`, `.md5`, `.sha`, `.sha1`, `.sha256`, `.sha512`, `.b3` and `.blake3` files, always only the one under the
  cursor. **Settings > Folders > Selection and mouse > Enter verifies checksum files** switches this off.
- **Format:** as `sha256sum` and `md5sum` write it. An existing checksum file is not overwritten. Files of older programs with
  names in Windows-1252 are read too.
- **A folder that takes no new file** is reported before anything is calculated.
- **Results:** further checks are added to the open window.
- **A line that points outside the folder** is reported, and that file is not opened.

## Split and combine in detail

- **Size:** bytes, or with KB, MB or GB. The choices are *100 MB*, *1 GB*, *4 GB minus one byte (FAT32)* and *4.7 GB (DVD)*. FAT32
  drives hold no larger file.
- **The `.crc` file** holds the name, size and checksum of the original. Without it the result is not checked.
- **A part is missing:** nothing is combined, and a message says so.
