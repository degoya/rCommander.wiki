# Tools

These tools find files, look into them, rename many at once and compare folders. Limits, special cases and all options are in
[Tools in detail](tools-details).

| What you want | Key |
| --- | --- |
| [Find a file, a text or duplicates](#find-files) | Alt+F7 |
| [See what fills a drive](#disk-usage-ctrlshiftl) | Ctrl+Shift+L |
| [Look into a file](#lister-f3) | F3 |
| [Preview each file as you move](#quick-view-ctrlq) | Ctrl+Q |
| [Rename many files](#multi-rename) | Ctrl+M |
| [Compare two files](#compare-files-by-content) | Ctrl+Shift+F3 |
| [Select what differs between two folders](#compare-directories-shiftf2) | Shift+F2 |
| [Make two folders alike](#synchronize-directories) | Alt+Shift+F2 |
| [Check that files are undamaged](#checksums) | Ctrl+Shift+F9, Ctrl+Shift+F10 |
| [Cut a large file into parts](#split-and-combine) | Ctrl+Shift+F11, Ctrl+Shift+F12 |
| [Check for viruses](#check-for-viruses) | **File** menu, once you have switched it on |

Most tools open in a [window of their own](tools-details#tool-windows). An AI assistant can use many of
them too, if you allow it: see [MCP server](mcp).

## Find files

1. Open the folder to search in and press **Alt+F7**.
2. At *Search for*, enter a name or a pattern, such as `*.txt`. Separate several with `;`.
3. To search inside the files, enter a word at *Find text*.
4. Press **Enter**. Hits appear while the search runs. **Esc** or **Stop** ends it.
5. Select a hit and click **Go to file**, or double-click it. The panel shows the file in its folder.

**F3** views the selected hit and **F4** edits it. If you close the window, your entries and the hits stay. Alt+F7
brings them back.

**Work with all hits:** **Feed to listbox** puts them into the panel as one list, like the
[branch view](panels#branch-view). **Copying, moving and deleting there act on the real files.**

You can narrow the search down:

- **Names:** `*` stands for any characters. What follows a `|` is left out: `*.txt | draft*`. *Recent* offers
  your last entries. See [Names and masks](tools-details#names-and-masks).
- **Folders:** *Search in* takes several folders, separated by `;`. *Search depth* limits how many levels are
  searched; empty means all.
- **Size, age and attributes** are on the tab [*Advanced*](tools-details#the-advanced-tab).
- **Archives:** *Search archives* also looks [into zip, 7z and tar files](tools-details#archives-in-a-search).
- **Faster on Windows:** *Everything* uses the index of the program
  [Everything](tools-details#everything), if it is running.

### Saved searches

Keep a search you need often under a name.

1. Set the conditions on the tabs *General* and *Advanced*.
2. On the tab *Saved searches*, type a name and click **Save**.

To use it again, click it there, or move to it with the arrow keys. It fills the fields. **Enter** starts the search.
**Delete** removes it at once, without a question. More:
[Saved searches in detail](tools-details#saved-searches-in-detail).

### Selecting duplicates

Find files can list files that you have more than once.

> Keep *Leave at least one file in each group unselected* ticked. Without it a rule can select every copy.

1. Press **Alt+F7** and choose the folder at *Search in*.
2. On the tab *Advanced*, tick **Find duplicate files** and **Same contents**. With only name and size ticked, the
   files may still differ inside. Untick *Same name* to find copies under other names too.
3. Press **Enter**, then click **Feed to listbox**.
4. In the panel, press **Num+** (the plus key on the number pad). *Select duplicate files* opens.
5. Leave the rule *Select files matching the mask* with `*.*` and click **OK**. All but one file of each group are
   selected. **Apply** does the same but keeps the window open.
6. Check the selection. Then press F8 to delete the selected copies, or F6 to move them.

**Before F8 deletes, rCommander checks that one unchanged copy of each file stays.** If none stays, it asks *Delete the
last copy?* and names the first files. That happens when you selected all copies, or when the other copy was changed or
removed after the search. **Enter** and **Escape** cancel. **Delete anyway** deletes what you selected.

*All older files* only selects copies with an earlier date. Copies often have the same date, and then it selects none.
[All rules, and choosing by folder](tools-details#selecting-duplicates-in-detail)

## Disk usage (Ctrl+Shift+L)

**Ctrl+Shift+L**, or **Commands > Disk usage...**, shows what takes up the space in the folder of the panel. The
largest subfolders are at the top, with their size, share, files and folders. The row *(files in this folder)* counts
the files that lie directly in it.

- **Enter** goes into a folder, **Backspace** goes back up.
- **Ctrl+Enter** opens the folder in the panel. There you can delete or move things.
- **Ctrl+R** reads everything again.
- **Esc** stops the reading. The sums then hold only what was read so far.

The tab *Largest files* lists the largest single files. **Feed to listbox** puts them into the panel.

[What is counted](tools-details#disk-usage-in-detail)

## Lister (F3)

**F3** shows the file under the cursor in Lister, the built-in viewer. It never changes the file. Files of any size
open at once. Each file gets its own window, so you can put several side by side. **Esc** or **F10** closes one.

The most important keys:

| Key | Action |
| --- | --- |
| N / P | Next / previous file. If files were selected, only those |
| F7 or Ctrl+F | Search; F3 goes to the next match, Shift+F3 to the previous one |
| Shift+F | Follow a growing log file, on or off |
| Ctrl+A, Ctrl+C | Select all, copy. You can also select with the mouse |
| Ctrl++ / Ctrl+- | Larger / smaller text. Ctrl with the mouse wheel works too |
| W | Wrap long lines, on or off |
| 5 | Markdown file: preview or text |
| 7 | Next view, where a file has several |

[All keys](tools-details#keys-in-lister), also for encodings and the hex view, are in the details.

What Lister shows:

- **Text**, in the right encoding in most cases. If letters look wrong, press **E** until they are right.
- **Pictures:** PNG, JPEG, GIF, WebP, BMP and ICO. For a photo, **7** shows the camera data (EXIF).
  [More](tools-details#images)
- **Markdown** files as a formatted preview. [More](tools-details#markdown)
- **Certificates and keys** with a check: expired, weak, or not belonging together. The contents of a private key are
  never shown. [More](tools-details#certificates-and-keys)
- **Many other formats** through [plugins](plugins#the-bundled-viewers), such as JSON, source code, Office, PDF,
  audio and video.

To use another program for F3, set it under **Settings > Programs > Programs > Viewer (F3)**.

### Follow a log file

1. Open the file with **F3**.
2. Press **Shift+F** or tick **Follow** at the top right. The view jumps to the end.
3. New lines now appear by themselves. Press **Shift+F** again to stop.

Scroll up to read in peace: the view stays there. **End** takes you back, and it runs along again.

This works for text files on your computer and on SFTP and FTP servers.
[More](tools-details#following-a-file)

## Quick View (Ctrl+Q)

1. Press **Ctrl+Q**. The other panel becomes a preview.
2. Move the cursor. The preview shows the file under it, just as Lister does. For a folder it shows the number of files
   and folders and the size of the files directly in it.
3. Press **Ctrl+Q** again to get the panel back.

**Tab** moves the keyboard into the preview. Lister's keys work there.

You can also keep the preview in a column of its own, beside both panels: see
[Favorites and preview columns](panels#favorites-and-preview-columns). On servers the preview
[waits a moment](tools-details#quick-view-in-detail).

## Multi-rename

![The multi-rename dialog for the six marked photos IMG_2041.jpg to IMG_2046.jpg: the name and extension masks, search and replace, case and counter, and the preview of the old and new names](images/screenshots/multi-rename.png)

1. Select the files and press **Ctrl+M**. The main window waits until you close Multi-rename.
2. Change *Rename mask*, or fill in *Search for* and *Replace with*.
3. Look at the list below. It shows the old and the new name of every file.
4. Press **Enter** or click **Start**. Until then nothing is renamed.

If a new name is not possible, the column *Conflict* says why, and *Start* stays off until you fix it.
**Undo** (Alt+U) takes the last multi-rename back. Press it again for the one before.

**The mask** is the pattern for the new name. Text in it is taken as it is, and placeholders in brackets are
filled in for each file. Upper and lower case matter:

| Placeholder | Stands for |
| --- | --- |
| `[N]` | The old name without the extension |
| `[N2-5]` | Characters 2 to 5 of the old name |
| `[C]` | A counter. *Start at*, *Step by* and *Digits* set how it counts |
| `[YMD]` | The date of the last change, such as 20261223 |
| `[hms]` | The time of the last change |

So `Holiday [C]` with 3 digits makes `Holiday 001.jpg`, `Holiday 002.jpg` and so on. The buttons below the mask insert
these placeholders, and *More placeholders* has the others. [All placeholders](tools-details#placeholders).

**Search and replace** changes only a part of the name: search for `IMG_`, replace with `Photo `. Upper and lower case
count as the same unless you tick *^ Case*. [All options](tools-details#search-and-replace).

**Rules you need again:** type a *Preset name* and click **Save** (F2). *Last used* in the list brings back the last
rule.

You can also [take the names from a file or edit them in your editor](tools-details#lists-of-names),
[sort into subfolders](tools-details#new-names-with-a-folder) and write a
[log](tools-details#multi-rename-in-detail).

## Compare files by content

1. Select two files in one panel. Or put the cursor on one file in each panel.
2. Press **Ctrl+Shift+F3**. The files stand side by side, and lines that differ are coloured.
3. **Alt+Down** goes to the next difference, **Alt+Up** to the previous one.

*Ignore white space*, *Ignore case* and *Ignore line endings* leave out differences that do not matter to you. For
binary or very large files you see only the sizes and the first byte that differs.
[More](tools-details#comparing-in-detail)

### Comparing by structure

With a compare plugin, files such as JSON or CSV can be compared by their data instead of line by line. If a plugin
knows both files, **Structure view** appears in the window. See
[Comparing by structure in detail](tools-details#comparing-by-structure-in-detail) and [Plugins](plugins).

### Editing in the compare window

1. Press **F6** for the *Edit mode*. A cursor shows the line and the side.
2. **Alt+Right** copies the block of differences under the cursor to the right file, **Alt+Left** to the left one.
   **Enter** lets you edit the line itself.
3. Press **Ctrl+S** to save. **Ctrl+Z** undoes a change.

If you close the window with unsaved changes, rCommander asks first. Some files cannot be edited here, for example in
archives. [All keys](tools-details#editing-keys) and
[what happens when you save](tools-details#saving).

### An external compare program

To compare with another program, choose it under **Settings > Programs > Programs > Compare tool**, for example WinMerge or
Beyond Compare. For one that is not in the list, choose *Custom* and enter its path at *External compare program*.

> Files on a server or in an archive go to that program as copies. **What you change in a copy is not written back.**

To get rCommander's own window anyway, hold **Shift** while you click **Commands > Compare by content...**.
[Where it looks for the programs](tools-details#external-compare-programs)

## Compare directories (Shift+F2)

**Shift+F2** compares the files in the two panels by name, size and time. In each panel it selects the files that
the other side does not have, has in an older version or has in another size. Times up to two seconds apart count as equal.
Then **F5** copies the selected files across.

Subfolders are not compared. Use [Synchronize directories](#synchronize-directories) for them. To also select folders that only
one side has, switch on *Num+, Num- and Shift+F2 select folders too* under
**Settings > Folders > Selection and mouse**.

## Synchronize directories

This makes two folders alike, for example a folder and its backup.

> The two *asymmetric* modes make one side an exact copy of the other. **On the changed side, newer files are replaced.
> Files that only this side has are deleted.** Read the list and the question before you go on.

1. Open one folder in each panel and press **Alt+Shift+F2**.
2. Choose the **Mode**:
   - *Both ways*: each side gets the missing and newer files of the other.
   - *Left to right* or *Right to left*: the same, but in one direction only.
   - *Make right like left (asymmetric)* or *Make left like right (asymmetric)*: an exact copy of one side.
3. Press **Enter** or click **Compare**. Nothing is copied yet. **Esc** stops the comparison.
4. Check the list. An arrow shows where a file will be copied, a cross that it will be deleted. A `≠` means that you
   have to decide.
5. To change an action, click it or press **Space**. **F3** compares the two files.
   **A click can also turn a row into a deletion, in every mode.**
6. Click **Synchronize...**. A question shows how much will be copied and deleted:
   - **Deletions are ticked at first**; untick them to keep the files.
   - Deleted files go to the recycle bin, unless you tick *Delete permanently, not into the recycle bin*. **That cannot be
     undone.**
   - If something is to be deleted on a side without a recycle bin, such as a server, nothing runs without that tick.
   - *Ask before replacing a file* is ticked at first. **Without it, files are overwritten without asking.**
7. Click **Synchronize**. The jobs run in the [queue](panels#queue-window).

[All options, and deleting without a recycle bin](tools-details#synchronizing-in-detail)

## Checksums

A checksum is a short code calculated from a file. If the file changes, its checksum changes too. So you can check later whether a
file is still intact.

**Create checksums:**

1. Select the files or folders and press **Ctrl+Shift+F9**. Folders are taken with everything in them.
2. Choose the kind of checksum. SHA-256 is a good choice for most cases. There are also CRC32, MD5, SHA-1, SHA-512 and BLAKE3.
3. Choose one checksum file for each file or one for all, and click **Create**.

**Check files:** press **Enter** on the checksum file, for example `checksums.sha256`. For several at once, select them and
press **Ctrl+Shift+F10**. *Verify checksums* in the context menu works too. The result lists every file, with the
problems first: different, missing or not readable.

[More about checksums](tools-details#checksums-in-detail)

## Split and combine

This helps when a file is too large for a drive or an upload.

**Split:**

1. Put the cursor on the file and press **Ctrl+Shift+F11**.
2. Enter the size of the parts or choose one. The dialog shows how many parts you will get.
3. Check the target folder. It is the folder of the other panel at first. Click **Split**.

You get `name.001`, `name.002` and so on, and a small `.crc` file. Keep it with the parts, because it is needed to check
the result.

**Combine:** put all parts into one folder. Press **Ctrl+Shift+F12** on the `.001` or the `.crc` file, check the
target folder and click **Combine**. With a `.crc` file the result is checked. If it does not match, it is removed.

Nothing is ever overwritten here. You can pause or cancel the job like a copy; what it had written is then removed.
[Sizes and names](tools-details#split-and-combine-in-detail)

## Check for viruses

rCommander can hand files to the virus scanner of this computer. This is **off at first**.

1. Tick **Virus check** under **Settings > Programs > Virus check** and click **Apply**.
2. Select files or folders and choose **File > Check for viruses**.
3. Read the results. **"No finding" does not mean that a file is harmless**, only that your scanner reported nothing.

On Linux and macOS you need ClamAV. [Everything about the virus check](virus-check)

## Related pages

- [Panels](panels)
- [Archives](archives)
- [Plugins](plugins)
- [Keyboard shortcuts](keyboard-shortcuts)
