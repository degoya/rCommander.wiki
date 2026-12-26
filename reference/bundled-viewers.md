# Bundled viewers

This page is for looking things up: which viewer opens a file, its settings and its limits. How to use viewers and
plugins is in [Plugins](plugins).

## Which viewer opens a file

Press **7** for the next view.

| Viewer | Files | Views, in this order |
| --- | --- | --- |
| [Office](#the-office-viewer) | `.docx` `.docm` `.xlsx` `.xlsm` `.pptx` `.pptm` | text, tree |
| [PDF](#the-pdf-viewer) | `.pdf` | text, tree |
| [Media](#the-media-viewer), audio | `.mp3` `.flac` `.ogg` `.opus` `.m4a` `.wav` `.aiff` `.aif` `.ape` `.wv` `.aac` | tree, text, cover |
| Media, video | `.mp4` `.m4v` `.mov` `.3gp` `.mkv` `.webm` | tree, text, cover |
| Media, photos | `.tif` `.tiff` `.dng` `.cr2` `.nef` `.arw` `.heic` `.heif` | tree, text |
| [SVG](#the-svg-viewer) | `.svg` `.svgz` | picture, coloured text |
| [JSON](#the-json-viewer) | `.json` `.geojson` `.jsonc` `.json5` `.jsonl` `.ndjson` | coloured text, tree |
| [XML](#the-xml-viewer) | `.xml` `.xsd` `.xsl` `.xslt` `.rss` `.atom` `.csproj` `.vbproj` `.vcxproj` `.props` `.targets` `.nuspec` `.resx` `.xaml` `.config` `.manifest` `.plist` | coloured text, tree |
| [YAML](#the-yaml-viewer) | `.yaml` `.yml` | coloured text, tree |
| [CSV](#the-csv-viewer) | `.csv` `.tsv` `.tab` `.psv` | coloured text, tree |
| [Config](#the-config-viewer), settings | `.ini` `.inf` `.cfg` `.conf` `.toml` `Cargo.lock` `.properties` `.reg` `.sln` `.editorconfig` | coloured text, tree |
| Config, git and Docker | `.gitconfig` `.gitmodules` `.gitignore` `.gitattributes` `.dockerignore` | coloured text, tree |
| Config, systemd | `.service` `.timer` `.socket` `.mount` `.path` `.target` | coloured text, tree |
| [Diff](#the-diff-viewer) | `.diff` `.patch` `.rej` | coloured text, tree |
| [Log](#the-log-viewer) | `.log` `.out` `.err` | coloured text |
| [Server config](#the-server-config-viewer) | `nginx.conf` `.nginx` `httpd.conf` `apache2.conf` `.htaccess` `ssh_config` `sshd_config` `crontab` `hosts` | coloured text |
| [Dockerfile](#the-dockerfile-viewer) | `Dockerfile` `Containerfile`, also with an ending such as `Dockerfile.dev`; `.dockerfile` `.containerfile` | coloured text |
| [Makefile](#the-makefile-viewer) | `Makefile` `GNUmakefile` `.mk` | coloured text |
| [HCL](#the-hcl-viewer) | `.tf` `.tfvars` `.hcl` | coloured text |
| [Shell script](#the-shell-script-viewer) | `.sh` `.bash` `.zsh` `.ksh` `.envrc` `PKGBUILD` `APKBUILD` | coloured text |
| Shell script, start files | `.profile` `.bashrc` `.bash_profile` `.bash_login` `.bash_logout` `.bash_aliases` `.zshrc` `.zshenv` `.zprofile` `.zlogin` `.zlogout` `.kshrc` | coloured text |
| [Batch file](#the-batch-file-viewer) | `.bat` `.cmd` | coloured text |
| [PowerShell](#the-powershell-viewer) | `.ps1` `.psm1` `.psd1` | coloured text |
| [Python](#the-python-viewer) | `.py` `.pyw` `.pyi` | coloured text |
| [Web code](#the-web-code-viewer) | `.html` `.htm` `.xhtml` `.vue` `.css` `.scss` `.less` `.js` `.mjs` `.cjs` `.jsx` `.ts` `.mts` `.cts` `.tsx` `.php` `.phtml` | coloured text |
| [SQL](#the-sql-viewer) | `.sql` `.ddl` `.dml` `.psql` `.pgsql` `.mysql` | coloured text |
| [C-family](#the-c-family-viewer) | `.c` `.h` `.cpp` `.cc` `.cxx` `.hpp` `.hh` `.hxx` `.ino` `.cs` `.csx` `.java` `.kt` `.kts` `.go` `.rs` | coloured text |
| [Schema](#the-schema-viewer) | `.proto` `.graphql` `.gql` `.graphqls` | coloured text |
| [Script](#the-script-viewer) | `.rb` `Gemfile` `Rakefile` `.pl` `.pm` `.lua` `.vbs` | coloured text |
| [Markup](#the-markup-viewer) | `.rst` `.tex` `.sty` `.bib` `.todo` `.taskpaper` | coloured text |

To open another extension with one of these viewers, use
[Extensions given to a plugin](plugins#choose-the-plugin-for-an-extension).

### Which plugin is asked first

rCommander shows pictures and Markdown itself, unless you gave their extension to a plugin. For any other file it asks up
to four plugins, in this order:

1. the one you chose under *Extensions given to a plugin*
2. plugins that know the exact file name, such as `Dockerfile` or `nginx.conf`
3. plugins that know the extension
4. plugins that know a pattern of the name, such as `Dockerfile.*` or `*.conf`
5. plugins that know how the content starts

Within a group, the order is by plugin name. A plugin can turn a file down, and the next one is asked. If all do, the
built-in viewer shows the file.

So `Dockerfile.dev` opens in the Dockerfile viewer, but `Dockerfile.toml` opens as a TOML file. Upper and lower case
make no difference. The folder does not count.

## What all viewers share

- **Trees:** click a node, or press **Right** and **Left**, to open and close it. A list of more than 1000 entries opens
  in ranges such as `[0..999]`.
- **Errors in the file:** the tree of a JSON, XML or YAML file starts with the line and column of the first error.
  Coloured text is shown as far as it can be read.
- **Settings:** a viewer's own settings are on its entry under **Settings > Plugins > Installed**. A change applies to the
  next file you open.
- **The folder `plugin-cache`** beside rCommander's database holds the plugins prepared for your computer. A portable
  copy has it in its own data folder. The first start after an update takes longer, because they are prepared again. You
  can safely delete the folder.

### Limits

| What | Limit |
| --- | --- |
| Size of a file, most viewers | 256 MiB |
| Size of a log or an Office document | 1 GiB |
| Size of a PDF or SVG file | 64 MiB |
| Size of a media file | none |
| Text a viewer shows | 256 MiB. Change it with *Largest text a viewer plugin may write (MiB)* |
| Colours in one line | the first 64 KiB, or 1 MiB in the viewers for C-family, HCL, Makefile, markup, PowerShell, Python, schema, script, server config and SQL |

A file over its size limit opens in the built-in viewer.

### Encoding

The encoding says how the bytes of a file become letters. Many viewers have the setting *Encoding*:

| Viewer | Choices | What `auto` does |
| --- | --- | --- |
| C-family, config, HCL, log, Makefile, markup, PowerShell, Python, schema, script, server config, SQL | `auto`, `utf-8`, `utf-16le`, `windows-1252` | Follows the mark at the start of the file (byte-order mark). Without one: UTF-8 if the file is valid UTF-8, else Windows-1252 |
| CSV | `auto`, `utf-8`, `windows-1252` | UTF-8 if the file is valid UTF-8, else Windows-1252, as Excel writes it |
| Batch file | `auto`, `utf-8`, `cp850`, `cp437`, `windows-1252` | UTF-8 if the file is valid UTF-8, else cp850, as a German Windows writes it |

A UTF-16 file without a mark at its start needs `utf-16le`.

The other text viewers read UTF-8. They show `�` where a byte is not valid.

### Files with credentials

**Files that are known to hold passwords or tokens are never given to a plugin.** Examples are `.env`, `.env.local`, `.npmrc`,
`winscp.ini`, `rclone.conf`, `.cargo/credentials.toml`, `logins.json`, `.docker/config.json`, `gh/hosts.yml` and
FileZilla's site files.

rCommander colours them itself, with the same colours. This works for UTF-8 files up to 1 MiB. They stay plain if
*Show a viewer plugin's text in colour* is off.

> **The values in these files are shown as they are, not hidden.** Watch out when you share your screen.

## Documents and media

### The Office viewer

- **Text:** the paragraphs and tables of a document, the sheets of a workbook or the slides of a presentation. A formula
  shows the value that Excel saved last. A date in a sheet shows as a number.
- **Tree:** title, author, dates and other properties, and the sheets or slides.
- **Rows shown per sheet:** `1000`, `10000` (default) or `100000`.

It shows no pictures and no embedded objects. It runs no macros and follows no link out of the document.

It refuses a document with more than 10,000 parts. It also refuses a part that unpacks to more than 64 MiB, or to more
than 500 times its packed size.

It cannot read the old formats `.doc`, `.xls` and `.ppt`, or a document with a password. The built-in viewer opens those.

### The PDF viewer

- **Text:** the text of up to 5000 pages, each under its number. You do not see the layout of the page.
- **Tree:** title, author, dates, number of pages, version, page size and whether the file is encrypted.

A PDF that needs a password to open is not shown.

### The media viewer

It shows what a file says about itself. It never plays anything.

- **Audio:** duration, codec, bit rate, sample rate, channels and tags.
- **Video:** duration and tags, and for each track its codec, picture size and language.
- **Photos:** the EXIF data, which is what the camera stored in the picture. For JPEG, PNG and WebP the
  [Lister](tools#lister-f3) shows it without a plugin.
- **Cover:** an embedded PNG or JPEG cover. Switch it off with *Show the embedded cover* (`on` by default).

Even very large films open at once, because only the facts are read. A damaged file, with parts that claim to be larger than
the file, is refused.

### The SVG viewer

- **Picture:** the drawing. You can zoom it like any picture. All text is drawn in the font Lato.
- **Coloured text:** the source of the drawing.
- **Longest side in pixels:** `512`, `1024` (default) or `2048`.
- **Background:** `transparent` (default), `white` or `black`.

A drawing larger than *Largest picture shown at full detail (megapixels)* under **Settings > Viewer > Display** is scaled
down.

**The viewer loads nothing from outside the file.** Links to other files or web addresses are ignored. Only pictures
embedded in the SVG are drawn. Entities defined in a `<!DOCTYPE ...>` are not used.

It refuses a drawing with a notice if:

- it is nested more than 256 levels deep
- its `<use>` references grow to more than a million elements
- its arcs need more than a million curves, for example because of a huge radius
- its transparent, filtered, masked or clipped groups need more than 64 million pixels. A shadow over the whole picture
  works at `1024` but not at `2048`
- it is an `.svgz` that unpacks to more than 64 MiB

## Data

### The JSON viewer

- **Coloured text:** anything invalid stands out in its own colour.
- **Tree:** `{n}` is an object with `n` entries, `[n]` is a list with `n` entries.
- **Text layout:** `as_is` (default) shows the file as it is. `pretty` puts it on separate lines, indented by two spaces. It
  leaves comments out.

The extension decides which variant is read:

| Variant | What is allowed |
| --- | --- |
| `.json`, `.geojson` | Plain JSON |
| `.jsonc` | Also `//` and `/* */` comments, and a comma before a closing bracket |
| `.json5` | Also keys without quotes, strings in single quotes and more number forms |
| `.jsonl`, `.ndjson` | One value per line. A broken line marks only itself |

### The XML viewer

- **Coloured text:** names, attributes, comments and invalid parts. The text between tags stays plain.
- **Tree:** one node per element. An element that holds only text shows it.
- **Text layout:** `as_is` (default), or `pretty` with one element per line, indented by two spaces.

A UTF-16 file opens in the built-in viewer.

### The YAML viewer

- **Coloured text:** keys, values, comments, anchors `&a`, aliases `*a` and tags such as `!!str`.
- **Tree:** follows the indentation. A `[...]` or `{...}` on one line is one node. Several documents in one file show as
  `document 1`, `document 2` and so on.

Aliases are shown as written, not replaced by their content. A wrong indentation, or a tab in it, counts as an error. The
viewer has no settings.

### The CSV viewer

- **Coloured text:** each column has its own colour. There are eight, and then they repeat. A broken field is red, for
  example one whose quote is never closed.
- **Tree:** one node per row (`row N`) with its fields. They are named after the header, or `column N` without one.
- **Separator:** `auto`, `comma`, `semicolon`, `tab` or `pipe`. `auto` takes a tab for `.tsv` and `.tab` and a pipe for
  `.psv`. For other files it takes the one found equally often in every one of the first lines. So a German file with
  decimal commas is split at its semicolons.
- **First line is a header:** `auto`, `yes` or `no`. `auto` says yes if no field of the first line is a number.
- **Encoding:** see [Encoding](#encoding).

### The diff viewer

- **Coloured text:** added lines are green, removed lines red. It reads unified, combined and context diffs, and the mail
  header of `git format-patch`.
- **Tree:** one node per file with the number of added and removed lines. It also says whether the file is new, deleted,
  renamed, copied or binary. Below it are the changed parts.

A diff without its extension is recognised by its first lines. The viewer has no settings.

### The log viewer

Errors are red, warnings yellow (ochre in the light theme), `INFO` is teal and `DEBUG` and `TRACE` are pale. Times,
addresses, paths, keys, quoted text and stack traces have colours too.

- **Level colour:** `word` (default) colours only the level. `line` colours the whole line of an error or warning and its
  stack trace.
- **Encoding:** see [Encoding](#encoding).

Rotated logs such as `app.log.1` are not opened, because their extension is `1`.

You can [follow a log](tools-details#following-a-file) while it grows. It then shows without colours.

## Configuration files

### The config viewer

- **Coloured text:** sections, keys, values, dates and comments. In a registry export also types such as `dword:`.
- **Tree:** the keys before the first section, then the sections with their keys. TOML tables are nested by their dots.
  `.properties` files have no levels. A Visual Studio solution (`.sln`) shows its projects and sections.
- **Encoding:** see [Encoding](#encoding). Registry exports in UTF-16 are recognised.

Other `.lock` files than `Cargo.lock` open in the built-in viewer.

### The server config viewer

It colours nginx, Apache, OpenSSH, crontab and hosts files, each by its own rules. In a crontab the command stays plain.
**Encoding:** see [Encoding](#encoding).

Any other `.conf` file goes to the config viewer first. If its first real line looks like nginx or Apache, the server
config viewer takes it. Such a line opens a block, ends in `;` or is a tag such as `<VirtualHost *:80>`.

### The Dockerfile viewer

It colours instructions, images, variables, ports and comments. An instruction that Docker does not know is red. Commands
after `RUN`, `CMD`, `ENTRYPOINT` and `HEALTHCHECK` have the colours of a shell script. The viewer has no settings.

### The Makefile viewer

It colours targets, assignments, variables, functions and directives. The commands of a target have the colours of a shell
script. **Encoding:** see [Encoding](#encoding).

### The HCL viewer

It is for Terraform and for every other `.hcl` file, for example from Packer, Nomad, Terragrunt or Vault. A string that is
not closed on its line is red. A `.tfvars.json` file opens in the JSON viewer. **Encoding:** see [Encoding](#encoding).

## Scripts and code

### The shell script viewer

It colours sh, bash, zsh and ksh scripts, also variables and commands inside strings. A quote that is never closed is red.
The viewer has no settings.

A file without an extension, or with one that no viewer knows, is recognised by its first line, such as `#!/bin/sh`, `#!/bin/bash` or
`#!/usr/bin/env bash`.

### The batch file viewer

It reads commands, labels and variables as cmd.exe does, in upper or lower case. The text after `echo` stays plain, except
for its variables. Lines continued with `^` and blocks in `( ... )` are followed. **Encoding:** see [Encoding](#encoding).

### The PowerShell viewer

It colours cmdlets, variables, types, parameters, operators and strings with the variables inside them. A string that is
never closed is red. **Encoding:** see [Encoding](#encoding).

### The Python viewer

It colours keywords, built-in names, decorators and strings, also the code inside f-strings. A string that is never closed
is red. A file with another extension or none opens here if its first line is a `#!` line with `python`. **Encoding:** see
[Encoding](#encoding).

### The web code viewer

It colours languages inside each other too: scripts and styles in HTML, PHP anywhere in a page, and code in template strings
and JSX. Minified files work. The viewer has no settings.

### The SQL viewer

One set of colours covers standard SQL, PostgreSQL, MySQL, MariaDB, SQLite and SQL Server.

A `.mysql` file, or a dump written by MySQL or MariaDB, is read by MySQL's rules: `#` starts a comment, `"..."` is a string
and a backslash protects the next character. **Encoding:** see [Encoding](#encoding).

### The C-family viewer

| Language | Extensions |
| --- | --- |
| C | `.c` |
| C++ | `.cpp`, `.cc`, `.cxx`, `.hpp`, `.hh`, `.hxx`, `.h`, `.ino` (Arduino) |
| C# | `.cs`, `.csx` |
| Java | `.java` |
| Kotlin | `.kt`, `.kts` |
| Go | `.go` |
| Rust | `.rs` |

The extension alone decides the language. A `.h` file is read as C++, which covers C too. Comments inside comments work in
Rust and Kotlin. **Encoding:** see [Encoding](#encoding).

### The schema viewer

It is for Protocol Buffers (`.proto`: proto2, proto3 and editions) and GraphQL (`.graphql`, `.gql`, `.graphqls`).
**Encoding:** see [Encoding](#encoding).

### The script viewer

It is for Ruby (`.rb`, `Gemfile`, `Rakefile`), Perl (`.pl`, `.pm`), Lua (`.lua`) and VBScript (`.vbs`). **Encoding:** see
[Encoding](#encoding).

### The markup viewer

It is for reStructuredText (`.rst`), LaTeX (`.tex`, `.sty`), BibTeX (`.bib`) and to-do lists (`.todo`, `.taskpaper`).
**Encoding:** see [Encoding](#encoding).

To-do lists follow TaskPaper and PlainTasks:

| What | How it is written |
| --- | --- |
| Project | A line that ends in `:`, such as `Website:` |
| Open task | Starts with `-`, `*`, `☐`, `□`, `❍`, `❑` or `[ ]`, then a space |
| Done task | Starts with `✔`, `✓`, `☑`, `+` or `[x]`, then a space |
| Cancelled task | Starts with `✘` or `✗`, then a space |
| Tag | `@high`, `@project(Website)` |
| Date tag, in its own colour | `@done`, `@started`, `@due`, `@created`, `@cancelled`, `@lasted`, `@wasted`, `@estimated`, `@today`, also with a time: `@done(26-05-10 14:15)` |

Done and cancelled tasks are pale, also when only `@done` or `@cancelled` says so. The line PlainTasks puts above its archive
(`--- ✄ ---`) is pale too.

`todo.txt` and a file named `TODO` are other formats and stay plain.

## Related pages

- [Plugins](plugins)
- [Tools: the Lister](tools#lister-f3)
- [Settings](settings#plugins)
