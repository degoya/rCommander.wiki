# MCP server

With the MCP server, an AI assistant such as Claude Code can work in rCommander. It lists folders, moves
the panels, copies, packs or renames files, and runs commands on a server.

MCP is the [Model Context Protocol](https://modelcontextprotocol.io), a common way to give assistants
tools. rCommander asks you before anything is deleted, overwritten or started. Its windows call the assistant an
*agent*.

## Your data and the AI provider

**Whatever an assistant reads goes to the provider of its AI client.** That includes file names, file
contents and terminal screens. The provider may process them in another country.

You choose the assistant and set [what it may read](#what-an-assistant-may-do). You or your organisation are
responsible for this processing.

rCommander itself contains no AI system, only tools. The transparency duties of the EU AI Act
(Art. 50) therefore fall on the provider of the AI system you connect.

## Connect an assistant in four steps

The steps show Claude Code. Other MCP clients start the same program with `mcp` after it.

1. Look at **Settings > MCP server > Server**. **MCP server on** must be switched on.
2. Run the command for [Windows](#claude-code-on-windows) or [WSL](#claude-code-in-wsl) below. Use your own
   path to the program.
3. Run `claude mcp list`. It should show rcommander as connected.
4. Ask something, for example "list the folder in the left rCommander panel".

### Claude Code on Windows

```powershell
claude mcp add rcommander -- "C:\Tools\rCommander\rcommander.exe" mcp
```

### Claude Code in WSL

Use the Windows program. This works even where WSL2 cannot reach Windows' `127.0.0.1` (NAT mode).

```bash
claude mcp add rcommander -- /mnt/c/Tools/rCommander/rcommander.exe mcp
```

### Two ways to connect

| Way | Address | Good to know |
| --- | --- | --- |
| **stdio** | `rcommander.exe mcp` | The assistant starts it |
| **HTTP** | `http://127.0.0.1:<port>/mcp` | Needs the open window and the access token |

With **stdio**, the calls go to your open window. If rCommander is not running, the assistant works without
a window. Both panels then start in the current folder, and [nobody can be asked](#without-a-window).

When you close rCommander, the stdio connection ends a few seconds later. A call that fails ends it at once.
Start rCommander again, then reconnect: in Claude Code, restart the server.

For **HTTP**, the status bar shows the address. The token is in the [settings](#port-token-and-the-instance-file):

```powershell
claude mcp add --transport http rcommander http://127.0.0.1:<port>/mcp --header "Authorization: Bearer <token>"
```

### Port, token and the instance file

The access token is the password for HTTP. rCommander makes it once. Under **Settings > MCP server >
Server** you can:

- switch the server on or off
- set the **Port**
- copy the token, or make a new one
- choose **New token at every start**

While the server is off, no assistant gets in, over HTTP or stdio.

Each change works at once. A new port or token
restarts the server, and the old token stops working. An HTTP client then needs the new token.
`rcommander mcp` finds it by itself.

If the server cannot start, rCommander keeps running and the status bar says why. How the token and the
instance file are stored is in the [tool reference](mcp-tools#token-and-instance-file).

## What an assistant may do

Every tool belongs to one of four kinds. You set the right for each kind under **Settings > MCP server >
Approvals > Rights of the tools**.

| Kind | What belongs to it | At first |
| --- | --- | --- |
| **Read** | Looks at things and moves the panels. Changes no file | Allowed |
| **Write** | Copies, moves, packs, renames, saves | Allowed |
| **Delete, overwrite, read screens** | Also reads what a terminal shows | Ask |
| **Run programs** | Opens files, starts shells, types into them, runs commands on a server | Ask |

- **Allowed** runs the tool without a question.
- **Ask** shows you [a question](#the-question-in-the-window) first.
- **Denied** refuses the tool. The assistant does not even see it in its list.

The last two kinds always ask, even if you set them to *Allowed*. A call can also be stricter than its tool: a
copy that overwrites counts as *Delete, overwrite*.

Some calls ask although writing is allowed, see [Security](#security).

To keep an assistant near your work, switch on **Ask before reading or writing outside the panels'
folders** on the same tab. It then asks for everything on this computer outside the two folders you see. rCommander
follows `..` and links to where they really lead.

### GUI only

Some decisions are yours alone. There is no tool for them:

- **Vault:** create, unlock or remove it, and change its master password.
- **Secrets:** store or remove a password, key or passphrase, or copy a connection with its secrets. Also type an
  archive's password.
- **Secret sources:** link a secret to a source, set its address and access, or give the reason for a
  checkout.
- **Trust:** answer a question about a host key or FTPS certificate. Also replace, forget or import one, or
  lift a revocation.
- **Connections:** quick connections (<kbd>Ctrl</kbd>+<kbd>N</kbd>), key sign-in, switching on files as root, and plugin
  connections.
  Also the passwords from a Total Commander import.
- **Server inventories:** set one up or remove it, or take over a new address that waits.
- **Port forwards and network drives:** add, change or start a forward, and map a drive.
- **Login scripts:** store a secret for one, and write the steps that send it.
- **Edited server files:** upload or discard them.
- **Virus check:** switch it on or off, change its settings, test the scanner and save a report.
- **Database:** back up to a place you choose, restore a backup, export or import settings.
- **Programs:** install, switch or remove plugins, install updates, and make a copy portable.
- **Your setup:** change keys, internal associations, own commands, Start menu entries, button bars and own
  themes.
- **The assistant's own questions:** only you answer them.

## The question in the window

When a tool has to ask, the call waits and the question comes to the front. It shows:

- the tool, its kind and its arguments, with secrets masked
- the panel it works on, with the folder, the selection and the entry under the cursor
- the server it concerns, with user, address and jump hosts
- names instead of numbers, such as the login script it deletes or the program a button starts
- for a terminal, its panel, its shell and the server

**What you see is what runs.** If the assistant changes the selection while you read, the call still takes
the entries you saw. If the panel shows another folder by then, nothing is done. The same holds if the server, the
connection or the entry was changed meanwhile.

| Button | What it means |
| --- | --- |
| **Allow** | This one call |
| **Allow for this session** | The same tool does not ask again while the assistant stays connected |
| **Allow here for 30 min** | Commands in one place, [see below](#allow-for-a-while) |
| **Deny** (<kbd>Esc</kbd>) | Nothing is done |

Without an answer, the call is declined after two minutes. The status bar counts the questions that wait.

With the keyboard, <kbd>Tab</kbd> goes from **Deny** to the other buttons. <kbd>Enter</kbd> or
<kbd>Space</kbd> presses them. In the first second only <kbd>Esc</kbd> works, so a key you were just typing
decides nothing. Each new question waits again.

The question hides nothing. rCommander refuses these calls instead of asking:

- a call with more than 32 arguments
- a call with a value longer than 1,000 characters
- a running or deleting call with something that looks like a password, cookie, token or login in an address

For a workspace, the question shows its name, its tabs and the terminal it opens. If the
workspace changes while you read, nothing is done. If its tabs do not fit in the question, only you can open
it.

### Allow for a while

**Allow for this session** is offered for writing tools and for reading one terminal's screen. For a copy
onto a server or a new host, it holds for that server only. Each later call takes the panels as they are when
it comes. If a panel changes its folder before the call runs, nothing is done.

**Allow here for 30 min** is offered for typing into a terminal and for running commands on a server. The
assistant may then run **any** command there without asking. Another terminal, another server or a new session
asks again. So does every other tool that runs something. Deleting and overwriting ask every time.

The time is **Minutes an executing call stays allowed** on the **Approvals** tab. With 0 it is never offered.

**To take everything back**, click *MCP: … allowed without asking* in the status bar. You can also choose
**Revoke what MCP may do without asking** in the command palette
(<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd>).

## Confirmation codes and the policy

### Without a window

If rCommander is not running, nobody can answer. Every tool that asks is refused.

> **Allow confirmation codes without a window** changes that. Nothing then proves that you saw the question.

The switch is on the **Approvals** tab. With it on, the tool answers with a question
and a code, and does nothing yet. The assistant should ask you and may call again with the code only if you
agree.

A code is random and works once, for ten minutes. It counts only for that tool, that session and exactly that
call. It is fixed to the entries the first call found, and the answer names them. If the panel shows another
folder by then, nothing is done. If what the question named was changed, you are asked anew. While the window runs,
codes count for nothing.

## Security

These rules hold whatever rights you set.

- **This computer only.** The HTTP server listens on `127.0.0.1`. It refuses requests without the token,
  from a web page, or to a foreign host name.
- **An assistant cannot widen its rights.** It cannot change the settings of the MCP server, the vault,
  plugins and updates. The same holds for every setting marked *Protected* in [Settings](settings), such as
  **Ask before a password goes over plain FTP**.
- **Clipboard and start are yours.** An assistant cannot change the terminal's clipboard and picture
  switches. A server could otherwise put a command into your clipboard, or receive a pasted picture unasked.
  It also cannot choose the workspace of the next start, which could open terminals.
- **Nothing unlocks the vault.** A tool that uses a secret does not keep it open longer either.
- **No secret leaves.** Tools for connections neither take nor return secrets. Every answer is masked:
  passwords in any spelling, and word for word the secrets from your unlocked vault. A private key
  becomes `[private key redacted]`. This covers file text, terminal screens and
  command output. An answer that cannot be checked is not sent. The error log is masked before it is stored.
- **A stored secret stays with its server.** Only you change the host, port, kind, user, jump host or proxy of such
  a connection, or of a jump host on its way. A way through a proxy is always yours to change.
- **A changed connection asks again.** A new server, port, user or key takes back its *Allow here for
  30 min*, whoever made the change.
- **Trust is yours.** The questions about [host keys](connections#host-keys) and FTPS certificates appear
  in the window only. For a changed key you see both fingerprints.
- **Files as root ask you.** Reading them asks once per connection, until rCommander closes. Writing asks
  every time. Without a window, both are refused.
- **Quick connections are out of reach.** An assistant can neither use nor log in over them.
- **No network shares.** A path such as `\\server\share` is refused. That also holds for file names, names
  from a mask, and workspaces the assistant saves. rCommander does not contact that server, so Windows never
  signs in there. WSL shares and network drives you mapped are allowed. Workspaces you save yourself may be on any
  share.
- **Letting a log keep less asks first.** So does deleting a rename preset or a saved filter.

### Before data goes to a server

Two kinds of call ask you even where writing is allowed.

- **Saving a connection to a new host and port.** This includes imports from an SSH config, Total Commander
  or Remote Desktop Manager. The question names the new servers.
- **Writing into a folder on a server or a portable device.** This covers copying, moving, packing,
  unpacking and synchronizing. It also covers adding to an archive there, and a file's comment. Splitting,
  combining or merging asks if the file is not already on that server. The question names the server and, for
  copies, the number of entries. A plugin's storage counts as a server. Loading a saved transfer list that writes to
  servers asks too, and names all of them.

rCommander connects to nothing to find this out. Copies between local folders, or from a server to this
computer, run as usual.

## Protected files

Some files never leave through MCP, whatever rights you set. They are not read, copied, moved, compared,
hashed or checked for viruses. A folder that holds one is not copied or moved either.

- **rCommander's own data:** the database with its `-wal` and `-shm` files, the instance file and
  everything in the backup folder. Any copy of the database counts too, known by its name and its contents.
- **Keys:** everything in a `.ssh` folder except `*.pub`, `known_hosts` and `config`. Also GnuPG key rings,
  and private keys and key stores such as `.pem`, `.key`, `.ppk`, `.p12` and `.pfx`.
- **Files with passwords or tokens**, for example:
  - `.env`, `.netrc` and `.git-credentials`
  - the stored passwords of FileZilla, WinSCP and Total Commander, and exports of Remote Desktop Manager
  - cloud and container logins, and everything in the gcloud, Azure, keyring and `pass` folders
  - the tokens of npm, PyPI, Cargo, gh, Vault, Terraform and rclone
  - the histories of shells and database clients
  - the passwords and signed-in sessions of browsers (Firefox's `cookies.sqlite` and
    `webappsstore.sqlite`, Chromium's `Cookies` and `Local State`)

rCommander follows links to the real file and ignores upper and lower case. Trailing dots, spaces and stream
names do not help either.

The files a command finds by itself are checked too. A content search skips protected files and counts them
as skipped. A folder comparison looks only at their size and time. A running job checks every file again right
before it opens it, also one from a saved queue list.

A folder listing still shows their names. You can open them yourself in the window.

### Protected places

No tool writes into places from which something could start by itself. Such a call is refused without a
question:

- rCommander's data and backup folder, and any file named like its database or instance file
- the folder of rCommander's program, and the folders of an update
- a file or folder named `rcommander.portable`, the mark of a [portable copy](installation)
- a `.ssh` folder
- autostart folders, and on macOS `Library/LaunchAgents` and `Library/LaunchDaemons`, yours and the system's
- the programs Windows installs for you (`%LOCALAPPDATA%\Programs`)
- the start-up files of shells, such as `.bashrc`, `.profile`, `.bash_logout`, `profile.ps1`,
  `fish/config.fish`, and fish's `conf.d` and `functions`
- Git's hooks and configuration: `.git/hooks/`, `.git/config`, `.git/config.worktree`, `~/.gitconfig`,
  `~/.config/git/config`
- Git's linked repositories: `.git/modules`, `.git/worktrees`, `.git/commondir`, and a `.git` that is a file
- systemd user units in `~/.config/systemd/user/`
- `.vscode/tasks.json` and `.vscode/settings.json`
- Cargo's configuration
- `~/.local/bin` and desktop launchers
- the environment of your session: `environment.d`, `.pam_environment` and the X session files

Also:

- **Every target counts.** Copying, unpacking, combining, splitting, linking, renaming and synchronizing are
  checked for each place they would write. That includes folders from an archive and links below the target.
- **Jobs check again** right before they write or rename an entry. A refused entry is listed.
- **Nothing is moved or renamed away** from these places. The folder above rCommander's program or data
  folder stays, too.
- **A folder that holds such a place** cannot be moved, for example one with `.ssh` or a Git repository in
  it. It can be renamed, unless the new name would make its content protected. The same holds for undoing a
  rename.
- **Linked worktrees and submodules** hold a `.git` file, so no tool copies them. Copy them in the window.
- **A symbolic link or junction** is judged by its name, wherever it leads. None is made under a protected name; you can do
  that in the window.
- **Deleting always asks**, and the question names the entries and their server.
- **Copying from these places** follows the rules for protected files.
- **A planted restore file is never used.** rCommander restores only the file that the window prepared.

## The call log

**Settings > MCP server > Log > Calls of the agents** lists every tool call and what rCommander decided:

| Decision | What it means |
| --- | --- |
| *allowed* | Your rights let it run |
| *asked* | A confirmation code was handed out |
| *confirmed* | You said yes, now or for the session, or a code was used |
| *declined* | You said no, the time ran out, or nobody could be asked |
| *denied* | Your rights forbid it |
| *refused* | Stopped before the rights, for example because of a secret or a network path |
| *unknown tool* | There is no such tool |

Each row also has the time, session, tool, kind and answer code. Arguments are masked
and cut to 2 KiB. Answers and confirmation codes are never kept.

Choose a session to see only its calls. **Refresh** reads the list again, **Clear** empties it. The log keeps
at most 10,000 calls from the last 30 days. With **Record the agents' calls** off, nothing is recorded. No
tool can read, clear or switch off the log.

## The tools

Names, kinds and limits are in the [tool reference](mcp-tools).

### Panels

[Open folders, select, sort, filter and change the view](mcp-tools#panels)

### Tabs, history and hotlist

[Use tabs, the folder history and the hotlist](mcp-tools#tabs-history-and-hotlist)

### Workspaces

Save, change and open [workspaces](workspaces). [Tools](mcp-tools#workspaces)

### Drives

[List drives and servers, show one in a panel, disconnect a network drive](mcp-tools#drives)

### Files

[Search, read, compare, split, synchronize and rename files](mcp-tools#files)

While you have the [virus check](virus-check#ai-assistants) switched on, an assistant can also
[check files on this computer for viruses](mcp-tools#virus-check) with `files_scan`.

### Archives

[List, test, pack, unpack and change archives](mcp-tools#archives). No tool takes a password.

### WSL

[List the installed distributions](mcp-tools#wsl)

### Terminals

[Start a shell, type into it and read its screen](mcp-tools#terminals)

### Operations queue

[Copy, move and delete, and steer the queue](mcp-tools#operations-queue)

### Connections

[Keep the connection tree, without its secrets](mcp-tools#connections).
More on secrets and questions: [What an AI assistant can do](connections-details#what-an-ai-assistant-can-do)

### SSH sessions

[Connect, test, and run one command on a server](mcp-tools#ssh-sessions)

### Port forwards

[List, stop and delete forwards](mcp-tools#port-forwards)

### Server files being edited

[See which files you edit, never their content](mcp-tools#server-files-being-edited)

### Login scripts

[Keep scripts that type after an SSH login](mcp-tools#login-scripts)

### Host keys

[Read the trusted and revoked keys](mcp-tools#host-keys)

### FTPS certificates

[Read the certificates you trusted](mcp-tools#ftps-certificates)

### Vault

[See whether the vault is locked, and lock it](mcp-tools#vault)

### Secret sources

[Find a password manager's entry, never its secret](mcp-tools#secret-sources)

### Column sets

[Keep your own column sets](mcp-tools#column-sets)

### User commands, Start menu and button bars

[List and run what you set up](mcp-tools#user-commands-start-menu-and-button-bars)

### Settings and database

[Read settings, change unprotected ones, make a backup](mcp-tools#settings-and-database)

### Diagnostics

[Read or clear the error log and set its limits](mcp-tools#diagnostics)

### Keys, themes, plugins and updates

[Read keys and plugins, choose a theme, check for an update](mcp-tools#keys-themes-plugins-and-updates)

### Code Mode

Run a short program that calls many reading tools. Off at first.
[Code Mode](mcp-tools#code-mode)

## Which commands have a tool

See [the list](mcp-tools#which-commands-have-a-tool).
