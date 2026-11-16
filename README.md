# nordpil

A lightweight, native MongoDB GUI written in Rust with [egui](https://github.com/emilk/egui).
It covers the everyday parts of MongoDB Compass in a fraction of the memory: about 75 MB
when idle, against roughly 1 GB for Compass.

![Documents in a collection tab](docs/screenshots/main.png)

## Features

- **Connections**: saved connections, edited as a connection string or as separate fields
  kept in sync. Passwords are stored in the system keyring, or asked for on each connect
  when there is none. AWS IAM sign-in (`MONGODB-AWS`, e.g. Atlas with IAM database users)
  uses your AWS credentials instead: pick a profile from `~/.aws/config`, SSO profiles
  included, or leave it empty for the default one or `AWS_PROFILE`. Connections can be
  colored and marked read-only, which blocks every write.
  Drag a connection in the sidebar to reorder the list, or use Move up and Move down in
  its right-click menu.
- **Browse**: a tree of databases and collections (with views, time series and capped
  collections marked). Create and drop databases and collections.
- **Go to collection**: Ctrl+K finds any collection by name, recent ones first, across
  every saved connection; picking one on a closed connection connects to it first.
- **Query**: filters in mongosh syntax (`{ age: { $gt: 30 }, _id: ObjectId('…') }`) with
  highlighting and autocomplete for operators, constructors, field names sampled from the
  collection and values from the current results. Brackets and quotes close themselves,
  and operators such as `$in` insert their brackets. Ctrl+L focuses the filter. Project,
  sort, collation, hint, skip, limit and max time. A slow query has a Stop button,
  which ends it on the server too. Query history and favorites per collection.
- **View**: list, JSON and table views with paging and counts. Right-click a field to add
  it to the filter (an array as is or with `$in`) or copy its value, objects and arrays included.
- **Edit**: insert, edit, clone and delete documents. Edits save only the changed fields
  and refuse to overwrite a document that changed since it was loaded. Bulk update and
  delete show how many documents match first.
- **Indexes**: keys, properties, size and usage; create, drop, hide and unhide.
- **Shell**: write mongosh-style JavaScript (`db.users.find({ age: { $gt: 30 } }).sort({ name: 1 })`)
  and run it, like Studio 3T's IntelliShell. Each statement's value gets its own result,
  shown in the list, JSON or table view with paging. Runs on an embedded QuickJS engine:
  no Node or mongosh needed. Covers reads, writes, cursors, the BSON types, `use` and
  `show`. Cursors also take `filter`, `reduce`, `find`, `some`, `every` and `flatMap`
  without a `toArray()` first. The first write of a run asks first; read-only connections refuse writes.
  Ctrl+Enter runs the statement at the cursor, Shift+Enter the whole script, and Ctrl+.
  or Esc stops it, along with the query it is waiting on. Ctrl+S and Ctrl+O save and open scripts.
  Autocomplete for collections, methods (array methods such as `includes`, `filter` and
  `reduce` included, also through variables), fields and the script's variables. Drafts,
  history and favorites per collection; open and save `.js` files. Results sit below or
  beside the script, with a divider that drags to give either side more room. With
  lookups on, right-clicking an id in a result runs a `find` for it in a new tab's shell.
- **Aggregation**: build a pipeline stage by stage, like Compass. Pick a stage, type its
  value with completion for stage keys, expression operators, `'$field'` references
  (from the stage before's output) and collection names. Each stage previews its first
  10 documents as you type, on a sample of the collection by default. Turn stages off,
  drag them into another order, or paste a pipeline from mongosh. Run reads the results
  page by page from one server cursor, so Next doesn't rerun the pipeline; a count shows
  the total. Stop (Ctrl+. or Esc) ends it on the server too. `$out` and `$merge` ask before
  writing. Export the results, explain the pipeline, copy it as shell code or open it in
  the Shell. Drafts, history and favorites per collection.
- **Ask AI**: describe a query or pipeline in words (Ctrl+I) and let Claude Code, Codex or
  a command of your own write it. The agent never sees your data: it gets the field
  names and types, the index keys, the collections you linked, and your current query
  with every value replaced by a placeholder that nordpil puts back in the answer. The
  built-in agents run without tools, in an empty folder, so they can't look anything up.
  Settings narrow down what it gets: all fields, top-level fields only or none, with or
  without types, and with or without indexes, linked collections and your query. The answer opens in an editable preview with a one-line explanation; refine it, see
  exactly what was sent, then apply it. Off until you pick an agent in Settings.
- **Import and export**: JSON, JSON lines and CSV, streamed with progress and cancel.
- **Themes**: dark, light or system mode, with a theme picked for each. Make your own
  in the theme editor, a panel beside the app where every color change shows at once,
  or by hand in a TOML file; see [Themes](#themes).
- **Settings**: three text sizes, and whether Ctrl+K searches all saved connections or
  only open ones.
- **Lock**: off by default; in Settings, lock after 15 min, 1 h, 4 h or 8 h without input,
  and Ctrl+Shift+L (⇧⌘L) locks at once. Your OS account unlocks it: on Linux polkit's own
  prompt when installed with `just install` or the `.deb`, otherwise a password field
  checked through PAM; on macOS Touch ID or your password. While locked nordpil drops its
  connections and loaded documents, and reconnects after. Turning the lock on asks once.
  If unlocking stops working, set `timeout = "off"` under `[lock]` in `config.toml`.
- **Vim keys**: opt in under Settings → Vim keys, for the shell editor and the filter bar.
  Normal, insert, visual and visual-line mode, with counts: `hjkl`, `w b e W B E`, `0 ^ $`,
  `gg G`, `f t F T ; ,` and `%`; `d c y` over any motion, `dd cc yy D C Y x X s S`, text
  objects for words, quotes and brackets (`ciw`, `di'`, `ca{`, `vi(`), `p P`, `r J ~`,
  `i a I A o O`, and `u` with Ctrl+R to redo. A pill in the editor shows the mode, and F1
  lists the keys. Where it differs from vim: the filter bar starts in insert mode each time
  it gets focus, while the shell keeps its mode. Esc in normal mode does nothing, so in the
  shell Ctrl+. stops a script. Ctrl+R redoes only in normal mode and refreshes elsewhere.
  There is one register, separate from the system clipboard, which Ctrl+C and Ctrl+V still
  use. `Y` copies to the line end, as in Neovim. No `.`, macros, marks, search or `:` commands.
- **Keyboard**: F1 lists every shortcut. Ctrl+W closes a tab and Ctrl+Shift+T brings it
  back, Ctrl+Tab and Ctrl+1–9 switch tabs, Alt+1/2/3/4 switch between Documents, Indexes,
  Shell and Aggregation, Ctrl+R reruns the query or pipeline, Ctrl+I asks AI, Ctrl+Shift+L
  locks nordpil and Ctrl+, opens the settings. On macOS the keys use
  ⌘ and the same commands sit in the menu bar; panels take ⌥⌘1–4, since Option+digit types
  a character there.
- **Tabs**: right-click a tab to duplicate it with its query, or a collection in the
  sidebar to open it in a new tab. The shell script and pipeline are kept per collection:
  only its first tab saves them. Tabs carry their connection's color.

| Go to collection (Ctrl+K) | Values from the results |
| --- | --- |
| ![Go to collection](docs/screenshots/goto.png) | ![Value autocomplete](docs/screenshots/autocomplete.png) |
| **Table view** | **Editing a document** |
| ![Table view](docs/screenshots/table.png) | ![Edit dialog](docs/screenshots/edit-document.png) |
| **Indexes** | **Light theme** |
| ![Indexes](docs/screenshots/indexes.png) | ![Light theme](docs/screenshots/main-light.png) |
| **Shell** | **Shell, side by side** |
| ![Shell](docs/screenshots/shell.png) | ![Shell side by side](docs/screenshots/shell-side-by-side.png) |
| **Aggregation** | **Keyboard shortcuts (F1)** |
| ![Aggregation](docs/screenshots/aggregate.png) | ![Keyboard shortcuts](docs/screenshots/shortcuts.png) |
| **Ask AI (Ctrl+I)** | **Choosing the agent** |
| ![Ask AI](docs/screenshots/ask-ai.png) | ![Ask AI settings](docs/screenshots/settings-ai.png) |
| **Theme editor** | **Choosing themes** |
| ![Theme editor](docs/screenshots/theme-editor.png) | ![Theme settings](docs/screenshots/settings.png) |

## Install

Download a build from [Releases](https://github.com/LajnaLegenden/nordpil/releases):

- **macOS**: the `.dmg` for your Mac (`arm64` for Apple Silicon, `x86_64` for Intel);
  drag nordpil to Applications. The app isn't notarized, so run
  `xattr -dr com.apple.quarantine /Applications/nordpil.app` once before opening it.
- **Linux** (`x86_64` or `aarch64`): the `.deb` (`sudo apt install ./nordpil-….deb`), the
  AppImage (`chmod +x`, then run it), or the `.tar.gz` with `./install.sh`
  (`./install.sh --user` installs into `~/.local` without sudo).

Release builds update themselves: the AppImage, a `.tar.gz` install in a folder you can
write (like `~/.local`) and nordpil.app download and install a new release, then offer a
restart. A `.deb` or a system-wide install shows a link to the release instead. Choose
Install, Notify or Off under Settings → Updates.

Or build from source with Rust 1.97 or newer.

On Linux, install it system-wide with a launcher entry and icon. This builds a release as
you, then copies the files to `/usr/local` with sudo:

```sh
just install          # or another prefix: just install /usr
just uninstall        # same prefix as install
```

On other platforms, or for the binary only:

```sh
cargo install --path crates/app
nordpil
```

On Linux, saving passwords needs a Secret Service keyring (GNOME Keyring, KeePassXC, …),
and the file picker uses the XDG desktop portal.

Saved connections, settings, themes, query history and recent collections live in the
platform config folder (`~/.config/nordpil/` on Linux); logs in the platform state
folder (`~/.local/state/nordpil/logs/` on Linux).

## Themes

nordpil ships Nordic frost, in dark and light. Settings pick the mode (system, dark or
light) and the theme for each. A theme of your own is a TOML file in the `themes`
folder of the config folder (Settings → Custom themes → Open folder); its file name
without `.toml` is its id:

```toml
# themes/fjord.toml
name = "Fjord"
base = "nordic-dark"  # nordic-dark, nordic-light, or another theme's id

[colors]
main = "#121d27"
accent = "#e0a35b"
scrim = "#06090da3"   # #rrggbb, or #rrggbbaa with alpha
```

A theme changes only the colors it lists; the rest come from its base, and a base can
build on another theme. Whether a theme is dark or light comes from the built-in at the
bottom. `accent_soft`, `focus` and `danger_soft` are their parent (`accent`, `danger`) at
the base's opacity, so they follow it when the theme sets only the parent.

After editing a file by hand, press Reload in Settings. A line with an unknown color name
or a bad color is skipped, and Settings says which; a file that isn't valid TOML, or
whose base is missing or builds on itself, can't be used and the built-in shows instead.

The theme editor (Edit next to a theme, or New theme) saves the same files. Saving
rewrites the file, so comments and skipped lines are dropped. A built-in can't change:
editing one starts a new theme based on it.

| Group | Colors |
| --- | --- |
| Surfaces | `app`, `side`, `main`, `surface`, `raised`, `hover`, `hover_tint`, `track`, `active`, `line`, `line_strong`, `scrim`, `shadow` |
| Text | `text`, `muted`, `subtle` |
| Accent | `accent`, `accent_ink`, `accent_soft`, `accent_text`, `focus` |
| Status | `danger`, `danger_soft`, `warn` |
| Syntax | `syntax_key`, `syntax_string`, `syntax_number`, `syntax_constructor`, `syntax_operator` |
| Connections | `conn_red`, `conn_orange`, `conn_yellow`, `conn_green`, `conn_teal`, `conn_blue`, `conn_purple`, `conn_pink` |

## Development

The workspace has four crates:

- `crates/query`: parses mongosh shell syntax into BSON and back, highlighting and
  autocomplete. No UI or database code.
- `crates/backend`: the database work on a background tokio runtime, saved connections,
  keyring access, import and export.
- `crates/shell`: runs shell scripts on embedded QuickJS. A JavaScript prelude provides
  the mongosh API; database calls go through a `Host` trait the backend implements.
- `crates/app`: the egui app.

`main` only changes through pull requests, merged by rebase. **CI** runs `cargo fmt`,
clippy, the unit tests and the Docker integration tests on every pull request that isn't a
draft, and it has to pass before merging.

Releases come from the **Release** workflow: run it from the Actions tab and pick a patch,
minor, major or prerelease bump, plus a pre-release tag like `beta` or `rc` for a
pre-release (0.2.1 minor `beta` → 0.3.0-beta.1; prerelease → 0.3.0-beta.2). It checks and builds everything for that version first; only if all of it passes
does it open a `chore: release vX` pull request with the version bump. Merging that pull
request starts the **Publish** workflow, which builds again from `main`, tags the commit
and publishes the release with the macOS and Linux files. Tick "dry run" to only build
the files, kept as one workflow artifact per file. The packaging lives in `scripts/` (`package-linux.sh`, `package-macos.sh`,
`bump-version.sh`, `next-version.sh`, `update-manifest.sh`) and runs locally too.

Each release carries `nordpil-update.json`, the SHA-256 of every file, signed with the
Ed25519 key in the `UPDATE_SIGNING_KEY` secret. The app installs only files listed in a
manifest that verifies against `crates/app/assets/update-key.pem`, for the version it
names. To replace the key, make a new pair with `openssl genpkey -algorithm ed25519`,
commit its public half (`openssl pkey -pubout`) there and update the secret; apps from
before the change stop updating until they're reinstalled.

Tasks use [just](https://github.com/casey/just):

```sh
just run          # start the app
just check        # formatting, lints and unit tests
just test-int     # integration tests against MongoDB in Docker
just screenshots  # render the UI to target/screenshots
```

## License

Licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE))
- MIT license ([LICENSE-MIT](LICENSE-MIT))

at your option.

The bundled [Geist](https://github.com/vercel/geist-font) fonts are under the SIL Open
Font License and the [Lucide](https://lucide.dev) icons under the ISC license; see
`crates/app/assets/fonts`.
