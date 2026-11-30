# Accessibility

What rCommander offers people who work without a mouse or with assistive technology, and where
it stops. rCommander is built for the keyboard, as Total Commander is; it follows Windows' high
contrast and text size; it does **not** work with a screen reader yet.

## Keyboard

- **Every action has a key or a way in.** Every command either has a key of its own or is
  reached from the keyboard another way: the command palette (Ctrl+Shift+P) finds any action by
  its name or its key, a dialog another key opens, or a question rCommander asks by itself. The
  few commands the window cannot reach yet - the error log, a connection's session settings,
  the saved file filters and changing the master password - are listed with their reason on
  [Keyboard shortcuts](keyboard-shortcuts#commands-without-a-key); most of them
  work through the [MCP server](mcp).
- **Dialogs work like Windows dialogs.** Tab and Shift+Tab go round every control in reading
  order, Enter presses the focused or the default button, Space presses a button or toggles a
  checkbox, the arrows choose in a list or a group, Escape cancels. Every control shows a focus
  ring when it has the keyboard.
- **Access keys.** Hold Alt and the dialogs underline one letter per button, checkbox and caption;
  Alt with the letter presses it. **Settings > Keyboard > General > Always underline access keys** shows
  the letters without Alt.
- **The menu bar.** Alt with a menu's underlined letter opens it; the arrows, Enter and Escape
  work in it.
- **An AI agent's question.** When an agent's call waits for your answer, *Allow* and *Allow for
  this session* join the focus ring about a second after the question appears: Tab from *Deny*
  reaches them, Enter or Space presses them. In that first second only Escape answers (it
  denies), so a key you were typing as the question popped up decides nothing. See
  [MCP server](mcp#the-question-in-the-window).

## Seeing the window

- **Visible focus.** The active panel's cursor row is filled in the accent colour with a bar on
  its left; the other panel's cursor row is tinted more quietly. Turn on **Outline the inactive
  panel's cursor** (Settings, Lists) when that tint is too faint for you: the other panel's cursor
  row then gets a thin frame, in the colour your theme sets for *Outline of the inactive cursor*
  (theme editor). Text fields, lists and checkboxes have a border you can see without focus.
- **Captions on fields.** Every text field has a caption beside or above it that stays while you
  type; the pale text inside an empty field is only an example or a hint.
- **Contrast.** Every built-in theme keeps its text, marked names, errors and warnings at 4.5:1
  or more against its backgrounds (WCAG AA). The theme editor warns when one of your themes falls below
  that. The built-in theme **High contrast** draws black on white and white on black; see
  [Themes](themes).
- **Windows' high contrast** (Windows). When you turn on a contrast theme in Windows (Settings >
  Accessibility > Contrast themes, for example *Aquatic*, *Desert*, *Dusk* or *Night sky*),
  rCommander draws the whole window in that theme's colours: backgrounds, text, the cursor row
  in the highlight colour, marked names and links in the link colour. A colour of the contrast
  theme that would be too weak is darkened or lightened until it reads. Turning it on or off
  takes effect within two seconds, without a restart; your chosen themes come back when it is
  off. While it is on, the theme editor's preview does not show.
- **Windows' text size** (Windows). The text size of Settings > Accessibility > Text size (100 to
  225 %) makes the whole interface larger - text, rows, buttons and dialogs together, so nothing
  is cut off. A change takes effect while rCommander runs. On Linux and macOS rCommander follows
  the display's scaling.

## Marked files: colour only

As in Total Commander, a marked file or folder is shown by the colour of its name alone, with no
check box or sign beside it. This is a deliberate choice: rCommander is meant to work the way
Total Commander users are used to, and it departs from the WCAG guideline that colour should not
be the only cue. To keep marks easy to see:

- every built-in theme keeps marked names at 4.5:1 or more against the list;
- you can choose the colour of marked names in your own theme
  (**Settings > Appearance > Themes**, *Marked names*);
- the panel's status line says in words how many files and folders are marked, and their size.

## Screen readers

rCommander does **not** work with a screen reader today. The interface toolkit it is built on
(iced) has no accessibility tree yet: it tells Windows nothing about the lists, rows, buttons,
fields and dialogs inside the window, so a screen reader such as Narrator, NVDA or JAWS sees one
window with a title and nothing inside it.

The one part a screen reader can read is the **Windows menu bar**. On Windows rCommander normally
draws its own menu bar in the theme's colours, which a screen reader cannot read. When a screen
reader is running at start, rCommander uses the Windows menu instead - unless you chose a menu
bar style yourself in **Settings > Appearance > Theme and window > Menu bar style**. You can pick
*Windows menu* there at any time.

rCommander will take screen-reader support as soon as a released version of iced offers it.

## Limits at a glance

| What | State |
| --- | --- |
| Keyboard for every action | Yes, except the few commands listed on [Keyboard shortcuts](keyboard-shortcuts) |
| Focus ring in dialogs | Yes |
| Windows' high contrast | Yes, followed while rCommander runs |
| Windows' text size | Yes, the whole interface scales |
| Marks beyond colour | No, colour only, as in Total Commander |
| Screen readers | Only the Windows menu bar; no accessibility tree |
