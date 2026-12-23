# Plugins

> **Pre-alpha.** Viewer plugins - the first kind - are in the current build, and rCommander ships
> twenty-seven plugins - viewers for Word, Excel, PowerPoint and PDF documents, audio and video files, JSON, XML, YAML, CSV, configuration files, shell scripts, batch files,
> PowerShell, Python, diffs, logs, web code, SVG, Dockerfiles, SQL, Makefiles, server
> configuration, C, C++, C#, Java, Kotlin, Go and Rust, Terraform/HCL, Protocol Buffers and
> GraphQL, Ruby, Perl, Lua and VBScript, reStructuredText, LaTeX and BibTeX. Secret sources and
> server inventories ([Connections](connections#server-inventories)) are plugins too. A packer
> plugin adds an archive format: such an archive opens like a folder - view, copy out, unpack,
> test - and, where the plugin can write, is packed, added to and deleted from. *Search archives* in Find files (Alt+F7) looks
> into such archives too, by name and by content. rCommander's own formats come first, and a plugin
> that is switched off opens nothing. A content plugin fills columns with facts from inside your
> files. A file-system plugin adds a tree of its own to the drive bar, and a connection plugin a kind of
> server to the connection manager; **S3 storage** is the one rCommander brings.

A plugin adds a file format to rCommander. It is a signed package (`.rcplug`) that runs in a
sandbox: it cannot open your files or the network by itself and never sees your passwords or keys. A
viewer sees only the file it is asked to show, and rCommander draws whatever it returns. A plugin
that works with a server reaches the one address you entered and allowed, and nothing else;
rCommander makes the requests and adds the credentials itself. Writing one is
[Plugin development](plugin-development).

## The Plugins page

**Configuration > Plugins...** in the menu bar opens it, as does Settings, page *Plugins*. It has
three tabs: *Installed*, *Settings* and *Advanced* (**Ctrl+Tab** switches them).

The tab *Installed* lists every installed plugin with its version, kind and state (*On*,
*Off*, *Suspended*; *bundled* for one that came with rCommander, *unsigned* for one installed in
development mode). A plugin that cannot run because none of its versions passes the signature
check still shows its name, version and kind, read from its package for display only, with the
reason: *key not trusted* when it is signed by a key you do not trust, else what was wrong. Select
a plugin to see who signed it, the files it shows - extensions and file names -, its versions, its
own settings and its latest calls.

### Install a plugin

1. *Install...* - pick the `.rcplug` file (the field beside it takes a path too).
2. The preview shows, before anything is written: name, version and author, the kind, the files
   the plugin claims and the views it offers, what it asks for, and how it is signed.
3. *Install* puts it in place; *Cancel* leaves everything as it was.

A first install runs at once. A newer version of an installed plugin runs from the next start.
*Asks for* lists every right of the package. If the new version may do or reach more than the one you
have, or claims further files, *Asks for more than before* names just that.

### Trust a signing key

Every package is signed. A package signed by rCommander's own key, or by a key you trusted
before, says *Signed by a key you trust.* A package signed by a key you have not seen shows the
key's **fingerprint**: compare it with the one the plugin's author publishes, and only then
install - installing from that preview trusts the key for the author's plugins from then on.
A package signed by a key you trust under another key id is refused; the preview names the id its
author has to use.
A package that names a key id you trusted for another key, a revoked key or a withdrawn version
cannot be installed, and neither can a package for a plugin you have installed that is signed by
another key than the installed one: remove the installed plugin first if you trust the new
signer. A plugin runs at most as many calls at once as its package declares. An unsigned package installs only in development mode (below).

### Revoke a key or withdraw a version

Select a plugin to see its details. *Revoke key...* is offered for a signing key you confirmed
yourself (not rCommander's own key): it asks first, then the key is no longer trusted. *Withdraw
version...* withdraws the version that runs. Either way no document opens with the plugin again (one already open
keeps going until you close it); it stays in the
list with the reason (*key revoked* or *version withdrawn*) and does not load again, also after a
restart; a newer version signed by a revoked key cannot be installed. Only you can do this in the
window - an AI assistant cannot.

### Enable, disable, versions

- *Disable* switches a plugin off - the built-in viewer shows its files again - and *Enable*
  back on. *Run plugins* at the top of the tab switches every plugin off at once.
- *Versions* lists what is installed. *Roll back* runs the previous version; *Remove version*
  removes one that is not running and not open in a viewer (*in use*).
- *Remove old versions...* (below the list of plugins) removes every old version of every plugin
  at once: each one that is not the version that runs, and each one that does not verify - such
  as an older build signed by a key this rCommander no longer trusts. *Roll back* has no earlier
  version to return to afterwards. It can be pressed only when there
  are any, and it asks first, listing each plugin, version and reason; *Remove* (or Enter)
  removes them, *Cancel* (or Escape) leaves everything. The version that runs, one under test,
  one that runs from the next start and a version that came with this rCommander stay; one open in a viewer is named and kept. The status line says how many
  went.
- A plugin that crashes, hangs or runs out of memory three times within five minutes is
  *Suspended*: *Resume* lets it run again. *Failures before a plugin is suspended* sets the
  number (1-10).
- *The plugin's settings* are the plugin's own choices, with the plugin's own labels in your language
  where it has them, saved with *Save plugin settings*.
- *Calls* sums up the plugin's calls: how many, how many failed (with the last failure's code)
  and how long one took on average. *Latest calls* opens the list of the last ones - what the
  plugin was asked and how each call ended; it starts closed. *Latest calls listed per plugin*
  (`plugins.recent_calls_shown`, 0-100, default 10) sets how many; 0 hides the list, the summary
  stays.

### Settings for every plugin

The tabs *Settings* and *Advanced* hold what applies to every plugin:

| Setting | What it does |
| --- | --- |
| *Run plugins* | Off: no plugin runs, and the built-in viewer shows every file. |
| *Load the viewer plugins after the start* | On by default: the viewer plugins load in the background once the window is open, so the first file in the Lister or Quick View opens without a pause. Off: they load with the first file. |
| *Failures before a plugin is suspended* | 3 by default, 1-10. |
| *Largest text a viewer plugin may write (MiB)* | 256 by default; the viewer shows what came up to it. |
| *Show a viewer plugin's text in colour* | Off shows a plugin's coloured text plain. |
| *Extensions given to a plugin* | Pairs such as `csv=<plugin id>`: that plugin shows the extension, or opens it as an archive when it is a packer plugin, ahead of what the plugins claim. `cpio=no-packer` leaves an extension to no packer plugin. One entry per extension; archive formats rCommander has built in stay built in. |
| *Development mode: accept unsigned plugins* | For plugin authors only; unsigned plugins stay marked as such. |

These settings decide which code runs, so an AI assistant over MCP can read the list of plugins
(`plugins_list`, with a packer's format and features) but never install, switch or change one.

## Viewer plugins in the Lister and Quick View

F3 (Lister) and Ctrl+Q (Quick View) open a file with the plugin that claims it - by its
extension, its whole file name, its first bytes and its size - unless rCommander shows the format
itself (images, Markdown). Up to four plugins are asked in turn, each group by name:

1. the one *Extensions given to a plugin* names for the extension;
2. those that claim the file's exact name (`Dockerfile`, `Makefile`, `nginx.conf`, `.htaccess`);
3. those that claim its extension;
4. those that claim a name pattern (`Dockerfile.*`, `.env.*`, `*.conf`);
5. those that claim how the file starts.

So `Dockerfile` and `Dockerfile.dev` open in the Dockerfile viewer, while `Dockerfile.toml` stays a
TOML file. Names are compared without regard to case, and only the file's name counts, never its
folder. A plugin that turns the file down passes it to the next; if all turn
it down, the built-in viewer shows it. The plugin runs in the background;
Quick View moving on to the next file stops it. If a plugin fails or is suspended, the built-in
viewer shows the file with a notice. Private keys, credential files and rCommander's own files
are never handed to a plugin. Credential files in a format a bundled viewer reads - `.env`,
`.npmrc`, `winscp.ini`, `rclone.conf`, `.cargo/credentials.toml`, `logins.json`,
`.docker/config.json`, `gh/hosts.yml`, FileZilla's site files and the like - are still coloured:
rCommander runs the viewer's colouring itself, inside the program, so no plugin sees the file and
nothing is written anywhere. This works for files up to 1 MiB in UTF-8; with *Show a viewer
plugin's text in colour* off they show plain.

A plugin's document can offer several **views** - coloured text, a tree, a picture: **7**
switches between them, as does the list in the Lister's title row; the first is shown first, the
others are made the first time you switch to them. Text a plugin writes is the Lister's own
text - wrap, search, selection, copy, hex and the text size all work on it.

## Packer plugins

A packer plugin adds an archive format. Archives of that format open like a folder and can be
searched, tested and unpacked. If the plugin can write, its format is offered in the *Pack files*
dialog (**Alt+F5**), and you can add files to such an archive or delete from it.

- rCommander lists the new archive and compares it with what you asked for before it replaces the
  old one. If the plugin fails, the old archive stays as it was.
- An archive with encrypted entries is not changed.
- The *Pack files* dialog shows a compression level only for a plugin whose format has one.
- *Extensions given to a plugin* (Settings, page *Plugins*) gives an extension to a packer plugin or
  takes it away: `dat=<plugin id>`, `cpio=no-packer`.
- Only one plugin per format can be installed; remove the first to install another.

rCommander ships with **cpio archives**, which reads and writes `.cpio` files; see
[Archives](archives#formats).

## Columns from plugins

A content plugin reads facts from your files and shows them as columns. rCommander ships with
**Image facts**: width, height, colour depth and megapixels of PNG, JPEG, GIF, BMP and WebP
pictures.

1. Open Settings, page *File lists*, tab *Columns*, and choose a column set or make a new one.
2. Add a column and pick a field such as *Image facts: Width*. A field with several units has one
   entry per unit.
3. Save, then right-click a panel's column header and choose the set.

The values appear as they are read, for the rows on screen first. A click on the column's title
sorts by it: rCommander reads every file in the folder, shows the progress in the title and sorts
once at the end. Files without a value come last; sorting by another column stops it.

The same fields work in [Find files](tools#find-files), in [multi-rename](tools#multi-rename) and when you
[synchronize directories](tools#synchronize-directories).

Plugin columns work on local drives and in WSL. They stay empty on servers, network drives and
devices, inside archives, and for files that OneDrive or another sync client keeps only in the
cloud: a column never downloads a file. Key and credential files are never given to a plugin. If a
plugin is switched off or removed, its column stays in the set, empty, and its title says why.

## File systems and connections from plugins

- A **file-system plugin** shows something as folders and files: its tree is an entry in the drive bar
  and opens in a panel, with paths such as `memory:///notes/today.txt`. The preview before you install
  it names the start of its paths and what the plugin may do.
- A **connection plugin** needs a server. You make its connections in the connection manager, and each
  one is a drive of its own - see [Connections of a plugin](connections#connections-of-a-plugin).

Copy, move, rename, delete, view, search and compare work there as elsewhere, as far as the plugin
and its server can. What a plugin cannot do is refused with a message, never done halfway. When
something fails, the message shows the plugin's own words behind its name (*S3 storage says: ...*), so
you can tell them from rCommander's.

If a plugin is switched off, updated or removed, its trees close and panels in them go to your home
folder. After a restart, tabs on such trees come back; see
[Tabs after a restart](panels#tabs-after-a-restart).

An overwrite asks you again if the target has changed since you were asked. If a copy fails, a file
may be left under the target's name, because rCommander does not remove a file there that could be
somebody else's.

### S3 storage

Opens the buckets of S3-compatible object storage as a drive. Make the connection as described under
[Connections of a plugin](connections#connections-of-a-plugin) with:

| Field | What to enter |
| --- | --- |
| Address | The storage's S3 address, such as `https://s3.example.net/`, without the bucket |
| Region | The region of your buckets; `us-east-1` if your provider names none |
| Bucket | One bucket, or empty to see all buckets the key may list |
| Access key ID, Secret access key | A key pair from your provider. Make one for rCommander alone, limited to the buckets you need |
| Session token | Only with temporary keys |

![The connection manager with a new S3 connection: name, folder, address, region, bucket, the fields for the key pair and, below them, the approval of the address](images/screenshots/s3-connection.png)

**What it was tested with:** rCommander's tests run against [Garage](https://garagehq.deuxfleurs.fr/), an
open-source S3 server. It has not been tried against Amazon S3 itself or another provider's service. If yours
behaves differently, please [report it](https://github.com/degoya/rCommander/issues).

- **Large files** go up in parts, up to 625 GiB a file. An upload you stop, or that breaks off, takes
  its parts back. Only when rCommander is killed or the machine loses power can parts stay at the
  server, where they cost storage: a lifecycle rule that ends incomplete multipart uploads
  (*AbortIncompleteMultipartUpload*) clears them up.
- **A new file never replaces one silently.** rCommander asks the server to refuse the upload when
  the name is taken. Some servers do not know that request; there rCommander looks before it writes,
  so a file somebody else puts there in the same moment can still be replaced.
- **Rename** copies on the server and then removes the original. A single file can have up to 5 GB; a
  folder is moved file by file. Access rights set on a single object are not kept.
- **Folders** are only the beginning of names. One made in rCommander stays; one made by another
  program may vanish with its last file.
- **Times** are the server's: an uploaded file has the time of its upload.
- **A file that changes while it is read** ends the copy with a message, and a move keeps the original.
  This also holds for a file of the same size written within the same second, as long as the storage
  names versions (a strong `ETag`); without one, rCommander compares size and time. Moving removes
  the original, and overwriting replaces the target, only while it is the version rCommander saw. If
  a storage ignores that condition, as Garage does when it writes or removes, a change in the very
  moment of the request can be lost.
- **An upload that was not confirmed** is reported as such when the connection broke and another
  version is there afterwards: look at the file before you copy it again.
- **Buckets** are not made or removed here, and **archived** objects (cold storage) have to be
  restored in the storage's own console before they can be read.
- The bucket stands in the path of the address, not in the host name (*path style*). A service that
  takes only the other way does not work.
- *The clock of this computer differs too much* means just that: set the clock and try again.

## Secret sources: passwords from a password manager

A **secret source** plugin lets a connection take its password, private key or passphrase from a
password manager instead of rCommander's vault - see
[A secret from a password manager](connections#a-secret-from-a-password-manager). It reaches its
manager only on the one port of this computer its package names; the install preview shows it as
`net_http localhost:<port>`, and installing is your confirmation. rCommander never asks for the
password manager's master password: you unlock it in the manager itself. Waiting for the manager
does not count against the plugin's own time limit, but one call waits at most 60 seconds for it
in all; past that the call ends (*The plugin's requests to its service took too long together*),
so a manager that answers slowly cannot hold a connection up for good.

### Bitwarden

The Bitwarden plugin (a separate, paid plugin; not part of the zip) speaks to the Bitwarden CLI's
local API. Set it up once:

1. Install the Bitwarden CLI (`npm install -g @bitwarden/cli`), point it at your server if you
   use Vaultwarden or a self-hosted Bitwarden (`bw config server https://...`) and sign in
   (`bw login`).
2. Unlock and start the local API in a console you leave open:
   `$env:BW_SESSION = bw unlock --raw` (PowerShell), then
   `bw serve --hostname 127.0.0.1 --port 8087`.
3. Install the plugin on the Plugins page and confirm its signing key.
4. Paste your licence key (one line starting with `RCL1.`) into the plugin's setting *Licence
   key* on the Plugins page and save. It is typed hidden and never shown to an AI assistant.
   Without a valid key the source shows *no licence*, in the Plugins list and under the
   connection, and hands out nothing. The key is checked by the plugin itself, offline - no
   server is asked.

Under a connection, *Bitwarden (ready)* then appears as a source. *locked* means Bitwarden is
locked or signed out (`bw unlock`, `bw serve` again); *not answering* means `bw serve` is not
running. Items are found by name, user name and address; passwords, SSH key items' private keys
and one-time codes are read from them. Bitwarden keeps no key passphrase of its own.

While `bw serve` runs it answers **every program on this computer**, as Bitwarden's own
documentation says: stop it (or `bw lock`) when you do not need it.

## The bundled viewers

rCommander ships twenty-five viewer plugins. Each is installed at the first start and switched on;
disable one on the Plugins page to get the built-in viewer back for its files. A bundled viewer
that an older development build of rCommander installed, and that no longer passes the signature
check, is replaced by the bundled one at the next start; its switch, its version choice and its
settings stay as they were. Each plugin is prepared for your computer once and kept prepared in
the folder `plugin-cache` beside rCommander's database (in portable mode, in the portable data
folder), so later starts are quick; after a plugin or rCommander is updated, the first start
prepares it again, and what nothing uses any more is cleared away. Deleting the folder is safe:
the next start only takes a little longer. JSON, XML, YAML,
CSV, configuration files and diffs offer two views, coloured text first and a tree on **7**; the
document and media viewers show text and a tree; the others colour the text only. All of them read a file once and keep only a small index, so files
of hundreds of megabytes open without being held in memory. A file that is not valid UTF-8 shows
`�` where its bytes are broken, and the colours stay on the right characters. A change to a
viewer's own settings applies to the next file opened.

### The JSON viewer

The **JSON viewer** is for `.json` and `.geojson` files, and for the variants JSONC (`.jsonc`),
JSON5 (`.json5`) and JSON Lines (`.jsonl`, `.ndjson`). It is
installed at the first start and switched on; disable it on the Plugins page to get the built-in
viewer back. It offers two views:

- **Coloured text** (shown first) - the file coloured like an editor: keys, strings, numbers,
  `true`/`false`/`null`, punctuation and anything invalid each in its theme colour.
- **Tree** (press **7**) - the structure to unfold: a key or `[index]` per node with its value,
  `{n}` or `[n]` for an object or list of `n` entries. Click a node, or Right and Left, to open
  and close it. A list of more than 1000 entries opens in ranges (`[0..999]`, ...). Invalid JSON
  shows a first node naming the line and column of the first error.

It reads a file once and keeps only a small index, so a JSON file of up to 256 MiB opens without
being held in memory (100 MiB in about a second); colouring and unfolding read only what is on
screen. A larger file opens in the built-in viewer.

- **JSONC** allows `//` and `/* */` comments and a comma before a closing bracket; **JSON5**
  allows those too, and bare keys, single-quoted strings and its extra number forms. Comments
  show in the comment colour, also every line inside a `/* */`.
- **JSON Lines** holds one value per line: each line is checked and coloured on its own, and the
  tree lists the lines' values. A broken line marks only itself.
- The variant goes by the extension; a `.json` file is read as plain JSON.

Its setting **Format** (Plugins page, the JSON viewer's settings): *as is* shows the file as it
is written; *pretty* indents it, two spaces a level - a minified file of one long line becomes
readable; comments are left out of the laid-out text. A change applies to the next file opened.

### The XML viewer

The **XML viewer** is for `.xml`, `.xsd`, `.xsl`, `.xslt`, `.rss`, `.atom`, `.csproj`, `.vbproj`,
`.vcxproj`, `.props`, `.targets`, `.nuspec`, `.resx`, `.xaml`, `.config`, `.manifest` and `.plist`
files (not `.svg` or `.html`).

- **Coloured text** - element names, attribute names and values, comments, `<?...?>` and
  `<!DOCTYPE ...>`, entities such as `&amp;`, CDATA and anything invalid each in its theme colour;
  the text between tags stays plain.
- **Tree** (press **7**) - one node per element, labelled with its start tag; an element that
  holds only text shows it as its value. Malformed XML shows a first node with the line and
  column of the error ("expected </b>, found </c>").
- **Format**: *as is*, or *pretty* - one element per line, two spaces a level.
- A UTF-16 file opens in the built-in viewer.

### The YAML viewer

The **YAML viewer** is for `.yaml` and `.yml` files - Docker Compose, GitHub workflows,
Kubernetes and the like.

- **Coloured text** - keys, strings (quoted and block scalars `|` and `>`), numbers,
  `true`/`false`/`null`/`~` and `yes`/`no`/`on`/`off`, comments, `---` and directives, anchors
  `&a`, aliases `*a` and tags `!!str` each in their theme colour.
- **Tree** (press **7**) - the mappings and sequences by their indentation; a `[...]` or `{...}`
  written on one line is one node with its text. A file with several documents shows
  `document 1`, `document 2`, ... Anchors and aliases are shown as written, never followed.
  Bad indentation or a tab in the indentation shows a first node with its line and column.
- No Format setting: YAML is shown as it is written.

### The CSV viewer

The **CSV viewer** is for `.csv`, `.tsv`, `.tab` and `.psv` files.

- **Coloured text** - every column in its own colour, eight colours in turn, so a column is easy to
  follow down the file; a quoted field over several lines keeps its column's colour; a broken
  field (a quote never closed, text after the closing quote) shows red.
- **Tree** (press **7**) - one `row N` per record, unfolding into its fields, each named by the
  header line (`column N` without one). More than 1000 rows open in ranges.
- **Separator**: *auto*, *comma*, *semicolon*, *tab* or *pipe*. *Auto* takes a tab for `.tsv` and
  `.tab`, a pipe for `.psv`, and otherwise the separator that appears equally often on every one
  of the first lines - so a German Excel file with decimal commas is split on its semicolons.
- **First line is a header**: *auto* (a header when none of its fields is a number), *yes* or *no*.
- **Encoding**: *auto*, *UTF-8* or *Windows-1252*. *Auto* reads Windows-1252 when the file is not
  valid UTF-8, which is how Excel writes CSV on Windows - umlauts and `€` show correctly.

### The shell script viewer

The **shell script viewer** colours sh, bash, zsh and ksh scripts: keywords, builtins and
function names, variables, strings with the variables and `$(...)` inside them, heredocs,
comments, numbers and operators; an unclosed quote shows red.

- It is offered for `.sh`, `.bash`, `.zsh` and `.ksh`; for the start files of bash, zsh and ksh
  (`.bashrc`, `.bash_profile`, `.bash_login`, `.bash_logout`, `.bash_aliases`, `.profile`,
  `.zshrc`, `.zshenv`, `.zprofile`, `.zlogin`, `.zlogout`, `.kshrc`); for `.envrc`; for
  `PKGBUILD` and `APKBUILD`; and for a file without an extension that starts with a shell's `#!` line
  (`#!/bin/sh`, `#!/bin/bash`, `#!/usr/bin/env bash` and the like - the full list is in the
  plugin's README). Any other file can be given to it under *Extensions given to a plugin*.
- Bytes that are not UTF-8 show as `�`. No settings.

### The batch file viewer

The **batch file viewer** colours `.bat` and `.cmd` files the way cmd.exe reads them, upper or
lower case alike: commands, `if` words and switches such as `/a` or `/i`, labels (also after
`goto` and `call`), variables (`%x%`, `%~dp0`, `%%i`, `!x!`), strings, numbers, `rem` and `::`
comments, operators, redirections and comparisons. The text after `echo` stays plain except its
variables; `^` continuations and `( ... )` blocks carry over lines.

- **Encoding**: *auto*, *UTF-8*, *cp850*, *cp437* or *Windows-1252*. *Auto* reads UTF-8 when the
  file is UTF-8 and cp850 otherwise - batch files from a German Windows are written that way, so
  their umlauts show correctly.

### The config viewer

The **config viewer** colours the small key-and-value formats: INI (`.ini`, `.inf`, `.cfg`,
`.conf`, `.gitmodules`, `.npmrc`, and the systemd units `.service`, `.timer`, `.socket`,
`.mount`, `.path` and `.target`), registry exports (`.reg`, UTF-16 read automatically),
`.properties`, `.editorconfig`, `.gitconfig`,
`.gitignore`, `.dockerignore`, `.gitattributes`, TOML (`.toml`, `Cargo.lock`) and Visual Studio
solutions (`.sln`: its projects and sections, GUIDs and versions; the tree shows a node per
project and section).

- **Coloured text** - sections, TOML tables and registry keys, keys, values, numbers,
  `true`/`false`/`on`/`off`/`yes`/`no` and TOML dates, registry types such as `dword:`, comments.
- **Tree** (press **7**) - keys before the first section, then the sections with their keys; TOML
  tables nest by their dots, arrays of tables as `[0]`, `[1]`; properties are flat.
- **Encoding**: *auto*, *UTF-8*, *UTF-16 LE* or *Windows-1252*. *Auto* follows a byte-order mark,
  else reads UTF-8 when the file is, else Windows-1252.
- `.env`, `.env.local`, `.env.production` and the like, `.npmrc`, `winscp.ini` and
  `rclone.conf` hold credentials, so they are never handed to this plugin; rCommander colours
  them in the same colours itself (see above). Their values are shown as they are, not hidden.
- A `.conf` that reads like nginx or Apache configuration - its first line that is no comment
  opens a block, ends with `;` or is a tag - is left to the server config viewer.

### The PowerShell viewer

The **PowerShell viewer** colours `.ps1`, `.psm1` and `.psd1`: keywords, cmdlets and functions,
variables, `$true`/`$false`/`$null`, types and attributes such as `[CmdletBinding()]`,
parameters and operators (`-eq`, `-match` ...), strings with their variables and `$( ... )`,
here-strings, numbers with `kb`/`mb`, line and block comments; a string left open shows red.

- **Encoding**: *auto* (byte-order mark, else UTF-8 when the file is, else Windows-1252 - how
  Windows PowerShell 5.1 saves), *UTF-8*, *UTF-16 LE*, *Windows-1252*. A UTF-16 file without a
  byte-order mark needs *UTF-16 LE*.

### The Python viewer

The **Python viewer** colours `.py`, `.pyw` and `.pyi`, and a file without one of those
extensions whose first line is a `#!` line naming `python`: keywords (`match`, `case` and `type`
where Python reads them as keywords), built-in functions, types and exceptions, decorators,
numbers, comments, and strings with any prefix (`r`, `b`, `f`, `rb` ...), triple-quoted strings
over several lines and the expressions inside f-strings; a string left open shows red.

- **Encoding**: *auto* (byte-order mark, else UTF-8 when the file is - Python 3's own default -
  else Windows-1252), *UTF-8*, *UTF-16 LE*, *Windows-1252*.

### The diff viewer

The **diff viewer** is for `.diff`, `.patch` and `.rej`, and for files that start with `diff ` or
a `git format-patch` header.

- **Coloured text** - added lines green, removed lines red, `@@` hunk headers marked with the
  function name after them, file headers (`diff --git`, `index`, `---`, `+++`, renames) stand
  out, a format-patch mail header is greyed like a comment. Unified, combined (merge) and context
  diffs.
- **Tree** (press **7**) - one node per file with its path and `+added −removed` (new, deleted,
  renamed, copied or binary said beside it), the hunks under it with their line counts.
- A `diff -u` saved without an extension is recognised by its `--- ` and `+++ ` lines; a YAML
  file that starts with `---` still opens in the YAML viewer, because its extension comes first.
  No settings.

### The log viewer

The **log viewer** is for `.log`, `.out` and `.err` files up to 1 GiB.

- Error levels red (`ERROR`, `FATAL`, `CRITICAL`, `ERR` ...), warnings yellow (ochre in the
  light theme), `INFO` teal, `DEBUG`/`TRACE` muted; timestamps (ISO, syslog, Apache),
  IP addresses, URLs, paths, `key=value` and JSON keys, quoted strings, and Java, .NET,
  JavaScript and Python stack traces coloured.
- **Level colour**: *word* colours the level word, *line* the whole line of an error or warning
  and its stack trace.
- **Encoding**: *auto*, *UTF-8*, *UTF-16 LE*, *Windows-1252*.
- The text stops at *Largest text a viewer plugin may write* (256 MiB by default). Rotated logs
  such as `app.log.1` are not offered (their extension is `1`).

### The web code viewer

The **web code viewer** colours HTML, XHTML, Vue, CSS, SCSS, LESS, JavaScript, TypeScript, JSX,
TSX and PHP - also languages inside each other: scripts and styles in HTML, CSS and JavaScript in
`style` and `on...` attributes, PHP anywhere in its page, code in template strings and JSX.

- Keywords, names of properties and attributes, strings and regular expressions, numbers, CSS
  units and colours, literals, comments, types and element names, function names, PHP variables
  and operators each in their theme colour.
- Minified files work; a line is coloured up to 64 KiB. No settings.
- Not `.json` (the JSON viewer) or `.svg` and `.xml` (the XML viewer).

### The SVG viewer

The **SVG viewer** is for `.svg` and `.svgz` files.

- **Picture** (shown first) - the drawing rendered: paths, gradients, transformations, embedded
  pictures, and text in a bundled font (Lato), since the plugin sees no installed fonts. Zoom and
  fit work as for any picture; a drawing larger than *Largest picture shown at full detail*
  (Settings, page *Viewer*, tab *Display*) is scaled down.
- **Source** (press **7**, and **7** again for the picture) - the SVG coloured like the XML
  viewer's. It is written only when you first switch to it, so Quick View stays quick.
- **Size**: the longest side 512, 1024 (default) or 2048 pixels. **Background**: transparent,
  white or black.
- It never loads anything from outside the file: links to other files or web addresses are
  ignored, only pictures embedded in the SVG itself are drawn. A `<!DOCTYPE ...>` is skipped, so
  no entity it defines is ever expanded. A file nested more than 256 levels
  deep, one whose `<use>` references would expand beyond a million elements, or a `.svgz` that
  unpacks to more than 64 MiB is refused with a notice. So is a drawing whose arcs would be cut
  into more than a million curves (an arc of a huge radius), or whose transparent, filtered,
  masked or clipped groups would need more than 64 million pixels of intermediate canvases -
  a drop shadow over the whole picture draws at 1024 pixels but is refused at 2048.

### The Dockerfile viewer

The **Dockerfile viewer** is for `Dockerfile` and `Containerfile`, in any case, for names such as
`Dockerfile.dev` or `Containerfile.prod`, and for `.dockerfile` and `.containerfile` files. It
colours the instructions (`FROM`, `RUN`, `COPY` ...), the image and stage names in `FROM`, flags
such as `--from` or `--mount`, the keys of `ENV`, `ARG` and `LABEL`, variables (`$VAR`,
`${VAR:-default}`), strings, ports, comments and parser directives (`# syntax=...`), continued
lines and heredocs; an instruction Docker does not know shows red. The shell part of `RUN`, `CMD`,
`ENTRYPOINT` and `HEALTHCHECK` gets the shell script viewer's colours. No settings.

### The SQL viewer

The **SQL viewer** is for `.sql`, `.ddl`, `.dml`, `.psql`, `.pgsql` and `.mysql` files - scripts,
migrations, dumps. One set of keywords covers standard SQL, PostgreSQL, MySQL and MariaDB, SQLite
and SQL Server: keywords, types, literals, function calls, strings (with `''` and prefixes such as
`N'...'` or `E'...'`), quoted names (`"..."`, `` `...` ``, `[...]`), variables and parameters
(`@x`, `:name`, `$1`), line and nested block comments, and PostgreSQL's `$$ ... $$` bodies over
several lines. A `.mysql` file, or a dump that MySQL or MariaDB wrote, also reads `#` comments,
`"..."` strings and backslash escapes as MySQL does.

- **Encoding**: *auto* (byte-order mark, else UTF-8 when the file is, else Windows-1252),
  *UTF-8*, *UTF-16 LE*, *Windows-1252*.

### The Makefile viewer

The **Makefile viewer** is for `Makefile`, `makefile`, `GNUmakefile` and `.mk` files: targets and
special targets such as `.PHONY`, every kind of assignment (`=`, `:=`, `::=`, `?=`, `+=`, `!=`),
variable references and function calls (`$(VAR)`, `$(wildcard ...)`, `$@`), directives
(`include`, `ifeq`, `define` ...), continued lines, and the recipe lines after a tab in the shell
script viewer's colours.

- **Encoding**: as the SQL viewer.

### The server config viewer

The **server config viewer** colours server configuration, each in its own grammar:

- **nginx** - `nginx.conf`, `.nginx` files and an nginx-like `.conf`: directives, blocks
  (`server`, `location` ...), variables such as `$host`, operators, comments and strings.
- **Apache** - `httpd.conf`, `apache2.conf`, `.htaccess` and an Apache-like `.conf`: directives,
  sections such as `<VirtualHost *:80>`, variables such as `%{HTTP_HOST}`, comments.
- **OpenSSH** - `ssh_config` and `sshd_config`: `Host` and `Match` blocks, keywords, `%h` and the
  like, comments.
- **crontab** - the five time fields, `@reboot`, `@daily` ..., `NAME=value` lines; the command
  stays plain.
- **hosts** - the address and its names, comments.

Values share their colours: strings, numbers with a unit (`30d`, `512k`), addresses
(`127.0.0.1:8080`, `10.0.0.0/8`) and `on`, `off`, `yes`, `no`. Any other `.conf` goes to the
config viewer first; it passes an nginx- or Apache-like one on to this viewer, which in turn
leaves an INI-like one to the config viewer. A file that is not well formed is coloured as far as
it reads, never refused.

- **Encoding**: as the SQL viewer.

### The C-family viewer

The **C-family viewer** colours seven languages, chosen by the file's extension, never by its
content:

| Language | Extensions |
| --- | --- |
| C | `.c` |
| C++ | `.cpp`, `.cc`, `.cxx`, `.hpp`, `.hh`, `.hxx`, `.h`, `.ino` (Arduino) |
| C# | `.cs`, `.csx` |
| Java | `.java` |
| Kotlin | `.kt`, `.kts` |
| Go | `.go` |
| Rust | `.rs` |

Keywords, types and constants of each language, numbers, comments, strings and characters, and
what each language has of its own: the C and C++ preprocessor (`#include <...>`, `#define`), C++
raw strings, C#'s `#region`, verbatim, interpolated and raw strings, Java and Kotlin annotations
and text blocks, Kotlin's `$x` and `${...}` templates, Go's raw strings, and Rust's lifetimes,
attributes, macros (`println!`), raw strings and raw names (`r#type`). Rust and Kotlin comments
nest. A `.h` file is read as C++, which covers C's words too.

- **Encoding**: as the SQL viewer.

### The HCL viewer

The **HCL viewer** colours Terraform's `.tf` and `.tfvars` and every other `.hcl` file (Packer,
Nomad, Terragrunt, Vault policies, `.terraform.lock.hcl`): block types and labels, attribute
names, strings with the `${...}` and `%{...}` sequences inside them, heredocs (`<<EOT`,
`<<-EOT`), `for` expressions, type constraints, functions, numbers and comments. A quoted string
its line leaves open shows red. A `.tfvars.json` is JSON and opens in the JSON viewer.

- **Encoding**: as the SQL viewer.

### The schema viewer

The **schema viewer** colours Protocol Buffers (`.proto`, proto2, proto3 and editions) and
GraphQL (`.graphql`, `.gql`, `.graphqls`), chosen by the extension: keywords, scalar and declared
types, fields, an `rpc`'s name, options, strings, numbers and comments; in GraphQL also
variables (`$id`), directives (`@deprecated`) and `"""` block strings.

- **Encoding**: as the SQL viewer.

### The script viewer

The **script viewer** colours four scripting languages, chosen by the file's name:

| Language | Names |
| --- | --- |
| Ruby | `.rb`, `Gemfile`, `Rakefile` |
| Perl | `.pl`, `.pm` |
| Lua | `.lua` |
| VBScript | `.vbs` |

Keywords, variables, constants and classes, functions, strings with what each language puts in
them (Ruby's `%w[...]` and `#{...}`, Perl's `q`, `qq`, `qw`, `m`, `s` with any delimiter, Lua's
long strings `[[...]]`), heredocs, numbers and comments - Ruby's `=begin` blocks, Perl's POD,
Lua's long comments.

- **Encoding**: as the SQL viewer.

### The markup viewer

The **markup viewer** colours reStructuredText (`.rst`), LaTeX (`.tex`, `.sty`), BibTeX
(`.bib`) and to-do lists (`.todo`, `.taskpaper`): section titles with their underlines,
directives, roles, targets and literal blocks; LaTeX commands, environments, math and `%`
comments; BibTeX entry types, citation keys, fields and values.

To-do lists follow TaskPaper and PlainTasks:

- **Projects** - a line ending in `:`, such as `Website:`.
- **Tasks** - a line starting with a mark and a space: open `-`, `*`, `☐`, `□`, `❍`, `❑` or
  `[ ]`; done `✔`, `✓`, `☑`, `+` or `[x]`; cancelled `✘` or `✗`.
- **Tags** - `@high`, `@project(Website)`. The date tags `@done`, `@started`, `@due`,
  `@created`, `@cancelled`, `@lasted`, `@wasted`, `@estimated` and `@today` have a colour of
  their own, and a date or time inside the parentheses - `@done(26-05-10 14:15)` - another.
- A task that is **done or cancelled**, by its mark or by `@done` or `@cancelled`, is dimmed; its
  tags keep their colours. PlainTasks' archive rule (`--- ✄ ---`) is dimmed too.
- `todo.txt` and a file named `TODO` are other formats and stay plain.

- **Encoding**: as the SQL viewer.

### The Office viewer

The **Office viewer** shows the text of Word, Excel and PowerPoint documents in their current
format - `.docx`, `.xlsx`, `.pptx` and the macro variants `.docm`, `.xlsm`, `.pptm`.

- **Text** (shown first): a document's paragraphs and tables; a workbook's sheets in their order,
  with the values of formulas as Excel last saved them; a presentation's slides in their order.
- **Tree** (press **7**): the document's properties - title, author, dates and the like - and its
  sheets or slides.
- **Rows shown per sheet**: 1,000, 10,000 (default) or 100,000.
- It reads only the parts of the document a view needs, never a picture, an embedded object or
  macros, and follows no link to a file or address outside the document. A document with more
  than 10,000 parts, or a part that unpacks to more than 64 MiB or to more than 500 times its
  packed size, is refused with a notice; so is an encrypted document. The old binary formats
  (`.doc`, `.xls`, `.ppt`) are not read.

### The PDF viewer

The **PDF viewer** shows the text of a `.pdf` page by page, each page under its number, and as
a tree (press **7**) its title, author, dates, page count, version, page size and whether it is
encrypted. A PDF protected by a password to open it is not shown; one encrypted with an empty
password opens. Files above 64 MiB are not read. It shows the text only, not how the page looks.

### The media viewer

The **media viewer** shows what is inside audio and video files, and the EXIF of photos the
built-in image view does not read.

- **Audio**: `.mp3`, `.flac`, `.ogg`, `.opus`, `.m4a`, `.wav`, `.aiff`, `.ape`, `.wv`, `.aac` -
  duration, codec, bit rate, sample rate, channels and the tags.
- **Video**: `.mp4`, `.m4v`, `.mov`, `.3gp`, `.mkv`, `.webm` - duration, the tracks with their
  codecs, picture size and language, and the tags.
- **Photos**: the EXIF of `.tif`, `.tiff`, camera raw files (`.dng`, `.cr2`, `.nef`, `.arw`) and
  `.heic`/`.heif`. JPEG, PNG and WebP stay with the built-in image view, which shows their EXIF
  itself ([Lister](tools#lister-f3)).
- **Views**: the facts as a tree first, the same as text on **7**, and an embedded PNG or JPEG
  cover as the picture - *Show the embedded cover* (on) turns that off.
- It reads only the headers and tags it needs, so a film of many gigabytes opens at once; a file
  whose parts claim sizes larger than the file itself is refused as damaged. It never plays a
  file.
