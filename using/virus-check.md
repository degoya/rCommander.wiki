# Check for viruses

rCommander can hand your files to the virus scanner of this computer and show you what it says. rCommander has no
virus scanner of its own. It deletes nothing by itself.

**The virus check is off at first.** While it is off, you do not see it in any menu, and rCommander contacts no virus
scanner.

## Switch it on

1. Open **Configuration > Settings...** and go to **Programs > Virus check**. Or press **Ctrl+F** there and type
   `virus`.
2. Tick **Virus check** and click **Apply**.
3. On Linux and macOS you need the program ClamAV. See [ClamAV on Linux and macOS](#clamav-on-linux-and-macos).
4. If you like, click [**Test scanner**](#test-the-scanner). It shows whether your scanner reports a harmless test file.

*Check for viruses* is now in the **File** menu, in the right-click menu and in the command palette. Switching it on
checks nothing yet.

**To switch it off,** untick **Virus check**. A check that is running ends. *Check for viruses* leaves the menus. Your other
choices on the tab are kept.

## Check files and folders

1. Select files or folders, or put the cursor on one.
2. Choose **File > Check for viruses**. You also find it in the right-click menu and with **Ctrl+Shift+P**.
3. Wait, or go on working. You can pause or cancel the check like a copy.
4. Read the [results](#read-the-results) in the window that opens.

A folder is checked with everything in it. For files on a server or in an archive, rCommander
[asks you first](#servers-plugin-drives-and-archives).

The command has no key at first. You can give it one under **Settings > Keyboard > Shortcuts**. For a
[button](button-bar), enter the command `scan.files`.

## Read the results

> **"No finding" does not mean that a file is harmless.** It means that your scanner reported nothing. A new virus, or a
> scanner that does not work properly, can also end in "No finding".

At the top you see how many files are in each group. Findings come first in the list:

| Result | What it means |
| --- | --- |
| **Finding** | Your scanner reported this file, or your virus protection blocked or removed it. Do not open it |
| **Not checked** | Nobody knows. *Detail* says [why](#why-a-file-was-not-checked) |
| **No finding** | The scanner looked at the file and reported nothing |

For a finding, *Detail* shows the name of the virus or one of these:

- *The virus protection gives no name*: usual on Windows. Look at the history of your virus protection.
- *Blocked by the administrator*: a rule on this computer forbids the file.
- *Blocked by the virus protection while reading*: rCommander was not allowed to read the file.
- *Removed by the virus protection*: the file was taken away while rCommander read it.

### What you can do in the window

| Button or key | What it does |
| --- | --- |
| **Go to file**, Enter or a double-click | Shows the file in the active panel |
| **Space** | Marks a row, or takes the mark off |
| **To recycle bin...** | Moves the marked files to the recycle bin, after a question |
| **Save report...** | Writes the results to a new text file on this computer |
| **Hide files without a finding** | Shows only the other rows, and takes the marks off the hidden ones |
| **Close**, Escape | Closes the window |

- **The recycle bin takes only marked files that did not change since the check.** A file that changed stays where it is,
  and its row says so.
- Files on a server, in an archive or on a drive without a recycle bin cannot go there from this window. Use
  **Go to file** and delete the file there.
- **The list is gone when you close the window.** Save the report first if you need it. An existing file is not
  replaced.
- If a dialog or the results of another check are open when a check ends, the status line shows the numbers. The window
  with the new results opens when you close the other one.

## Why a file was not checked

| Detail | What it means and what you can do | In the report |
| --- | --- | --- |
| *no virus protection on this computer answers* | No scanner is there, or it does not run | `no_scanner` |
| *the scanner refused it* | ClamAV may not be used from your account, or its [address is not safe](#when-clamav-does-not-answer) | `scanner_refused` |
| *the scanner did not answer in time* | Check the file again | `scanner_timeout` |
| *the scanner reported an error; its protection may be switched off* | Look whether your virus protection is switched on | `scanner_answer` |
| *the scanner stopped at a limit of its own* | The file or archive is too much for the scanner's settings | `scanner_limit` |
| *larger than the largest file for the virus check* | See [Large files](#large-files). An archive beyond the [limits for archives](archives#limits) also counts | `too_large` |
| *the scanner does not look at files this small* | The file is empty, or has at most 5 bytes with ClamAV | `too_small` |
| *encrypted* | The scanner cannot look inside. Unpack the archive and check the files | `encrypted` |
| *a RAR archive rCommander could not look into* | Encrypted files in it would not show. Unpack it and check the files | `not_looked_into` |
| *changed while it was checked* | Another program wrote to the file. Check it again | `changed` |
| *no longer there* | The file was deleted or moved meanwhile | `vanished` |
| *in use by another program* | Close that program and check again | `locked` |
| *could not be read* | You have no rights, the archive is damaged, or the connection broke | `unreadable` |
| *a link: what it leads to was not checked* | Check the file it leads to | `link` |
| *not an ordinary file* | A device, for example. Nothing to check | `not_a_file` |
| *only in the cloud, not on this computer* | Download the file first. rCommander does not do it for you | `cloud_only` |
| *kept from agents* | An [AI assistant](#ai-assistants) started the check and may not read this file | `kept_from_agents` |
| *cancelled* | You cancelled the check before this file | `cancelled` |
| *virus check switched off* | The virus check was switched off before this file | `switched_off` |

The saved report is in English and uses the short words of the last column.

## Which scanner is asked

- **Windows:** the virus protection that is registered with Windows. rCommander asks it through AMSI, the way Windows
  offers to every program. The results name it *Windows (AMSI)*.
- **Linux and macOS:** ClamAV. Its service `clamd` must run on this computer.

Your scanner may also act by itself when rCommander reads a file. It can show a message, or block or remove the file. Its own
settings decide that, not rCommander.

### What the scanner may send to its maker

rCommander gives the content of the files only to the scanner on this computer. A Windows scanner also gets the file name,
without the folder.

> **Your scanner may send details or suspicious files to its maker.** Its own settings decide that. Look there before you
> check confidential files.

### Test the scanner

**Test scanner** gives your scanner a harmless test file named EICAR, which virus scanners are made to report, and an
ordinary text. The button is on the **Virus check** tab and in the results window.

> Your virus protection then reports a finding named EICAR. That is only the test file. It is not written to your drive.

| What you read | What it means |
| --- | --- |
| *Scanner not tried* | You have not clicked the button yet |
| *it reports the harmless test file* | The scanner works |
| *it does not tell the harmless test file from an ordinary text* | Do not rely on its answers |
| *The scanner could not be tried* | The line says why |

**rCommander never runs this test by itself.** The test makes your virus protection raise an alarm, and on a computer at work
others may see it too. So you decide when. Without the test, rCommander cannot know whether a scanner that reports nothing is
switched on.

The result counts until you quit rCommander, or change the switch or the ClamAV address.

## Large files

**Largest file for the virus check (MiB)** is 100 at first. You can set it from 1 to 1024 MiB, that is 1 GiB. A larger file
is *Not checked*.

A file is in memory as a whole while it is checked. For files of 1 GiB you need at least 1 GiB of free memory.

**The scanner may have a lower limit of its own.** For ClamAV, rCommander uses the smaller one, so a file that is too large
is not reported as "No finding". See [ClamAV's limits](#clamavs-limits). Windows does not tell rCommander such a limit.
A scanner can also leave out parts of large files or archives without a word. The results window then says so.

## Servers, plugin drives and archives

**Files on a server or a plugin drive** have to be loaded first, because your scanner runs on this computer.

1. Choose **Check for viruses** and click **Check**.
2. rCommander counts the files and asks *Load files for the virus check?* You see how many files there are and
   how much is loaded.
3. Click **Load and check**. **Cancel** loads no file and ends the check.

The files go into memory, not to your drive. Files over the size limit are not loaded. If the size of a file is
not known, the question says so. Loading takes as long as a download.

If the connection breaks, rCommander tries again. A file it could not read to the end is *Not checked*.

**For a phone, tablet or camera** there is no question about the amount. **Network drives and shares** count as drives of
this computer. They are checked at once, without a question.

**An archive** goes to the scanner as one file. The scanner decides how far it looks inside. To check each file in it as well:

1. Choose **Check for viruses** on the archive.
2. Tick **Also check files inside archives one by one** and click **Check**.

Each file in the archive then has its own row. An archive inside the archive is checked as one file. An archive over the
size limit is *Not checked* as a whole, but the files in it can still be checked this way. You can also open the archive
in the panel and check single files there.

- **Encrypted zip and 7z archives** are *Not checked*, unless the scanner finds something. rCommander does not ask for the
  password. In a RAR archive it notices encryption only on this computer and with
  [UnRAR](archives#rar-archives). Any other RAR archive without a finding is *Not checked*. For formats from plugins you need the tick.
- **An archive on a server** may be read more than once with the tick. More can then be loaded than the question says.
- **Entries that no listing shows**, for example two of the same name, are counted as *Not checked*.

## Check by itself after unpacking or copying

Two more switches are on the **Virus check** tab. Both are off at first, and both work only while **Virus check** is on.

| Switch | What is checked |
| --- | --- |
| **Check for viruses after unpacking** | The files that were just unpacked, also those you copied out of an opened archive with F5 |
| **Check for viruses after copying from a server** | The files that were just copied or moved from a server or a plugin drive to this computer |

> **The files are there before the check ends.** Do not open them until you have seen the result.

- The check is a job of its own and starts when the copy has ended. The copy does not get slower. If you copy several
  files or folders at once, one check starts after the last of them. It does not wait for a job you paused.
- Only new files are checked, not the rest of the folder. Files you skipped do not count.
- If the copy is cancelled or fails, the files that were complete are still checked.
- The results window opens for a finding or a file that was not checked. It does not open if the only such files are too
  small for the scanner. It also stays closed if you cancel the check or switch it off before anything was found. The status
  bar then shows the numbers.
- If the scanner cannot be asked, the status bar says that the new files were not checked, and why.
- A finding changes nothing. The file stays until you decide.
- Network drives, shares, phones and cameras do not count as servers. What you unpack to a server,
  phone or camera is not checked.
- A copy that had already started when you ticked the switch is not checked. If you quit rCommander before the check has
  run, it is not made up for later. A copy that goes on after a restart checks only what it finishes then.

## ClamAV on Linux and macOS

rCommander talks to `clamd`, the service of ClamAV. The program `clamscan` alone is not enough. The first download of the
virus signatures can take some minutes. `clamd` does not start without them.

**Debian and Ubuntu**

1. Run `sudo apt install clamav-daemon`.
2. Wait until `/var/lib/clamav` holds a file whose name starts with `main`. Then run `sudo systemctl restart clamav-daemon`.
3. In rCommander, click **Test scanner**. *ClamAV address* can stay empty.

**Fedora**

1. Run `sudo dnf install clamd clamav-freshclam`.
2. In `/etc/clamd.d/scan.conf`, remove the `#` before `LocalSocket /run/clamd.scan/clamd.sock`.
3. Run `sudo freshclam`, then `sudo systemctl enable --now clamd@scan`.
4. Add yourself to the group that may use the service: `sudo usermod -aG virusgroup "$USER"`. Log out and in again.
5. In rCommander, click **Test scanner**.

**macOS with Homebrew**

1. Run `brew install clamav`.
2. Go to the folder `/opt/homebrew/etc/clamav`, on a Mac with an Intel processor `/usr/local/etc/clamav`. Copy
   `freshclam.conf.sample` to `freshclam.conf` and `clamd.conf.sample` to `clamd.conf`. Put a `#` before the line
   `Example` in both.
3. Create a folder for the socket: `mkdir -p "$(brew --prefix)/var/run/clamav"`.
4. In `clamd.conf`, set `LocalSocket /opt/homebrew/var/run/clamav/clamd.sock`. On an Intel Mac the path starts with
   `/usr/local`.
5. Run `freshclam`, then `sudo brew services start clamav`.
6. In rCommander, click **Test scanner**.

### The address

A socket is a special file through which programs on one computer talk to each other. If **ClamAV address** is empty,
rCommander takes the socket from ClamAV's configuration, or looks in the usual places under `/run`.

Enter an address only if that does not work:

- a socket with its full path, such as `/run/clamav/clamd.ctl`
- a port of this computer, such as `127.0.0.1:3310` or `[::1]:3310`

> The content of every checked file goes to this address. rCommander refuses the address of another computer. At a port it
> cannot check which program answers, so prefer a socket.

### ClamAV's limits

ClamAV has limits of its own in `clamd.conf`. rCommander reads them there. It uses the smallest of `StreamMaxLength`,
`MaxFileSize`, `MaxScanSize` and your own limit. On Debian and Ubuntu that is often 25 MiB.
If rCommander cannot read `clamd.conf`, it takes 25 MiB.

To check larger files, raise all three values, restart `clamd` and raise the limit in rCommander.

ClamAV does not say when it leaves out parts of an archive. With `AlertExceedsMax yes` in `clamd.conf` it does, and the file
is then *Not checked*.

The results window shows how old ClamAV's signatures are. If they are more than a week old, it warns you. Run
`freshclam` then.

### When ClamAV does not answer

If a check does not start, the message says why. After a change, click **Test scanner** to see whether it works.

- *no virus protection on this computer answers*: `clamd` does not run, or its socket is somewhere
  else. Enter it at **ClamAV address**.
- *the scanner refused it*: your account may not use the socket, or other users could replace it. rCommander sends
  nothing to a socket in a folder that everybody may write to, such as `/tmp`. Set `LocalSocket` to a folder that only the
  system or you can change.
- *the scanner did not answer in time*: `clamd` may still be starting. Try again after a minute.
- *the scanner gave an answer rCommander does not understand*: another program listens at this address.

## AI assistants

An [AI assistant](mcp) can start a check too, but only while you have the virus check switched on.

- It can check **only files on this computer**, archives included. Servers, network shares, phones and plugin drives are
  refused.
- It does not get to your keys, passwords and rCommander's own data. [Protected files](mcp#protected-files)
  are not checked for it.
- It gets the results of its own checks, but no content of a file. Such a check opens no window; the status line shows you
  the numbers.
- Of a check that you started, it sees only the numbers, not the files.
- What it unpacks or copies from a server is checked too if you switched that on. That check also leaves out protected
  files. For a finding the results window opens. Otherwise only the status line shows the numbers.
- It cannot switch the virus check on or off, change its settings, test the scanner or save a report.

## Good to know

- One check runs at a time. The next one waits.
- The list holds up to 10,000 rows, findings first. Further files are counted.
- A pause begins after the file that is being checked.
- A check does not go on after a restart of rCommander. Start it again.
- A key or button for the check does nothing while the check is off. The status line says where the switch is.
- On Windows the virus protection works inside rCommander while it checks. If it crashes, rCommander can end with it.

## Not tried yet

These cases have not been tried with real programs. If something is wrong there, please
[tell us](https://github.com/degoya/rCommander/issues).

- On Windows: files that are only in OneDrive.
- On Windows: other virus protection than Microsoft Defender.
- On Windows 10 and 11: which messages your virus protection shows on the screen during a check.
- On macOS: ClamAV, and files that are only in iCloud.

## Related pages

- [Archives](archives)
- [Connections](connections)
- [Settings](settings#programs)
- [MCP server](mcp)
