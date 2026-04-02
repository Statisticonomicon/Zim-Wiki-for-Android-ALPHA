# Zim Wiki for Android — Developer Handover Document

**Version:** 0.2.0 | **Language:** Kotlin 2.2.10 (bundled) | **UI:** Jetpack Compose (BOM 2025.03.01) | **Build:** AGP 9.1.0, Gradle 9.4.1
**Min SDK:** 26 (Android 8.0) | **Target SDK:** 35 | **License:** GPL-2.0 | **Last updated:** April 2026

---

## 1. What This Project Is

A native Android app for reading and editing Zim Desktop Wiki notebooks (https://zim-wiki.org). It reads and writes the same plain-text `.txt` files with wiki markup that the desktop app uses. No database, no proprietary format. Edit on your phone, sync the folder, open on desktop — or vice versa.

The desktop Zim is Python/GTK and cannot run on Android. This is a ground-up Kotlin/Compose implementation that understands the same file format.

### What works right now

- Open any Zim notebook from device storage via Android's file picker (SAF)
- Browse the full page tree in a navigation drawer
- Render wiki pages with headings, bold, italic, underline, strikethrough, monospace, links, lists, checkboxes, code blocks, tables, images, LaTeX equations, superscript, subscript, horizontal rules
- Parse both Zim wiki syntax AND Markdown syntax (including `# headings`, `*italic*`, `` `code` ``, `[links](url)`, `![images](src)`, ` ```code blocks``` `, `- [x] checkboxes`, `---` rules)
- Render LaTeX equations via embedded WebView with KaTeX (both inline `$...$` and block `$$...$$`), cached for offline use after first load
- Load images from notebook attachment folders via Coil (6-path resolution strategy)
- Edit pages with syntax-highlighted raw markup editor and formatting toolbar
- **Autosave with 3-second debounce** — saves silently in the background while you type
- **Backup before every overwrite** — creates `.bak` files automatically before saving
- **Conflict detection** — warns if the file was modified externally before you save, with overwrite/cancel dialog
- **Spell check** — Android system spell checker enabled in the editor
- Create, delete (with confirmation), and search pages
- **Open attachments with external apps** — tap images/PDFs/files to open with another app via FileProvider
- **Share page as plain text** — share via Android share sheet (messaging, email, clipboard, etc.)
- **External URL handling** — web links open in default browser, file links open with app chooser
- Journal plugin: creates date-organised pages (`Journal/2026/04/01.txt`)
- Task list: aggregates all checkboxes from every page into one view
- Session restore: remembers last notebook and page between app launches
- Saves edits back to the original storage location via SAF
- Refresh from source (re-copy from original location)
- Back navigation history
- Cyberpunk dark theme (Daltonism-safe, no greens, amber/cyan/magenta palette)

---

## 2. Project Structure

```
zim-android/
├── build.gradle.kts                    # AGP 9.1.0, Kotlin 2.2.10 (bundled), Compose plugin
├── settings.gradle.kts                 # Module declarations
├── gradle.properties                   # JVM args, AndroidX
├── gradle/wrapper/
│   └── gradle-wrapper.properties       # Gradle 9.4.1
├── gradlew / gradlew.bat              # Wrapper scripts
├── .gitignore
├── local.properties.template
├── README.md                           # Project overview with format reference
├── BEGINNER_GUIDE.md                   # Zero-to-running setup guide
├── DEVELOPER_CONTEXT.md                # This file
├── FULL_DOCUMENTATION.md               # Website-ready comprehensive docs
│
├── sample-notebook/                    # Test notebook (copy to device to test)
│   ├── notebook.zim
│   ├── Home.txt
│   ├── Tasks.txt
│   ├── Getting_Started.txt
│   └── Getting_Started/
│       └── Formatting.txt              # Showcases all syntax including tables/LaTeX
│
└── app/
    ├── build.gradle.kts                # Dependencies, SDK 36, Compose BOM 2025.03.01
    ├── proguard-rules.pro
    └── src/
        ├── main/
        │   ├── AndroidManifest.xml     # Permissions: storage, internet
        │   ├── res/
        │   │   ├── drawable/
        │   │   │   ├── zim_logo.png            # Official Zim globe-with-pen logo
        │   │   │   └── ic_launcher_foreground.xml
        │   │   ├── mipmap-*/ic_launcher.png    # App icon (Zim logo, all densities)
        │   │   └── values/                     # Strings, dark theme, icon background
        │   └── java/com/zimwiki/android/
        │       │
        │       ├── MainActivity.kt              # 455 lines
        │       │   Entry point. SAF folder picker, root Scaffold with drawer,
        │       │   top bar (journal/tasks/edit/more menu), welcome screen with
        │       │   Zim logo, task list screen, new page dialog, delete confirmation
        │       │   dialog, link routing (internal wiki + external URLs), breadcrumbs.
        │       │
        │       ├── model/
        │       │   └── Models.kt                #  89 lines
        │       │       ZimPageHeader, ZimPage, ZimNotebook, PageTreeNode,
        │       │       WikiNode (11 variants including Table, LatexBlock),
        │       │       WikiInline (11 variants including LatexInline),
        │       │       ListItem
        │       │
        │       ├── parser/
        │       │   └── ZimWikiParser.kt         # 377 lines
        │       │       Stateless singleton. Parses both Zim wiki AND Markdown syntax.
        │       │       parsePageHeader, generatePageHeader, parseBody, parseInline,
        │       │       parseTable, serializeBody, serializeInlines, mergeTextNodes.
        │       │       Supports: headings (Zim ====== and Markdown #), bold, italic
        │       │       (Zim // and Markdown * _), underline, strikethrough, monospace
        │       │       (Zim '' and Markdown `), links (Zim [[ ]] and Markdown [ ]( )),
        │       │       images (Zim {{ }} and Markdown ![ ]( )), bullet/numbered lists,
        │       │       checkboxes (Zim [ ]/[*]/[x] and Markdown - [ ]/- [x]),
        │       │       code blocks (Zim ''' and Markdown ```), tables (| | |),
        │       │       LaTeX ($inline$ and $$block$$), super/subscript, horizontal rules.
        │       │
        │       ├── repository/
        │       │   ├── NotebookRepository.kt    # 218 lines
        │       │   │   File I/O: load notebooks, read/write pages, create/delete,
        │       │   │   build page tree, search by name and content.
        │       │   │
        │       │   ├── SafNotebookHelper.kt     # 156 lines
        │       │   │   Copies notebooks from SAF content:// URIs to internal storage.
        │       │   │   Syncs saves back to original location. Handles create/delete sync.
        │       │   │
        │       │   ├── PreferencesManager.kt    # 127 lines
        │       │   │   SharedPreferences wrapper. Stores: last notebook URI/path/name,
        │       │   │   last viewed page path, recent notebooks list (up to 10),
        │       │   │   editor font size, theme preference.
        │       │   │
        │       │   ├── JournalHelper.kt         # 103 lines
        │       │   │   Creates date-organised pages: Journal/YYYY/MM/DD.txt
        │       │   │   with proper headers and parent index pages.
        │       │   │
        │       │   └── TaskListHelper.kt        # 107 lines
        │       │       Scans all pages for checkbox items (both Zim and Markdown syntax).
        │       │       Returns sorted: open first, then completed, then crossed.
        │       │
        │       └── ui/
        │           ├── MainViewModel.kt         # 612 lines
        │           │   AndroidViewModel. Holds AppUiState (reactive via mutableStateOf).
        │           │   Session restore on init. SAF notebook opening with local copy.
        │           │   Page navigation with history stack. Edit/save with SAF sync.
        │           │   Search, create, delete (with confirmation). Journal entry creation.
        │           │   Task list loading. Refresh from source.
        │           │
        │           ├── theme/Theme.kt           # 176 lines
        │           │   Cyberpunk/cassette futurism dark theme. Daltonism-safe palette:
        │           │   amber primary, cyan secondary, magenta tertiary, orange errors.
        │           │   No greens. Always-dark mode. Sets status/nav bar colours.
        │           │
        │           ├── viewer/WikiPageViewer.kt  # 438 lines
        │           │   Renders WikiNode AST as Compose UI. Uses LinkAnnotation.Clickable
        │           │   for reliable link handling (not deprecated ClickableText).
        │           │   Table rendering with headers/borders. LaTeX via WebView+KaTeX.
        │           │   Image loading via Coil. Code blocks with language labels.
        │           │
        │           ├── editor/WikiEditor.kt     # 237 lines
        │           │   Raw markup editor with VisualTransformation for live syntax
        │           │   highlighting: amber headings, cyan links, blue code, yellow LaTeX,
        │           │   teal tables. Formatting toolbar with 14 buttons including LaTeX
        │           │   and table template insertion.
        │           │
        │           ├── navigation/NotebookDrawer.kt # 262 lines
        │           │   ModalDrawerSheet with notebook header, search bar, collapsible
        │           │   page tree (LazyColumn with recursive items), search results.
        │           │
        │           └── components/Components.kt # 164 lines
        │               BreadcrumbBar (clickable path segments), QuickInsertBar
        │               (template chips — not yet wired into editor).
        │
        └── test/
            ├── parser/ZimWikiParserTest.kt      # 475 lines, 30+ tests
            └── repository/NotebookRepositoryTest.kt # 264 lines, 20+ tests

Total: ~4,450 lines Kotlin (app) + ~740 lines tests = ~5,190 lines
```

---

## 3. Architecture

MVVM without dependency injection. Four layers:

```
┌──────────────────────────────────────────────────────────┐
│                      UI LAYER                            │
│  MainActivity ─ scaffold, toolbar, dialogs, link routing │
│  WikiPageViewer ─ renders WikiNode AST → Compose         │
│  WikiEditor ─ syntax-highlighted markup editor           │
│  NotebookDrawer ─ page tree + search                     │
│  Theme ─ cyberpunk dark, Daltonism-safe                  │
├──────────────────────────────────────────────────────────┤
│                   VIEWMODEL LAYER                        │
│  MainViewModel ─ AppUiState, all user actions,           │
│    session restore, navigation history, SAF sync         │
├──────────────────────────────────────────────────────────┤
│                    DOMAIN LAYER                          │
│  ZimWikiParser ─ wiki text ↔ AST (parse + serialize)     │
│  Models ─ ZimPage, WikiNode, WikiInline, etc.            │
├──────────────────────────────────────────────────────────┤
│                     DATA LAYER                           │
│  NotebookRepository ─ file I/O, tree, search             │
│  SafNotebookHelper ─ SAF ↔ internal storage copy/sync    │
│  PreferencesManager ─ session persistence                │
│  JournalHelper ─ date-based page creation                │
│  TaskListHelper ─ checkbox aggregation                   │
└──────────────────────────────────────────────────────────┘
```

### Data flow: opening a notebook

1. User taps "Open Notebook" → SAF folder picker launches
2. User selects folder → `MainActivity` gets `content://` URI
3. `MainViewModel.openNotebookFromSaf(uri)` called
4. `SafNotebookHelper.copyNotebookFromSaf(uri)` copies all files to app internal storage
5. `NotebookRepository.loadNotebook(localDir)` scans directory tree → `ZimNotebook`
6. ViewModel builds `PageTreeNode` list, updates `AppUiState`
7. Auto-opens first page. Session state saved to `PreferencesManager`.

### Data flow: viewing a page

1. `MainViewModel.openPage(page)` called
2. `NotebookRepository.readPage(file)` reads `.txt` file
3. `ZimWikiParser.parsePageHeader()` splits header from body
4. `ZimWikiParser.parseBody()` converts body → `List<WikiNode>`
5. ViewModel stores nodes in `AppUiState.parsedNodes`
6. `WikiPageViewer` renders each `WikiNode` as Compose UI
7. Links use `LinkAnnotation.Clickable` with callback → clicks are handled reliably

### Data flow: editing and saving

1. User taps Edit → `startEditing()` copies body to `editText`
2. `WikiEditor` displays raw markup with syntax highlighting via `VisualTransformation`
3. Each keystroke → `updateEditText()` updates state and resets 3-second autosave timer
4. After 3 seconds of no typing → `performSave(returnToViewer=false)` auto-saves silently
5. Before writing, checks `hasFileChanged()` — if file was modified externally, shows conflict dialog
6. `NotebookRepository.writePage()` creates `.bak` backup, then writes header + body
7. `SafNotebookHelper.syncFileToSaf()` writes back to original SAF location
8. Body is re-parsed, viewer updates, new timestamp stored for future conflict checks

### Data flow: session restore

1. App launches → `MainViewModel.init` calls `restoreLastSession()`
2. Reads `lastLocalPath` and `lastNotebookUri` from `PreferencesManager`
3. If local copy exists → loads directly and navigates to `lastPagePath`
4. If local copy gone → re-copies from saved SAF URI
5. If SAF URI invalid → clears saved session, shows welcome screen

---

## 4. Dependencies

| Library | Version | Purpose |
|---------|---------|---------|
| Compose BOM | 2025.03.01 | UI framework version management |
| Material 3 | (via BOM) | Design system |
| Material Icons Extended | (via BOM) | Full icon set |
| Compose Foundation | (via BOM) | `LinkAnnotation`, `Image`, layout |
| Navigation Compose | 2.9.0 | Declared but lightly used |
| Lifecycle ViewModel Compose | 2.9.0 | ViewModel integration |
| Activity Compose | 1.10.1 | `BackHandler`, activity integration |
| DocumentFile | 1.1.0 | SAF file access |
| Coroutines Android | 1.10.1 | Async operations, autosave debounce |
| Coil Compose | 2.7.0 | Image loading for wiki attachments |
| Material3 Window Size Class | (via BOM) | Tablet detection (for future use) |
| JUnit 4 | 4.13.2 | Unit testing |
| Coroutines Test | 1.10.1 | Testing coroutines |

---

## 5. Known Limitations and Bugs

### Must fix before public release

1. **SAF copy is one-way on open.** The app copies the notebook to internal storage when you first open it. Subsequent external edits (e.g., from desktop Zim via sync) are NOT picked up automatically. User must manually "Refresh from source" in the menu. A file watcher or periodic sync would fix this.

2. **No undo/redo in editor.** The editor has autosave but no history stack for undo/redo.

3. **QuickInsertBar not wired.** The template chips component exists in `Components.kt` but is not placed in the editor UI.

4. **Image loading only works for local files.** Web images (`http://...`) in wiki markup are not loaded. The Coil integration resolves image paths relative to the page's attachment folder using a 6-path resolution strategy.

### Parser gaps

5. No Zim table syntax (only Markdown pipe tables are supported)
6. No `@tag` annotations
7. No CamelCase auto-linking
8. No indented paragraph blocks
9. LaTeX inline `$...$` may false-positive on dollar signs in normal text

### UI gaps

10. No tablet/landscape layout (side-by-side tree + content)
11. No page rename/move (would require updating all links)
12. No attachments browser (images display inline; other files open externally)
13. No find & replace within a page

### Architecture gaps

14. No dependency injection (ViewModel creates its own dependencies)
15. Single ViewModel for entire app (should split as features grow)
16. No Room database (search is brute-force file reads)
17. No sync mechanism (relies on external tools like Syncthing)

---

## 6. Roadmap

### Phase 1 — Polish
- [ ] Wire QuickInsertBar into editor
- [ ] Undo/redo in editor
- [ ] Tags support
- [ ] Search highlighting within pages
- [ ] Recently opened notebooks on welcome screen
- [ ] Insert date/time button in editor toolbar

### Phase 2 — Features
- [ ] Tablet layout with persistent side panel
- [ ] Page rename with link updating
- [ ] File watcher for external changes (replacing manual Refresh)
- [ ] Attachments browser
- [ ] Find & replace within a page
- [ ] Calendar view for journal entries

### Phase 3 — Advanced
- [ ] Full-text search index with Room/SQLite
- [ ] Backlinks view
- [ ] Export to HTML/PDF
- [ ] Plugin system (Kotlin-native)
- [ ] WYSIWYG editor mode
- [ ] Home screen widget for quick journal entry

---

## 7. Android-Specific Gotchas

Things that bit us during development and will bite you too:

**Regex:** Android's regex engine (ICU/Java) is stricter than Kotlin/JVM desktop. You MUST escape `]` inside character classes (`[^\\]]` not `[^]]`) and `}` when used as a literal (`\\}` not `}`). Every regex pattern in the parser has been audited for this.

**SAF (Storage Access Framework):** You cannot convert a `content://` URI to a filesystem path reliably. The `getPathFromUri` hack works on some devices but fails on others (SD cards, USB storage, cloud providers). The app copies notebooks to internal storage instead. This is the officially recommended approach.

**ClickableText is deprecated and buggy.** It doesn't handle clicks properly inside `verticalScroll` containers. We use `LinkAnnotation.Clickable` with regular `Text` instead — this is the Compose 1.7+ recommended approach.

**Kotlin version must match Compose compiler.** With Kotlin 2.0+, the Compose compiler is integrated as a plugin (`org.jetbrains.kotlin.plugin.compose`). You no longer set `kotlinCompilerExtensionVersion`. Also: do NOT use `kotlin { }` blocks in `build.gradle.kts` if they conflict with AGP's own Kotlin extension — use `compileOptions { }` inside the `android { }` block instead.

**AGP 9.x has built-in Kotlin.** You must NOT apply `org.jetbrains.kotlin.android` — AGP 9.x bundles Kotlin support internally. Applying both causes "Cannot add extension with name 'kotlin'" crashes. Only apply `com.android.application` and `org.jetbrains.kotlin.plugin.compose`. See the AGP 9.0 migration guide for details.

---

## 8. How to Contribute

1. Clone the project, open in Android Studio (Otter 3 Feature Drop or newer)
2. Let Gradle sync (first time downloads ~500MB of dependencies)
3. Copy `sample-notebook/` to an emulator or device
4. Run — verify the app opens the notebook and renders pages
5. Run tests: `./gradlew test` (note: some parser tests need updating)
6. Pick an item from the roadmap, create a branch, implement, test, PR

### Code conventions

- Kotlin code style (official)
- Composables are PascalCase, prefixed by feature: `WikiHeading`, `WikiParagraph`
- Section dividers: `// ─── Section Name ───`
- All public methods have KDoc comments
- Test names use backtick descriptive format: `` `parse bold text`() ``
- No greens in the UI — use amber/cyan/magenta (Daltonism-safe palette)

### Important: regex safety

When adding new regex patterns, ALWAYS escape `]`, `}`, and `{` even when not strictly necessary on desktop JVM. Android's regex engine will crash at runtime otherwise, and the crash only shows on device, not in unit tests run on desktop.

---

## 9. Zim Wiki Format Quick Reference

### Page file structure
```
Content-Type: text/x-zim-wiki
Wiki-Format: zim 0.6
Creation-Date: 2024-01-15T10:30:00+00:00

====== Page Title ======

Body content here.
```

### Notebook filesystem layout
```
notebook_root/
├── notebook.zim              # [Notebook] config with name=...
├── Home.txt                  # Top-level page
├── My_Project.txt            # Underscores become spaces in display
├── My_Project/               # Subfolder for child pages
│   ├── Design.txt            # Path: "My Project:Design"
│   └── Design/
│       └── Mockups.txt       # Path: "My Project:Design:Mockups"
└── Journal/
    └── 2026/
        └── 04/
            └── 01.txt        # Journal entry for 2026-04-01
```

### Supported syntax (Zim + Markdown)

| Syntax | Type | Result |
|--------|------|--------|
| `====== text ======` | Zim | Heading 1 |
| `# text` | Markdown | Heading 1 |
| `**text**` | Both | Bold |
| `//text//` | Zim | Italic |
| `*text*` or `_text_` | Markdown | Italic |
| `__text__` | Zim | Underline |
| `~~text~~` | Both | Strikethrough |
| `''text''` | Zim | Monospace |
| `` `text` `` | Markdown | Monospace |
| `[[target]]` | Zim | Wiki link |
| `[[target\|label]]` | Zim | Labelled link |
| `[label](url)` | Markdown | Link |
| `{{image.png}}` | Zim | Image |
| `![alt](src)` | Markdown | Image |
| `* item` | Zim | Bullet list |
| `- item` | Markdown | Bullet list |
| `1. item` | Both | Numbered list |
| `[ ] text` | Zim | Unchecked checkbox |
| `[*] text` | Zim | Checked checkbox |
| `[x] text` | Zim | Crossed checkbox |
| `- [ ] text` | Markdown | Unchecked checkbox |
| `- [x] text` | Markdown | Checked checkbox |
| `'''` ... `'''` | Zim | Code block |
| ` ``` ` ... ` ``` ` | Markdown | Code block (with language) |
| `\| col \| col \|` | Both | Table |
| `$expr$` | LaTeX | Inline equation |
| `$$` ... `$$` | LaTeX | Block equation |
| `^{text}` | Zim | Superscript |
| `_{text}` | Zim | Subscript |
| `-----` | Zim | Horizontal rule |
| `---` or `***` | Markdown | Horizontal rule |

### Link resolution
- `[[PageName]]` — absolute from notebook root
- `[[Parent:Child]]` — hierarchical path
- `[[+SubPage]]` — relative to current page
- `[[:TopLevel]]` — explicit absolute
- `[[https://example.com]]` — external URL (opens browser)
