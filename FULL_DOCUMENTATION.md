# Zim Wiki for Android — Documentation

> A native Android client for Zim Desktop Wiki notebooks.
> Read, edit, and organise your wiki pages on your phone.

---

## Overview

Zim Wiki for Android brings the Zim Desktop Wiki experience to Android. It reads and writes the exact same plain-text files that the desktop application uses, so you can seamlessly work across devices.

### Key Features

- **Full Zim wiki format support** — headings, bold, italic, underline, strikethrough, monospace, links, lists, checkboxes, code blocks, images, tables, superscript, subscript, horizontal rules
- **Markdown support** — `# headings`, `*italic*`, `` `code` ``, `[links](url)`, ` ```code blocks``` `, `- [x] checkboxes`, pipe tables
- **LaTeX equations** — inline `$x^2$` and block `$$\int f(x) dx$$` rendered via KaTeX (cached for offline use)
- **Syntax-highlighted editor** — live colour-coding of wiki markup while you type
- **Autosave** — saves automatically after 3 seconds of inactivity, so you never lose work
- **Backup protection** — creates `.bak` backup files before every save
- **Conflict detection** — warns you if a file was changed externally before overwriting
- **Spell check** — Android system spell checker enabled in the editor
- **Open attachments** — tap images, PDFs, or any linked file to open with another app
- **Share pages** — share any page as plain text via messaging, email, or clipboard
- **External links** — web URLs open in your default browser
- **Journal plugin** — one-tap creation of date-organised diary pages
- **Task list** — aggregated view of all checkboxes from every page
- **Session memory** — reopens your last notebook and page automatically
- **Dark cyberpunk theme** — Daltonism-safe colour palette (amber, cyan, magenta)
- **No cloud required** — everything stays on your device as plain text files

### Screenshots

The app features a dark cyberpunk-inspired interface with the official Zim Wiki globe logo. The navigation drawer shows your page tree on the left. The main view renders wiki content with full formatting. The editor provides syntax highlighting and a formatting toolbar.

---

## Getting Started

### Requirements

- Android 8.0 (Oreo) or newer
- A Zim notebook folder on your device (or use the included sample)

### Installation

Download the APK and install it on your device. You may need to enable "Install from unknown sources" in your phone's Settings → Security.

### First Launch

1. Open the app — you will see the welcome screen with the Zim globe logo
2. Tap **Open Notebook**
3. Navigate to a folder containing a `notebook.zim` file
4. Select the folder — your notebook loads

The app remembers your last notebook. Next time you open it, you go straight to where you left off.

---

## Using the App

### Reading Pages

Tap any page in the navigation drawer (swipe from the left edge or tap the ☰ menu icon). Pages render with full formatting:

- **Headings** appear in different sizes with underlines for H1/H2
- **Bold**, *italic*, underline, and ~~strikethrough~~ text renders correctly
- **Links** are highlighted and tappable — internal links navigate to the target page, external URLs open in your browser
- **Code blocks** appear with monospace font on a tinted background, with language labels when specified
- **Tables** render with header rows, borders, and horizontal scrolling for wide tables
- **LaTeX equations** render beautifully using KaTeX (requires internet on first load to download the library)
- **Images** from the page's attachment folder display inline
- **Checkboxes** show their status visually (open, completed, cancelled)

### Navigating

- **Breadcrumb bar** at the top shows your current location (e.g., Home > Projects > Design). Tap any segment to jump to that level.
- **Back button** in the toolbar returns to the previous page (history is maintained)
- **Links** in page content are tappable for navigation
- **Search** in the drawer finds pages by name or content

### Editing Pages

1. Tap the **pencil icon** ✏️ in the toolbar
2. The raw wiki markup appears in a syntax-highlighted editor
3. Use the **formatting toolbar** at the top for quick insertion:
   - Bold, Italic, Underline, Strikethrough
   - Code, Link, LaTeX
   - Heading, Bullet list, Numbered list, Checkbox
   - Table template, Horizontal rule, Code block
4. Tap **Save** to save and return to the rendered view
5. Tap **Cancel** to discard changes

The editor highlights different markup elements in different colours: amber for headings, cyan for links, electric blue for code, yellow for LaTeX, teal for tables.

**Autosave:** The app saves your work automatically after 3 seconds of inactivity. You do not need to tap Save to keep your changes — they are saved in the background. The Save button saves and returns you to the rendered view.

**Spell check:** Android's system spell checker is enabled. Misspelled words will be underlined and you can tap them for suggestions.

**Backup:** Every time a page is saved, the previous version is kept as a `.bak` file in the same folder. If something goes wrong, you can recover the previous version.

