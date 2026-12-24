# Workspaces

A workspace remembers what both panels show. Call it up, and the window looks that way again. For example, one workspace
has your projects on the left and a web server on the right, and another has two servers as terminals.

## Make one in three steps

1. Set up both panels the way you want them.
2. Choose **Workspaces > Save current state as...** in the menu bar.
3. Type a name and press **Enter**.

To get it back later, press **Ctrl+Shift+W**, choose it and press **Enter**.

## What a workspace keeps

- the tabs of each panel with their folders, and which tab is in front
- whether a panel shows files or a terminal
- the active panel and the position of the divider
- if you like, a theme of its own. The window uses it while this workspace is the last one you called up. Your theme
  setting stays as it is

A panel of a workspace has 1 to 32 tabs. A tab can be on your computer, in WSL or on a server, but not in an archive. A
name has up to 64 characters.

Tabs on plugin drives, such as S3 storage, and on phones or cameras are left out, and so are tabs after the 32nd.
rCommander tells you how many when you save.

## Calling one up

- **Ctrl+Shift+W** opens the workspaces window. Type a few letters, then press **Enter** or double-click.
- **The Workspaces menu** in the menu bar lists them all. **Manage...** there opens the window.
- **The command palette** (**Ctrl+Shift+P**) has a row *Workspace: ...* for each.
- **A key of its own:** click **Add key...** in the workspaces window. **Settings > Keyboard > Shortcuts** has **Add key for a
  workspace...** too.

### What happens to your open tabs

> **Normally all other tabs of both panels are closed.** To change that, choose *Calling up a workspace* under
> **Settings > Folders > Start and tabs**.

| Choice | What happens |
| --- | --- |
| *Replace all tabs* (default) | You see exactly the workspace's tabs |
| *Replace the tabs, keep locked ones* | Your locked tabs stay |
| *Add the tabs* | The workspace's tabs come after yours |

A folder that is already open is not opened twice. A terminal of the same kind that already runs in the panel is used
again.

If a server was deleted or does not answer, its tab is left out. The status bar says so, and the rest still opens.

## The workspaces window

![The workspaces window over the panels: three saved workspaces on the left, and on the right the form of the selected one with its name, themes, active panel and split, and the tabs and view of each panel](images/screenshots/workspaces.png)

| Key | What it does |
| --- | --- |
| Letters | Narrow the list |
| **Enter** | Call up the workspace and close the window |
| **Insert** | New workspace from the panels as they are now |
| **F2** | Rename |
| **Delete** in the list, or **F8** | Delete, after a question |
| **Ctrl+Up**, **Ctrl+Down** | Move it up or down the list |
| **Escape** | Close |

### The form

On the right you can change the selected workspace:

- *Name* and *Key*
- *Theme (light)* and *Theme (dark)*, or *The window's*
- *Active panel*, and *Split* for the divider
- *Start*: [call it up when rCommander starts](#at-the-start)
- for each panel, its tabs: the drive, WSL distribution or server, and the path. Buttons take the panel's current folder, move
  the tab or remove it. *Locked* locks it
- *Active tab*, and *View*: *Files* or *Terminal*
- for a terminal: *This computer*, *WSL distribution* or *SSH server*, with its start folder

The buttons below:

- **Take current state** replaces the workspace's panels with what you see now, at once and without **Save**. With unsaved
  changes it asks first.
- **Apply** saves, calls the workspace up and closes the window.
- **Save** only saves. **Close** closes the window. With unsaved changes it [asks first](commands#unsaved-changes).

## At the start

Tick *Call up when rCommander starts* in the form. Only one workspace can have this. Without one, rCommander opens the tabs
of the last time.

You can also choose it under **Settings > Folders > Start and tabs > Workspace at the start**. *None* switches it off, and so
does deleting the workspace. If the environment variable `RC_START_DIR` gives a start folder, that folder wins.

## For AI assistants

An assistant can manage your workspaces. Before it calls one up, rCommander asks you and shows its name, tabs and
terminals. An assistant cannot save one that points to a network share on another computer. You can. See
[MCP tools](mcp-tools#workspaces).
