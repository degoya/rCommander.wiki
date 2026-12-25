# Archives

An archive is one file that holds many others, such as a `.zip`. rCommander opens archives like folders, unpacks them
and makes new ones. It works with zip, 7z and tar, and through a bundled plugin with cpio, a Unix format. It can also read [RAR
archives](#rar-archives) if you have a program for them.

## The usual tasks

| What you want | How |
| --- | --- |
| Look into an archive | Put the cursor on it and press **Enter** |
| Take single files out | Open the archive, select the files and press **F5** |
| Unpack all of it | **Alt+F9** |
| Pack files into a new archive | Select them and press **Alt+F5** |
| Add files to an archive | Open it in the other panel and press **F5** on the files |
| Check that an archive is undamaged | **Alt+Shift+F9** |
| Check an archive for viruses | [Virus check](virus-check#servers-plugin-drives-and-archives), off at first |

## Archives in the panel

![The left panel shows the inside of a tar archive, its name in square brackets in the path bar, and a column for the packed size](images/screenshots/archive-in-panel.png)

1. Move the cursor to the archive and press **Enter**. The panel shows what is in it.
2. Go through its folders as usual.
3. To copy something out, select it and press **F5**. It goes to the folder in the other panel. If a file of that name
   is already there, rCommander asks. *Skip all* keeps every existing file.
4. To leave, press Enter on `..` at the top. The cursor is then on the archive.

**F3** shows a file in the viewer. **F4** and **Enter** open a **read-only copy** in your editor or in the program for
that kind of file. The copy is deleted when rCommander quits.

- The column *Packed* shows how much room a file takes in the archive.
- You can type a path into an archive, such as `C:\data\backup.zip\docs`.
- **After a restart** the tab shows the archive again. If the archive is gone, you see the folder it was in.
- *[encrypted]* behind a name means that you need a password. Only [unpacking](#unpacking) with Alt+F9 asks for it.
  Opening such a file or copying it out with F5 fails.
- *[unsafe path]* marks a name that would [lead out of the target folder](#safety).

**Enter goes by the file name.** A `.docx` or `.jar` is an archive inside, but it opens in its program. **Ctrl+PgDn**
opens any archive in the panel, whatever its name is. It also opens one on a server. To open every archive in its
program with Enter, turn off *Enter opens archives* under **Settings > Folders > Selection and mouse**.

An archive inside another archive does not open. Copy it out first.

## Unpacking

1. Move the cursor to an archive, or select several, and press **Alt+F9** or **Alt+F6**.
2. Check the target. It is the folder in the other panel, and you can change it.
3. Click **Unpack**.

You can also set:

- **Files to unpack:** only some files, for example `*.txt`.
- **Unpack each archive into a folder of its own.**
- **Keep folder paths:** turn it off to put all files into one folder.
- **Existing files:** *Ask*, *Skip*, *Overwrite*, *Overwrite older* or *Rename the new file*.

You can pause or cancel the job like a copy. A file gets its real name only when it is complete; until then it ends in
`.rcpart`. If you cancel, or part of the archive is damaged, no half files are left. An existing file is not lost
either. This also holds for F5.

**Encrypted archives** (zip and 7z) ask for the password. It is used for this archive only and is not stored. If it is
wrong, you are asked again. *Cancel* skips the encrypted files.

**Downloaded archives stay marked** (Windows). Windows marks files from the Internet and warns you before it starts
them. Everything you take out of such an archive gets the same mark, also with F5 or Enter. Files from an archive on a
server are marked too. A drive with FAT or exFAT cannot hold the mark; the job then [tells
you](panels-details#large-files-and-download-marks).

**Check for viruses:** rCommander can hand what you unpacked to your virus scanner. You switch this on under **Settings >
Programs > Virus check**. See [Check by itself after unpacking or
copying](virus-check#check-by-itself-after-unpacking-or-copying).

## Packing

1. Select the files and folders and press **Alt+F5**.
2. Check the name of the archive. It goes into the folder in the other panel.
3. Choose the *Format*: zip, 7z, tar, tar.gz, tar.xz, tar.bz2 or tar.zst. A [plugin](plugins#packer-plugins) can add
   more, such as cpio.
4. Click **Pack**. If the archive already exists, rCommander asks before it replaces it.

**Level** goes from 0 (only store, fast) to 9 (smallest). You can also choose:

- *Include subfolders* and *Keep folder paths*. Both are on at first.
- *Each entry into an archive of its own*. Two entries of the same name, for example from a search, are refused.
- *Solid archive (7z)*: packs all files as one block. This makes the archive smaller and is on at first.
- *Store links as links (tar, zip)*. If it is off, a link is packed as the file it points to.

> **Delete the packed files (move to archive)** deletes the originals once the archive is complete. rCommander asks
> first. **Alt+Shift+F5** opens the dialog with this already ticked.

A file that changed while it was being packed is not deleted. It is listed as an error. One case stays hidden: an FTP server
that lists times without seconds, and a change within the same minute that keeps the size. For older files, some servers
list only the day.

If you cancel or something
goes wrong, no broken archive is left under the name you chose. If something else makes or changes an archive of that
name meanwhile, that one stays, and the packing ends with an error.

## Changing an archive

You can add files to an archive and delete files from it. This works with zip, 7z, plain tar and cpio. For anything
else, such as renaming, editing or a new folder, unpack it first.

### Add files

If the archive already has a file of that name, you choose *Overwrite*, *Skip* or *Cancel*.

> **Upper and lower case do not matter here:** *Overwrite* for `readme.txt` also replaces a `README.TXT`. If the archive
> holds both, only the one with exactly the same name is replaced.

1. Open the archive in one panel and go to the folder you want, if any.
2. In the other panel, select the files and press **F5**. The dialog *Add to archive* opens.
3. Click **Add**.

**F6** adds the files and then deletes the originals. rCommander asks first. The options are those of
[Packing](#packing).

### Delete files

> **There is no recycle bin inside an archive.** What you delete there is gone for good.

Open the archive, select the entries and press **F8** or **Del**. rCommander asks first. If something
else changes the archive after you confirm, nothing is deleted. Choose the entries again.

### Your archive is safe meanwhile

rCommander writes a new archive beside the old one, reads it back, and only then replaces the old one. After an error,
a cancel or a crash the old archive is as it was. A leftover `.rcpart` file is removed at the next change. Several jobs
that change one archive run one after the other.

With a format from a plugin, such as cpio, some old entries cannot be compared, for example links. The job then says how
many. The archive was changed all the same.

The entries that stay keep their dates. On Linux and macOS the archive keeps its rights; on Windows it gets those of
its folder. An archive you reach through a link is changed where it lies.

With a large archive you can save the second reading: turn off *Check a changed archive* under **Settings > Folders >
Advanced**.

### When an archive cannot be changed

- It is a compressed tar such as `.tar.gz`, a single compressed file such as `.gz`, or an archive that unpacks itself.
  Unpack it and pack it anew.
- It holds encrypted entries.
- It is a RAR archive.
- It is on a server or inside another archive. Local drives, WSL folders and network drives are fine.
- The file is read-only, or another program has it open.
- Something else changed it meanwhile.
- The drive has no room for the new archive beside the old one.

## Testing an archive

Press **Alt+Shift+F9** on an archive, or select several first. rCommander reads every file in it and checks it. The
status line then shows how many are OK, how many are damaged, with the first names, and how many are encrypted.
**Encrypted files are not tested.** This test does not look for viruses. For that there is the
[virus check](virus-check#servers-plugin-drives-and-archives).

## RAR archives

rCommander can read RAR archives, but not make or change them. It uses the program UnRAR, which you install yourself:

- **Windows:** install WinRAR.
- **Linux and macOS:** install the package `unrar`.

rCommander looks in `Program Files\WinRAR` and in the folders of your `PATH` that start at a drive or at `/`. On Linux
and macOS it also looks in `/opt/homebrew/bin` and `/usr/local/bin`. For a program somewhere else, enter it at *UnRAR
program* under **Settings > Programs > Programs**. The line below the field shows which one was found.

A `.rar` then opens with **Enter** like a folder. You can view files, copy them out with F5 and unpack with Alt+F9.
Open a set of several parts by its first part.

These do not work:

- **Encrypted RAR archives.** Open them in WinRAR.
- **RAR archives on a server or inside another archive.** Copy them to your computer first.
- **Searching:** *Find files* does not look into RAR archives.

Without UnRAR, Enter opens a `.rar` in the program your system has for it. The status line reminds you of the setting
once until you restart.

## Formats

| Format | Open and unpack | Pack | Add and delete |
| --- | --- | --- | --- |
| zip, also over 4 GiB (zip64) | yes | yes | yes |
| 7z | yes | yes | yes |
| tar | yes | yes | yes |
| tar with gzip, xz, bzip2 or zstd (`.tar.gz`, `.tgz` and so on) | yes | yes | no |
| cpio | yes | yes | yes |
| `.gz`, `.xz`, `.bz2`, `.zst`: a single compressed file | yes, as an archive with one entry | no | no |
| rar | with UnRAR | no | no |

- **zip:** very old archives do not say how their names are written. rCommander then reads the names as DOS text (code
  page 437).
- **tar.zst:** level 0 stores the files. The levels 1 to 9 all give the same result, the fastest.
- **Formats from plugins**, such as cpio: files inside such an archive cannot go straight into another one of the same
  format. Unpack them first.
- **cpio:** only the *newc* format, which Linux uses. It does not compress, so the dialog offers no level. A file in
  it must be smaller than 4 GiB. An initial RAM disk with a second part behind the first opens but cannot be changed.

## Safety

Archives from strangers can be made to do harm. rCommander stops this:

- **Names that lead out of the target folder**, such as `..\file`, `C:\file` or `\\server\share`, are not unpacked with
  Alt+F9. The job lists them as skipped. F5 out of the opened archive copies such a file without the dangerous part of
  its name, so it stays in the target folder.
- **Links** in an archive are shown but not created. rCommander also does not write through a link that is already in
  the target folder.
- **Archive bombs**, small files that unpack to a huge size, are refused. The [limits](#limits) are below.
- **Free space** is checked before unpacking with Alt+F9. If the files do not fit, nothing is written.
  A server does not always tell how much is free.
- **Special rights** (set-user-id on Linux and macOS) are not taken over.

An AI assistant can work with archives if you allow it, but not open encrypted ones. Deleting and overwriting need
your confirmation; see [MCP server](mcp).

### Limits

| What | Limit |
| --- | --- |
| Entries in an archive | 1 million |
| Unpacked size of an archive | 64 GiB |
| Unpacked size of one entry | 500 times its packed size; checked from 256 MiB |
| Parts of a path in an archive | 2,048 |
| One name with its path, or the target of a link | 64 KiB |
| All names together | 256 MiB |
| Header data of one entry in a tar | 16 MiB |
| Working memory for unpacking xz and 7z | 256 MiB |

A folder counts as an entry even if the archive names it only in the paths of its files. An archive beyond a limit is
refused with an error. You can change only the last limit: *Archive decoder memory (MiB)* under **Settings > Folders >
Advanced**. Raise it only for an archive you trust. It counts for archives you open afterwards.

256 MiB is more than any usual setting of xz or 7-Zip needs. The archive itself says how much it wants. If that is
over the limit, rCommander refuses the archive before it takes any memory. So a tiny crafted file cannot take gigabytes.

### Names Windows cannot store

On Windows, some names in an archive are not allowed. rCommander shows and unpacks them under a similar name. The
archive itself does not change.

| In the archive | Becomes |
| --- | --- |
| One of `< > : " ? *`, a vertical bar or a control character | `_` in its place: `a:b.txt` becomes `a_b.txt` |
| A dot or space at the end | `_` in its place: `notes.` becomes `notes_` |
| A device name such as `CON`, `NUL`, `COM1` or `LPT1`, also with an extension | `_` in front: `con.txt` becomes `_con.txt` |

On Linux and macOS the panel shows such names unchanged, but **files with such names are not unpacked**. The job lists
them as skipped. On every system the same happens to names that are longer than 255 characters (on Linux and
macOS 255 bytes) or that hold a character which turns the reading direction.

## Related pages

- [Panels](panels): copying, selecting and the queue
- [Find files](tools#find-files): search inside archives
- [Packer plugins](plugins#packer-plugins): more formats
- [Check for viruses](virus-check)
- [Settings](settings#folders)
