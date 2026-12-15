<p align="center">
  <h1 align="center">Notepad++ Web Edition</h1>
  <p align="center"><b>A complete, dependency-free advanced text editor that runs entirely in your browser.</b></p>
  <p align="center">
    <i>Multi-tab editing · 35 languages · plugins · side-by-side compare · macros · 7 themes — all in one 280&nbsp;KB file.</i>
  </p>
</p>

---

## ✨ Highlights

| | |
|---|---|
| 📝 **35 languages** | JavaScript, TypeScript, Python, Java, C/C++, C#, PHP, SQL, Go, Rust, Kotlin, Swift, Markdown, YAML, Diff … full syntax highlighting with multi-line comments & strings |
| 🔌 **Plugin system** | Plugin Manager with enable/disable — **Compare** (side-by-side diff), **JSON Tools**, **XML Tools**, **TextFX** (Base64/URL/HTML entities/ROT13), Lorem Ipsum, Word Frequency |
| 🔎 **Search everything** | Regex find/replace with captures, find in files, replace in all open documents, highlight-all, search marks |
| 🎨 **7 themes** | Light, Dark, Obsidian, Monokai, Solarized Light/Dark, High Contrast |
| ⚡ **Power tools** | Command palette, quick open, macros (record & playback), column editor, function list, clip library, folder-as-workspace, checksums (MD5/SHA) |
| 🖥️ **Familiar UX** | Notepad++/TextPad muscle memory: tabs, bookmarks, line ops, EOL conversion, minimap, split view, live Markdown preview, Zen mode |
| 📦 **Zero dependencies** | One self-contained HTML file — works offline, from disk, from a USB stick. No install, no server, no uploads |

---

## 📸 Screenshots

### Light theme — multi-tab editing with JavaScript highlighting
<img src="screenshots/01-light-theme.png" width="850" alt="Light theme, JavaScript highlighting, minimap, status bar">

### Dark theme — split view with find & replace bar
<img src="screenshots/02-dark-split-find.png" width="850" alt="Dark theme, split view, find and replace">

### Theme switching — Solarized Dark applied live
<img src="screenshots/03-theme-switching.png" width="850" alt="Theme submenu, Solarized Dark">

### Command palette — every action a keystroke away
<img src="screenshots/04-command-palette.png" width="850" alt="Command palette in Monokai theme">

### Function List panel & end-of-line markers
<img src="screenshots/05-function-list-eol.png" width="850" alt="Function list sidebar and EOL markers">

### Plugins menu — Compare, JSON/XML Tools, TextFX
<img src="screenshots/06-plugins-menu.png" width="850" alt="Plugins menu with Compare submenu">

### Compare plugin — side-by-side file diffing
<img src="screenshots/07-compare-diff.png" width="850" alt="Side-by-side comparison with changed and added lines highlighted">

---

## 🗂️ Feature tour

**Documents & files** — multi-tab editing with dirty indicators · New/Open/Save/Save All/Print · drag & drop · session restore & recent files · session save/load files · reload from disk · EOL conversion (LF/CRLF/CR)

**Editing** — undo/redo with smart coalescing · duplicate/delete/move/join lines · toggle comment · case conversion · sort (with options), dedupe, reverse, randomize · line filters · paragraph reflow · trim whitespace · column editor · insert date/GUID/file/special characters · auto-close brackets · auto-indent · word auto-completion

**Search** — find/replace with regex captures, case, whole word, in-selection · find all in open docs · **find in files** · **replace in all open documents** · mark all occurrences · bookmarks with cut/copy/delete marked lines · go to line / matching brace

**View** — word wrap · line numbers · whitespace & EOL display · indent guides · minimap · **sync scrolling** · split view · live Markdown/HTML preview · zoom · full-screen Zen

**Plugins** — Plugin Manager · **Compare** (diff two files or a file on disk — ignore case/whitespace, swap, difference navigation) · JSON format/sort/minify/validate · XML pretty/minify/validate · TextFX encodings · Lorem Ipsum · Word Frequency

**Macros & automation** — keystroke recording & playback · repeat N times · named macro library · checksums MD5/SHA-1/SHA-256 · export to colored HTML

---

## ⌨️ Keyboard shortcuts

| Shortcut | Action | Shortcut | Action |
|---|---|---|---|
| `Ctrl+N / O / S` | New / Open / Save | `Ctrl+F / H` | Find / Replace |
| `F3 / Shift+F3` | Find next / previous | `Ctrl+G` | Go to line |
| `Ctrl+D` | Duplicate line | `Ctrl+/` | Toggle comment |
| `Ctrl+Shift+P` | Command palette | `Ctrl+Shift+O` | Quick open |
| `Alt+C` | Column editor | `Alt+R / Alt+M` | Macro record / playback |
| `Alt+Z` | Word wrap | `F11` | Zen / full screen |

*(full list inside the app: Help → Keyboard Shortcuts)*

---

## 🏗️ Engineering notes

- **Single-file build** — `build.py` inlines the modular source (editor core, tokenizer for 35 languages, app shell, plugin system) into one portable `index.html`
- **Custom tokenizer** with multi-line comment/string state, embedded `<script>`/`<style>` regions, and zero-metric-impact rendering (transparent textarea over highlighted layers)
- **LCS line-diff engine** powering the Compare plugin (pairing modified lines, ignore-case/whitespace normalization)
- **Production-ready deployment**: pm2 cluster multi-instance (`notepad-9002`), nginx reverse proxy, certbot TLS, split-topology runbook (app in LXC behind private IP, nginx on public edge)
- Fully client-side — nothing you type ever leaves your machine

---

<p align="center">
  <i>Source code is maintained in a private repository — this is the public showcase.</i><br>
  Built with vanilla JavaScript, CSS and Python. No frameworks, no dependencies.
</p>
