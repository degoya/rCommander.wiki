# Connections

A connection lets you work with the files on a server as if they were on your own computer. You set a server up
once and then open it with a click. There are two kinds:

- **SSH** is the usual way into a Linux server. It is encrypted and gives you the server's files (over SFTP) and
  a terminal.
- **FTP and FTPS** are common for web space and network storage. You get files only. FTPS is encrypted, plain
  FTP is not.

rCommander does not show remote desktops, so there is no RDP or VNC.

## Create and open a connection

You need the server's address, your user name and your password. Your provider or administrator has them.

1. Press **Ctrl+F**, or choose **Net > Connections...**, and click **New connection**.
2. Fill in *Name* (any name you like), *Host* (the server's address) and *User*. Leave *Protocol* on *SSH*
   unless you were told to use FTP or FTPS. The usual *Port* is already filled in.
3. Under *Log in with*, choose *Password* and type it. Click **Save**. The first time, you also choose a
   [master password](#passwords-keys-and-the-master-password). **Remember it well: it cannot be recovered.**
4. Click **Open in panel**. For an FTP server, double-click it in the list on the left.

The server's files appear in the active panel, the one you used last.

**The first time you open an SSH server**, rCommander asks whether you trust it. Compare the *Fingerprint*, a
short code that identifies the server, with the one from your provider or administrator. If they match, choose
**Trust and save** and open the connection again. See [Host keys](#host-keys).

**If it does not work**, click **Test connection** in the form, or see
[When a connection fails](#when-a-connection-fails).

![The connection manager over the panels: the demo connections Web server and Build machine over SSH, Backup storage over FTPS and Public mirror over anonymous FTP, the selected one's host, port and user in the form beside the list](images/screenshots/connection-manager.png)

Limits, rare cases and every field are in [Connections in detail](connections-details).

## Opening a server

An open server behaves like a local drive: you browse, copy, rename and delete as usual. See
[Server panels](panels#server-panels). There are three ways to open one:

- **From the connection manager:** **Enter** or a double click opens files or a terminal, as *Opens as* in the
  form says. For SSH there are also the buttons **Open in panel** and **Terminal** (Shift+Enter).
- **From the drive bar**, the row of drive buttons: click the server's button. The drive menu (Alt+F1, Alt+F2)
  lists every server, and so does the favorites column.
  [Which servers have a button](connections-details#servers-in-the-drive-bar)
- **By typing:** click the free space in the path bar and enter `sftp://<connection name>/<path>`. For FTP
  servers use `ftp://` or `ftps://`.

The server opens in its *Start folder*. If that is empty, you see your home folder, or with FTP the folder where
the login starts. Later it opens in the folder the panel last showed there.

**To disconnect**, press **Ctrl+Shift+F** in the file list. The panel goes back to a local folder. The next time
you use the server, rCommander logs in again.

### Quick connection

For an SSH server you need only once, press **Ctrl+N**. Fill in *Host*, *Port (22)* and *User*, then a
*Password* or a *Private key file* with its *Key passphrase*. **Connect** shows the server's home folder in the
active panel. **Esc** closes the dialog and ends an attempt under way.

**Nothing is saved**, and the password is never written to a log. The connection ends when you disconnect or
close rCommander. While it is open, it has a button in the drive bar.

To keep it, tick **Save as connection** and give it a *Name*. Its password is then stored, so you are asked for
the master password.

## The connection manager

**Ctrl+F** opens it. On the left is a tree of folders and connections, for example *Customers / Acme / web-01*.
On the right is the form of the selected one. The manager is a window of its own, so you can leave it open while
you work in the panels. **Escape** closes it.

> **Deleting a folder deletes everything in it**, stored passwords and keys included. rCommander asks first.

- **Find a server:** just type. The letters go into *Filter by name or host*.
- **New connection:** Insert. **New folder:** F7.
- **Copy a connection:** **Duplicate** (Shift+F5). The copy has the stored passwords too.
- **Move:** drag it, or use Ctrl+X and Ctrl+V.
- **Rename:** F2. **Delete:** F8 or Del.
- **Show it in the drive bar, or not:** Space, or the star above the tree.

More: [every key](connections-details#keys-in-the-connection-manager),
[every field](connections-details#the-form-field-by-field) and
[colours for a server](connections-details#colours-for-a-connection).

## Transfers

Copy with **F5** and move with **F6**, as between local folders. You can also copy between two servers: open
them in the two panels. SFTP and FTP mix freely.

**Within one SSH server** the server copies large files itself, if it can. That is quick even on a slow line. You
need to do nothing. More: [Copies within one server](connections-details#copies-within-one-server).

Transfers run in the background. A file has a temporary name ending in `.rcpart` until it is complete. A move
checks the size before it removes the source.

**When the connection breaks**, rCommander tries again after 5, 10 and 20 seconds. It goes on where it stopped,
if it can. If that fails, the job waits in the [queue](panels#queue-window) as *Interrupted - resume or cancel*.
It stays there even when you quit, and a notice reminds you at the next start.
A file copied out of an archive on a server starts again from its beginning.
**Cancel removes the part already copied.**

rCommander can have copied files [checked for viruses](virus-check#check-by-itself-after-unpacking-or-copying). This is off at
first.

More: [Transfers in detail](connections-details#transfers-in-detail).

### Limit the speed

A large transfer can slow down everything else on your line. One speed limit for all servers together prevents that.

1. Press **Ctrl+Shift+Q** to open the queue window.
2. Click **Speed limit (KiB/s)**.
3. Type the limit, for example 512, and press **Enter**. Type 0 to remove it.

The limit takes effect at once, also for running transfers. You also find it under **Settings > Transfers > Queue**.
Copies on this computer are never slowed, nor are copies a server makes itself. More:
[What the speed limit counts](connections-details#what-the-speed-limit-counts).

## Editing files on a server

1. Press **F4** on the file. rCommander fetches a copy into a folder only you can read, and your editor opens
   it.
2. Edit and save as usual.
3. rCommander asks *Upload the change?* Choose **Upload** or **Not now**. Tick *Upload changes without asking*
   to stop the question.

Shift+F4, Enter and F3 with an external viewer work the same way.

The status bar shows *Server files open: n*. Click it to see them all. If you quit with changes not yet
uploaded, rCommander names them and keeps the copies. The next start offers *Upload*, *Discard* or *Later* for
each.

What happens when someone else changed the file:
[Editing in detail](connections-details#editing-in-detail).

## Running a command

To run one command on an SSH server without a terminal:

1. Click **Run command...** in the connection manager. Or type the command into the
   [command line](panels#command-line) while the active panel shows the server.
2. Click **Run**. You see the *Output*, the *Errors* and the *Exit code*.

A command is stopped after 60 seconds; **Cancel** stops it earlier. It cannot ask you anything, so a `sudo` that
wants a password does not work here. Use the [SSH terminal](terminal#ssh-terminals) for that.
[Limits](connections-details#run-command-in-detail)

## Passwords, keys and the master password

rCommander can store a connection's **password**, its **private key** and the key's **passphrase**. A private
key is a file that logs you in instead of a password. The passphrase protects that file.

They are stored encrypted, in a part of the database called the **vault**. The **master password** opens it.

> **There is no recovery.** Without the master password, the stored passwords and keys are lost. Your
> connections and everything else stay.

- **You choose it** when you store your first password, key or passphrase. It needs at least 8 characters.
- **You are asked for it** (*Unlock the vault*) only when you store something or a connection needs it, never at
  the start. Cancelling stops only that one action.
- **The vault locks itself** after 15 minutes without use, after 8 hours at the latest, and when Windows locks
  or goes to sleep. You can change this under **Settings > Vault**.
- **If you store nothing**, because your keys are in an agent, for example, you never need one.

A stored password is never shown again. The field says *Stored - type to replace it*. *Remove the stored
password* deletes it; keys and passphrases have the same button.

**To log in with a key**, choose *Private key* under *Log in with* and pick the file with **Browse...**. The
connection then uses the file where it is. Tick *Store the key file in the vault when saving* to keep the key in
rCommander instead. One [backup](backup) then holds your connections, passwords and keys.

More: [changing the master password, key formats, encryption](connections-details#the-vault) and
[one-time codes from your phone](connections-details#one-time-codes).

### Set up key sign-in

rCommander can enter a key on an SSH server for you. Afterwards the connection signs in without the password.

1. Select a stored SSH connection in the connection manager.
2. Click **Set up key sign-in...** below its form.
3. Check the server and the line in the question.
4. Click **Add line**.

rCommander adds this one line to `~/.ssh/authorized_keys` on the server and changes nothing else there. Then it
signs in with the key alone. Only if that works does the connection use the key. A stored password stays stored.

If rCommander may not write the file safely, it shows the line for you to copy. More:
[Key sign-in in detail](connections-details#key-sign-in-in-detail).

### Shared credentials

If many servers use the same account, store it once:

1. Click **New credential** under the tree and fill in *Name*, *User* and *Password* or key. Save it.
2. In each connection's form, choose it under **Credential** instead of *Its own*.

When the password changes, you change it in one place. More:
[Shared credentials in detail](connections-details#shared-credentials-in-detail).

### A secret from a password manager

With a plugin for your password manager, a connection can take its password, key or
passphrase from there. See [Plugins](plugins).

1. Under the connection's form, find **Secret source** and choose the password manager.
2. Type part of a title, user or address and press **Search**.
3. Click the entry. It applies at once, without saving.

rCommander fetches the secret every time you connect and never stores it. More:
[Secrets from a password manager](connections-details#secrets-from-a-password-manager).

### Secret sources with an address

Some sources are servers of their own and need an address first. See
[how to set one up](connections-details#secret-sources-with-an-address).

### A password from the Windows Credential Manager

On Windows, **Secret source** also offers the
[Windows Credential Manager](connections-details#windows-credential-manager), without a plugin.

## SSH connections

A panel and a terminal on the same server share one login. How rCommander logs in and keeps the session is in
[Sessions and logging in](connections-details#sessions-and-logging-in).

### OpenSSH certificates

Some companies sign their users' keys. rCommander uses such a certificate by itself when it lies beside the key.
See [OpenSSH certificates](connections-details#openssh-certificates).

### Files as root

You can log in as a normal user and still work with a server's files as root, the administrator account. The
server needs `sudo`, with a rule that lets your user run `sftp-server` as root.

> **Be careful: as root you can change or delete any file on the server.**

Switch on *Files as root (sudo)* in the connection's form. It is off by default. The tab then carries a small
red shield. To switch one tab back and forth, right-click it.

[More, and what the messages mean](connections-details#files-as-root-in-detail)

## ssh-agent and Pageant

An agent is a small program that holds your keys. If you use one, choose *SSH agent or Pageant* under *Log in
with*. rCommander then stores nothing.

- **Windows:** the OpenSSH agent and **Pageant** both work. To start the OpenSSH agent, run
  `Get-Service ssh-agent | Start-Service` in PowerShell. Then add your key with `ssh-add`.
- **Linux and macOS:** the agent named by the environment variable `SSH_AUTH_SOCK`.

If a server refuses you because too many keys were tried, see
[Keys from an agent](connections-details#keys-from-an-agent).

## Host keys

Every SSH server has a host key that proves its identity. The *fingerprint* is its short form. rCommander checks
the key before it sends any password or key of yours.

**A server you have not used before** opens *Unknown SSH host key*. Compare the fingerprint with the one the
administrator gave you. Then choose:

- **Trust and save:** you are not asked again.
- **Connect once:** only the next connection is allowed, within five minutes.
- **Cancel:** no connection.

After a yes, connect again.

> **A changed key** opens a red warning, *WARNING: the server's host key has changed*, and stops the connection.
> The server may have been reinstalled, or someone may be intercepting the connection. Replace the key (*Replace
> stored key...*) only if you know why it changed.

### Managing trusted keys and certificates

**Settings > Host keys** lists every SSH host key and TLS certificate you trusted. **Remove** makes rCommander
ask again at the next connection. **Import known_hosts** takes over the keys OpenSSH already trusts. More:
[Host keys in detail](connections-details#host-keys-in-detail).

## FTP and FTPS

Choose the *Protocol* your provider names:

| Protocol | Port | Encrypted |
| --- | --- | --- |
| *FTPS (explicit TLS)* | 21 | Yes |
| *FTPS (implicit TLS)* | 990 | Yes |
| *FTP (unencrypted)* | 21 | **No** |

You log in with a user and password, or anonymously.

> **Plain FTP sends your password and your files in clear: anyone on the way can read them.** Use FTPS where the
> server offers it.

rCommander therefore asks *Send the password unencrypted?* before it sends anything. Choose **Send this time**,
**Send until rCommander closes** (for this server) or **Cancel**. The status line reminds you while you are
connected.

More: [FTP in detail](connections-details#ftp-in-detail).

## FTPS certificates

An FTPS server proves its identity with a certificate. If your system trusts it, you notice nothing. Many
network storage devices, routers and small providers sign their own. Then rCommander asks you, before it sends a
password.

Compare the fingerprint in *Untrusted TLS certificate* with the one the administrator gave you. Choose
**Trust and save**, **Accept once** or **Cancel**. After a yes the connection opens right away.

> **A changed certificate** stops the connection: *WARNING: the server's certificate has changed*. Only if you
> know why it changed, remove the trusted one with **Forget** under the connection's form, and connect again.

More: [Certificate questions](connections-details#certificate-questions).

## Login scripts

A login script types for you after an SSH login. A common use is to become root with `sudo -i`:

1. Click **Login scripts...** in the connection manager.
2. Under *Start from a template*, choose *sudo -i with password*, then **Save**.
3. In the connection's form, choose the script under *Login script*.
4. If you log in with a key or an agent, type your sudo password into *Password (script/sudo)* below it.
5. Save the connection and open it with **Terminal**.

The script runs only in the terminal. For files, see [Files as root](#files-as-root). All steps and the test
run: [The script editor](connections-details#the-script-editor).

## Jump hosts

Some servers can be reached only through another server, often called a bastion. Set up both as SSH connections.
Then choose the bastion under **Jump host** in the form of the server behind it. More:
[Jump hosts in detail](connections-details#jump-hosts-in-detail).

## Through a proxy

Some networks let you out only through a proxy. rCommander can send SSH connections through a SOCKS5 or HTTP proxy.
You enter the proxy once, and many connections can use it.

**The proxy's own password travels to it unencrypted.** Do not use one there that you need elsewhere. Your SSH login
stays encrypted all the way to the server.

1. Press **Ctrl+F** and click **New proxy**.
2. Fill in *Name*, *Type*, *Host* and *Port*. Your administrator has them.
3. If the proxy asks for a login, enter *User* and *Password*. Click **Save**.
4. Open the form of your SSH connection, choose the proxy under **Proxy** and click **Save**.

Terminal, files and port forwards of this connection now use the proxy. If the proxy fails, the connection fails:
rCommander never tries the direct way instead. More: [Proxies in detail](connections-details#proxies-in-detail).

## Port forwards

A port forward makes a service on the server's network reachable on your own computer, as `ssh -L` does. For
example, a database there can answer at `127.0.0.1:15432` here.

> **Every program and every user of this computer can use a forwarded port**, and reach the target through it.

1. In the SSH connection's form, find *Port forwards* and click **Add forward**.
2. Under *Local*, enter the address and *Port* on your computer.
3. Under *Target*, enter the *Host as the server sees it* and its *Port*.
4. Click **Save forward**, then **Start**. **Stop** ends it.

Closing the connection or quitting rCommander stops its forwards **without a question**. More:
[Port forwards in detail](connections-details#port-forwards-in-detail).

## Import from `~/.ssh/config`

If you use OpenSSH, you can take over its list of servers:

1. Click **Import ssh config...** in the connection manager, then **Read**.
2. Tick the servers you want.
3. Choose a folder under *New connections go to*, then click **Import**.

Importing again adds nothing twice. What is read, and how to take keys along:
[Import from an ssh configuration](connections-details#import-from-an-ssh-configuration).

## Import from Total Commander

This takes over the directory hotlist, the folder tabs, the list colours and font, your user commands and Start
menu, and the FTP, FTPS and SFTP connections.

1. Choose **Settings > Import/Export > Import from Total Commander...**. Your `wincmd.ini` and `wcx_ftp.ini` are
   usually found by themselves. If not, pick them with **Browse...**.
2. Click **Read** and tick what you want.
3. To bring the passwords too, tick *Import the passwords*. rCommander then asks for your master password.
4. Click **Import**.

Importing again adds nothing twice. A user command of the same name is replaced; the preview marks it *Changed*,
and you can leave it out. Total Commander's files are never changed. More:
[Import from Total Commander](connections-details#import-from-total-commander).

## Import from Remote Desktop Manager

This takes over the SSH connections you keep in Devolutions Remote Desktop Manager (RDM).

1. In RDM, choose *File → Export → Export vault (.rdm)*. Export **without a master key**; a file protected with
   one is refused.
2. In the connection manager, click **Import RDM export...** and pick the file.
3. Click **Read**, tick what you want, then click **Import**.

**Passwords are not imported.** Type each one into its connection once. More:
[Import from Remote Desktop Manager](connections-details#import-from-remote-desktop-manager).

## Server inventories

If your company lists its servers in NetBox, Proxmox or another system, an inventory plugin can read that list.
rCommander then keeps a folder of connections up to date with it.

1. Install the plugin for your system under **Settings > Plugins > Installed**.
2. In the connection manager, click **Inventories**, then **New inventory**.
3. Enter a *Name*, the *Plugin*, the *Address* and the API token, a kind of password for programs. Save.
4. Click **Preview** to see what would change, then **Sync**.

A sync never deletes a connection, even if its server left the inventory.

**New addresses.** The automatic sync keeps the address of a connection with stored secrets, and of a jump host on
its way. The status bar tells you once that a new address waits.

1. Choose **Inventories** in the connection manager and pick the inventory.
2. Check the old and the new address of each server.
3. Click **Take over** beside a server, or **Take over all**.

More:
[Inventories in detail](connections-details#inventories-in-detail).

## Connections of a plugin

A connection plugin adds another kind of server, such as S3 storage. See
[Plugins](plugins#file-systems-and-connections-from-plugins).

1. Make a new connection and choose the plugin under **Connection to**.
2. Enter a name, a folder and the **address**, `https://...`. Do not put a user or password into it.
3. Fill in the plugin's fields and the credentials.
4. Read the address once more. Then tick **Allow the plugin to reach ... and nothing else**, and save.
5. Open it with **Enter**, a double click or **Open in panel**.

> **Another address removes the approval and the stored credentials**, so that they never go to a server you did
> not enter them for.

More: [Plugin connections in detail](connections-details#plugin-connections-in-detail).

## When a connection fails

**Test connection** in the form tries the connection as you saved it and says why it fails.

| Message | What it means |
| --- | --- |
| *The SSH server cannot be reached.* | Wrong host or port, or the network or a firewall is in the way |
| *The SSH server did not answer in time.* | Connecting or logging in took too long, or no files or terminal opened within 30 seconds |
| *The SSH server accepted none of the login methods tried.* | Check the user, password, key or agent |
| *The vault is locked. Unlock it in rCommander.* | Enter the master password |
| *This SSH server is not trusted yet.* | Answer the question, see [Host keys](#host-keys) |
| *This SSH server presented a host key different from the stored one.* | The server's key changed, see [Host keys](#host-keys) |
| *The proxy cannot be reached or did not answer in time.* | Check the proxy's host and port, see [Through a proxy](#through-a-proxy) |
| *The proxy refused the login.* | Check the user and password of the proxy |
| *The connection was lost.* | The next use connects again |
| *The SSH server does not offer SFTP.* | You can log in, but the server gives no access to files |

[More messages](connections-details#testing-a-connection)

## Related pages

- [Panels](panels) and [Terminal](terminal)
- [Backup and restore](backup)
- [MCP server](mcp): an AI assistant can use your connections, but never sees a password or key
