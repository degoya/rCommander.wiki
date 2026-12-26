# Terminal

A terminal is a window for typing commands. In rCommander it opens inside a panel, in the folder you are looking at.
One key switches between the files and the terminal, and your shell (the program that reads your commands) keeps
running meanwhile.

![The left panel shows files, the right one a PowerShell terminal in its own folder, with a bar for its sessions above it](images/screenshots/terminal.png)

## Open a terminal in three steps

1. Go to a folder in the panel and press **Ctrl+Ö**. On a US keyboard this is **Ctrl+;**, also
   wherever this page says Ctrl+Ö.
2. Type your commands. If you change the folder with `cd`, the panel remembers it.
3. Press the same key again. The files are back, in the folder the shell was in last.

> **Closing a tab ends its terminals without asking, and so does quitting rCommander.** What still runs in them
> normally [ends too](#when-a-terminal-closes).

## Switching

| German | US | What it does |
| --- | --- | --- |
| Ctrl+Ö or Ctrl+^ | Ctrl+; or Ctrl+\` | Switches between files and terminal |
| Ctrl+Shift+Ö or Ctrl+Shift+^ | Ctrl+Shift+; or Ctrl+Shift+\` | Opens another terminal and lets you choose the shell |
| Ctrl+Ä | Ctrl+' | Lays the terminal over both panels, and back |

The second row works from the file list only; in a terminal, click **+** in the bar above it. The keys belong to a place
on the keyboard, not to a letter. For other keyboards, see [Keys on other keyboards](#keys-on-other-keyboards).

- **The first time**, the key starts your [default shell](#shells). In a WSL folder it starts the shell of that Linux
  distribution. After that you return to the same running shell.
- **In a folder of another system**, a matching shell opens beside the first one. This happens, for example, when you
  go from `C:` to a WSL folder.
- **To choose a shell**, press **1** to **9**, or use the arrows and **Enter**. **Esc** cancels. If only one shell is
  installed, it starts at once. On a server panel you get a shell on that server.
- **Over both panels**, the terminal opens first if the panel shows files. The other panel is only hidden. It comes
  back when you switch to the files, close the last terminal or make the other panel active. After a restart you see
  two panels again.

## Inside the terminal

**Every key goes to the shell**, also Tab, the F keys and Ctrl+Tab. Programs such as `vim` and `htop` get the keys
they need. rCommander keeps only the key for the files, the key for both panels, **Ctrl+Shift+A** for the [list of
sessions](#terminals-in-folder-tabs), **Ctrl+Alt+V** for [pictures](#paste-a-screenshot) and **Ctrl+Shift+G** for the
[search](#find-text-in-the-output).

**Shift+Page Up**, **Shift+Page Down** and the mouse wheel scroll back through the output.

### Copy and paste

**Some text asks before it is pasted.** Each line break runs what comes before it. So with a line break the terminal
asks first, for example *Paste 3 lines?*. **Enter** pastes, **Esc** cancels. Control characters except Tab are asked
about too, because they act like keys such as Ctrl+C.

- **Select** with the mouse. A double-click selects a word, a triple-click a line.
- **Copy** with **Ctrl+C** or a right click. This also clears the selection.
- **Paste** with **Ctrl+V**. On Windows a right click pastes too when nothing is selected.
- **Stop a program** with **Ctrl+C** while nothing is selected.

**Ctrl+Shift+C** and **Ctrl+Shift+V** always copy and paste; on a Mac these are **Cmd+C** and **Cmd+V**. You can
switch each of the other ways off, or have text copied as soon as you select it. See [Settings](#settings).

### Find text in the output

1. Click into the terminal and press **Ctrl+Shift+G**. On a Mac **Cmd+F** works too.
2. Type the text. Every match is marked, and the current one has a frame.
3. Press **Enter** for the next match, **Shift+Enter** for the one before.
4. Press **Esc** to close the search. The keys go to the shell again.

The search covers the screen and the lines above it that the terminal still keeps. It also finds text that wraps into
the next line. It looks for exactly what you type, not for a pattern. Tick *Match case* to tell capital letters apart.

New output does not stop the search. The marks stay on their text. When the terminal drops its oldest lines, their
matches go too.

You can click into the terminal and work on while the bar is open. **Esc** then goes to the program. Click into the bar
first to close it with **Esc**, or use its **X**.

- **More than 10,000 matches**: the number ends in `+`. Only the newest 10,000 are counted.
- **Full-screen programs** such as `vim`: only what the program shows is searched.
- **Your search text** is not stored. It is gone when the bar closes.

The search is also in the menu **Commands**, as *Find in terminal...*. To give the key to your programs, turn off *Search
in a terminal's output* under **Settings > Terminal > Shell**. You can choose another key under **Settings >
Keyboard**. Choose one with a letter: a program would get an F key as well.

### Paste a screenshot

> **In an SSH terminal the picture is uploaded to `/tmp` on the server without asking.**

Press **Ctrl+Alt+V** to give a picture on the clipboard to a program such as Claude Code. rCommander saves it as a PNG
file and pastes the path of the file. This works on Windows only.

In other terminals the file goes into your temporary folder. In WSL you get its path under `/mnt`. The file is removed
when the terminal closes.

*Ctrl+Alt+V pastes an image as a file path* under **Settings > Terminal > Copy and paste** switches this off. The key then
pastes nothing, and the status line says so.

If there is no text on the clipboard, Ctrl+V goes to the program. Programs that can paste a picture themselves then do
so.

### Programs that use the mouse

Some programs take the mouse for themselves, such as `htop`, Midnight Commander, or tmux with `mouse on`. They get the
clicks and the wheel. **Hold Shift** to use the mouse for the terminal: to select, copy, paste or scroll back.

### Programs that copy by themselves

A program in a terminal can put text on your clipboard. The status line then says *Clipboard set by terminal ...*.
There are limits:

- No program can read the clipboard this way.
- The terminal must be visible in a panel. Copies from others are dropped.
- The text can have up to 1 MiB.
- **Programs on a server may not do it**, so that no server fills your clipboard unasked. To allow it, turn on
  *Programs on a server may copy to the clipboard*.

### Colours and font

The colours come from your [theme](themes) and change with it, also in open terminals. A [WSL
distribution](themes#a-theme-per-wsl-distribution) and a [connection](themes#a-theme-per-connection) can have a theme
of their own. Font and size are under **Settings > Appearance > Fonts**.

## Panel and terminal in the same folder

- **The terminal follows the panel.** When you switch to the terminal, the shell changes to the panel's folder. It
  also does so when you change the panel's folder while the terminal is shown.
- **The panel follows the terminal.** When you switch back, you see the folder the shell was in last.

Each direction has [a switch](#settings).

**rCommander types nothing into a running program.** It changes the folder only at an empty prompt. The prompt is the
line where the shell waits for you. If a program is running, or you have begun a line, it waits for the next prompt.
The panel's status line says so.

**A shell stays on its own system.** A Windows shell does not go into a WSL folder. A WSL shell does not leave its
distribution's folders. An SSH terminal never follows the panel.

This works with PowerShell, Windows PowerShell, cmd, bash and zsh, and in WSL with bash. Other shells stay in their
folder, and the status line says so. You do not have to set anything up. For shells that rCommander does not start
itself, see [Adding the integration yourself](#adding-the-integration-yourself).

### New files show at once

When a command in a local or WSL terminal ends, the panels with local folders are read again. A file the command made
appears at once. To switch this off, use *Read the panels again when a terminal command ends* under **Settings >
Folders > Refresh**. SSH terminals do not do this.

## Terminals in folder tabs

Each folder tab has its own terminals, and you can open several in one tab. The bar above the terminal lists them. A
click shows one, its **x** closes it, and **+** opens another.

If you click another folder tab, you see that tab's files or its terminal. When you come back, the same shell is still
running. New tabs start with their files, and so do tabs you copy to the other panel.

**With the keyboard**, press **Ctrl+Shift+A** in the terminal for the list of its sessions:

- Choose one with the arrows or its first letter. **Enter** shows it.
- **Delete** closes the chosen one.
- **Esc** returns to the terminal.

**When a shell ends**, for example after `exit`, you see the tab's newest other terminal, or its files if there is
none. The status line shows the exit code. In a tab you are not looking at, this happens without a message.

## Shells

| Shell | Where |
| --- | --- |
| PowerShell 7, Windows PowerShell, Command Prompt (cmd) | Windows |
| One entry for each installed WSL distribution, such as *WSL: Ubuntu* | Windows |
| Your login shell (fish, for example), bash, zsh and sh | Linux and macOS |

You see the shells that are installed. Choose the one Ctrl+Ö starts at *Default shell* under **Settings > Terminal >
Shell**. If it is missing, rCommander takes the first shell it finds.

cmd and Windows PowerShell come from the Windows system folder (`%SystemRoot%\System32`). A program of the same name
elsewhere is not started in their place.

### WSL

A WSL shell starts in the Linux folder that matches the panel's:

| Panel shows | The WSL shell starts in |
| --- | --- |
| `C:\Users\you\Documents` | `/mnt/c/Users/you/Documents` |
| `\\wsl.localhost\Ubuntu\home\you\src` (in *WSL: Ubuntu*) | `/home/you/src` |
| A folder of another distribution, or on a network share | Your home folder (`~`) |

A stopped distribution starts when you open its shell. You see its start-up messages in the terminal.

## SSH terminals

An SSH terminal runs a shell on a server. It uses the same connection as the server's panel. You need a [saved
connection](connections#create-and-open-a-connection).

- **From a [server panel](panels#server-panels)**, press Ctrl+Ö. The shell starts in the panel's folder.
- **From the connection manager**, click **Terminal**. The shell opens in the active panel. It starts in the
  connection's *Start folder*, or in your home folder there.

**Ctrl+Ö in an SSH terminal shows the files of that server**, in the folder the shell is in. Not every server's shell
reports its folder, and *Panel follows the terminal* may be off. You then see the folder the panel last showed on this
server, or else the *Start folder* or your home folder. Press the key again to return to the same shell.

**After `sudo -i`** the files are still read as the user you logged in with. If that user may not open the shell's
folder, you see the nearest folder above it. The status line says so and offers *Open as root*. A connection with
[files as root](connections#files-as-root) shows the folder itself.

**Another server gets a tab of its own**, named after its connection. The first shell keeps running in its tab. If you
choose its server again, you return to that shell.

When the shell ends or the connection is lost, the terminal closes. The server sees it as a terminal of the type
`xterm-256color`.

### The login script

If the connection has a [login script](connections#login-scripts), it runs before you can type. The status line shows
its steps. Keys you press meanwhile do nothing, except **Ctrl+C**, which stops the script. If the script fails or
takes too long, the terminal and the status line say so, and you can use the shell.

Passwords come from the vault, the encrypted store in rCommander. They are never shown or logged. If the vault is
locked, rCommander asks for the master password when the connection needs it. A secret stored with the script is
different: the terminal does not open until you unlock the vault.

## Assistants and terminals

An AI assistant can open, read and use terminals if you allow it. You confirm each start and each input; see [MCP
server](mcp).

## When a terminal closes

At first, everything that was started in a terminal ends with it: a build, an `ssh`, or a window you opened from it.
Otherwise it would run on unseen. To let programs run on, turn off *End programs started in a terminal with it*. Then
only the shell ends.

**On Linux and macOS** the programs are told to end. Those that do not are stopped after 2 seconds, and by force after
2 more. With the setting off, this holds for the shell only. A program you started with `setsid` always runs on.

**When rCommander quits** or crashes, or you end it in the task manager, its terminals end too. Usually this takes a
moment. If something does not answer, such as a network drive, it can take about ten seconds. After that you can
replace the program file. Only an `rcommander mcp` process may stay. It belongs to the assistant that started it.

## Settings

The switches are under **Settings > Terminal > Shell** and **Settings > Terminal > Copy and paste**. Each one is
explained in [Settings](settings#terminal). *Shell integration* and *End programs started in a terminal
with it* hold for terminals you open after the change.

## Keys on other keyboards

| Place on the keyboard | German | US | Spanish | French |
| --- | --- | --- | --- | --- |
| Right of L: files and terminal | Ctrl+Ö | Ctrl+; | Ctrl+Ñ | use the key left of 1 |
| Left of 1: the same | Ctrl+^ | Ctrl+\` | Ctrl+º | Ctrl+² |
| Second to the right of L: both panels | Ctrl+Ä | Ctrl+' | Ctrl+´ | Ctrl+ù |

With Shift, the first two open another terminal. On a French keyboard the key right of L is M, and Ctrl+M opens
[Multi-rename](tools#multi-rename). If you change the keyboard layout, the keys stay in their place. The menus show
what your layout prints on them.

## Adding the integration yourself

The *shell integration* is a few lines that tell rCommander the shell's folder and where its prompt is. rCommander
hands them to the shells it starts and does not touch your profile files. They print only these two things and type
nothing.

You need the lines below only for a shell that rCommander does not start itself, or if *Shell integration* is off.

**For your safety:**

- With the integration on, each terminal has a random code of its own (`RC_SHELL_NONCE`). A program or a file that
  imitates the marks does not know it and is ignored. **Without the code, for example with *Shell integration* off,
  such imitations count.**
- Folder names are quoted, so that nothing in a name runs as a command.
- A folder on a network share (`\\server\share`) is ignored when a shell reports it, so the panel does not follow
  there. This way no program can make Windows sign in to a foreign share. WSL folders are fine.
- A folder that a server reports is only looked up on that server.
- On an SSH server, a start folder is refused if its name holds a control character or one of `& | < > ^ %`. The
  terminal then does not open. Start it from another folder.

**PowerShell 7 and Windows PowerShell:** put this at the end of your `$PROFILE`.

```powershell
# rCommander shell integration for PowerShell 7 and Windows PowerShell 5.1: at every prompt the
# folder (OSC 9;9) and the prompt marks (OSC 133), around the prompt you already have.
# rCommander runs it with -EncodedCommand after your profile; to add it yourself, put it at the
# end of your $PROFILE. Started by rCommander, every mark ends in ;rc=$env:RC_SHELL_NONCE, the
# session's nonce: a mark a program prints carries none and is ignored.
if (-not $global:__rcPromptWrapped) {
    $global:__rcPromptWrapped = $true
    $global:__rcPrompt = $function:prompt
    function global:prompt {
        $esc = [char]27
        $mark = if ($env:RC_SHELL_NONCE) { ";rc=$env:RC_SHELL_NONCE" } else { '' }
        $out = "$esc]133;D$mark$esc\"
        $location = $executionContext.SessionState.Path.CurrentLocation
        if ($location.Provider.Name -eq 'FileSystem') {
            $out += "$esc]9;9;`"$($location.ProviderPath)`"$mark$esc\"
        }
        $out += "$esc]133;A$mark$esc\"
        if ($global:__rcPrompt) {
            $out += & $global:__rcPrompt
        } else {
            $out += "PS $location> "
        }
        $out + "$esc]133;B$mark$esc\"
    }
}
```

**bash:** save this as `~/.rcommander.bash`. Then add `PROMPT_COMMAND="source
~/.rcommander.bash${PROMPT_COMMAND:+;$PROMPT_COMMAND}"` to `~/.bashrc`.

```bash
# rCommander shell integration for bash: before every prompt the folder (OSC 7) and the prompt
# marks (OSC 133). rCommander runs it through PROMPT_COMMAND ('eval "$RC_SHELL_INTEGRATION"');
# To add it yourself: save it as ~/.rcommander.bash and put
# PROMPT_COMMAND="source ~/.rcommander.bash${PROMPT_COMMAND:+;$PROMPT_COMMAND}" in ~/.bashrc.
# Started by rCommander, every mark ends in ;rc=$RC_SHELL_NONCE, the session's nonce: a mark a
# program prints carries none and is ignored.
# shellcheck shell=bash disable=SC1003  # the ST of an OSC is ESC and a backslash
__rc_status=$?
if [[ -z ${__rc_loaded-} ]]; then
    __rc_loaded=1
    __rc_mark=${RC_SHELL_NONCE:+;rc=$RC_SHELL_NONCE}
    # The folder as a file URL, every byte but [A-Za-z0-9/._~-] percent-encoded.
    __rc_osc7() {
        local LC_ALL=C path=$PWD encoded='' char i
        for ((i = 0; i < ${#path}; i++)); do
            char=${path:i:1}
            case $char in
                [A-Za-z0-9/._~-]) encoded+=$char ;;
                *)
                    printf -v char '%%%02X' "'$char"
                    encoded+=$char
                    ;;
            esac
        done
        printf '\e]7;file://%s%s%s\e\\' "${HOSTNAME-}" "$encoded" "$__rc_mark"
    }
    __rc_precmd() {
        printf '\e]133;D;%s%s\e\\' "$1" "$__rc_mark"
        __rc_osc7
        printf '\e]133;A%s\e\\' "$__rc_mark"
        # The end of the prompt, once in PS1 whatever ~/.bashrc made of it.
        [[ $PS1 == *'133;B'* ]] || PS1+="\[\e]133;B$__rc_mark\e\\\\\]"
    }
    __rc_return() { return "$1"; }
fi
__rc_precmd "$__rc_status"
__rc_return "$__rc_status"
```

**zsh:** put this into `~/.zshrc`.

```zsh
__rc_mark=${RC_SHELL_NONCE:+;rc=$RC_SHELL_NONCE}
# The folder as a file URL, every byte but [A-Za-z0-9/._~-] percent-encoded.
__rc_osc7() {
    emulate -L zsh
    local LC_ALL=C encoded= char
    local -i i
    for (( i = 1; i <= ${#PWD}; i++ )); do
        char=${PWD[i]}
        if [[ $char == [A-Za-z0-9/._~-] ]]; then
            encoded+=$char
        else
            printf -v char '%%%02X' "'$char"
            encoded+=$char
        fi
    done
    printf '\e]7;file://%s%s%s\e\\' "$HOST" "$encoded" "$__rc_mark"
}
__rc_precmd() {
    local ret=$?
    printf '\e]133;D;%s%s\e\\' $ret "$__rc_mark"
    __rc_osc7
    printf '\e]133;A%s\e\\' "$__rc_mark"
    # The end of the prompt, once in PS1 whatever a theme made of it.
    [[ $PS1 == *'133;B'* ]] || PS1+=$'%{\e]133;B'"$__rc_mark"$'\e\\%}'
}
autoload -Uz add-zsh-hook
add-zsh-hook precmd __rc_precmd
```

**cmd** has no profile. rCommander sets its `PROMPT` variable for the shells it starts.

## Planned

- SSH terminals for quick connections (Ctrl+N). Today you need a saved connection.
- SSH terminals that follow the panel's folder.

## Related pages

- [Panels](panels) and [Connections](connections)
- [Keyboard shortcuts](keyboard-shortcuts)
- [Workspaces](workspaces): bring back panels and terminals together
