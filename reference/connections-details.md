# Connections in detail

This page is for looking things up: fields, limits and rare cases. How to use connections is in
[Connections](connections). Every setting with its default is in [Settings](settings).

## Keys in the connection manager

The keys for moving, renaming and deleting entries are in
[Keyboard shortcuts](keyboard-shortcuts#connection-manager-ctrlf). These come on top:

| Key | What it does |
| --- | --- |
| Enter | Opens or closes a folder; opens a connection as its *Opens as* says |
| Shift+Enter | Opens a terminal on the SSH server, in the active panel |
| Ctrl+Enter | Connects to the SSH server; the manager stays open |
| Shift+F5 | Duplicates the connection; the copy is named *web (2)*, for example |
| A letter | Goes into the filter, which then has the keyboard |
| Tab | Goes on to the buttons under the tree, then the form |
| Alt+O, Alt+M, Alt+U | *Open in panel*, *Terminal*, *Run command...* for the SSH server in the form |

Enter, Shift+Enter and Ctrl+Enter work in the filter too, on the row the cursor is on. Holding Alt underlines
the buttons' letters.

## The window and the tree

- **At the start** the cursor is on the connection you last connected to, or on the row you left. To start in
  the filter, switch off *The connection manager opens in its list, on the connection used last*
  (**Settings > Keyboard > Keys**).
- **Keyboard:** Tab and Shift+Tab go round everything, and keys work where the frame is. While you filter, the
  arrows, Page Up and Page Down still move in the tree. In the main window, its keys go to the panels.
- **The window** opens where you left it. Ctrl+F brings it to the front, its X closes it. *Run command* opens
  over it.
- **The tree** nests up to 32 levels. Names are unique within a folder. Folders come first, then connections,
  then shared credentials (a diamond, with the user beside the name).
- **A row** shows name and host, a narrow tree the names alone. Cut-off values show whole in the tooltip.
- **The toolbar** has a button for each action on an entry. Its tooltip names the key. A right click offers the
  same, and *New connection*, *New folder* and *Duplicate*.
- **Dragging:** a line shows where the entry lands, and a folder that takes it in lights up. Below the last row
  means the end of the top level. Leaving the tree cancels.
- **Duplicate** puts the copy right below, with its name open to change. It has every field, the login script,
  the shared credential and its own secrets. A locked vault asks for the master password first. The drive-bar
  mark and the session settings are not copied; at the top level the copy shows in the drive bar anyway.

## The form, field by field

Only the fields that fit the protocol are shown. FTP logs in by password or anonymously, and opens only as
files. *Name*, *Host*, *Port*, *User*, *Password*, *Key passphrase* and *Notes* need no explanation. The others:

| Field | Meaning |
| --- | --- |
| *Protocol* | *SSH*, *FTP (unencrypted)*, *FTPS (explicit TLS)* or *FTPS (implicit TLS)* |
| *Jump host* | [Another server to go through](#jump-hosts-in-detail) |
| *Proxy* | [A proxy to go through](#proxies-in-detail) |
| *Credential* | *Its own*, or a [shared credential](#shared-credentials-in-detail) |
| *Log in with* | *Password*, *Private key*, *SSH agent or Pageant*, *Keyboard-interactive* (for a server that asks by prompt only) or *Anonymous* |
| *Private key file* | The key's path; **Browse...** opens the file dialog in `~/.ssh` |
| *Store the key file in the vault when saving* | Keeps the key itself, not only its path |
| *One-time code seed* | For [one-time codes](#one-time-codes) |
| *Login script* | The [script](connections#login-scripts) that runs in the terminal |
| *Password (script/sudo)* | With a key or an agent: the [password for the script or sudo](#passwords-for-scripts-and-sudo) |
| *Files as root (sudo)* | See [Files as root](#files-as-root-in-detail) |
| *Opens as* | *Files* (the default) or *Terminal* |
| *Start folder* | The folder it opens in |
| *Theme (light)*, *Theme (dark)* | [Colours for a connection](#colours-for-a-connection) |
| *Show in the drive bar* | Gives the server a button there |

**Saving is all or nothing.** While a field is wrong, nothing is saved, and the reason shows at the field. An
unreadable key file, a wrong passphrase or a locked vault count too. A name, user or start folder may hold no
line break or other control character.

**Changing host, port, user, jump host or proxy** applies from the next use. Panels on the connection leave it, and its
port forwards end. Open terminals and running jobs finish on the server they began on.

## Testing a connection

**Test connection** connects, checks the host key, logs in and disconnects. It uses the connection as saved, so
save your changes first. It shows the login method and the time it took, or why it failed. A server that does
not answer takes as long as its time limits; until then it says *Testing the connection...*

After a successful test over SSH or FTPS, a second line names the [*Key exchange*](#key-exchange).

An SSH connection's form also shows its session: *No session open.*, *Connecting...* or *Connected, 2 channels
open.* **Connect** (Ctrl+Enter) opens the session, **Disconnect** closes it.

The common messages are under [When a connection fails](connections#when-a-connection-fails). Rarer
ones:

| Message | What it means |
| --- | --- |
| *This connection has no user name to log in as.* | Fill in *User* in the form |
| *The SFTP server did not answer in time.* | Listing a folder or reading a file took too long |
| *The folder on the server holds more entries than a listing may show.* | More than 500,000 entries; over FTP this shows as a protocol error |

## Colours for a connection

*Theme (light)* and *Theme (dark)* give a connection a [theme](themes) of its own for each mode.
*Default* is the window's theme.

- The panel that shows the connection (list, headers and tab) and its SSH terminal use it. The other panel, the
  menus, the dialogs and local terminals keep the window's theme. A WSL distribution can have
  [a theme of its own](themes#a-theme-per-wsl-distribution).
- Only themes of the matching mode are offered. If you delete a theme, the connection falls back to *Default*.
- *Themes of connections and WSL distributions* (**Settings > Appearance > Window**) switches both off.
- Duplicate, export and import carry the themes. If one is missing there, the import says so.

## Servers in the drive bar

- **Connections** marked *Show in the drive bar* have a button. By default these are the ones at the top of the
  tree.
- **Folders** can carry the star too; those at the top have it by default. The button opens a list of all
  servers in the folder, marked or not, with subfolders indented.
- **Open connections** have a button with a plug symbol, quick connections included. The drive menu marks them
  *Connected*. A click returns to the folder last shown there. A right click, or Shift+F10 in the menu, offers
  *Disconnect*, also when no panel shows the server. *Show open connections in the drive bar*
  (**Settings > Folders > Drives**) switches these buttons off.
- **A server that opens as a terminal:** a click shows the shell the tab already runs there, and starts no
  second one. *Open in panel* in the connection manager shows the files.
- **After Ctrl+Shift+F** every panel that showed the server goes to a local folder. That is the last one in its
  tab's history, otherwise the other panel's folder, otherwise your home folder.

## Sessions and logging in

rCommander keeps one SSH session per connection. It sends a sign of life every 30 seconds and closes a session
unused for 10 minutes. After the line dropped, the next use connects again. Ctrl+Shift+F closes the session at
once; for FTP it also closes the one kept for the panels. A
[quick connection](connections#quick-connection) checks the host key like any other.

Login methods are tried in this order. Only an AI assistant can set another order for a connection.

1. **ssh-agent or Pageant**
2. **Private key**, from the vault or from its file
3. **Password**, from the vault

The log names the method that worked, never a secret.

The login may take 30 seconds. Waiting for a password manager does not count, but a touch or PIN for the agent does.
If a server's name has several addresses and one does not answer, rCommander tries the next.

### Key exchange

The key exchange is how both sides agree on an encryption key. rCommander offers `mlkem768x25519-sha256` for SSH
and `X25519MLKEM768` for FTPS first. With them, recorded traffic stays unreadable even to a later quantum
computer. A server that does not know them gets a classical one, `curve25519-sha256` for SSH. FTPS needs TLS 1.3
for the new one. `sntrup761x25519` is not offered. There is nothing to set.

### Key sign-in in detail

[Set up key sign-in](connections#set-up-key-sign-in) keeps to these rules:

- **The key** is an Ed25519 key made on your computer. Its private half is kept only in the vault. If the vault is
  locked, rCommander asks for the master password.
- **A key already in the vault** is used, never replaced.
- **If the server already has the key**, nothing is written.
- **New on the server:** a missing `.ssh` folder gets the rights 700, a missing `authorized_keys` 600. Existing
  rights stay as they are.
- **You add the line yourself** if your home folder, `.ssh` or `authorized_keys` belongs to another user or others
  may write to it. The same goes for a link, a file over 1 MiB and a server that does not tell owner and rights.
  Click **Copy line**, add it on the server, then click **Try sign-in**.
- **If the connection breaks off**, the old sign-in keeps working. Set the key up again. rCommander then checks
  first whether the line arrived.
- **Not available** with an agent, a key file, a certificate, a shared credential or a secret source.
- **An AI assistant** can neither start this nor answer the question.

## One-time codes

Some servers ask for a verification code after the password, for example with PAM `google-authenticator` or Duo
in TOTP mode. rCommander can answer for you.

Paste the `otpauth://totp/...` link or the Base32 secret from the authenticator setup into the connection's
*One-time code seed*. It is stored in the vault. rCommander sends the current code when the server's question
contains `verification code`, `one-time`, `OTP` or `token`. Without a seed the question stays unanswered. Seed
and codes never appear in logs.

- *Answer one-time code questions at the SSH login* (**Settings > Terminal > SSH**) switches this off.
- If the server asks only after the login, use a login script with the step *Send one-time code*. It sends the
  code even while that setting is off.
- **From a password manager:** *One-time code from*, beside the seed field, picks an entry there. The password
  manager makes the code; its seed never reaches rCommander. The entry comes before a seed you typed in. The
  Windows Credential Manager cannot do this.

## The vault

**To change the master password**, open **Settings > Vault > Change master password...**, or choose *Change the
master password* in the command palette.

> **Backups made before the change still open only with the old password.** Keep it as long as you keep them.

Type the current password once and the new one twice (at least 8 characters). Every stored secret is encrypted
again in one step, also those of shared credentials. No old encrypted value stays in the database file. The
status line confirms it.

- **Removing it:** when you remove the last secret, rCommander offers to remove the vault and its master
  password.
- **Two rCommander windows on one database:** after one changes the master password, the other stores nothing
  until you unlock it again.
- **Locking:** what an AI assistant does never counts as use. After the vault locks, a password still on a
  terminal screen stays hidden from assistants.
- **Storing a key** reads its file once: OpenSSH, PEM, PKCS#8 or PuTTY `.ppk` version 2 or 3, at most 64 KiB.
  rCommander opens it with its passphrase to prove both are right. The key's type, fingerprint and comment stay
  readable. The file stays where it was. A [certificate](#openssh-certificates) beside it is taken along.
- **Encryption:** the master password itself is never stored. Argon2id derives a key from it. Each secret is
  encrypted on its own with XChaCha20-Poly1305 and bound to its row, so it does not open in another connection.
- **Limits:** after three wrong passwords, each try waits longer. A database whose key settings need more than 1
  GiB of memory or 16 passes is refused.

## Shared credentials in detail

- **New credential** puts it into the folder at the cursor, marked with a diamond. It has *Name*, *User*,
  *Password*, *Private key file*, *Key passphrase* and *Store the key file in the vault when saving*. Saving
  asks for the master password.
- **A connection that uses one** hides its own password and key fields. It logs in as the credential's user,
  unless its own *User* is filled in. An FTP connection always needs its own *User*.
- **A changed password** is used the next time each connection connects.
- **F2** renames a credential. Ctrl+X and Ctrl+V, or dragging, move it.
- **F8 or Del** deletes it, after a question that says how many connections use it. These go back to their own
  user and secrets.
- **An export** of your settings does not yet include which credential a connection uses.
- *Let connections use shared credentials* (**Settings > Vault**) switches them all off: connections use their
  own user and secrets, and the manager shows no credentials.

## Secrets from a password manager

**Secret source** shows one choice per secret: *Vault*, or a source with its state. The state is *ready* or
*failed*, or one you can mend: *locked* (unlock it in the password manager), *not answering* (start its service)
or *no licence*.

- rCommander stores only which entry to use, with its title and user. The secret never gets into the database,
  the log or a backup. Choose *Vault* to undo the choice.
- rCommander never asks for the password manager's own master password.
- If a source cannot answer when you connect, the message names it and the reason. The connection stays
  editable. If the source or the entry is gone, pick the entry again.
- Export and import carry which entry is used, never the secret. An imported connection with one is not ticked
  by itself.

> **Tick such a connection only if you trust the file**: its server would receive the password manager's secret.

### Secret sources with an address

Some sources are servers of their own.

1. Click **Secret sources** in the connection manager. It lists the installed ones that need an address.
2. Enter the **address** (`https://...`, or `http://` for this computer) and the access, such as a token.
3. Tick **Allow the plugin to ask this address** and save. Until then the plugin reaches nothing.
4. **Test** says whether the source answers.

If the vault is locked, the page asks for the master password. What you typed stays and is then saved.

The token goes into the vault and only to this address. The plugin never sees it. Spaces around it are cut off;
one with a line break is refused. Each source has one address.
**Changing it removes the approval and the stored access.**

When a source fails, the message shows the plugin's own words behind its name. Anything from the server's answer
shows as an ellipsis.

### Borrowed secrets

Systems for privileged access (PAM) lend a password for one session and often change it afterwards. A source
that lends works like this:

- **The secret stays in memory.** It is borrowed when the connection opens. It goes back when the session ends,
  when you disconnect, after a test or a failed SSH login, when you switch its plugin off, and when
  rCommander ends. A loan that ran out is borrowed anew.
- **If the system wants a reason,** the connect stops and the connection manager opens. Type it into *Checkout
  reason* under *Secret source*, press *Set* and connect again. *Keep the checkout reason for later connects*
  (**Settings > Vault**) keeps it until rCommander ends.
- **A source can lend an account,** a user name with the password, over SSH or FTP. The status bar names it. It
  serves this one session and is stored nowhere. What was lent for a jump host goes back too.
- **If the source does not take it back,** the window says so once. rCommander tries again later and when you
  quit.
- **If the account ends during a session,** disconnect and connect again. A running session never gets another
  one.

## Windows Credential Manager

Choose it under **Secret source**, search by name, user or comment and click the entry. The password is read
every time you connect.

- It lists the *generic* credentials: Control Panel > Credential Manager > Windows Credentials > Generic
  Credentials. On the command line, `cmdkey /generic:<name> /user:<user> /pass` adds one.
- Entries stored by Windows itself, `cmdkey` and Git Credential Manager work.
- rCommander only reads. Create, change and delete the entries in Windows.
- *Offer the Windows Credential Manager as a secret source* (**Settings > Vault**) switches it off.

## Keys from an agent

- On Windows both agents are asked, the OpenSSH agent first. A key held by both counts once.
- The connection's own key is offered first, then the agents' keys. A server counts every key against its limit
  of tries. If one refuses you, lower *Most agent keys offered per login* (**Settings > Terminal > SSH**).
- Certificates an agent holds are offered before the keys.

## OpenSSH certificates

Some companies sign their users' keys with their own certificate authority (CA). The server then trusts the CA
instead of each key.

- **Where it comes from:** the file beside the key, such as `id_ed25519-cert.pub` for `id_ed25519`, or the
  agent. This works for a key in the vault and for one used by its path.
- **Storing a key in the vault** takes the certificate along. If it is no user certificate for that very key,
  the key is not taken. The message says why (*...is not an OpenSSH user certificate*, *...belongs to another
  key*). The certificate is public and stored readable. A new key without one removes the old certificate.
- **At the login** the certificate is offered before the key itself. If the server refuses it, the key is tried
  alone. If it is not issued for the connection's user, the message says so.
- **An expired certificate,** or one not valid yet, is not sent: *The key's certificate has expired and was not
  sent. Ask your CA for a new one.* After a renewal, store the key again.
- **The form** shows *Certificate <key id> for <principals>* with its validity. Principals are the user names it
  is issued for. One that is not valid shows in red.
- *Use OpenSSH certificates at the SSH login* (**Settings > Terminal > SSH**) switches all this off. Keys then
  log in alone.
- **An export** does not carry the certificate yet. After importing, store the key again from its file.

## Host keys in detail

**The question** shows *Server*, *Key type*, *Fingerprint* and a small picture made from the key. The
fingerprint is SHA256, written as `ssh-keygen -lf` prints it. The keyboard starts on *Cancel* (or *Back*), so
Enter alone never trusts anything. The status bar says what happened.

- **A changed key** shows the *Stored key* and the *Presented key*. *Replace stored key...* asks once more
  (*Replace the key*, *Back*). There is no way to connect without replacing it.
- **Another type of key** from a server you already trust, say Ed25519 where an RSA key is stored, shows as
  unknown, with a warning.
- **A revoked key** is one that an imported `known_hosts` file marks `@revoked`. It stops the connection at
  once, whatever server presents it: *This SSH server presented a host key that an imported known_hosts file
  marks as revoked.* No password or key is sent. Such a key can be neither trusted nor saved.

**The list** under **Settings > Host keys** shows *Server*, *Port*, *Type* (the kind of key, or *TLS
certificate*), *Fingerprint (SHA-256)* and *Trusted since* (in UTC). Nothing there trusts a key by hand.

- **Search** filters by server, key type or fingerprint as you type.
- **Remove**, or Del on the selected row, asks first; Enter removes, Esc keeps it.
- **Import known_hosts** reads `%USERPROFILE%\.ssh\known_hosts`. A note says how many keys were new, already
  trusted, changed and skipped.
- A key in that file that differs from the one you trusted is never taken over. The note is then a warning.
- A key from a hashed `known_hosts` shows as *(hashed name)* without a port. Searching for its server finds it.
- Revoked keys are listed last, as *Revoked (...)* with their server names. Remove asks *Remove the revocation
  of the key ...?* After that, the key is treated like any other again.

## Jump hosts in detail

- *(none: direct)* means no jump host. Up to 4 can stand in a row, and the way may not lead back to itself. The
  form shows it whole, such as *via bastion → inner*. Only SSH connections use jump hosts or can be one.
- A connection that others go through cannot be deleted. Give those another jump host first.
- **Every hop checks its own host key.** The question says which hop it is, such as *bastion.example.net (hop 1
  of 3: bastion)*. A changed key stops the whole chain before any secret goes to that hop or a later one.
- **Every hop logs in on its own,** with its own method, key, password or one-time code. A login script runs on
  the target only. A message from a hop, such as a refused login, names that hop's connection.
- **The hops belong to the target's session** and end with it. Disconnecting the jump host itself cuts no target
  off.
- An export carries a connection's jump host.

## Proxies in detail

- **Types:** *SOCKS5* and *HTTP (CONNECT)*, each with or without a login. Only SSH connections use a proxy. FTP, quick
  connections and an encrypted way to the proxy are not supported.
- **Names:** the proxy looks up the server's name, not this computer. A name that only the proxy knows works.
- **With jump hosts:** choose the proxy on the first jump host. A connection has a jump host or a proxy, not both.
- **Password:** it is stored in the vault. A proxy with a user but no stored password ends the connection with a message.
- **Login:** SOCKS5 allows 255 bytes each for user and password. For HTTP, the user name may hold no colon.
- **Changing** type, host, port or user applies from the next use, as with a connection. A new password alone leaves
  open sessions as they are.
- **Deleting:** a proxy in use cannot be deleted. Give its connections another one first.
- **Transfers** that lost their connection try again while the proxy cannot be reached. If the proxy refuses, the job
  pauses.
- **Export:** a file with proxies needs rCommander 0.52 or newer. A connection is not imported if its proxy, or a
  jump host on its way through a proxy, is missing. Tick those in the import as well.
- **Import with another address:** a file without the password removes the one stored here. The import warns you.

## Port forwards in detail

- **In the form** you can also give a forward a *Name (optional)* and tick *Start with the session*. It then
  starts when you open the connection in the window. *Edit* changes it. A running one shows how many connections
  it carries. A connection can have up to 32.
- **Stopping:** Ctrl+Shift+F and quitting stop a connection's forwards. *Stop all port forwards* in the command
  palette stops every one.
- **Address:** `127.0.0.1` and `::1` cannot be reached by other computers. `0.0.0.0`, `::` or another address
  needs *Allow port forwards from other computers* (**Settings > Terminal > SSH**). The firewall will then ask.
- **A forward that does not start** says why: another program holds the port, or it is below 1024 and you lack
  the rights.
- **After a lost session** the next connection through a forward connects the session again. The status bar
  shows *Forwards: n*, with each one in the tooltip. Both can be switched off on the same tab.
- An export carries a connection's forwards. If one could not be added at the import, the connection's row says so.

Not offered: forwards to the server's side (`ssh -R`), SOCKS (`ssh -D`) and X11 forwarding.

## Run command in detail

- The dialog *Run a command on <name>* shows the *Exit code*, or the signal that ended the command.
- At most 1 MiB of output and 1 MiB of errors are kept (*(cut off at the limit)*).
- Esc closes the dialog.
- For a `sudo` with a password, use the terminal with a [login script](connections#login-scripts).
- `cd` on the command line still changes the panel's folder.

## The script editor

**Login scripts...** in the connection manager opens the editor in a window beside it. Esc, *Close* or the X
closes it. With unsaved changes it [asks first](commands#unsaved-changes). A secret you typed
has a button of its own to store it; the question does not cover it.

Start with *New script*, or under *Start from a template* with *sudo -i with password*, *su - root* or *Second
password after login*. Then set the *Name*, the time limits *Wait per step* and *Whole script* (in milliseconds)
and the *Steps*:

| Step | What it does |
| --- | --- |
| *Wait for* | Waits for a pattern in the output, with a time limit; the pattern is a regular expression such as `(?i)password.*:` |
| *Send text* | Types a text; *Press Enter after* adds Enter |
| *Send secret* | Types the connection's password or a secret stored with the script, never shown |
| *Send Enter* | Presses Enter |
| *Send one-time code* | Types the current code of the connection's seed |
| *Pause* | Waits some milliseconds |

*Add a step:* adds one at the end. *Move up*, *Move down* and *Remove* change the list. A pattern that is not
valid shows at its field and is not saved. *Save* (Enter), *Close* and *Delete* are at the bottom.

> **Deleting a script** also deletes the secrets stored with it. The connections that run it then run none. rCommander
> asks first.

> **Put *Send secret* right after a *Wait for* its password prompt.** Otherwise the secret could land in the
> shell and its history.

The editor warns in red about this. **Settings > Terminal > SSH** can switch the warning off.

**Secrets.** You choose the secret of a *Send secret* step in a list. A password that belongs to the script,
such as root's for `su -`, goes into *Secrets stored with this script* (*Label*, *Value*, *Store*). Save the
script first. If the vault is locked, the editor asks for the master password and then stores the secret. These
secrets are encrypted in the vault and never appear in logs. The step says so while none is stored.

**Test run** plays the script against sample output you paste (*Run against the sample*), without connecting. It
names the line each step matched, or where the script stopped.

### Passwords for scripts and sudo

If you log in with a key or an agent, *Password (script/sudo)* appears when it is needed: for the script or for
*Files as root (sudo)*. Otherwise the switch *Password for the login script or sudo* opens it.

- It is encrypted in the vault and never used to log in to the server. The key's passphrase is never sent in its
  place.
- If none is stored, saving says so. The terminal then asks for it: **Store in the vault**, or use it this once.

### While a script runs

The script runs before you can type. The status line shows *Login script <name>: step 2 of 4 - Ctrl+C stops it.*
and then *... done.* If it times out or fails, the terminal and the status line say so, and the shell is yours.

Its secrets are read from the vault before anything is typed. If the vault is locked:

- A script that sends the connection's password asks for the master password.
- A terminal whose script sends a secret of its own does not open (*vault locked*). Unlock the vault and try
  again.

## Files as root in detail

- **For one tab:** the tab's menu, or *Show the server's files as root, or as the login user* in the command
  palette. The shield's tooltip is *Files as root*.
- **For one folder:** if your user may not open it, the status line offers *Open as root*. That holds until you
  close rCommander, or choose *Always for this connection*.
- **Overwriting a file**, also when you edit it with F4, keeps its owner, group and rights. A new file belongs
  to root.
- **The password:** rCommander first tries `sudo` without one. If `sudo` asks, it gets the login password, or
  with a key or an agent the *Password (script/sudo)*. If none is stored, you are asked. It is sent once and
  never appears in a command line or a log. A wrong one is not tried again by itself.
- **Path of sftp-server** is needed only when the program is in none of the usual places.

| Message | What to do |
| --- | --- |
| *The server has no sudo...* | Install `sudo`, or log in as a user with the rights |
| *sudo on the server does not allow this user...* | Add a rule for your user to the sudoers file |
| *sudo did not accept the connection's password...* | Correct the password in the connection's form |
| *sudo on the server runs only from a terminal...* | `requiretty` is set; remove it for your user |
| *The server's sftp-server program was not found...* | Enter its path in the connection's form |

After any of these the panel stays where it was. It never shows the normal user's files instead.

## Upper and lower case on SFTP servers

A server on Windows or macOS takes `Data` and `data` for one name, one on Linux for two. rCommander finds out by
looking at the home folder when it opens the server's files. It writes nothing.

Where case does not count, copying `Data` into `data\sub` is refused as a copy into itself. Renaming `a.txt` to
`A.TXT` goes through a temporary name.

If the check guesses wrong, set *Upper and lower case on SFTP servers* (**Settings > Transfers > Servers**) for
all servers.

## FTP in detail

- **The question about the password** comes before the user name is sent. An anonymous login never asks. After a
  yes the connection opens in the same panel, unless that panel has gone somewhere else.
- *Ask before a password goes over plain FTP* (**Settings > Transfers > Servers**) controls it.
  **Off, rCommander logs in at once and warns only afterwards.**
- **Connections:** one per server for listings and commands, and up to two more for transfers. A third transfer
  waits, and so does one for which the server allows no session. An unused connection is closed after five
  minutes.
- **Links** show at once, as links. What a link points to is asked when you enter, open or copy it; a link to a
  folder then shows as a folder. *Look up FTP links when listing* (same tab) asks for up to 64 links of each
  listing instead. That takes one or two requests per link, and the links show last. It counts for new connections.
- **Passive and active mode:** passive is the default. Active mode accepts exactly one data connection, from the
  server's address. In both modes data goes only to the server's own address.
- **Encoding of file names,** where the server does not offer UTF-8: Latin-1 by default, or UTF-8. The form has
  neither the mode nor the encoding yet; only an AI assistant can set them.
- **Commands a server refuses:** rCommander tries the usual alternative (`EPSV` or `PASV`, `LIST -a` or `LIST`)
  and remembers what worked. Otherwise the message names the command. If both passive modes are refused, ask
  the server's administrator to allow them.
- **Large folders:** a listing may take 5 minutes, as long as data keeps coming. After 30 seconds without any it ends.
- **Encryption:** explicit TLS starts with the command `AUTH TLS`.

## Certificate questions

*Untrusted TLS certificate* appears when a certificate is self-signed, comes from an unknown authority or is for
another name. It shows *Server*, *Fingerprint (SHA-256)*, *Subject*, *Issuer*, *Valid from*, *Valid until* (in
local time) and the reason. rCommander never switches the check off.

- **Accept once** holds for the next connection to that server, within five minutes.
- **A changed certificate** stops the connection even when the new one is validly signed. The warning shows both
  fingerprints and offers only *Cancel*.
- **A trusted certificate that has expired** gives a warning too, and can only be accepted once.
- **The trusted one** shows under the connection's form (*Trusted certificate ..., since ...*). You can also
  remove it under **Settings > Host keys**.

## Transfers in detail

**How many at once.** Two transfers per server and four in all, unless you change it under
**Settings > Transfers > Queue**.

**Between two servers** the data streams through rCommander, with no copy on your disk. If the target fails, the
error says so (*On the target:*). A connection lost on either side is resumed.

**Resuming** needs a source with the same size and time, and an end of the `.rcpart` part that matches. A move
compares the whole of a part it did not begin itself, because its source goes afterwards. An FTP server must also
support `REST`. Otherwise the file starts over. If a copy finds a part that an earlier copy
left, it offers **Resume** beside *Overwrite*. *Retries after a lost connection* and *First wait before a retry*
are under **Settings > Transfers > Advanced**.

**Rights of an SFTP upload.** While it runs, the file on the server is readable by you alone. When complete,
everyone may read it (644). *Rights of a completed SFTP upload* (**Settings > Transfers > Servers**) changes
that. A copy that keeps the source's attributes sets those afterwards. A file overwritten in place keeps its own
rights.

### Copies within one server

Copy or move between two folders of the same SSH connection, and the server does the work. The contents do not
cross your line. Progress, pause, cancel and the questions about existing files work as always.

The server needs OpenSSH 9.0 or newer, or another server with the SFTP extension `copy-data`. Otherwise rCommander
copies through this computer, as before. It also does so for:

- files under 1 MiB
- copies with *Verify after copy*
- a part file you resume
- files opened as root
- two connections, even to the same server
- a file the server refuses to copy.

- **Pause and cancel** act after the piece the server is working on, usually within a second.
- **When the connection breaks**, the copy of that file starts again from its beginning.
- **If rCommander is ended during such a copy**, a hidden file such as `.big.bin.7.rcpart` can stay beside the target.
  You can delete it.
- **Moving to another file system** of the server copies the file first. The source goes only when the copy is complete.
  The server must offer the extension `statvfs@openssh.com`, as OpenSSH does.

To switch it off, clear *Copy directly on the SSH server* under **Settings > Transfers > Servers**.

### What the speed limit counts

- It holds for SFTP, FTP and connections of a plugin, such as S3.
- It does not hold for network drives, WSL folders, phones and cameras.
- A copy from one server to another counts once.
- A copy that a server makes itself does not count. Its contents do not cross your line.
- Checking a file after the copy reads it again. Those bytes count too.
- Packing, unpacking, checksums and virus checks count when their files are on a server.
- Unpacking onto a server counts the unpacked files, not the archive.
- The viewer and comparing by content are not limited.

The limit is an average. SFTP fetches up to 2 MiB of a file ahead. S3 sends and fetches larger blocks at full speed
and pauses in between. Your line can be busy for short moments.

## Editing in detail

Whether rCommander asks before an upload, and checks the server's file first, is set under
**Settings > Programs > Server files**.

- **When the file on the server changed meanwhile:** choose *Overwrite*, *Upload as copy* (beside it) or *Not
  now*. If the file is gone, choose *Upload anyway*. rCommander compares size and time.
- **The upload** goes to a temporary name and takes the file's name only when complete. The file keeps its
  rights. A link is followed to its file.
- **A file with several hard links or another owner** is written in place, after a question, so that links and
  owner stay. **If that upload is interrupted, a half-written file may be left on the server.**
- **The list** *Server files being edited* is in the command palette too. States are *Unchanged*, *Changed*,
  *Uploading*, *Uploaded*, *Changed on the server* and *Failed*. Each file has *Upload now* and *Done*. Up to 32
  copies can be open at once.
- **Kept copies** lie in rCommander's data folder, so a logout or a restart does not remove them.
- **Programs:** Enter refuses a server file that would run as a program: an extension of `PATHEXT` on Windows,
  an execute bit elsewhere. Copy it first with F5, or turn on *Enter opens programs on a server* on the same
  tab.
- **Download mark (Windows):** every fetched copy is marked as a download (`Zone.Identifier` with `ZoneId=3`).
  SmartScreen warns before it runs, and Office opens it in Protected View. On FAT or exFAT the copy stays
  unmarked and the log says so. Linux and macOS have no such mark.

## Import from an ssh configuration

**What is read:** only your own `~/.ssh/config` (on Windows `%USERPROFILE%\.ssh\config`) and the files under
`~/.ssh/config.d/`, or the same files of a WSL distribution. `Include` lines are followed, wildcards too, up to
8 levels deep; loops are caught.

**What becomes a connection:** every `Host` that is a plain name, with `HostName`, `User`, `Port` and the first
`IdentityFile` as a key path. Several names on one line give one connection each. A host with an identity file
logs in with the key, others with the agent.

| In the file | What happens |
| --- | --- |
| `ProxyJump <alias>` | Becomes the [jump host](#jump-hosts-in-detail), if that alias is imported too or was before; a list or `user@host:port` stays a note |
| `LocalForward` | Becomes a [port forward](#port-forwards-in-detail) that does not start with the session. From the 33rd of a host on they are skipped, with a warning. The report names each one that could not be added |
| `LocalForward` on an address other computers reach | Listens on `127.0.0.1` instead, with a warning |
| `Host` with a pattern (`*`, `?`, `!`), `Match`, options before the first `Host` | Skipped, with the reason |
| Further `IdentityFile` lines | Noted in the connection's notes as not used |
| `RemoteForward`, `DynamicForward`, `ProxyCommand` | Not used |
| Other options | Listed by name only |

**The preview** shows each host as *New*, *Update*, *Already imported* or *Not imported*, for example because
the folder already has a connection of that name. Nothing is written before you click Import. If you change the
path after *Read*, the preview is dropped, in the other imports too. The suggested folder *Imported from ssh
config* is made when first needed.

**Importing again** updates only host, port, user and key path, even if you renamed or moved the connection.

**Keys** stay files unless you tick *Store key in the vault* for a host. The master password is asked for only
after the import. What became of each key shows under its host. For an encrypted key, type its passphrase there
and press *Store key* (or Enter); a wrong one can be tried again. A key that cannot be stored does not stop the
others. A key file on a network share (`\\server\share\...`) is refused, so that a configuration cannot make
rCommander open a share.

**Safety.** A file that contains key material, or an include that points to a key file, stops the whole import.
The report shows only option names and line numbers of your file.

## Import from Total Commander

**The files.** `wincmd.ini` is looked for in `%APPDATA%\GHISLER`, then where Total Commander's registry entry
says; `wcx_ftp.ini` where `wincmd.ini` names it, or beside it. You can also type a path. They may be UTF-16,
UTF-8 or ANSI, at most 1 MiB each.

**The preview** shows each entry as *New*, *Already there*, *Changed*, *Folder missing* or *Not imported*, with
the reason.

| What | How it is taken over |
| --- | --- |
| Hotlist | Folders and submenus, into a hotlist folder *Imported from Total Commander*. Not: programs, Total Commander commands, servers, plugin folders |
| Tabs | Added to the open ones, or in their place (*Replace the open tabs*). Locked tabs stay locked, and names you gave tabs come along. One whose folder is missing comes only when you tick it |
| Connections | Into the folder *Imported from Total Commander*, with their own folders below it (a `\|` in a name separates them). `sftp://` means SSH, `ftps://` FTPS (implicit TLS on port 990), `ftp://` or none FTP |
| Font | The file list font (*Configuration → Display → Fonts*, for all resolutions). 10 points there are size 13 here |
| User commands, Start menu | From `usercmd.ini` and `wincmd.ini`, see [User commands](commands#importing-from-total-commander) |
| Button bars | With [an import of their own](button-bar#importing-total-commanders-bars) |
| Keys, other settings | Not imported |

**Passwords** go straight into the vault. Total Commander only scrambles them; that is not encryption.
rCommander never shows or logs them. One protected by Total Commander's master password cannot be read: enter it
again in its connection.

**Colours** (*Configuration → Color*) go into your [themes](themes) *Custom (light)* and *Custom
(dark)*, which are then chosen for their mode. The normal look goes to the light one, the dark mode to the dark
one. Taken over are text, background, second background, cursor, cursor text and marked names. A colour left at
its default, or a cursor that follows the theme, stays as it is in rCommander. An inverted cursor or selection
is listed as not imported.

**Colours by file type** (*Define colors by file type*) are added after yours. A rule for the same mask replaces
yours where it stands. At most 64 rules fit. Rules on a saved search filter are not imported.

**Paths.** Only the variables Total Commander itself uses are filled in (`%COMMANDER_PATH%`, `%APPDATA%`,
`%USERPROFILE%`, `%ProgramFiles%` and the like). So a file cannot pull other values from your computer. Any
other name, or one that is not set, stays as written. One set to nothing becomes nothing. A `%` that opens no
name (`C:\100% done`) is plain text. `\\?\C:\x` is taken as `C:\x`, and `\\?\UNC\server\share` as
`\\server\share`.

## Import from Remote Desktop Manager

- **The file** is read as XML, at most 16 MiB, and never changed. You can also type its path.
- **SSH connections** come from SSH shells, PuTTY's SSH sessions, SFTP and SCP entries, with host, port, user
  and key file path. A key path on a network share or with RDM's variables is not taken; the connection then
  asks for a password.
- **They go into the folder** *Imported from Remote Desktop Manager*, with RDM's folders below it.
- **FTP and FTPS entries** are *Not imported*: *Not supported yet: FTP and FTPS entries will follow.*
- **RDP, VNC, web, database and other entries** are *Not imported*, with the reason. RDM's folder entries have
  no row. Its credential entries are not taken over yet.
- **The preview** shows each entry as *New*, *Update*, *Already imported* or *Not imported*, with its folder,
  kind, host, user and port. *Password not imported* marks entries that have a password in RDM; RDM stores it in
  a form of its own.
- **Importing again,** also from a later export, adds nothing twice. Entries are known by RDM's own ID. Only
  host, port, user and key path are updated.

## Inventories in detail

- **Preview** lists what would be new, changed, unchanged, no longer in the inventory or left out. It changes
  nothing. If you have not seen it yet, the first **Sync** shows it; click **Sync** again.
- **Later syncs** run by themselves. *Inventory sync every (minutes)* (**Settings > Transfers > Servers**) sets
  how often; 0 means only when you ask.
- **A server that left the inventory** is counted, never deleted.
- **What a sync overwrites:** the connection's name, address, port and folder. Some
  [new addresses](#new-addresses-from-an-inventory) wait for you first. If you rename or move one, the next
  sync undoes it.
- **What stays yours:** a connection's credentials, login script and drive-bar mark. After the first sync, also
  its user, protocol, note and tags.
- **What is left out and counted:** a host with a broken name, address or folder, and a machine without an
  address.
- **Limit:** an inventory that lists more than 10,000 hosts is refused, and nothing is changed.
- **The API token** is stored in the vault and sent only to the inventory's address. The plugin never sees it. A
  new address or plugin removes it.
- **Certificates:** a certificate the system does not trust, such as a Proxmox node's own, becomes the
  [certificate question](#certificate-questions), never an unchecked connection.
- **Your own plugin:** `rcommander plugin new --type inventory` starts one, see
  [Plugin development](plugin-development).

### New addresses from an inventory

- The automatic sync updates the name and folder of every server. Only the address of a connection with stored
  secrets waits, and that of a jump host on its way.
- You also find **Take over** under the form of the connection. Save or drop your changes there first.
- The list shows up to 50 servers. More follow when these are done.
- If the address changed again in the meantime, the connection stays as it is. The list then shows the newer one.
- Open terminals and running transfers go on with the old server until they end. New ones use the new address.
- The entry disappears when the inventory names the old address again or the server leaves it, and when you change
  the address yourself.
- **Sync** in this window takes over all addresses at once. **Preview** shows first which ones change.

## Plugin connections in detail

- **The address** may be `http://` only for a server on this computer.
- **The credentials** go into the vault. Afterwards the form says only that one is stored. An empty field
  changes nothing, **Remove** deletes a stored one. The plugin never sees them: rCommander adds them to its
  requests.
- **A plugin signed by another key than before** loses the approval and the stored credentials, as with another
  address.
- **Another name or folder** leaves the approval and the credentials as they are.
- **A new version of the plugin** keeps the approval. The connection asks for it again if that version puts a credential
  into its requests that was only used to sign them before. The same holds after *Roll back*. The stored credentials
  stay.
- **In the drive bar** a connection at the top level always has a button. One in a folder has it while a tab
  shows it. The path bar shows the connection by its name.
- **The tree says why a connection is not ready:** a missing or switched-off plugin, an address not allowed yet,
  or missing credentials.
- **When you quit,** running transfers are stopped. The plugin gets a few seconds to clean up at the server.

## What an AI assistant can do

An assistant works through the MCP server. What it can do, and what stays yours, is under
[MCP server](mcp#what-an-assistant-may-do) and its [Security](mcp#security). For connections, also:

- A password manager's entry or a shared credential counts as a stored secret. Only you change the server, port,
  kind, user, jump host or proxy of such a connection.
- The same goes for every jump host on the way to such a connection.
- When an assistant syncs an inventory, a new address for such a connection [waits for you](#new-addresses-from-an-inventory).
- Only you take a shared credential, or a login script that sends a secret, off a connection.
- If the way leads through a proxy, only you change the jump host and proxy, even without a stored secret.
- It may add, rename and delete proxies; a new address asks you first. The address of a stored proxy and its password
  change only in the window.
- Of a key's certificate it sees key ID, serial number, user names, validity and the CA's fingerprint, never the
  text.
- A login over plain FTP is refused until you agree: *Allow it in rCommander first*. The question waits in the
  window.
- Your yes to reading files as root also ends when you switch *Files as root* off. A tab in the background needs
  it too.
- It is never asked for a login script's missing password. The terminal opens, and the script stops with the
  reason.
- Its imports store no keys and bring no port forwards, user commands or Start menu.