**Conflict detection:** If the file was modified by another app or by syncing while you had it open, the app will warn you before overwriting. You can choose to overwrite or cancel.

### Sharing Pages

1. Tap the **⋮** (three dots) menu in the toolbar
2. Tap **Share page**
3. The page content is shared as plain text via Android's share sheet
4. Choose any app: messaging, email, notes, clipboard, etc.

### Opening Attachments

- **Images** in your notes are displayed inline. Tap any image to open it in your phone's gallery or image viewer.
- **File links** (PDFs, documents, etc.) open with the appropriate app on your phone via Android's app chooser.
- **Web links** open in your default browser.

### Creating Pages

1. Open the drawer and tap **New Page**
2. Enter a page name
3. For nested pages, use colons: `Projects:MyProject:Design`
4. Tap **Create** — the page is created with a title heading and opened for editing

### Deleting Pages

1. Tap the **⋮** (three dots) menu in the toolbar
2. Tap **Delete page**
3. Confirm in the dialog — the page and any child pages are removed

### Journal

Tap the **calendar icon** 📅 in the toolbar to open today's journal entry. If it does not exist, it is created automatically with the structure:

```
Journal/
  2026/
    04/
      01.txt    ← "Tuesday 01 April 2026"
```

This matches the Zim Desktop Wiki's journal plugin format.

### Task List

Tap the **checklist icon** ☑️ in the toolbar to see all checkboxes from every page in your notebook, grouped by status:

- **Open** tasks first (unchecked)
- **Completed** tasks (checked)
- **Cancelled** tasks (crossed out)

Tap any task to jump to the page it is on.

### Refreshing

If you have edited your notebook on your desktop computer and want to pick up the changes on your phone:

1. Sync your notebook folder to your phone (via Syncthing, Dropbox, Google Drive, USB, etc.)
2. In the app, tap **⋮ → Refresh from source**
3. The app re-reads the notebook from the original location

---

## Supported Syntax

The app understands both Zim wiki syntax and Markdown syntax. You can mix them freely.

### Text Formatting

| What you type | What you get | Format |
|---------------|-------------|--------|
| `**bold**` | **bold** | Both |
| `//italic//` | *italic* | Zim |
| `*italic*` or `_italic_` | *italic* | Markdown |
| `__underline__` | underline | Zim |
| `~~strikethrough~~` | ~~strikethrough~~ | Both |
| `''monospace''` | `monospace` | Zim |
| `` `monospace` `` | `monospace` | Markdown |
| `^{superscript}` | superscript | Zim |
| `_{subscript}` | subscript | Zim |

### Headings

Zim uses equals signs (more = means higher level):
```
====== Heading 1 ======
===== Heading 2 =====
==== Heading 3 ====
=== Heading 4 ===
== Heading 5 ==
```

Markdown uses hash signs:
```
# Heading 1
## Heading 2
### Heading 3
```

### Links

```
[[PageName]]                    Zim wiki link
[[PageName|Display Text]]      Zim link with label
[[https://example.com]]         External URL (Zim)
[Display Text](https://...)     Markdown link
[[+SubPage]]                    Relative link (child of current page)
[[:TopLevel]]                   Absolute link from root
```

### Images

```
{{./photo.jpg}}                 Zim image (from page attachments)
{{./photo.jpg|My Photo}}        Zim image with alt text
![My Photo](./photo.jpg)        Markdown image
```

Images are loaded from the page's attachment folder (a subfolder with the same name as the page).

### Lists

```
* Bullet item                   Zim bullet list
- Bullet item                   Markdown bullet list
	* Nested item               Tab-indented for nesting
1. Numbered item                Numbered list
```

### Checkboxes

```
[ ] Open task                   Zim unchecked
[*] Completed task              Zim checked
[x] Cancelled task              Zim crossed out
- [ ] Open task                 Markdown unchecked
- [x] Completed task            Markdown checked
```

### Code Blocks

Zim style:
```
'''
def hello():
    print("Hello!")
'''
```

Markdown style (with optional language):
````
```python
def hello():
    print("Hello!")
```
````

### Tables

```
| Name    | Role      | Status |
|---------|-----------|--------|
| Alice   | Developer | Active |
| Bob     | Designer  | Away   |
```

The first row becomes the header (bold, highlighted background). The separator row (`|---|---|`) is optional but recommended.

### LaTeX Equations

Inline: `The formula is $E = mc^2$ which shows...`

Block:
```
$$
\int_{-\infty}^{\infty} e^{-x^2} dx = \sqrt{\pi}
$$
```

LaTeX is rendered using KaTeX. An internet connection is needed the first time to load the KaTeX library (it is cached after that).

### Horizontal Rules

```
-----                           Zim (5+ dashes)
---                             Markdown (3+ dashes)
***                             Markdown (3+ asterisks)
```

