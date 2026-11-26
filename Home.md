# rCommander

![rCommander](images/rcommander-logo.png)

rCommander is a two-panel file manager in the tradition of Total Commander and Double Commander,
written in Rust. It is built for Windows first; Linux and macOS packages ship with every release
since 0.9.0.

> **Early development.** Releases run on Windows, Linux and macOS. Every page marks a feature as
> *planned* until it ships, so "planned" disappears feature by feature.

## Start here

| If you want to | Read |
| --- | --- |
| Install it or build it from source | [Installation](installation) |
| Find your way around | [First steps](first-steps) |
| Work with files | [Panels](panels) |
| Connect to servers | [Connections](connections) |
| Use a terminal in a panel | [Terminal](terminal) |
| Open, pack or unpack archives | [Archives](archives) |
| Find files, view them, rename many at once | [Tools](tools) |
| Start programs and commands from buttons | [Button bar](button-bar) |
| Make commands of your own, a Start menu, start as administrator | [User commands and the Start menu](commands) |
| Back up or restore your data | [Backup and restore](backup) |
| Add a file format with a plugin, or write one | [Plugins](plugins), [Plugin development](plugin-development) |
| Look up a key | [Keyboard shortcuts](keyboard-shortcuts) |
| Look up a setting | [Settings](settings) |
| Let an AI assistant drive it | [MCP server](mcp) |
| Work by keyboard, with high contrast or large text | [Accessibility](accessibility) |
| Privacy, licence and trademarks | [Legal and privacy](legal) |

## What it does

- **Two panels, keyboard first.** Tabs with folder history, the most visited folders and a
  directory hotlist, column and brief views, column sets of your own, thumbnails, a folder tree,
  git status beside the names, sorting, selection with Ins and Space, quick search, quick filter,
  file filters and an ignore list, and a command line; Explorer's icons and context menu, F-key
  operations (F3 view … F8 delete) through a background queue with progress, conflict handling
  and a queue window, copy and move with rename masks such as `*.bak`, drag and drop with the
  Explorer, and a command palette (Ctrl+Shift+P). Panels can read their folder again by
  themselves when it changes. *In the current build.*
- **Tools.** File search (Alt+F7) - also inside archives and, on Windows, through Everything -,
  duplicate files and a disk-usage window, the branch view (Ctrl+B), the Lister (F3) and Quick
  View (Ctrl+Q) with viewers for Office documents, the text of PDFs and the details of pictures,
  audio and video, multi-rename (Ctrl+M), compare by content with an edit mode or your own
  compare tool, synchronize directories, checksums, split and combine, properties and
  attributes, links, occupied space. *In the current build.*
- **Archives as folders.** zip, 7z and tar archives opened in the panel, tested, extracted,
  packed, added to (F5) and deleted from (F8), and searched by Find files. *In the current
  build.*
- **Your own commands.** Button bars as in Total Commander (also imported from `.bar` files),
  user commands and a Start menu, internal associations that open files by type with the
  programs you choose, and programs started as administrator. *In the current build.*
- **A terminal in any panel.** Switch a panel from the file list to PowerShell, cmd, a WSL shell
  or a shell on an SSH server and back with one key; a local shell and the panel follow each
  other's folder. *In the current build.*
- **WSL and servers in the drive bar.** WSL distributions next to `C:`, SSH and FTP servers next
  to them, phones and cameras on USB (MTP) as devices. *In the current build: SSH servers open in a panel over SFTP, FTP and FTPS servers
  over FTP.*
- **A small connection manager.** SSH, FTP and FTPS servers in folders (Ctrl+F), passwords and
  keys in an encrypted vault, ssh-agent and Pageant, import from `~/.ssh/config` and, under Settings → Import,
  from Total Commander (hotlist, tabs, connections), login scripts such as `sudo -i` that run when an SSH
  terminal opens, a command run on a server, host-key and FTPS certificate questions in the
  window, connection tests, quick connections on Ctrl+N; jump hosts, local port forwards and
  login with OpenSSH user certificates; secrets from a password manager. *In the current
  build.*
- **Copy anywhere.** Local ↔ SFTP/FTP and server ↔ server (F5, F6), and a broken transfer
  resumes where it stopped, also after a restart. A file on a server opens for editing through a
  local copy whose saves go back up. *In the current build.*
- **One file to back up.** Settings, connections and the encrypted passwords and keys live in
  one database that you can back up at any time, also while rCommander runs; in portable mode
  everything stays in a folder next to the program. *In the current build.*
- **Every function for agents.** A built-in MCP server lets Claude Code and other assistants use
  the same commands as the keyboard; anything destructive or that runs a program asks you first,
  in the window. *In the current build, growing with every feature.*

## What it will not do

- No remote desktop (RDP, VNC).
- No Total Commander plugins (WCX, WDX, WFX, WLX) before 1.0.

## Status

What each release changed is in the repository's
[CHANGELOG.md](https://github.com/degoya/rCommander/blob/main/CHANGELOG.md).
