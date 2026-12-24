# Plugins

A plugin adds something to rCommander: a viewer for a file format, a new kind of archive, extra columns or a
new kind of storage. rCommander brings 28 plugins. They are switched on, so you can use them right away.

If you want to write one yourself, read [Plugin development](plugin-development).

## What rCommander brings

| Kind | What it adds | Included |
| --- | --- | --- |
| Viewer | Shows a file format in Lister and Quick View | [25 viewers](#the-bundled-viewers) |
| [Packer](#packer-plugins) | An archive format | **cpio archives** |
| [Content](#columns-from-plugins) | Columns with facts from inside your files | **Image facts** |
| [Connection](#file-systems-and-connections-from-plugins) | A kind of server | **S3 storage** |
| [File system](#file-systems-and-connections-from-plugins) | A tree of its own in the drive bar | – |
| [Secret source](#secret-sources-passwords-from-a-password-manager) | Passwords from a password manager | – |
| [Inventory](connections#server-inventories) | A list of servers from another system | – |
| [Compare](tools#comparing-by-structure) | Compares two files by their data instead of line by line | – |

## Install a plugin

A plugin is one file that ends in `.rcplug`.

> Before you trust a key you have not seen, [compare its fingerprint](#trust-a-signing-key).

1. Open **Settings > Plugins > Installed**.
2. Click **Install...** and choose the file. You can also type its path into the field beside the button.
3. Read the preview. It shows name, version, author and kind, the files the plugin opens and the views it offers. It also
   shows what the plugin asks for and who signed it.
4. If the preview shows a fingerprint, compare it with the one the author publishes. Go on only if they match.
5. Click **Install**. **Cancel** changes nothing.

A new plugin runs at once. A newer version of a plugin you already have runs from the next start.

*Asks for* lists every right of the plugin. If a new version wants more rights or more files than the old one, or uses
credentials in a new way, *Asks for more than before* says so.

### Trust a signing key

Every plugin is signed. The signature tells you who made it and that nobody changed it. The preview shows one of
these:

- *Signed by a key you trust.* The key belongs to rCommander, or you trusted it before.
- *Signed by a key you have not trusted yet.* You see the key's **fingerprint**, a short code that identifies it.

> **Compare the fingerprint with the one the author publishes. Install only if they match.** Installing trusts this
> key for all plugins of the author from then on.

rCommander refuses a package if:

- you revoked its key, or withdrew this version
- its key differs from the one that signed the installed plugin. If you trust the new signer, remove the installed
  plugin first
- it uses a key name (*key id*) that you trusted for another key
- you already trust its key under another key id. The preview names the id that the author has to use
- it is not signed. Only *Development mode* accepts such a package, and the plugin stays marked as *unsigned*

### What a plugin may do

Plugins run in a sandbox, a closed-off area inside rCommander.

- A plugin cannot open your files or the network by itself. It never sees the passwords and keys you stored in
  rCommander.
- A viewer gets only the file it has to show. rCommander draws the result.
- A plugin for a server reaches only the address that you entered and allowed. rCommander sends the requests and
  adds the credentials itself.
- Private keys, [known files with credentials](bundled-viewers#files-with-credentials) and rCommander's own
  files are never given to a plugin.

## The Plugins page

Open it with **Configuration > Plugins...** in the menu bar, or in the Settings. It has three tabs: *Installed*,
*Settings* and *Advanced*. **Ctrl+Tab** switches between them.

*Installed* lists each plugin with its version, kind and state: *On*, *Off* or *Suspended*. *bundled* marks the ones
that came with rCommander.

If no version of a plugin passes the signature check, the plugin does not run. The list then gives the reason, for
example *key not trusted*.

Select a plugin to see:

- who signed it, the files it opens and its versions
- *The plugin's settings*. Click **Save plugin settings** after a change
- *Calls*: how often it ran, how often it failed and how long it took on average. The last error is named too
- *Latest calls*: what the plugin was asked and how it ended. Click to open the list

### Enable, disable, versions

- **Disable** switches a plugin off, and **Enable** switches it on again. Without a viewer plugin, the built-in viewer
  shows the file.
- *Run plugins* at the top switches all plugins off or on.
- **Roll back** goes back to the previous version.
- **Remove version...** deletes the version you choose, even the one that runs. It asks first and says whether another version
  takes over. Settings and connections of the plugin stay stored. A version that is open in a viewer
  (*in use*) cannot be deleted. To remove a plugin, delete all its versions. A plugin that came with
  rCommander returns at the next start, so **Disable** it instead.

**Suspended** means that a plugin crashed, hung or ran out of memory three times within five minutes. rCommander then
stops using it. **Resume** lets it run again.

#### Remove old versions

> After this, **Roll back** has no earlier version to go back to.

**Remove old versions...** below the list removes the versions that do not run or that fail the signature check, for
all plugins at once. You see the list with the reasons first. **Remove** or **Enter** deletes them, **Cancel** or
**Escape** does not.

These versions stay:

- the one that runs, one under test and one that starts next time
- the ones that came with this rCommander
- one that is open in a viewer. It is named in the message

The status line tells you how many were removed. The button is grey when there is nothing to remove.

### Revoke a key or withdraw a version

Do this if you no longer trust an author, or if one version is bad.

> **You cannot undo either of them.**

- **Revoke key...** ends your trust in the key. All plugins signed with it stop, and newer ones cannot be installed.
  You can revoke only keys that you trusted yourself, not rCommander's own.
- **Withdraw version...** stops the version that runs now. If an older installed version passes the check, that one
  runs instead.

Both ask first. A stopped plugin stays in the list with the reason *key revoked* or *version withdrawn*. It does not
come back after a restart. A document that is already open stays open until you close it.

### Settings for every plugin

The tabs *Settings* and *Advanced* hold the settings that apply to all plugins:

- *Load the viewer plugins after the start*: the first file then opens without a wait.
- *Show a viewer plugin's text in colour*: switch it off for plain text.
- *Extensions given to a plugin*: see [below](#choose-the-plugin-for-an-extension).
- *Latest calls listed per plugin*: 0 hides the list, the summary stays.
- *Failures before a plugin is suspended*.
- *Largest text a viewer plugin may write (MiB)*: the viewer shows the text up to there.
- *Largest file a compare plugin is handed (MiB)*: larger files are compared line by line only.
- *Development mode: accept unsigned plugins*: only for people who write plugins.

Defaults and ranges are in the [settings reference](settings#plugins). An AI assistant can read the list
of plugins, but it cannot install, switch or change one.

### Choose the plugin for an extension

With *Extensions given to a plugin* on the tab *Settings* you decide which plugin opens an extension. Enter pairs with
spaces between them, one per extension:

- `csv=<plugin id>` gives `.csv` files to this plugin, before all others.
- `dat=<plugin id>` with a packer plugin opens `.dat` files as archives.
- `cpio=no-packer` keeps all packer plugins away from `.cpio` files.

Archive formats that are built into rCommander stay built in.

## Viewer plugins in the Lister and Quick View

Press **F3** for [Lister](tools#lister-f3), the built-in viewer, or **Ctrl+Q** for Quick View. rCommander picks the right plugin by the
name and the content of the file.

Many viewers offer several **views** of a file, for example coloured text and a tree. Press **7** for the next view, or
choose one from the list in Lister's title row.

In a text view you can wrap, search, select and copy as usual. Hex view and text size work too.

If a plugin fails, the built-in viewer shows the file with a notice.

[Which plugin is asked first](bundled-viewers#which-plugin-is-asked-first)

## Packer plugins

A packer plugin adds an archive format. Such an archive opens like a folder. You can view, copy out, unpack and test
its files. *Search archives* in [Find files](tools#find-files) (**Alt+F7**) looks into it too, by name and by content.

If the plugin can write, its format is also in the *Pack files* dialog (**Alt+F5**). You can then add files to an
archive and delete from it.

- rCommander checks the new archive before it replaces the old one. If something fails, the old archive stays.
- An archive with encrypted entries is not changed.
- *Pack files* shows a compression level only if the format has one.
- Only one plugin per format can be installed. Remove the first to install another.
- rCommander's own formats come first.

**cpio archives** reads and writes `.cpio` files. See [Archives](archives#formats).

## Columns from plugins

A content plugin reads facts from your files and shows them as columns. **Image facts** brings width, height, colour
depth and megapixels of PNG, JPEG, GIF, BMP and WebP pictures.

1. Open **Settings > File lists > Columns**. Choose a column set or make a new one.
2. Add a column and pick a field such as *Image facts: Width*. A field with several units has one entry per unit.
3. Save. Then right-click a column header in the panel and choose the set.

The rows on screen are filled first. Click the column's title to sort by it. rCommander then reads every file in the
folder, shows the progress in the title and sorts at the end. Files without a value come last. Sorting by another
column stops this.

You can use the same fields in [Find files](tools#find-files), in [multi-rename](tools#multi-rename) and when you
[synchronize directories](tools#synchronize-directories).

**The columns work on local drives and in WSL only.** They stay empty on servers, network drives and devices and
inside archives. They also stay empty for files that a sync client such as OneDrive keeps only in the cloud. A column
never downloads a file.

If the plugin is off or removed, its column stays in the set but is empty. Its title says why.

## File systems and connections from plugins

- A **file-system plugin** shows something as folders and files. You find it in the drive bar. Its paths look like
  `memory:///notes/today.txt`. The preview before you install it shows how they start and what the plugin may do.
- A **connection plugin** adds a kind of server. You set up each server in the connection manager, and it becomes a
  drive. See [Connections of a plugin](connections#connections-of-a-plugin).

You can copy, move, rename, delete, view, search and compare there as usual, if the plugin and its server can do it.
If they cannot, you get a message, and nothing is done halfway. The plugin's own words come after its name, for example
*S3 storage says: ...*

Before it overwrites, rCommander asks again if the target has changed since the first question.

> **After a failed copy, check the target.** A file may be left there under the new name. rCommander does not delete it,
> because it could belong to somebody else.

If a file grows while it is copied to such a drive, the copy fails and the file already there stays.

If the plugin is switched off, updated or removed, its trees close and their panels go to your home folder. After a
restart, the tabs [come back](panels#tabs-after-a-restart).

### S3 storage

S3 is a way to store files on a server in *buckets*, which are like top-level folders. Many providers offer it. The
plugin shows the buckets as a drive.

Make the connection as described in [Connections of a plugin](connections#connections-of-a-plugin), with these fields:

| Field | What to enter |
| --- | --- |
| Address | The S3 address of the storage, such as `https://s3.example.net/`, without the bucket |
| Region | The region of your buckets. `us-east-1` if your provider names none |
| Bucket | One bucket, or empty to see all buckets the key may list |
| Access key ID, Secret access key | A key pair from your provider |
| Session token | Only with temporary keys |

**Make a key pair for rCommander alone, limited to the buckets you need.**

![The connection manager with a new S3 connection: name, folder, address, region, bucket, the fields for the key pair and, below them, the approval of the address](images/screenshots/s3-connection.png)

The plugin is tested with [Garage](https://garagehq.deuxfleurs.fr/), an open-source S3 server. It has not been tried
with Amazon S3 or another provider. If yours behaves differently, please
[report it](https://github.com/degoya/rCommander/issues).

#### When files can be lost or replaced

> - **A new file can replace one with the same name** if somebody else saves it at the same moment. rCommander asks the
>   server to refuse that, but some servers do not know this request.
> - **A change by somebody else can be lost** if it comes at the very moment you overwrite or move the file. rCommander
>   replaces or removes only the version it saw, but some servers ignore that condition. Garage is one of them.
> - **If rCommander says that the server did not confirm an upload**, look at the file before you try again. The server gave no
>   clear answer, and another version may be there now.

#### Good to know about S3

- **Size:** a file can have up to 625 GiB. Large files go up in parts.
- **When the connection breaks**, rCommander tries again after 5, 10 and 20 seconds and sends the file from its start.
  If that fails, the job waits in the [queue](panels#queue-window) until you resume or cancel it. Your old file stays
  until the new one is complete.
- **A waiting upload ends when you quit.** It does not come back at the next start, unlike a copy to an SSH server.
- **If only the last answer was lost**, rCommander reads the file back once and compares it. If somebody else's file is
  there, it asks you.
- **Stopped uploads** remove their parts. If rCommander is killed or the power fails, parts can stay on the server and
  cost money. Set up a lifecycle rule for incomplete uploads there (*AbortIncompleteMultipartUpload*).
- **Rename** copies the file on the server and then removes the original. A single file can have up to 5 GB. A folder is
  moved file by file. Access rights set on a single file are not kept.
- **Folders** are only the beginning of names. One made by another program may vanish with its last file. One made in
  rCommander stays.
- **Times** are the server's. An uploaded file has the time of its upload.
- **If a file changes while it is copied**, the copy ends with a message. A move keeps the original. rCommander
  recognises this by the version (a strong `ETag`), or by size and time if the server names none. By size and time, it
  misses a file of the same size written within the same second.
- **Buckets** cannot be made or removed here.
- **Archived files** (cold storage) must be restored in the provider's console before you can read them.
- **The bucket stands in the path of the address** (*path style*), not in the host name. A service that needs it in the
  host name does not work.
- *The server refused the request because the clock of this computer is wrong.* Set date and time, then try again.

## Secret sources: passwords from a password manager

A **secret source** plugin takes a connection's password, private key or passphrase from your password manager. It is
then not stored in rCommander. How to choose one is in
[A secret from a password manager](connections#a-secret-from-a-password-manager).

- The plugin reaches the manager through one port of this computer, or at the address you allowed. The preview shows
  the port as `net_http localhost:<port>`. By installing you confirm it.
- rCommander never asks for the master password. You unlock the manager itself.
- One call waits at most 60 seconds for the manager. Then it ends with *The plugin's requests to its service took too
  long together; the call was ended.*

## The bundled viewers

rCommander installs 25 viewers at the first start and switches them on. If you prefer the built-in viewer for a format,
**Disable** its plugin.

- **Documents and media:** Word, Excel, PowerPoint and PDF (text only), SVG drawings, facts and tags of audio, video and
  camera files.
- **Data:** JSON, XML, YAML, CSV, diffs and logs.
- **Configuration:** INI, TOML, registry exports, nginx, Apache, OpenSSH, crontab, hosts, Dockerfiles, Makefiles and
  Terraform.
- **Scripts:** shell, batch, PowerShell, Python, Ruby, Perl, Lua and VBScript.
- **Code and markup:** HTML, CSS, JavaScript, TypeScript, PHP, SQL, C, C++, C#, Java, Kotlin, Go, Rust, Protocol Buffers,
  GraphQL, reStructuredText, LaTeX, BibTeX and to-do lists.

Which viewer opens which extension, and all settings and limits, are in
[Bundled viewers](bundled-viewers).

## Related pages

- [Bundled viewers](bundled-viewers)
- [Connections](connections)
- [Tools](tools)
- [Plugin development](plugin-development)

## Links to each viewer

Each viewer is described on the page [Bundled viewers](bundled-viewers). These headings are here for older
links.

### The JSON viewer

[Details](bundled-viewers#the-json-viewer)

### The XML viewer

[Details](bundled-viewers#the-xml-viewer)

### The YAML viewer

[Details](bundled-viewers#the-yaml-viewer)

### The CSV viewer

[Details](bundled-viewers#the-csv-viewer)

### The shell script viewer

[Details](bundled-viewers#the-shell-script-viewer)

### The batch file viewer

[Details](bundled-viewers#the-batch-file-viewer)

### The config viewer

[Details](bundled-viewers#the-config-viewer)

### The PowerShell viewer

[Details](bundled-viewers#the-powershell-viewer)

### The Python viewer

[Details](bundled-viewers#the-python-viewer)

### The diff viewer

[Details](bundled-viewers#the-diff-viewer)

### The log viewer

[Details](bundled-viewers#the-log-viewer)

### The web code viewer

[Details](bundled-viewers#the-web-code-viewer)

### The SVG viewer

[Details](bundled-viewers#the-svg-viewer)

### The Dockerfile viewer

[Details](bundled-viewers#the-dockerfile-viewer)

### The SQL viewer

[Details](bundled-viewers#the-sql-viewer)

### The Makefile viewer

[Details](bundled-viewers#the-makefile-viewer)

### The server config viewer

[Details](bundled-viewers#the-server-config-viewer)

### The C-family viewer

[Details](bundled-viewers#the-c-family-viewer)

### The HCL viewer

[Details](bundled-viewers#the-hcl-viewer)

### The schema viewer

[Details](bundled-viewers#the-schema-viewer)

### The script viewer

[Details](bundled-viewers#the-script-viewer)

### The markup viewer

[Details](bundled-viewers#the-markup-viewer)

### The Office viewer

[Details](bundled-viewers#the-office-viewer)

### The PDF viewer

[Details](bundled-viewers#the-pdf-viewer)

### The media viewer

[Details](bundled-viewers#the-media-viewer)
