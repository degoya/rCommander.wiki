# Connections

> **Pre-alpha.** The connection manager with its connection test, the vault, login scripts, the
> host-key and certificate dialogs, SSH servers in a panel (SFTP), SSH terminals and commands run
> on a server, FTP and FTPS servers in a panel, copying to and from servers and resuming a
> broken transfer are in the current build.

rCommander has a small connection manager for SSH (and FTP) servers — not a remote desktop
manager: there is no RDP or VNC.

## The connection manager

![The connection manager over the panels: the demo connections Web server and Build machine over SSH, Backup storage over FTPS and Public mirror over anonymous FTP, the selected one's host, port and user in the form beside the list](images/screenshots/connection-manager.png)

**Ctrl+F** or **Net > Connections...** in the menu bar opens the connection manager: the tree of folders
and connections on the left, the selected connection's form on the right. It opens with the
keyboard in the tree, on the connection you used last (the one you last connected to, or the row
you left the manager on), so the arrows and Enter choose at once; a folder that holds it opens.
Typing a letter there puts it into *Filter by name or host*, which filters as you type; the arrows
and Page Up/Down still move in the tree, Enter connects. Settings page *Keyboard*, tab *Keys*, *The connection
manager opens in its list, on the connection used last*, off: the manager opens in the filter. Tab and Shift+Tab go round everything in the manager - the filter, the
tree, the buttons under it, each field of the form and the buttons - and the keys work where the
frame is. Escape closes the manager from anywhere in it.

The manager is a window of its own: move it, resize it, leave it open and work on in the main
window beside it - the main window's keys go to the panels while the manager does not have the
keyboard. It opens where you left it; **Ctrl+F** brings it to the front, its X closes it as Escape
does. *Run command* opens over it, in its window; the login-script editor opens in a window of
its own beside it. Settings page
*Appearance*, tab *Window*, *Dialogs in windows of their own*, switches this off: the manager then opens
over the main window.

**The tree** (for example *Customers / Acme / web-01*): folders nest up to 32 levels, names are
unique within a folder. A folder lists its folders, its connections, then its
[shared credentials](#shared-credentials) (a diamond, the user beside the name).

| Key | Action |
| --- | --- |
| Arrows, Enter | Move; Enter opens or closes a folder, and opens a connection in the active panel as its *Opens as* says: its files, or a terminal |
| Shift+Enter | Terminal on the SSH server at the cursor, in the active panel |
| Ctrl+Enter | Connect to the SSH server at the cursor; the manager stays open |
| Insert | New connection (a shared credential: the *New credential* button) |
| Shift+F5 | Duplicate the connection: a copy named *web (2)* right under it, with its password, key and passphrase; its name is open to change |
| F7 | New folder |
| F2 | Rename |
| F8, Del | Delete, after a question; a folder goes with everything in it and their stored secrets |
| Space | Show the connection - or the folder - in the drive bar, or no longer |
| Ctrl+Up, Ctrl+Down | Move the entry up or down among its neighbours (folders stay before connections) |
| Ctrl+Left, Ctrl+Right | Outdent: out of its folder into the one that holds it; indent: into the folder just above it on the same level |
| Shift+F10, the Menu key | The context menu of the entry at the cursor, as a right click |
| Ctrl+X, Ctrl+V | Move: cut, choose a folder, paste |
| A letter | Into the filter, which then has the keyboard |
| Tab | On to the buttons under the tree, then the form |
| Alt+O, Alt+M, Alt+U | *Open in panel*, *Terminal*, *Run command...* of the SSH server whose form shows, from anywhere in the manager; holding Alt underlines these letters on every button |

Enter, Shift+Enter and Ctrl+Enter work in the filter too, on the row the cursor is on.

**The toolbar** above the tree does the same with a click: *Rename*, *Up*, *Down*, *Outdent*,
*Indent*, the star (*Show in the drive bar*) and *Delete*; a button that cannot act on the entry
at the cursor is greyed out, and its tooltip names its key. A right click on an entry opens the
same actions as a menu, with *New connection*, *New folder* and *Duplicate* besides.

**Dragging** an entry shows where it lands: a line above or below a row puts it there, a folder
lit up takes it in, and below the last row it goes to the end of the top level. Folders always
stand before connections; leaving the tree with the pointer cancels the drag.

**Duplicate** under the tree (or Shift+F5) copies the connection at the cursor: every field, its
login script, the shared credential it uses and its own secrets, which are encrypted again for the
copy. With the vault locked the master password is asked first. The copy is not marked for the
drive bar (one at the top level shows there anyway) and keeps no session settings. An AI assistant
cannot duplicate over MCP: the copy carries secrets.

*Filter by name or host* above the tree narrows it as you type. Each row is one line, the name and
the host in columns; a value too long for its column is cut and shows whole as a tooltip, and a
narrow tree shows the names alone. The manager fills the window but for a margin.

**The form** of a connection: *Name*, *Protocol* (SSH, FTP (unencrypted), FTPS (explicit TLS),
FTPS (implicit TLS)), *Host*, *Port*, *User*, *Log in with* (*Password*, *Private key*, *SSH agent
or Pageant*, *Keyboard-interactive*, *Anonymous*), *Password*, *Private key file* (**Browse...** opens
Windows' file dialog in `~/.ssh`; with *Take the key file into the vault when saving*), *Key passphrase*, *Login script*, with a key or an agent *Password (script/sudo)* (see [Login scripts](#login-scripts)), *Files as root (sudo)* (see [Files as root](#files-as-root)), *Opens as* (*Files* or
*Terminal*), *Start folder*, *Theme (light)* and *Theme (dark)* (see below), *Notes* and *Show in
the drive bar*. *Save* checks every field and
shows a problem at the field; nothing is saved while one is wrong - a name, user or start folder
with a line break or another control character included. A save is all or nothing: when a part
is refused - a key file that cannot be read, a wrong passphrase, a locked vault - the connection
stays as it was, and the reason shows at its field. A change of host, port, user or jump host
applies from the next use: panels on the connection leave it and its port forwards end, while open terminals and running
jobs finish on the server they began on. The fields offered follow the
protocol: FTP logs in by password or anonymously, and opens as files only. *Credential* takes the
user and secrets from a [shared credential](#shared-credentials) instead.

**Test connection** in the form tests the connection without keeping a session, for SSH and FTP
alike: connect, check the host key, log in, disconnect; it shows the login method and the time it
took, or why it failed. While it runs a circle turns beside *Testing the connection...* and the button
waits for the answer; a server that does not answer takes as long as its timeouts. An SSH connection's form also shows its session - *No session open.*,
*Connecting...* or *Connected, 2 channels open.* - with **Connect** or **Disconnect**.

When the test succeeds over SSH or FTPS, a second line names the *Key exchange* the server agreed to:
`mlkem768x25519-sha256` (SSH) and `X25519MLKEM768` (FTPS) are post-quantum. Plain FTP has no such line.

**Colours per connection:** *Theme (light)* and *Theme (dark)* give a connection a
[theme](themes) of its own for each mode (*Default*: the window's theme). The panel that shows the
connection - its list, headers and tab - and its SSH terminal draw in that theme, so you tell
servers apart at a glance; the other panel, the menus and the dialogs keep the window's theme.
Local and WSL terminals always use the window's theme. Only themes of the matching mode are
offered; a theme you delete falls back to *Default*. **Settings > Appearance > Window >
Themes of the connections** turns the colours per connection off without forgetting them.
Duplicate, the export and the import carry the two themes; an import into a rCommander that lacks
the theme brings the connection in without one and says so.

## Opening a server

An SSH server opens in a panel over **SFTP**, an FTP or FTPS server over **FTP**, in its *Start
folder* or else its home folder (on FTP where the login starts), and the panel then works as on a
local drive (see [Panels](panels#server-panels)).

- **From the connection manager:** **Open in panel** under the form of an SSH connection shows
  its files in the active panel and closes the manager. **Terminal** (Shift+Enter in the tree)
  starts a shell on the server in the active panel (see [Terminal](terminal#ssh-terminals)).
  **Enter** (or a double click) does the one the connection's *Opens as* names: *Files* (the
  default) as *Open in panel*, *Terminal* as *Terminal*. **Connect** (Ctrl+Enter) opens its
  session and leaves the manager open, and **Run command...** opens the dialog of
  [one command](#running-a-command); these are for SSH servers.
- **From the drive bar:** a click on a server shows it in that panel - its files, or for an SSH
  connection whose *Opens as* is *Terminal* a shell on it. The drive menu (Alt+F1, Alt+F2) and
  the favorites column open a server the same way. A server picked again shows the shell that
  panel's tab already runs on it and starts no second one; *Open in panel* in the connection
  manager shows the files of such a server. The bar shows each server
  marked *Show in the drive bar* (Space in the tree) as a button of its own; by default those are
  the connections at the top of the tree. A folder carries the star too: the folders at the top of
  the tree have it by default, and a folder deeper down gets it with Space, the toolbar's star or
  its *Show in the drive bar* switch. Each starred folder with servers in it is a button that opens
  a list of only its servers, marked or not, right under the button, a subfolder's indented under
  its name. Alt+F1 and Alt+F2 list every server.
- **Open connections:** every server with a session open now - SFTP, FTP or FTPS, saved or a
  quick connection - has a button of its own in the drive bar, with a plug symbol, and is marked
  *Connected* in the drive menu. A click takes the panel back to the folder last shown there,
  without logging in again; a right click (or Shift+F10 on its row in the menu) offers
  *Disconnect*, also when no panel shows the server. *Show open connections in the drive bar*
  (Settings, page *Folders*, tab *Drives*, on) switches the buttons off.
- **Typed:** the path bar's *Go to:* field takes `sftp://<connection name>/<path>` and
  `ftp://<connection name>/<path>` (also `ftps://`).
- **Back where you were:** opening a server again returns to the folder the panel last showed
  there.
- **Large folders** show their first entries while the rest is still arriving; the *Owner*
  column (Settings, page *File lists*, tab *Columns*) shows who owns each entry (see
  [Panels](panels#server-panels)).

**Ctrl+Shift+F** in the file list closes the active panel's server connection. Every panel that
showed that server goes back to a local folder: the last one in its tab's history, otherwise the
other panel's folder, otherwise your home folder. The next step on the server logs in again.

### Quick connection

**Ctrl+N** connects to an SSH server that is not in the tree: *Host*, *Port (22)*, *User*, and a
*Password* or a *Private key file* with its *Key passphrase*; **Connect** shows the server's home
folder in the active panel. Esc closes it.

- **Not saved** (the default), the connection lives only in memory until you close rCommander or
  disconnect it with Ctrl+Shift+F; its password is never written to the database or a log, and no
  master password is asked. It appears in the drive bar while it is open.
- **Save as connection** with a *Name* puts it into the tree, its password or passphrase into the
  vault - only then is the master password asked (or set, the first time: then you type it twice).
- The host key is checked as for every SSH connection.
- An assistant cannot reach a quick connection: over MCP it does not exist.

## Running a command

**Run command...** in the connection manager, or a command typed into the
[command line](panels#command-line) while the active panel shows an SSH server, opens *Run a
command on <name>*. **Run** sends the command to the server, where your login shell runs it
without a terminal, and shows its *Output*, its *Errors* and its *Exit code* (or the signal that
ended it). The command is stopped after 60 seconds, and at most 1 MiB of output and of errors is
kept (*(cut off at the limit)*). **Cancel** stops a running command; Esc closes the dialog.

Nothing can answer a prompt there, so a `sudo` that asks for a password does not work - use the
[SSH terminal](terminal#ssh-terminals) with a login script for that. On the command line, `cd`
still moves the panel instead of running anything.

An assistant runs a command with `ssh_exec`; you confirm each call in the window, with the
connection and the full command shown. See [MCP server](mcp#ssh-sessions).

## Passwords, keys and the master password

A connection can keep its **password**, its **private key** and the key's **passphrase**, each
**encrypted** in rCommander's database. You type them in the connection manager's form; a stored
secret is never shown again (*Stored - type to replace it*), and *Remove the stored password*
(key, passphrase) deletes it.

- **No secrets, no master password.** If you only use ssh-agent, Pageant or local files,
  rCommander never asks for one - not at start, not when you add a connection that uses an
  agent.
- **The master password is set when you store the first secret** (at least 8 characters). There
  is **no recovery**: without it the stored secrets are lost; connections and everything else
  stay.
- **It is asked for only when a secret is about to be stored, or a connection needs one while the
  vault is locked** (*Unlock the vault*), never at start-up. Cancelling the question cancels only
  that action.
- **The vault locks itself** after 15 minutes without your use - what an AI assistant does never
  counts as use - and after 8 hours unlocked at the latest, however busy it is. It also locks when
  Windows locks (Win+L) or goes to sleep. Settings, page *Vault*, changes all three.
- **After it locks** a password still on a terminal screen stays hidden from AI assistants.
- **Two rCommander windows on one database:** after one changes the master password, the other
  refuses to store a secret with the old one and asks you to unlock again, instead of losing it.
- **Removing the last secret** offers to remove the vault and its master password; then nothing
  asks again.
- **Changing the master password**: Settings, page *Vault*, *Change master password...* (or the
  command palette's *Change the master password*), offered once a master password is set. Type
  the current password and the new one twice (at least 8 characters). It re-encrypts every
  stored secret in one step and leaves no old encrypted value in the database file; the status
  line confirms it. Backups made before the change still open only with the old password.
- **How it is kept:** the master password is never stored; a key is derived from it (Argon2id)
  and each secret is encrypted on its own (XChaCha20-Poly1305), bound to its row, so a value moved
  to another connection does not open. After three wrong passwords each try waits longer. A
  database from elsewhere cannot make unlocking hang or run out of memory: rCommander refuses key
  settings above 1 GiB of memory or 16 passes. An AI assistant can lock the vault, never unlock it.

**Private keys live in the database**, so that one [backup](backup) holds your connections,
passwords and keys together. Taking a key in reads its file once (OpenSSH, PEM, PKCS#8 or PuTTY
`.ppk` version 2 or 3, at most 64 KiB), opens it with its passphrase to prove both are right, and
stores it encrypted. The key's type, fingerprint and comment stay readable for display; the file
itself is left where it was. A connection can also keep pointing to a key file by its path.
A certificate file beside the key (`<key>-cert.pub`) is taken along; see
[OpenSSH certificates](#openssh-certificates).

AI assistants never see a secret: no MCP tool takes, returns or unlocks one, and every answer is
masked. See [MCP server](mcp#security).

### A secret from a password manager

With a **secret-source plugin** installed (a password manager such as Bitwarden, see
[plugins](plugins)), a stored connection's password, private key or passphrase can come from the
password manager instead of the vault. Under the form, **Secret source** shows one choice per
secret the connection uses: *Vault*, or each source with its state (*ready*, *locked*, *not
answering*, *no licence*, *failed*).

- **Choose the source**, type part of a title, user or address and press **Search**; click the
  entry. It is mapped at once - no Save needed. Choosing *Vault* again removes the mapping.
- **Only the mapping is stored** - which source and which entry, with its title and user to show.
  The secret itself is fetched from the password manager **at every connect** and never written
  to rCommander's database, its log or a backup.
- **When the password manager cannot answer**, connecting says why and names the source:
  locked (unlock it in the password manager - rCommander never asks for its master password), not
  answering (start its service), no licence, or the plugin failed. The connection stays editable.
- **A source that is removed or switched off** is named when you connect, not before; so is an
  entry that is no longer in the password manager - pick it again.
- **Export and import** carry the mapping, never the secret. An imported connection with mappings
  is not ticked by itself: tick it only if you trust the file, because its server would receive
  the password manager's secret.
- **AI assistants** can list the sources and search one (titles, users, addresses), never map a
  secret or read one; a connection with a mapping changes its server, port, kind or user only in
  the window.
- **One-time code from a password manager**: for an SSH connection, *One-time code from* beside
  the seed field picks a password-manager entry the same way. At each login the password manager
  makes the current code; its seed never reaches rCommander. A mapped entry comes before a seed
  typed into the connection. Only password-manager plugins are offered, not the Windows
  Credential Manager. Without a licence the plugin answers *no licence* and the login says so.

**PAM systems that lend a secret.** Systems for privileged access lend a password for one
session instead of handing it out, and often change it afterwards. A secret source that lends
borrows the secret when the connection opens, keeps it in memory only for that session, and
gives it back when the session ends - closed, idle or lost -, when you disconnect, after a test
or a failed SSH login, and when rCommander ends; a lease that ran out is borrowed anew. A system
that wants a reason stops the connect and opens the connection manager on that connection:
type it into *Checkout reason* under *Secret source*, press *Set* and connect again. *Keep the
checkout reason for later connects* (Settings, page *Vault*, on) keeps it for that connection
until rCommander ends; off, every checkout asks again. Only you can give a reason - an
assistant's connect that needs one fails. No PAM plugin is available yet; the plugins for
particular systems will be paid plugins.

### Secret sources with an address

Some secret sources are servers. **Secret sources** in the connection manager lists the installed ones
that need an address:

1. Enter the **address** (`https://...`, or `http://` for this computer) and what the source asks for,
   such as an access token. It goes into the vault and is sent only to this address; the plugin
   never sees it. Spaces around it are cut off, and one with a line break in it is refused.
2. Tick **Allow the plugin to ask this address** and save. Until then the plugin reaches nothing.
3. **Test** says whether the source answers.

Each source has one address. Changing it removes the approval and the stored access. When a source
fails, the message shows the plugin's own words behind its name; what the plugin adds from the
server's answer is left out as an ellipsis. An assistant sees that such a source is set up, but only you
search it.

**A lent account.** A source can lend a user name together with the password. Then the connection
logs in with that account, over SSH or FTP, and the status bar names it. The account is used for this one
session, stored nowhere, and given back when the session ends, also what was lent for a jump host. If
the source does not take it back, the window says so once and rCommander tries again later and when
you quit. When a lent account ends during a session, disconnect and connect again: a running session
is never given another account.

### A password from the Windows Credential Manager

On Windows, **Secret source** also offers the **Windows Credential Manager**, free and without a
plugin. It lists the *generic* credentials (Control Panel > Credential Manager > Windows
Credentials > Generic Credentials, or `cmdkey /generic:<name> /user:<user> /pass`): search by
name, user or comment, click the entry. Its password is read at every connect, as above.

- rCommander **only reads**: create, change and delete the entries in Windows.
- Entries stored by Windows itself, `cmdkey` and Git Credential Manager are read correctly.
- **Settings > Vault > Offer the Windows Credential Manager as a secret source** switches it
  off; only you, in the window, can change it.

### Shared credentials

When many servers share one account, keep its user and secrets once: **New credential** under
the tree adds a *shared credential* to the folder at the cursor, shown with a diamond. Its form
has *Name*, *User*, *Password*, *Private key file* (with *Take the key file into the vault when
saving*) and *Key passphrase*; saving it asks for the master password as a connection does.

In a connection's form, **Credential** chooses *Its own* or a shared credential. With one chosen,
the connection's own password, key and passphrase fields go away: it logs in with the
credential's secrets, and as the credential's user unless its own *User* is filled in (FTP
always names its own user). Change the
password in the credential once, and every connection on it uses the new one at its next connect.

- F2 renames a credential, Ctrl+X and Ctrl+V or dragging moves it, F8 or Del deletes it after a
  question that says how many connections use it; they fall back to their own user and secrets.
- A new master password re-encrypts the credentials together with every other secret.
- **Settings > Vault > Let connections use shared credentials** switches them off: every
  connection uses its own user and secrets again, and the manager shows no credentials. Only you,
  in the window, can change it.
- An AI assistant can list, add, rename, move and delete credentials, but never sees or stores a
  secret of one, changes its user or points a connection at it - and the host of a connection
  on a credential stays yours to change.
- Not yet: the import from Remote Desktop Manager does not take RDM's credential entries, and a
  configuration export does not carry which credential a connection uses.

## ssh-agent and Pageant

If your keys are already in an agent, rCommander uses them and stores nothing.

- **Windows:** the OpenSSH agent service (`ssh-agent`, started with `Get-Service ssh-agent |
  Start-Service` and filled with `ssh-add`) and **Pageant**. Both are asked, the OpenSSH agent
  first; a key held by both is listed once.
- **Linux and macOS:** the agent named by `SSH_AUTH_SOCK`.
- Listing the keys shows each key's type, comment, SHA256 fingerprint and which agent holds it -
  never the key itself - within a second; without a running agent the answer says so at once.
  An assistant reaches the list over MCP (`ssh_agent_identities`).
- **Certificates** an agent holds for its keys are offered too, before the keys (see
  [OpenSSH certificates](#openssh-certificates)).
- **At a login** the connection's own key is offered first, then the agents' keys, at most
  Settings, page *Terminal*, tab *SSH*, *Most agent keys offered per login* (5, 1 to 20) - a server counts
  every key it is offered against its limit of tries.

## Import from `~/.ssh/config`

Your OpenSSH client configuration can be imported into the tree: *Import ssh config...* in the
connection manager, or an assistant over MCP (`connections_import_ssh_config`).

- **What is read:** only your own `~/.ssh/config` (on Windows `%USERPROFILE%\.ssh\config`) and the
  files under `~/.ssh/config.d/`, or the same files of a WSL distribution. `Include` lines are
  followed, with wildcards, up to 8 levels deep and with a guard against loops.
- **What becomes a connection:** every literal `Host` name, with `HostName`, `User`, `Port` and
  the first `IdentityFile` as a key path (not the key itself). Several names on one `Host` line
  give one connection each. A host with an identity file uses key authentication, others the
  agent.
- **What is skipped, with its reason:** hosts with patterns (`*`, `?`, `!`), `Match` blocks and
  defaults before the first `Host`. Further identity files are noted in the connection's notes
  as not used. Other options are listed by name only.
- **`ProxyJump <alias>`** makes the connection of that alias its [jump host](#jump-hosts), when
  the alias is imported in the same run or came from your ssh config before; a list of jump
  hosts or a `user@host:port` stays a note. **`LocalForward`** becomes a
  [port forward](#port-forwards) that does not start with the session; one on an address other
  computers reach listens on `127.0.0.1` instead, with a warning. Port forwards come in from the
  window only, never over MCP. `RemoteForward`, `DynamicForward` and `ProxyCommand` are not
  used.
- **Preview first:** *Read* shows every host as *New*, *Update*, *Already imported* or *Not
  imported* (for example when the folder already has a connection of that name) before anything
  is written; you tick the hosts to import. Changing the path afterwards drops the preview, so
  *Import* always takes the file you saw (the same on the Total Commander and RDM pages).
- **Where they go:** a folder you choose (*New connections go to*), by default *Imported from ssh
  config*, created with the first new connection.
- **Key files** stay paths unless you tick *Key into the vault* for a host. Then, after the
  import, the key goes into the vault - the master password is asked at that moment, and only
  then. What became of each key is shown under its host: taken, or why not. An encrypted key
  shows a passphrase field under its host: type the passphrase and press *Take key* (or Enter);
  a wrong one is said there and you can try again. A key that cannot be taken does not stop the
  others. Only a key file on this computer or in a WSL distribution is taken; one on a network
  share (`\\server\share\...`) is refused, so a configuration cannot make rCommander open a
  share. An assistant over MCP never takes a key into the vault.
- **Importing again** updates the imported connections instead of duplicating them, even after
  you renamed or moved one; it changes only host, port, user and key path.
- **Safety:** a file that contains key material, or an include that points to a key file, stops
  the whole import. The report never repeats the text of your file beyond option names and line
  numbers.

## Import from Total Commander

**Settings > Import/Export > Import from Total Commander...** takes over what you set up in Total
Commander (it moved there from the connection manager, because it brings more than connections): the directory hotlist, the folder tabs, the list colours and the list font from `wincmd.ini`, and the FTP, FTPS and SFTP
connections from `wcx_ftp.ini`. An assistant can do it over MCP (`import_total_commander`), never
with passwords.

- **Where the files are found:** `wincmd.ini` in `%APPDATA%\GHISLER`, else where Total
  Commander's registry entry says; `wcx_ftp.ini` where `wincmd.ini` names it or beside it. You can
  also type the path of either file or pick it with **Browse...**. They are read as UTF-16, UTF-8 or ANSI, at most 1 MiB each,
  and never changed. Of the `%variables%` in their paths only those Total Commander itself uses
  are filled in (`%COMMANDER_PATH%`, `%APPDATA%`, `%USERPROFILE%`, `%ProgramFiles%` and the like),
  so a file cannot pull other values from your environment. As in Total Commander, any other
  name, or one that is not set, stays in the path as written, one set to nothing becomes nothing,
  and a `%` that opens no name (`C:\100% done`) is plain text. A path written as `\\?\C:\x` or
  `\\?\UNC\server\share` is taken as `C:\x` or `\\server\share`.
- **Preview first:** *Read* lists the hotlist entries, the tabs of the left and right panel and
  the connections, each as *New*, *Already there*, *Changed*, *Folder missing* or *Not imported*
  with its reason. You tick what to import, then *Import*.
- **Hotlist:** entries that change folders, with their submenus as folders, go into a hotlist
  folder *Imported from Total Commander*. Entries that start programs, run Total Commander
  commands or point to servers or plugin folders are not imported.
- **Tabs:** added to the open tabs, or replacing them (*Replace the open tabs*); locked tabs stay
  locked. A tab whose folder no longer exists is imported only when you tick it.
- **Connections** go into the connection folder *Imported from Total Commander*, Total
  Commander's own folders below it (a `|` in a Total Commander connection name separates its
  folders, as Total Commander shows them); the protocol comes from the host's prefix (`sftp://`,
  `ftps://`, port 990 for implicit FTPS, else FTP).
- **Passwords** are taken only when you tick *Take the passwords*: then rCommander asks for your
  master password and puts them straight into the vault. A password that Total Commander protects
  with its own master password cannot be read; such a connection comes without one and asks you
  to enter it again. Total Commander's password scrambling is not encryption, so rCommander treats
  these passwords as secrets from the first byte: never shown, never logged.
- **Colours and fonts:** the colours of Total Commander's *Configuration → Color* go into your
  [themes](themes) *Custom (light)* and *Custom (dark)*, which are then chosen for their mode -
  those of the normal look to the light one, those of Total Commander's dark mode to the dark
  one: text, background, second background, cursor, cursor text and marked names. A colour Total Commander leaves at its default, and its
  cursor when it follows the theme, stays as it is in rCommander. Its *Define colors by file type*
  rules are added after yours (a rule for the same mask is replaced where it stands); rules on a
  saved search filter are not imported, since rCommander colours by file mask only, and at most
  64 rules fit. The file list font (*Configuration → Display → Fonts*, the setting for all
  resolutions) becomes the file lists' font; Total Commander's 10 points are rCommander's size 13.
  An inverted cursor or selection has no counterpart and is listed as not imported.
- **User commands and the Start menu:** `usercmd.ini` and the Start menu of `wincmd.ini` come in
  as [user commands and Start menu entries](commands#importing-from-total-commander) - from the
  window only, never over MCP.
- **Importing again** adds nothing twice.

Keys, button bars and other settings of Total Commander are not imported.

## Import from Remote Desktop Manager

*Import RDM export...* under the tree of the connection manager takes over the SSH
connections you keep in Devolutions Remote Desktop Manager (RDM). An assistant can do it over MCP
(`import_remote_desktop_manager`), never with passwords.

- **What is read:** an export you made in RDM with *File → Export → Export vault (.rdm)*,
  **without a master key** - you pick it with **Browse...** or type its path. An export protected
  with a master key is encrypted as a whole and is refused with a message saying so; export again
  without one. The file is read as XML, at most 16 MiB, and never changed.
- **What becomes a connection:** SSH shells, PuTTY's SSH sessions, SFTP and SCP entries become SSH
  connections, with host, port, user and a key file path. A key path on a network share or with RDM's
  variables is not taken; the connection then asks for a password.
- **What is not imported (yet):** FTP and FTPS entries are listed as *Not imported - not
  supported yet*; they follow in a later version. RDP, VNC, web, database and every other kind of
  entry rCommander has no connection for are listed as *Not imported* with the reason; RDM's
  folder entries themselves are no row.
- **Preview first:** *Read* lists every entry as *New*, *Update*, *Already imported* or *Not
  imported*, with its folder, kind, host, user and port. You tick what to import, then *Import*.
- **Where they go:** into the folder *Imported from Remote Desktop Manager*, RDM's folders below
  it.
- **Importing again**, of the same file or a later export, adds nothing twice: entries are known
  by RDM's own ID, and only host, port, user and key path are updated.
- **Passwords are not imported.** RDM keeps them obfuscated with its own, undocumented scheme
  (`SafePassword`); rCommander does not decode it. The preview marks which entries have a password
  (*Password not taken*); enter it once in the connection and it goes into the vault. For the
  same reason an assistant cannot read an `.rdm` file over MCP; only the import reads it.

## SSH connections

rCommander keeps one SSH session per connection and shares it between everything that uses the
server; it sends a keepalive every 30 seconds, closes an idle session, and connects again on the
next use after the line dropped: an SFTP panel and an SSH terminal on the same server share one
TCP connection. In the connection manager *Test connection* tests it and *Connect* /
*Disconnect* open and close its session; **Ctrl+Shift+F** in the file list closes the active
panel's connection (for FTP also the session it keeps for its panels). An assistant connects,
disconnects and tests over MCP (`connections_connect`, `connections_disconnect`,
`connections_test`).

**Post-quantum key exchange.** rCommander offers `mlkem768x25519-sha256` first, so a recording of the
traffic stays unreadable even to a later quantum computer. The server has to support it too; one that
does not gets a classical key exchange (`curve25519-sha256`) and works as before. `sntrup761x25519` is
not offered. There is nothing to set.

**Logging in**, in this order unless a connection sets another:

1. **ssh-agent or Pageant** - nothing is stored in rCommander.
2. **Private key** - stored in the vault (with its passphrase), or referenced by its file path.
3. **Password** - stored in the vault; *Keyboard-interactive* when the server only asks by prompt.

**One-time codes (two-factor login).** A server that asks for a verification code after the
password - PAM `google-authenticator`, Duo in TOTP mode - can be answered by rCommander itself:
paste the `otpauth://totp/...` link or the Base32 secret from the authenticator setup into the
connection's *One-time code seed*. The seed is stored in the vault, and at the login rCommander
answers the server's question for a code (`verification code`, `one-time`, `OTP`, `token`) with
the current code; the other questions are answered as before. Without a seed the question stays
unanswered, as before. *Answer one-time code questions at the SSH login* (Settings, page *Terminal*, tab *SSH*, on by
default) switches it off. A server that asks for the code only after the login gets it from a
login script's *Send one-time code* step. The seed and the codes never appear in logs or MCP
answers; an assistant only sees that a connection has a seed. With a password-manager plugin
installed, the code can come from its entry instead (see *Secret source* above).

The server's host key is checked before any secret is read, and the log names the method that
got in, never a secret. When a stored secret is needed and the vault is locked, the window asks
for the master password; an assistant's call is refused with *vault locked* instead and never
unlocks it.

**Upper and lower case.** An SFTP server on Windows or macOS takes `Data` and `data` for one name,
one on Linux for two. rCommander finds out once when it opens the server's files, by looking at
the home folder under its own name and in the other case - it writes nothing. Where case does not
count, copying `Data` into `data\sub` is refused as a copy into itself, and renaming `a.txt` to
`A.TXT` goes through a temporary name, so the new case sticks. *Upper and lower case on SFTP
servers* (Settings, page *Transfers*, tab *Servers*, *Detect for each server*) sets it for every server instead,
where the check guesses wrong - for connections made after the change.

**When it fails**, the answer says why:

| Message | Meaning |
| --- | --- |
| *The SSH server cannot be reached.* | No connection to host and port: name, port, network or firewall |
| *The SSH server did not answer in time.* | Connecting, the handshake or the login took too long, or the server did not open a file session or a terminal within 30 seconds |
| *The SSH server accepted none of the login methods tried.* | Every method in the order was refused; check user, key, password or agent |
| *This connection has no user name to log in as.* | The form's *User* is empty |
| *The vault is locked. Unlock it in rCommander.* | A stored secret is needed and the vault is locked |
| *This SSH server is not trusted yet.* / *...presented a different host key...* | See [Host keys](#host-keys) |
| *The connection was lost.* | The line dropped; the next use connects again |
| *The SSH server offers no SFTP.* | The server allows a login but no file access over SFTP |
| *The SFTP server did not answer in time.* | A listing or a file request took too long |
| *The folder on the server holds more entries than a listing may show.* | More than 500,000 entries; over FTP a listing past that number fails as a protocol error |

### Files as root

A panel can show and change a server's files as root while you log in as a normal user. Switch on
*Files as root (sudo)* in the connection's form; it is off by default. The server needs `sudo`, with
a rule that lets your user run `sftp-server` as root.

- **The password.** rCommander first tries `sudo` without one. If `sudo` asks, it gets the
  connection's password: the login password, or with a key or an agent *Password (script/sudo)*.
  Without a stored one you are asked. It is sent once, never appears in a command line or a log, and
  a wrong one is not tried again by itself.
- **How you see it.** The tab carries a small red shield; its tooltip says *Files as root*.
- **Back and forth.** The tab's menu (right click) switches this tab between *Files as root* and the
  login user, as does *Show the server's files as root, or as the login user* in the command palette.
- **Without the option**, a folder your user may not open offers *Open as root* in the status line:
  until rCommander is closed, or *Always for this connection*.
- **Overwriting a file keeps its owner, group and rights**, also when you edit it with F4. A new file
  belongs to root.
- **Path of sftp-server** is needed only when the program is in none of the usual places.
- **Assistants** can never switch this on. Before one reads root's files, rCommander asks you once per
  connection; your yes holds until rCommander closes or you switch *Files as root* off. Every call
  that writes there asks you each time. Both hold whatever your rules allow otherwise, also for a tab
  behind another one. Without an answer, or without a window, the call is refused.

| Message | What to do |
| --- | --- |
| *The server has no sudo...* | Install `sudo`, or log in as a user with the rights |
| *sudo on the server does not allow this user...* | Add a rule for your user to the sudoers file |
| *sudo did not accept the connection's password...* | Correct the password in the connection's form |
| *sudo on the server runs only from a terminal...* | `requiretty` is set; remove it for your user |
| *The server's sftp-server program was not found...* | Enter its path in the connection's form |

After any of these the panel stays where it was; it never shows the normal user's files instead.

### OpenSSH certificates

Where a company signs its users' keys with its own SSH certificate authority (CA), the server
trusts the CA instead of each key. rCommander logs in with such a certificate:

- **Taking a key into the vault** also takes the certificate beside its file (`id_ed25519` and
  `id_ed25519-cert.pub`). It must be an OpenSSH user certificate for that very key; otherwise the
  key is not taken and the message says why (*...is not an OpenSSH user certificate*, *...belongs
  to another key*). The certificate is public and stored readable beside the encrypted key; a new
  key without one removes the old certificate.
- **A key file** a connection points to brings the certificate beside it to the login, and so do
  the certificates an [agent](#ssh-agent-and-pageant) holds.
- **At the login** a key's certificate is offered before the key itself. One whose validity has
  ended, or not begun, is not sent (*The key's certificate has expired and was not sent. Ask your
  CA for a new one.*); a refused certificate leaves the key to try alone. When the server refuses
  a certificate that is not issued for the connection's user, the message says so.
- **The connection form** shows under the stored key *Certificate <key id> for <principals>* and
  its validity; an expired one, or one not yet valid, shows in red before you connect. Once a
  CA renews it, take the key in again.
- *Use OpenSSH certificates at the SSH login* (Settings, page *Terminal*, tab *SSH*, on) switches it off:
  keys then log in alone and the agents' certificates are passed over.

An assistant sees a stored key's certificate - key id, serial, principals, validity, the CA's
fingerprint - over MCP, never the certificate's text. An export of your connections does not
carry the certificate yet: after importing it, take the key in again from its file.

## Jump hosts

A server that is reachable only through another one - a bastion - gets that one as its **Jump
host**: a field of the SSH connection's form that lists your other SSH connections, or *(none:
direct)*. The jump host may have a jump host of its own; the form shows the whole way (*via
bastion → inner*). A chain is at most 4 hops long, may not come back to itself, and only SSH
connections use or are jump hosts. A connection that others go through is not deleted - give
them another jump host first.

- **Connecting** goes from the outermost jump host inwards, each hop through the one before it.
  Every hop checks its own host key under its own name - the question says which hop it is, such
  as *bastion.example.net (hop 1 of 3: bastion)* - and a changed key stops the whole chain before any
  secret goes to that hop or a later one.
- **Every hop logs in with its own** method, key, password or one-time code, and keeps its own
  keepalive. A login script runs on the target only.
- **The hops belong to the target's session**: they end with it, and disconnecting the jump host
  in the window cuts no target off. Two targets behind the same bastion each log in there once.
- A message from a hop names the hop's connection, such as a refused login on the bastion.
- An assistant can connect through a jump host, but over MCP choosing a new jump host for a
  connection that has stored secrets is done in the window only, because the way decides which
  server answers under that name. An export carries a connection's jump host.

## Port forwards

An SSH connection can forward ports of this computer to hosts the server reaches, as `ssh -L`
does - a database on the server's network on `127.0.0.1:15432`, say. *Port forwards* in the SSH
connection's form lists them, up to 32 per connection:

- *Add forward* (or *Edit*) asks for the *Local* address and *Port*, the *Target* - its *Host as
  the server sees it* and *Port* -, a *Name (optional)* and *Start with the session*; *Save
  forward* keeps it.
- *Start* and *Stop* on each row; a running one shows how many connections it carries. A
  forward with *Start with the session* starts when its connection opens - from the window, never
  when an assistant connects.
- **Ctrl+Shift+F** (closing the connection) and quitting rCommander stop all forwards of the
  connection without a question; the command palette's *Stop all port forwards* stops every one.
- **Who reaches it:** every program and every user of this computer can reach a forwarded port,
  also on `127.0.0.1`, and through it the target. Only `127.0.0.1` and `::1` are offered;
  `0.0.0.0`, `::` or another address that other computers reach needs *Allow port forwards from
  other computers* (Settings, page *Terminal*, tab *SSH*, off) - and the firewall will ask. A port another
  program holds, or one under 1024 without the rights, does not start, and the message says why.
- *Reconnect port forwards after a lost session* (on): the next connection through a forward
  connects its session again; off, a lost session stops its forwards.
- *Show running port forwards in the status bar* (on): *Forwards: n* while some run, each one in
  its tooltip.

Forwards to the server's side (`ssh -R`), SOCKS (`ssh -D`) and X11 forwarding are not offered.
An assistant lists, stops and deletes forwards over MCP (`forwards_list`, `forwards_stop`,
`forwards_stop_all`, `forwards_delete`); saving and starting one is done in the window only,
because a port that listens is a decision of trust. An export carries a connection's forwards.

## Host keys

rCommander keeps the SSH host keys you trusted with their SHA256 fingerprint, the way
`ssh-keygen -lf` prints it, and tells an unknown key from a changed one.

- **An unknown key** opens *Unknown SSH host key* over the window: *Server*, *Key type*,
  *Fingerprint* and its randomart picture. Compare the fingerprint with the one the server's
  administrator gave you, then choose *Connect once*, *Trust and save* or *Cancel*.
- **A changed key** opens a red warning, *WARNING: the server's host key has changed*, with the
  *Stored key* and the *Presented key*. The connection is stopped; there is no "connect anyway".
  Only *Replace stored key...* and *Cancel* are offered, and replacing asks once more (*Replace
  the key*, *Back*). That is what a man-in-the-middle attack looks like - replace the key only if
  you know why it changed.
- The keyboard starts on *Cancel* (or *Back*), so Enter alone never trusts anything; Esc cancels.
  The status bar says what happened; connect again afterwards.
- **An unknown key of another type** for a server whose key you trusted (say an Ed25519 key where
  an RSA one is stored) is shown as unknown with a warning that other key types are stored;
  rCommander asks the server for the stored key types first.
- **A revoked key** - one an imported `known_hosts` file marks `@revoked` - stops the connection
  at once, before any question and whatever server presents it: *This SSH server presented a host
  key that an imported known_hosts file marks as revoked.* No password or key is sent, and such a
  key can be neither trusted nor saved.
- These are your decisions only: no assistant can trust, replace or forget a key. An assistant can
  list the stored keys and the revoked ones; over MCP an unknown key is refused.

### Managing trusted keys and certificates

Settings, page **Host keys**, lists every SSH host key and TLS certificate you trusted in one
table: *Server*, *Port*, *Type* (the key type, or *TLS certificate*), *Fingerprint (SHA-256)*
and *Trusted since* (UTC). A key imported from a hashed `known_hosts` shows as *(hashed name)*
without a port.

- **Search** filters by server, key type or fingerprint as you type; a hashed name is found by
  the server it stands for.
- **Remove** (or Delete on the selected row; the arrow keys select) asks first; Enter removes,
  Esc keeps it. The next connection to that server asks again, as for a server never seen.
- **Import known_hosts** reads your own OpenSSH file (`%USERPROFILE%\.ssh\known_hosts`). The note
  under the page says how many keys were new, already trusted, changed and skipped. A key in the
  file that differs from the one you trusted is never taken over: the trusted key stays, and the
  note is shown as a warning. A line marked `@revoked` is kept as a revoked key.
- **Revoked keys** are listed last, as *Revoked (...)* in the *Server* column with the server
  names of their `known_hosts` line. Remove on one asks *Remove the revocation of the key ...?*; after Enter a
  server presenting it is judged like any other key again.
- Nothing on this page trusts a key; a new key is trusted only in the question of the connection
  that meets it.

## Server inventories

Servers kept in NetBox, Proxmox or another inventory need not be entered a second time. An
inventory plugin reads the hosts of such a system, and rCommander keeps a folder of connections in
step with them. **Inventories** under the connection manager's tree sets one up: a *Name*, the
*Plugin*, the *Address* of the system and its API token. The token is stored in the vault and sent
only to that address; the plugin never sees it, and a new address or plugin forgets it.

*Preview* shows what a sync would do - new, changed, unchanged, no longer in the inventory, left
out - without changing anything; *Sync* does it. Your own fields of a connection - credentials,
login script, drive-bar mark, and the user, protocol, note and tags after the first sync - stay
as they are. A host that left the inventory is counted, never deleted. *Inventory sync every
(minutes)* (Settings, 60) syncs every inventory synced before again; 0 syncs only when you ask.
An inventory that lists more than 10,000 hosts is refused, and a host with a broken name,
address or folder is left out and counted.

An inventory on an `https://` address is checked like an FTPS server: a certificate the system
does not trust - a Proxmox node signs its own - becomes the certificate question in the window
(see [FTPS certificates](#ftps-certificates)), never an unchecked connection.

A machine without an address is not created; the preview lists it as left out.

The inventory plugins for particular systems are installed like any plugin (Settings, page *Plugins*, tab *Installed*);
`rcommander plugin new --type inventory` starts one of your own
([Plugin development](plugin-development)). An assistant lists the inventories and
starts a sync over MCP (`inventory_sources`, `inventory_refresh`); setting one up or deleting it
is always done in the window.

## Login scripts

A login script types after an SSH login what you would type, step by step:

| Step | What it does |
| --- | --- |
| *Wait for* | Waits for a pattern (a regular expression such as `(?i)password.*:`) in the output, with a time limit |
| *Send text* | Types a text, optionally followed by Enter |
| *Send secret* | Types the connection's password or a secret stored with the script, never shown |
| *Send Enter* | Presses Enter |
| *Send one-time code* | Types the current one-time code of the connection's seed |
| *Pause* | Waits some milliseconds |

Templates start the common cases: *sudo -i with password*, *su - root* and *Second password after
login*. A *Send secret* step must come right after a *Wait for* its prompt, so a secret is never
typed blind. A script has a time limit per step and for the whole run, and a *Test run* plays it
against sample output you paste, without connecting. Each connection names the script it runs
(*Login script* in the form). Secrets stored with a script are encrypted in the vault like the
connection's own, and never appear in logs.

**The editor** opens with *Login scripts...* in the connection manager, in a window of its own
beside it - the manager stays usable, and each closes on its own (Esc, *Close* or the window's X): *New script* or *Start from a
template* on the left; on the right a *Name*, *Wait per step* and *Whole script* in milliseconds,
then the *Steps*. They are numbered cards joined by a line and run from top to bottom, each with
its kind, its fields, the arrows *Move up* and *Move down* and *Remove*; *Press Enter after* is a checkbox, and *Add a
step:* adds one at the end. A *Send secret* step chooses its secret in a list: the connection's
password or one stored with the script. *Secrets stored with this script* (*Label*, *Value*,
*Store*, once the script is saved) keeps passwords that belong to the script rather than to one
connection, such as root's for `su -`. A *Send secret* step says so while
no secret is stored, and warns in red when the step before it does not wait for a password
prompt: the secret could be typed into the shell and kept in its history (Settings > Terminal > SSH >
*Warn when a login script types a secret without a password prompt*). A pattern that is not a
valid regular expression shows at its field and is not saved. *Test run* plays the script against
a sample you paste (*Run against the sample*) and says which step matched on which line, or where
it stopped. *Save* (Enter), *Close* and, at the left, *Delete* are the button row at the bottom.

Example - a server you log in to with a key, then `sudo -i`: start from the template *sudo -i
with password*, *Save*, pick the script under *Login script* in the connection, and type your sudo
password into *Password (script/sudo)* below it. The script runs when the connection opens as a
terminal (*Opens as*), not in the file view; for files see [Files as root](#files-as-root).

**The password beside a key or an agent.** *Password (script/sudo)* shows as soon as the chosen
script sends the connection's password; otherwise the switch *Password for the login script or
sudo* opens it. It is encrypted in the vault like the other secrets and serves the login script
and [files as root](#files-as-root) only: it is never used to log in to the server, and the key's passphrase is never sent in its
place. Without one stored, saving says so, and opening the terminal asks for it - with **Store in
the vault**, or for this terminal only. An assistant's call is never asked: its terminal opens and
the script stops with the reason.

**In action:** when an SSH terminal opens, the connection's script runs on the new shell before
you can type: the status line shows *Login script <name>: step 2 of 4 - Ctrl+C stops it.* and
then *... done.* A script that times out or fails says so in the terminal and the status line,
and the shell is yours. Its secrets are read from the vault before anything is typed. With the
vault locked, a script that sends the connection's password asks for the master password first;
one that sends a secret stored with the script does not open (*vault locked*) - unlock the vault
and open the terminal again. See [Terminal](terminal#ssh-terminals).

An assistant can create and edit scripts over MCP too (`login_scripts_*`); a *Send secret* step,
the steps before it, assigning a script that has one and storing a script's secret are refused
there - they are yours alone, in the window.

## FTP and FTPS

A connection can be **FTP** (unencrypted), **FTPS with explicit TLS** (AUTH TLS, port 21) or
**FTPS with implicit TLS** (port 990). It logs in with a user and the password stored in the
vault, or anonymously. Each FTP connection keeps its data mode (passive by default, or active) and
the encoding of file names (Latin-1 by default, or UTF-8); an assistant sets them today. Active
mode accepts exactly one data connection, from the server's address. Certificates are checked
against the system's authorities first; for one they do not vouch for, you decide (below).

FTPS prefers the post-quantum group `X25519MLKEM768`. It needs a server with TLS 1.3 that supports the
group; any other gets a classical one.

An FTP server opens in a panel as an SSH server does; a large folder fills in while it arrives.
Links show at once, as links: rCommander asks the server what one points to only when you enter,
open or copy it, and from then on a link to a folder shows as a folder. *Look up FTP links when
listing* (Settings, page *Transfers*, tab *Servers*, off) asks for every link of a listing instead - up to 64,
shown last once the listing is in - for connections made after the change. rCommander keeps one
connection per server
for listings and commands and up to two more for transfers; a third transfer waits. An idle
connection is kept alive and closed after five minutes unused; Ctrl+Shift+F closes it at once.
A connection the server dropped meanwhile is noticed before it is used again and replaced by a
new login. A server that allows fewer sessions than that (for example two) is respected: the
extra transfer waits for a free connection; only a server that takes no session at all shows an
error saying so.
An assistant reaches the same folders as `ftp://<connection name>/<path>`.

A server that refuses `EPSV` gets `PASV` and the other way round, and one that refuses `LIST -a`
gets a plain `LIST`; rCommander remembers what worked for that server. When a server refuses a
command, the message names it - for example that it refuses both passive modes and active mode is
worth a try. The data connection always goes to the server's own address, whatever a `PASV` reply
names. An unencrypted **FTP** session says in the status line that the password and the files
cross the network in clear.

**Before a password goes over plain FTP** rCommander asks, before it sends the user name: *Send
the password unencrypted?* - **Send this time** (the next connection only), **Send until
rCommander closes** (that server, until you quit), or **Cancel**, which sends nothing. While
the question waits, the status bar shows no error; after a yes the connection opens right away in
the same panel, unless that panel went somewhere else meanwhile. An anonymous login sends no password and never asks. *Ask before a password
goes over plain FTP* (Settings, page *Transfers*, tab *Servers*, on) off logs in at once and only warns
afterwards. An assistant cannot answer this question: its FTP login is refused (*Allow it in
rCommander first*) and the question waits in the window for you.

## FTPS certificates

Many FTPS servers - NAS devices, routers, small hosters - sign their own certificate. rCommander
never switches the check off; it asks you once, as for an SSH host key.

- **An untrusted certificate** (self-signed, from an unknown authority, or for another name)
  opens *Untrusted TLS certificate*: *Server*, *Fingerprint (SHA-256)*, *Subject*, *Issuer*,
  *Valid from*, *Valid until* (in local time, as your system writes dates) and the reason it was
  refused. Compare the fingerprint with the one
  the server's administrator gave you, then choose **Accept once** (the next connection to that
  server only, within five minutes), **Trust and save**, or **Cancel**. After a yes the connection
  opens right away in the same panel. No password is sent before the certificate is accepted.
- **A changed certificate** - another one than you trusted, even a validly signed one - stops the
  connection with a warning, *WARNING: the server's certificate has changed*, and both
  fingerprints. Only *Cancel* is offered. If you know why it changed, remove the trusted one
  (below) and connect again.
- **An expired trusted certificate** warns too and can only be accepted once.
- **The trusted certificate** shows in the connection manager under an FTPS connection's form
  (*Trusted certificate ..., since ...*), with **Forget** to remove it; the next connection asks
  again. Settings, page *Host keys*, lists and removes them too
  ([Managing trusted keys and certificates](#managing-trusted-keys-and-certificates)).
- These are your decisions only: an assistant can list the trusted certificates
  (`certificates_list`) but never accept, trust or forget one.

## Connections of a plugin

A **connection plugin** (see [Plugins](plugins#file-systems-and-connections-from-plugins)) adds a kind of
server, such as S3 storage. Its connections stand in the same tree as your SSH and FTP servers.

1. Make a new connection and choose the plugin under **Connection to**.
2. Enter a name, a folder and the **address**: `https://...`, or `http://` for a server on this
   computer. No user or password belongs in it.
3. Fill in the plugin's fields, and the credentials. They go into the vault; afterwards the form says
   only that one is stored. An empty field changes nothing, **Remove** takes a stored one away.
4. Tick **Allow the plugin to reach ... and nothing else**, read the address in it once more, and save.
   The plugin never sees the credentials: rCommander adds them to its requests.
5. Open it with **Enter**, a double click or **Open in panel**. The path bar shows the connection by its
   name.

A connection at the top level is always in the drive bar; one in a folder is there while a tab shows
it. The tree says why a connection is not ready: the plugin is missing or switched off, the address is
not allowed yet, credentials are missing.

**Another address drops the approval and the stored credentials**, so that they never go to a server you
did not enter them for. The same holds when the plugin is signed by another key than before. Transfers
still running when you quit are stopped, and the plugin gets a few seconds to clean up at the server.

## Transfers

- **Local ↔ server** with F5 and F6 between panels, in the background queue with progress; see
  [server panels](panels#server-panels) for the temporary `.rcpart` name and the size check
  before a move removes its source.
- **Server ↔ server** with F5 and F6 between two server panels: any pairing of SFTP and FTP, two
  servers or one. The data streams through rCommander - read and written at once, with no copy on
  your disk and constant memory; within one SFTP server it uses its one connection. If the
  target fails, the error says so (*On the target:*); a lost connection on either side resumes
  as below.
- **At once:** two transfers per server and four in all by default (settings page *Transfers*, tab *Queue*).
- **Rights of an SFTP upload:** while it runs, the file on the server is readable by you alone;
  once complete it gets *Rights of a completed SFTP upload* (Settings, page *Transfers*, tab *Servers*):
  *Everyone may read* (644, the default), *The group may write too* (664) or *Only you* (600). A
  copy that keeps the source's attributes sets those afterwards; a file overwritten in place keeps
  its own rights. For connections made after the change.
- **Resume:** when the connection breaks, the file is tried again after 5, 10 and 20 seconds on a
  new connection and continues where its `.rcpart` part ends - over SFTP and over FTP when the
  server supports `REST` (otherwise it starts over). It continues only while the source keeps its
  size and time and the end of the part matches; otherwise the file starts over. When the retries
  are used up the job pauses as *Interrupted - resume or cancel* in the
  [queue](panels#queue-window); quitting rCommander keeps it, and after the next start a notice
  says how many interrupted transfers wait there. Cancel removes the part. A copy that finds a
  part an earlier copy left asks with **Resume** beside *Overwrite*. Settings page *Transfers*, tab *Advanced*:
  *Retries after a lost connection* and *First wait before a retry*.

## Editing files on a server

**F4**, **Shift+F4**, **Enter** and **F3** with an external viewer work on files of SFTP, FTP and
FTPS servers too: the file is fetched through the queue into a local copy
in a folder only you can read, and your editor or program opens the copy. rCommander watches it:

- **When you save**, it asks *Upload the change?* - *Upload* or *Not now*, with *Upload changes
  without asking* to stop asking. *After a server file opened for editing is saved* (Settings,
  page *Programs*, tab *Server files*) chooses *Ask* or *Upload without asking*.
- **Before an upload** the file on the server is looked at (*Check the server's file before an
  upload*, on): if its size or time changed since you opened it, you choose *Overwrite*, *Upload
  as copy* (beside it) or *Not now*; if it is gone, *Upload anyway*. The upload goes to a
  temporary name and takes the file's name only when complete, with the file's rights given back.
  A file with several hard links or another owner is written in place, after a question, so links
  and owner stay. A link is followed to its file.
- **The status bar** shows *Server files open: n*; a click (or *Server files being edited* in the
  palette) lists them with their state - *Unchanged*, *Changed*, *Uploading*, *Uploaded*,
  *Changed on the server*, *Failed* - and *Upload now* and *Done* for each. Up to 32 copies are
  open at once.
- **Quitting** with changes not uploaded names them and keeps the copies; the next start offers
  *Upload*, *Discard* or *Later* for each. The kept copies lie in rCommander's data folder, so a
  logout or a restart does not take them; one whose record cannot be written is never deleted.
- **Programs:** Enter refuses a server file that would run as a program (an extension of
  `PATHEXT` on Windows, an execute bit elsewhere) - copy it first with F5, or turn on *Enter
  opens programs on a server* (Settings, page *Programs*, tab *Server files*).
- **Download mark (Windows):** every copy fetched for editing gets the mark a browser gives a
  download - a `Zone.Identifier` stream with `ZoneId=3`, the Internet zone - so SmartScreen warns
  before it runs and Office opens it in Protected View. The mark is set before rCommander notes
  the copy's starting state, so it never counts as a save. On a drive without streams (FAT, exFAT)
  the copy stays unmarked and the log says so; Linux and macOS have no such mark.

An assistant can list the files open for editing over [MCP](mcp)
(`remote_edits_list`); its `file_open` on a server file gives a read-only copy that nobody
watches, with the same download mark. Uploading, skipping and closing copies is done in the window only.