---

## File Format

### Page Files

Every page is a plain `.txt` file with a header block:

```
Content-Type: text/x-zim-wiki
Wiki-Format: zim 0.6
Creation-Date: 2026-04-01T10:30:00+00:00

====== Page Title ======

Your content here.
```

### Notebook Structure

```
my-notebook/
├── notebook.zim              ← Identifies this as a Zim notebook
├── Home.txt                  ← A page called "Home"
├── Projects.txt              ← A page called "Projects"
├── Projects/                 ← Child pages of "Projects"
│   ├── Website.txt           ← "Projects:Website"
│   └── Website/
│       └── Design.txt        ← "Projects:Website:Design"
└── Journal/
    └── 2026/
        └── 04/
            └── 01.txt        ← Journal entry for April 1, 2026
```

- Page names use **underscores** in filenames but display as **spaces** in the app
- Nested pages live in a **subfolder** with the same name as the parent page
- The `notebook.zim` file contains the notebook name and configuration
- All files are plain text — you can edit them with any text editor

---

## Technical Details

### Build Information

| Component | Version |
|-----------|---------|
| Android Gradle Plugin | 9.1.0 |
| Kotlin | 2.2.10 (built-in) |
| Gradle | 9.4.1 |
| Compose BOM | 2025.03.01 |
| Min Android version | 8.0 (API 26) |
| Target Android version | 16 (API 36) |

### Permissions

- **Storage access** — to read and write notebook files
- **Internet** — to load the KaTeX library for LaTeX rendering (cached after first use for offline access)

### Architecture

The app is built with Kotlin and Jetpack Compose using the MVVM pattern:

- **Parser** — converts wiki text to an abstract syntax tree (AST) and back
- **Repository** — handles file I/O with automatic backup, notebook scanning, and search
- **ViewModel** — manages application state, autosave, conflict detection, and user actions
- **UI** — renders the AST as native Android UI components

All data stays as plain text files. There is no database. This ensures full compatibility with the desktop Zim application.

### Project Statistics

- **14 Kotlin source files** totalling ~4,450 lines
- **2 test files** totalling ~740 lines
- **45+ parser unit tests** covering headings, formatting, links, lists, checkboxes, code blocks, tables, LaTeX, round-trip serialization
- **20+ repository unit tests** covering file I/O, notebook loading, search, page creation/deletion, backup

---

## FAQ

**Q: Can I use this alongside Zim Desktop Wiki?**
A: Yes. The app reads and writes the same file format. Sync your notebook folder between devices using any tool (Syncthing, Dropbox, Google Drive, USB).

**Q: Does it need an internet connection?**
A: Only the first time you view a LaTeX equation (to download the KaTeX library). After that, LaTeX is cached and works offline. Everything else works fully offline.

**Q: Where are my files stored?**
A: When you open a notebook, the app copies it to internal storage for reliable access. Edits are saved back to the original location. Your files remain as plain `.txt` files. A `.bak` backup of the previous version is kept alongside each file.

**Q: Can I edit the files with another app?**
A: Yes. They are plain text. Any text editor can open them. The app will detect if a file has been modified externally and warn you before overwriting. You can also use "Refresh from source" in the ⋮ menu to pick up external changes.

**Q: Will I lose my work if the app crashes?**
A: The app autosaves every 3 seconds while you are editing. Even if the app is closed unexpectedly, at most 3 seconds of typing is lost. Previous versions are also backed up as `.bak` files.

**Q: Can I open PDFs and other files linked in my notes?**
A: Yes. Tap any file link (PDF, image, document, etc.) and Android will offer to open it with an appropriate app on your phone. Tap images displayed in notes to view them full-screen in your gallery app.

**Q: Why is the theme dark?**
A: The app uses a cyberpunk-inspired dark theme designed to be accessible for people with colour vision deficiency (Daltonism). It avoids red-green colour distinctions and uses amber, cyan, and magenta instead.

**Q: Can I change the theme colours?**
A: Yes. Edit `Theme.kt` in the source code. All colour constants are at the top of the file.

**Q: Does it support Zim desktop plugins?**
A: The Journal and Task List plugins are reimplemented natively. Other desktop plugins (which are Python/GTK scripts) cannot run on Android directly, but their functionality can be reimplemented in Kotlin.

**Q: How do I report bugs?**
A: Open an issue on the project's GitHub repository with steps to reproduce the problem, the error message (if any), and your Android version and phone model.

---

## License

This project is licensed under the GPL-2.0 license, matching the Zim Desktop Wiki project. The Zim wiki format and file structure are documented openly. This app is independent of the desktop Zim project but fully compatible with it.
