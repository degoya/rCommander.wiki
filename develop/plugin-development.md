# Plugin development

> **Pre-alpha.** The contract (`rcommander:plugin@0.10.0`) may still change before its 1.0; a plugin
> is rebuilt against a new one, and the host still runs plugins built against older ones.

An rCommander plugin is a **signed WebAssembly component**. It runs in a sandbox with no file
system, no processes, no network and no WASI: it reaches exactly the interfaces its kind is made
of and its manifest grants, and nothing can be asked for at run time. rCommander renders what a
plugin returns - a plugin never draws a window of its own. Installing and using plugins is
[Plugins](plugins).

## Which kind for what

Every kind has a template, which `rcommander plugin new --type <kind>` writes for you, and a complete
plugin to read beside it. The three under `sdk/examples` explain their code step by step; two of them
bring a small server with invented data to try them against.

| Kind | What it is for | Template | Complete plugin |
| --- | --- | --- | --- |
| `viewer` | Shows a file in the Lister and Quick View | [`viewer`](https://github.com/degoya/rCommander/tree/main/sdk/templates/viewer) | [`json-viewer`](https://github.com/degoya/rCommander/tree/main/plugins/json-viewer) |
| `packer` | An archive format, opened like a folder and packed into | [`packer`](https://github.com/degoya/rCommander/tree/main/sdk/templates/packer) | [`cpio-packer`](https://github.com/degoya/rCommander/tree/main/plugins/cpio-packer) |
| `content` | Facts read from a file, as columns of a panel | [`content`](https://github.com/degoya/rCommander/tree/main/sdk/templates/content) | [`image-info`](https://github.com/degoya/rCommander/tree/main/plugins/image-info) |
| `filesystem` | A tree of its own in the drive bar | [`filesystem`](https://github.com/degoya/rCommander/tree/main/sdk/templates/filesystem) | [`memory-drive`](https://github.com/degoya/rCommander/tree/main/plugins/memory-drive) |
| `connection` | A server of your own as a drive | [`connection`](https://github.com/degoya/rCommander/tree/main/sdk/templates/connection) | [`s3-storage`](https://github.com/degoya/rCommander/tree/main/plugins/s3-storage) |
| `secrets` | A source for a connection's password, key or passphrase, read or lent | [`secrets`](https://github.com/degoya/rCommander/tree/main/sdk/templates/secrets) | [`key-cabinet`](https://github.com/degoya/rCommander/tree/main/sdk/examples/key-cabinet) |
| `inventory` | The hosts another system keeps, as a folder of connections | [`inventory`](https://github.com/degoya/rCommander/tree/main/sdk/templates/inventory) | [`machine-list`](https://github.com/degoya/rCommander/tree/main/sdk/examples/machine-list) |
| `compare` | Two files compared by what they hold | [`compare`](https://github.com/degoya/rCommander/tree/main/sdk/templates/compare) | [`subtitle-compare`](https://github.com/degoya/rCommander/tree/main/sdk/examples/subtitle-compare) |

## What you need

- Rust with the target `wasm32-unknown-unknown` (`rustup target add wasm32-unknown-unknown`).
- `wasm-tools` 1.261.0, the version rCommander's own plugins are made with:
  `cargo install wasm-tools --version 1.261.0 --locked`.
- `rcommander.exe` of the release you build for: `rcommander plugin ...` writes, packages,
  signs and checks plugins.

On Windows `rcommander.exe` is a program with a window: started from a console it prints into
that console, but the prompt may come back before it is done. In cmd `start /wait rcommander
plugin ...`, in PowerShell `Start-Process -Wait`, waits for it and its exit code.

## Start from the scaffold

```bash
rcommander plugin new --type viewer --out my_viewer
cd my_viewer
cargo test
cargo build --release --target wasm32-unknown-unknown
wasm-tools component new target/wasm32-unknown-unknown/release/my_viewer.wasm -o target/my_viewer.wasm
```

`plugin new` writes a small, working viewer: CSV and TSV files as a Markdown table, any other
file as text. It compiles, packages and passes conformance before you change a line, so the first
failure you see is about your code. The folder's name becomes the crate's (`--name` sets
another), and the scaffold gets:

- its own **id**, a UUIDv7 in `manifest.toml` - keep it across versions;
- its own **key pair**: the private half in `plugin-signing.key`, the public half in
  `manifest.toml`. A `.gitignore` written before the key keeps it, `target/` and `*.rcplug` out of
  version control;
- `src/lib.rs` (the logic, with what the host promises a viewer at the top), `src/table.rs`,
  `src/types.rs` (the contract's shapes as plain Rust), `src/lib_tests.rs` - all of it runs with
  `cargo test` without a WebAssembly toolchain;
- `src/guest.rs`, the translation into the contract's vocabulary, built only for `wasm32` with
  `wit-bindgen` 0.64;
- `wit/rcommander.wit`, the contract; `locales/en.json`; `README.md`; `CHANGES.md`, a
  `## <version>` section per version in one to three sentences for the people who install it.

## A secret source

```bash
rcommander plugin new --type secrets --out my_source
```

A secret source answers rCommander while it connects: `status` (ready, locked, unreachable,
unlicensed), `search` (ids, titles, users and addresses of the entries matching a query - never a
value) and `get` (one secret of one entry: password, private key, passphrase or the current
one-time code). It receives no secret of rCommander's, and it never asks for a manager's master
password: a locked manager answers `locked` and the person unlocks it in the manager itself.

It reaches its manager through `http`, granted in the manifest as one port of this machine:

```toml
[capabilities]
net_http = { loopback = 8087 }   # plain HTTP to localhost:8087, nothing else
```

The install preview shows the port, so installing is the person's confirmation, and an update
that moves it asks again. A request to anything else - another port, another host, `https`,
rCommander's own MCP port - is refused before it leaves; a redirect is answered, never followed;
an answer larger than `[limits] max_response_bytes` is refused. The time a call waits for its
requests does not count against the call's own time limit - each request at most up to its own
limit, and 60 seconds per call in all; a call whose requests take longer together ends with
`plugin_http_time_budget`. The scaffold speaks to an example bridge with three plain-text
requests; replace them with your manager's local API.

### Lending a secret for a session

Systems for privileged access (PAM) lend a password for one session instead of handing it out,
and often change it afterwards. A source that works this way says so in its manifest and needs
contract 0.5.0 or later:

```toml
[secrets]
checkout = true
```

rCommander then asks `checkout(id, field, reason)` instead of `get` when a connection logs in.
The answer is a **lease**: its id, the secret and, if the system says, when it runs out (Unix
seconds). rCommander keeps it in memory for the session alone and calls `checkin(lease-id)` when
the SSH session ends - closed, idle or lost -, when the person disconnects, after a test or a
failed login, and when rCommander ends; a lease that ran out is checked out anew. `reason` is
what the person typed in the connection manager, or none. A system that wants one and got none
fails with the code `checkout.reason_required`, and rCommander asks the person for a reason
before it connects again. A source without
`checkout = true` is never asked, and sources built against 0.3.0 and 0.4.0 run unchanged.

## A compare plugin

```bash
rcommander plugin new --type compare --out my_compare
```

A compare plugin compares two files by what they hold rather than line by line - a JSON file by
its keys, a table by its rows. When a person compares two files by content and both have an
extension or name the manifest's `[match]` claims, rCommander hands them to the first enabled
compare plugin and shows its answer as the **Structure** view of the compare window, beside the
line diff. The scaffold compares two `key=value` files by key, whatever their order.

- **Two calls.** `status` answers `ready` or `unlicensed` (a paid plugin without a valid licence;
  the compare window then shows the line diff alone). `compare(a, b)` reads both files through
  `source` and answers a list of changes, a summary and notices.
- **A change** has its kind (added, removed, changed, moved), a path (such as `$.server.port` or
  a row and column), optionally a column, the old and the new value, and the lines a click
  jumps to - `a` is the old side, `b` the new one, lines count from 1.
- **The two files are all it reaches**: no network, no other file, nothing written. Key and
  credential files are never handed to a plugin, and neither is a file over the person's limit
  (*Largest file a compare plugin is handed*, 16 MiB).
- **The answer is checked.** At most 10,000 changes - list the first ones and set `truncated`
  when there are more; a longer list is refused as a whole. Every value is cut at 1,024
  characters, the summary's counts may not be below the changes listed, and a notice code comes
  only from the plugin's own namespace.

A compare plugin needs contract 0.6.0 and `min_app_version = "0.21.0"`; its manifest has no
`magic`, because the files' heads are not read.

## What the host promises a viewer

- **The file is a handle, never a path.** `source` gives its name, size and bytes, read in
  windows of at most 1 MiB. There is no file system to reach anything else.
- **One document, several views.** `open` names every output the document offers - `text`,
  `highlighted` (coloured text), `markdown`, `image`, `tree`, `pages` - the first shown, each one
  listed in the manifest's `[viewer] outputs`; the host refuses any other. The person switches
  between them with **7**.
- **One store per document.** What `open` learned stays for the calls after it until the file is
  closed; memory, fuel and time are counted per call. Reading a byte earns fuel, so a viewer
  that streams its file is not starved by its size.
- **Moving on cancels.** Quick View moves to the next file: ask `should-stop` between windows and
  end with `cancelled`. A call that keeps running is ended.
- **Classes, not colours.** Coloured text names a token class per span (`key`, `string`,
  `number`, `comment`, ...); the theme colours it, and only the lines on screen are asked for.
- **Every answer is checked.** Outputs the document did not name, tokens outside their line,
  a tree too deep or too wide, text over the limit, a raster of the wrong size - refused or cut,
  and a plugin that crashes three times in five minutes is suspended.

## The manifest

```toml
manifest_version = 1
plugin_type = "viewer"
api_version = "0.1.0"                          # the contract built against
id = "019d0000-0000-7000-8000-0000000000a1"   # UUIDv7, stable across versions
name = "CSV table"
version = "1.0.0"                              # strict SemVer
key_id = "csv_table-release-v1"
public_key = "...base64 Ed25519..."

[match]                                        # which files rCommander offers the plugin
extensions = ["csv", "tsv"]
names = []                                     # whole file names: ["Dockerfile", "*.mk"]
magic = []                                     # [{ offset = 0, hex = "25504446" }]
max_size = 268435456

[viewer]
outputs = ["markdown", "text"]

[capabilities]                                 # a viewer is granted nothing

[metadata]
description = "Shows CSV files as a table."
author = "Jane Doe"
license = "MIT"
min_app_version = "0.1.0"                      # the first rCommander that accepts api_version
                                               # ("0.19.0" or later with [match] names)

[limits]                                       # optional: memory_bytes, fuel, timeout_milliseconds
timeout_milliseconds = 30000
```

At most 1 MiB, unknown keys refused. `[[settings]]` declares the plugin's own settings
(`type = "choice"` with `values`, or `"text"`), shown on its page in Settings; a text setting
with `masked = true` (a licence key, a token) is typed hidden and never shown to an AI assistant. A failure code
the plugin reports starts with its id (`<id>.<condition>`) and has its text in
`locales/en.json`; the host drops any other code.

### Which plugin a file goes to

`[match]` claims files three ways: `extensions` (what follows the last dot, without it, any
case), `names` (whole file names) and `magic` (bytes at an offset). A file larger than
`max_size` is never offered.

`names` takes whole file names, never a folder: compared without regard to case, with `*` as the
only wildcard (`Dockerfile`, `Dockerfile.*`, `*.mk`, `.env.*`). At most 32 names of at most 64
characters each; no path separator or character Windows forbids in a name, none twice, and none
made of `*` and `.` alone. A manifest with `names` needs `min_app_version = "0.19.0"` or later -
an older rCommander refuses the package.

rCommander asks the plugins in this order, each group by plugin name, up to four in all, and the
first that does not turn the file down in `probe` shows it:

1. the plugin the person gave the extension to (*Extensions given to a plugin*);
2. an exact name in `names` (`Dockerfile`, `nginx.conf`);
3. the extension in `extensions`;
4. a name pattern with `*` in `names` (`Dockerfile.*`, `*.conf`);
5. `magic`.

So an exact name wins over every extension, and an extension over a pattern: `Dockerfile.dev`
goes to a plugin claiming `Dockerfile.*`, while `Dockerfile.toml` stays with the one claiming
`toml`. A plugin that claims broadly - `*.conf`, say - should decline in `probe` the files it
cannot read, so the next one gets them.

## Package, sign, check

```bash
rcommander plugin package --manifest manifest.toml --component target/my_viewer.wasm \
  --locales locales --key plugin-signing.key --output my_viewer.rcplug
rcommander plugin verify my_viewer.rcplug --trusted-key my_viewer-release-v1=<public_key>
rcommander plugin conformance my_viewer.rcplug --trusted-key my_viewer-release-v1=<public_key>
```

- `package` checks the manifest, the translations and the component's imports, signs the
  package and verifies the result. `--key` may be left out when `RCOMMANDER_PLUGIN_SIGNING_KEY`
  holds the key's PEM text. `--development` writes an unsigned package, which only development
  mode installs - for your own tests, never for a release.
- `verify` checks a package as installing it would and says what it is; for a key it does not
  know it prints the fingerprint to compare.
- `conformance` answers whether this rCommander would run your package, and exits 1 if not.
  `--json` prints the report for a CI job.
- `keygen --out <file>` writes another key pair, for a release key kept apart from the one
  `plugin new` wrote. A key file is never overwritten.

A `.rcplug` is a ZIP of exactly `manifest.toml`, `component.wasm`, `signature.ed25519` and
`locales/<lang>.json`; the Ed25519 signature covers all of them, so neither the component nor a
translation can be swapped after the release.

### What conformance checks

| Check | What it asks |
| --- | --- |
| `package` | The package verifies as installing would: archive, manifest, API version, translations, signature, limits, and every import the manifest grants |
| `world` | The component exports the world its kind requires |
| `viewer_empty_source` | `probe`, `open` and the first output the document names, on an empty file named like one `[match]` claims, end in an answer or a refusal - never a crash, an exhausted budget or an answer against the rules |
| `secrets_no_service` | A secret source's `status` and a `search` with its granted port refused, as when the manager is not running, end in an answer or a refusal - never a crash |
| `inventory_no_service` | An inventory's `list` while its system does not answer ends in an answer or a refusal - never a crash |
| `compare_identical` | A compare plugin finds no change between two identical empty files of a type it claims: `status` and `compare` end in an answer without changes or a refusal - never a crash |

It does not check that your viewer shows a real file correctly: the report says what was
verified, not that the plugin is good.

### Imports

A component may import only `rcommander:plugin` interfaces - and of those only what its kind
and manifest grant. One that imports anything else (a `wasi:` interface a dependency pulled in)
is refused when packaged, installed and run. `wasm-tools component wit my_viewer.wasm` shows its
imports; rCommander's `scripts/check-plugin-imports.sh` and the CI workflow refuse any outside
the contract.

## CI

`sdk/ci/plugin.yml` of rCommander's repository is a GitHub Actions workflow for a plugin's own
repository: test, build, refuse imports outside the contract, package, verify and run
conformance on a Windows runner with the rCommander release it pins (`RCOMMANDER_VERSION`).
Only a push to the default branch or a tag signs, with the key from the repository secret
`PLUGIN_SIGNING_KEY`; a pull request is checked unsigned in development mode.

## Licence

The scaffold and the CI workflow are MIT licensed, unlike rCommander itself (GPL-3.0-or-later):
a plugin built from them may carry any licence.

## The contract

`wit/rcommander.wit` is the contract. The reference below is generated from it.

<!-- BEGIN wit-reference -->
<!-- Generated by scripts/wit-reference.sh from crates/rc-plugin-api/wit/rcommander.wit. Edit the WIT, not this part. -->

### Contract reference: `rcommander:plugin@0.10.0`

Every world a plugin can be built against, and every interface in the contract, as the WIT
states them. A world's name is also the scaffold's: `rcommander plugin new --type <name>`
for the world `<name>-plugin`.

#### Worlds

| World | Imports | Exports | Scaffold |
| --- | --- | --- | --- |
| `viewer-plugin` | `host`, `source`, `sink`, `settings` | `viewer` | `--type viewer` |
| `packer-plugin` | `host`, `source`, `sink`, `settings`, `entry-sinks`, `pack-sources` | `packer` | `--type packer` |
| `filesystem-plugin` | `host`, `source`, `sink`, `settings`, `ask` | `filesystem` | `--type filesystem` |
| `connection-plugin` | `host`, `source`, `sink`, `settings`, `ask`, `connection`, `http`, `http-streams` | `filesystem` | `--type connection` |
| `content-plugin` | `host`, `source`, `settings` | `content` | `--type content` |
| `secrets-plugin` | `host`, `settings`, `http` | `secrets` | `--type secrets` |
| `inventory-plugin` | `host`, `settings`, `http` | `inventory` | `--type inventory` |
| `compare-plugin` | `host`, `source`, `settings` | `compare` | `--type compare` |

#### Interface `types`

**enum `failure-kind`**

`not-found`, `exists`, `access-denied`, `not-supported`, `bad-data`, `wrong-password`, `cancelled`, `io`, `other`

**record `failure`**

| Field | Type |
| --- | --- |
| `kind` | `failure-kind` |
| `code` | `option<string>` |
| `params` | `list<tuple<string, string>>` |

**enum `entry-kind`**

Used by the packer world (`list`, `pack-entry`) and the file-system world (`list`, `stat`).

`file`, `folder`, `link`

**record `entry`**

Used like `entry-kind`. `modified` as in `source-info`; `attributes` the Windows `FILE_ATTRIBUTE_*` bits read-only (0x1), hidden (0x2), system (0x4) and archive (0x20), every other bit cleared by the host; a folder or a link is its `kind`, never a bit.

| Field | Type |
| --- | --- |
| `name` | `string` |
| `kind` | `entry-kind` |
| `size` | `option<u64>` |
| `modified` | `option<string>` |
| `attributes` | `u32` |

**record `source-info`**

`modified`: RFC 3339 in UTC with a numeric offset (`2025-11-19T10:00:00+00:00`), a fraction of a second only when the time has one; none when the backend does not know the time.

| Field | Type |
| --- | --- |
| `name` | `string` |
| `size` | `u64` |
| `modified` | `option<string>` |

**type `source`** = `u32`: a handle valid for this call or session, never a path

**type `sink`** = `u32`

#### Interface `host`

always; rDownloader's `host` without `wait` and `secret-available`

- `log: func(level: string, message: string)`
- `now-unix-seconds: func() -> u64`
- `random-bytes: func(count: u32) -> list<u8>`

#### Interface `source`

by kind; rDownloader's `source`: a handle, never a path

Uses `failure`, `source`, `source-info` from `types`.

- `info: func(src: source) -> source-info`
- `read-at: func(src: source, offset: u64, length: u32) -> result<list<u8>, failure>` - &lt;= 1 MiB
- `progress: func(done: u64, total: option<u64>)`
- `should-stop: func() -> bool`

#### Interface `sink`

by kind; rDownloader's `sink`, addressed by handle

Uses `failure`, `sink` from `types`.

- `write-at: func(out: sink, offset: u64, bytes: list<u8>) -> result<_, failure>` - &lt;= 1 MiB
- `committed: func(out: sink) -> u64`
- `sync: func(out: sink) -> result<_, failure>`
- `progress: func(done: u64, total: option<u64>)`
- `should-stop: func() -> bool`

#### Interface `settings`

by manifest; rDownloader's `destination-settings`

- `setting: func(name: string) -> option<string>` - The value of the declared setting `name` for the call in progress: what the person chose, else the manifest's default. `none` for a name the manifest does not declare.

#### Interface `ask`

by kind: a question in rCommander's dialog, titled "&lt;plugin name&gt; asks"

- `confirm: func(question: prompt) -> bool` - false when nobody can answer
- `choice: func(question: prompt, options: list<prompt>) -> option<u32>` - at most 16 options
- `text: func(question: prompt, default: option<string>) -> option<string>` - never for a password

**record `prompt`**

A text of the plugin's locales: `code`, with `params` for its placeholders.

| Field | Type |
| --- | --- |
| `code` | `string` |
| `params` | `list<tuple<string, string>>` |

#### Interface `connection`

by kind: the connection a call belongs to

- `field: func(name: string) -> option<string>` - What the person entered in the form's field `name`; none for an empty or an undeclared one. A secret slot is no field: its value is never answered.

#### Interface `http`

capability `net_http`; rDownloader's `http` without templates or cookies

Uses `failure` from `types`.

- `request: func(method: string, url: string, headers: list<tuple<string, string>>, body: list<u8>) -> result<http-response, failure>` - One request to a target the manifest grants; a redirect is answered, never followed.

**record `http-response`**

| Field | Type |
| --- | --- |
| `status` | `u16` |
| `headers` | `list<tuple<string, string>>` |
| `body` | `list<u8>` |

#### Interface `http-streams`

capability `net_http`, connection kind: bodies past `http`'s 1 MiB

Uses `failure`, `source`, `sink` from `types`.

Uses `http-response` from `http`.

- `send: func(method: string, url: string, headers: list<tuple<string, string>>, body: source, offset: u64, length: u64) -> result<http-response, failure>` - As `http.request`, the body `length` bytes of `body` from `offset`, at most 64 MiB.
- `receive: func(url: string, headers: list<tuple<string, string>>, out: sink, length: u64) -> result<http-response, failure>` - A GET whose 2xx body goes into `out` from its start, at most `length` bytes; the answer's `body` is empty then. Any other status is answered as `http.request` answers it.

#### Interface `viewer`

Uses `failure`, `source`, `sink` from `types`.

- `probe: func(src: source) -> bool`
- `open: func(src: source, purpose: purpose, theme: theme) -> result<document, failure>`
- `text: func(out: sink) -> result<string, failure>` - the encoding written
- `tokens: func(first-line: u32, count: u32) -> result<list<list<token>>, failure>` - highlighted
- `image: func(out: sink) -> result<string, failure>` - png, jpeg, gif, bmp, webp, rgba:&lt;w&gt;x&lt;h&gt;
- `page: func(index: u32, width: u32, height: u32, out: sink) -> result<_, failure>`
- `children: func(node: option<u64>) -> result<list<tree-node>, failure>`
- `search: func(needle: string, from-page: u32, backwards: bool) -> result<option<u32>, failure>`
- `thumbnail: func(src: source, size: u32, out: sink) -> result<string, failure>`

**enum `purpose`**

`lister`, `quick-view`

**enum `output`**

`text`, `highlighted`, `markdown`, `image`, `tree`, `pages`

**record `theme`**

| Field | Type |
| --- | --- |
| `dark` | `bool` |
| `background` | `string` |
| `foreground` | `string` |
| `accent` | `string` |

**record `document`**

first shown

| Field | Type |
| --- | --- |
| `outputs` | `list<output>` |
| `title` | `option<string>` |
| `pages` | `option<u32>` |

**record `tree-node`**

| Field | Type |
| --- | --- |
| `id` | `u64` |
| `label` | `string` |
| `value` | `option<string>` |
| `has-children` | `bool` |

**enum `token-class`**

`keyword`, `key`, `string`, `number`, `literal`, `comment`, `punctuation`, `operator`, `type-name`, `function`, `invalid`

**record `token`**

UTF-8 bytes within its line

| Field | Type |
| --- | --- |
| `start` | `u32` |
| `len` | `u32` |
| `class` | `token-class` |

#### Interface `entry-sinks`

by kind: the target of one entry, opened by the host - never a path

Uses `failure`, `sink` from `types`.

- `open: func(index: u64) -> result<sink, failure>` - The sink for entry `index` of the running `extract`; each asked-for index at most once.
- `finish: func(out: sink) -> result<_, failure>` - The entry is complete: the host checks its length against the listing and puts it in place.

#### Interface `pack-sources`

by kind: one file to pack, opened when the plugin reaches it

Uses `failure`, `source` from `types`.

- `open: func(index: u32) -> result<source, failure>` - The contents of `entries[index]` of the running `pack`; at most 16 open at once.
- `close: func(src: source)`

#### Interface `packer`

Uses `failure`, `entry`, `entry-kind`, `source`, `sink` from `types`.

- `open: func(archive: source, password: option<string>) -> result<archive-info, failure>`
- `%list: func() -> result<list<archive-entry>, failure>` - a batch, at most 4096; until empty
- `extract: func(indices: list<u64>) -> result<list<tuple<u64, failure>>, failure>` - Extracts the entries asked for, in the plugin's order, each into an `entry-sinks` sink; answers the entries that failed (an archive-wide failure is the error).
- `pack: func(target: sink, base: option<source>, entries: list<pack-entry>, options: pack-options) -> result<_, failure>` - A new archive into `target`: `base`'s entries kept (adding), then `entries`.
- `delete: func(base: source, target: sink, indices: list<u64>) -> result<_, failure>` - `base` without the entries at `indices` (its listing's order) into `target`.

**record `archive-info`**

`entries`: the count the header announces, if it does; `sequential`: a solid archive whose entries unpack only in the plugin's order; `encrypted`: names or entries need a password.

| Field | Type |
| --- | --- |
| `entries` | `option<u64>` |
| `sequential` | `bool` |
| `encrypted` | `bool` |

**record `archive-entry`**

`folder`: the `/`-separated folder inside the archive, empty at the top; `entry.name` the last name. An entry's index is its position in the listing, from 0, across all batches.

| Field | Type |
| --- | --- |
| `folder` | `string` |
| `entry` | `entry` |
| `packed` | `option<u64>` |
| `encrypted` | `bool` |

**record `pack-entry`**

`path`: `/`-separated inside the archive, cleaned by the host; `kind` file or folder.

| Field | Type |
| --- | --- |
| `path` | `string` |
| `kind` | `entry-kind` |
| `size` | `u64` |
| `modified` | `option<string>` |
| `attributes` | `u32` |

**record `pack-options`**

`level` 0 (store) to 9; `password` only for a manifest with `encrypt`.

| Field | Type |
| --- | --- |
| `level` | `u8` |
| `password` | `option<string>` |

#### Interface `filesystem`

Uses `failure`, `entry`, `source`, `sink` from `types`.

- `%list: func(path: string, cursor: option<string>) -> result<listing, failure>` - Every path is absolute in the plugin's tree, `/`-separated, from `/`; the host sends only names the plugin listed or the person typed, checked - never `.`, `..` or an empty name.
- `stat: func(path: string) -> result<entry, failure>` - a link described, not followed
- `read: func(path: string, offset: u64, length: option<u64>, out: sink) -> result<_, failure>` - `length` bytes from `offset` into `out`, to the end when none.
- `write: func(path: string, mode: write-mode, src: source) -> result<_, failure>` - The file from `src`, read front to back; `source.info` has its size. `exists` for `create-new` onto an entry. In `append` mode the source starts at the file's current length.
- `rename: func(old-path: string, new-path: string, replace: bool) -> result<_, failure>`
- `mkdir: func(path: string) -> result<_, failure>` - one level; the host recurses
- `remove-file: func(path: string) -> result<_, failure>`
- `remove-dir: func(path: string) -> result<_, failure>` - empty only; the host recurses
- `set-mtime: func(path: string, modified: string) -> result<_, failure>`
- `set-attributes: func(path: string, attributes: u32) -> result<_, failure>`
- `free-space: func(path: string) -> option<u64>`
- `stat-version: func(path: string) -> result<option<string>, failure>` - A token of the contents now at `path`, another one once they are others. None: the plugin does not know, and size and time are compared. 1 to 256 printable ASCII characters, compared for equality alone: rCommander never takes it apart, nor for a checksum of the contents.
- `read-version: func(path: string, version: string, offset: u64, length: u64, out: sink) -> result<_, failure>` - The four below get a `version` that `stat-version` answered and act on a file of that version alone. While another one is there they change nothing and fail with the kind `io` and the code `version.changed`; with no file there it is `not-found`. `length` bytes of this version from `offset` into `out`; fewer only where the version ends.
- `write-version: func(path: string, version: string, src: source) -> result<_, failure>` - `write` in the mode `truncate` over a file of this version.
- `rename-version: func(old-path: string, new-path: string, version: string) -> result<_, failure>` - `rename` onto a file `new-path` of this version, which it replaces.
- `remove-version: func(path: string, version: string) -> result<_, failure>` - `remove-file`

**enum `write-mode`**

`append` continues a file at its current length.

`create-new`, `truncate`, `append`

**record `listing`**

One batch of a folder, at most 4096 entries; `next` the cursor of the following one.

| Field | Type |
| --- | --- |
| `entries` | `list<entry>` |
| `next` | `option<string>` |

#### Interface `content`

Uses `failure`, `source` from `types`.

- `fields: func() -> list<field>` - at most 64 fields, 16 units, 64 choices
- `get: func(src: source, wanted: list<tuple<u32, u32>>, slow-allowed: bool) -> list<answer>` - One answer per wanted (field, unit) pair, in their order; unit 0 for a field without units.

**enum `field-type`**

`integer`, `float`, `date`, `time`, `datetime`, `boolean`, `choice`, `text`

**record `field`**

`name`, `units` and `choices` are keys (`a-z0-9_`, at most 32 characters), shown in the plugin's locales (`field.&lt;name&gt;`, `unit.&lt;name&gt;`, `choice.&lt;name&gt;`) or as they are; `descending`: the field sorts largest first.

| Field | Type |
| --- | --- |
| `name` | `string` |
| `type` | `field-type` |
| `units` | `list<string>` |
| `choices` | `list<string>` |
| `descending` | `bool` |

**variant `value`**

`date` `2025-11-19`, `time` `10:00:00`, `datetime` RFC 3339 as `source-info.modified`; `float` finite; `choice` an index into the field's `choices`; `text` at most 1024 characters.

| Case | Payload |
| --- | --- |
| `integer` | `s64` |
| `float` | `f64` |
| `date` | `string` |
| `time` | `string` |
| `datetime` | `string` |
| `boolean` | `bool` |
| `choice` | `u32` |
| `text` | `string` |

**variant `answer`**

`delayed`: slow - ask again with `slow-allowed`.

| Case | Payload |
| --- | --- |
| `value` | `value` |
| `empty` |  |
| `delayed` |  |
| `failed` | `failure` |

#### Interface `secrets`

Uses `failure` from `types`.

- `status: func() -> source-state`
- `search: func(query: string, limit: u32) -> result<list<secret-entry>, failure>` - never a value
- `get: func(id: string, field: secret-field) -> result<string, failure>` - the one secret answer
- `checkout: func(id: string, field: secret-field, reason: option<string>) -> result<lease, failure>`
- `checkin: func(lease-id: string) -> result<_, failure>` - a lease checkout handed out
- `checkout-for: func(id: string, field: secret-field, reason: option<string>, target: lease-target) -> result<grant, failure>` - Asked in place of `checkout` from contract 0.9.0 on; `checkin` gives it back.

**enum `source-state`**

`ready`, `locked`, `unreachable`, `unlicensed`

**enum `secret-field`**

`password`, `private-key`, `passphrase`, `totp`

**record `secret-entry`**

| Field | Type |
| --- | --- |
| `id` | `string` |
| `title` | `string` |
| `user` | `option<string>` |
| `url` | `option<string>` |

**record `lease`**

expires: Unix seconds

| Field | Type |
| --- | --- |
| `id` | `string` |
| `value` | `string` |
| `expires` | `option<u64>` |

**record `lease-target`**

The server a lent secret is for: `host` as the connection names it, `address` its IP address when rCommander knows it.

| Field | Type |
| --- | --- |
| `host` | `string` |
| `address` | `option<string>` |
| `port` | `u16` |
| `user` | `option<string>` |

**record `grant`**

`user`: the account the system lent, when it is another than the connection's.

| Field | Type |
| --- | --- |
| `id` | `string` |
| `value` | `string` |
| `user` | `option<string>` |
| `expires` | `option<u64>` |

#### Interface `inventory`

Uses `failure` from `types`.

- `%list: func() -> result<list<inventory-host>, failure>` - at most 10 000 hosts

**enum `protocol`**

`ssh`, `sftp`, `ftp`, `ftps`

**record `inventory-host`**

folder `a/b`, empty: the top

| Field | Type |
| --- | --- |
| `external-id` | `string` |
| `name` | `string` |
| `address` | `string` |
| `port` | `u16` |
| `protocol` | `protocol` |
| `user` | `option<string>` |
| `folder` | `string` |
| `tags` | `list<string>` |
| `note` | `option<string>` |

#### Interface `compare`

Uses `failure`, `source` from `types`.

- `status: func() -> compare-state`
- `compare: func(a: source, b: source) -> result<comparison, failure>` - at most 10 000 changes

**enum `compare-state`**

`ready`, `unlicensed`

**enum `change-kind`**

`added`, `removed`, `changed`, `moved`

**record `change`**

a is old, b new; lines from 1

| Field | Type |
| --- | --- |
| `kind` | `change-kind` |
| `path` | `string` |
| `column` | `option<string>` |
| `old-value` | `option<string>` |
| `new-value` | `option<string>` |
| `old-line` | `option<u32>` |
| `new-line` | `option<u32>` |

**record `notice`**

a code of its locales

| Field | Type |
| --- | --- |
| `code` | `string` |
| `params` | `list<tuple<string, string>>` |

**record `compare-summary`**

| Field | Type |
| --- | --- |
| `added` | `u32` |
| `removed` | `u32` |
| `changed` | `u32` |
| `moved` | `u32` |
| `truncated` | `bool` |

**record `comparison`**

| Field | Type |
| --- | --- |
| `summary` | `compare-summary` |
| `changes` | `list<change>` |
| `notices` | `list<notice>` |
<!-- END wit-reference -->
