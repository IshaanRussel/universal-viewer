<div align="center">

<img src="logo.png" alt="Universal Viewer logo" width="120"/>

# Universal Viewer

**Open 212 file formats — documents, code, PDF, EPUB, images, 3D models, archives, audio and video — entirely in your browser.**
**No uploads. No accounts. Works offline.**

[Open the Live App](https://ishaanrussel.github.io/universal-viewer/) · [Report a Bug](https://github.com/IshaanRussel/universal-viewer/issues) · [Request a Feature](https://github.com/IshaanRussel/universal-viewer/issues) · [MIT License](LICENSE)

![Version](https://img.shields.io/badge/version-v8.8.4-4f46e5)
![License](https://img.shields.io/badge/license-MIT-green)
![Formats](https://img.shields.io/badge/formats-212-blue)
![Code languages](https://img.shields.io/badge/code_languages-32-0ea5e9)
![Uploads](https://img.shields.io/badge/uploads-0-success)
![Offline](https://img.shields.io/badge/offline-100%25-black)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-ff6d00)

</div>

---

## Table of Contents

- [About](#about)
- [Feature Highlights](#feature-highlights)
- [Supported Formats](#supported-formats)
- [Feature Guide](#feature-guide)
- [Settings and Customization](#settings-and-customization)
- [Keyboard and Touch Reference](#keyboard-and-touch-reference)
- [Privacy and Security](#privacy-and-security)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

---

## About

Universal Viewer (shown in the interface as **Universal File Viewer**) is a **privacy-first, single-file web application** that renders 212 file formats across 11 categories directly in your browser. Every file you open is processed **locally on your device** — nothing is uploaded, tracked, or sold.

The entire application — markup, styles, logic, and most format engines — ships inside **one `index.html` file** (~6 MB). That design choice is deliberate:

- **Portable** — copy the file anywhere and it still works, even without an internet connection.
- **Private by default** — there is no backend to send anything to.
- **Zero-install** — open a URL (or the file itself) and start viewing.

| | |
|---|---|
| **Formats supported** | 212, across 11 categories |
| **Code languages** | 32, with syntax highlighting — 4 run live in a sandbox |
| **Files uploaded** | 0 — all processing is local |
| **Network needed** | None for core viewing; optional features are consent-gated |
| **License** | MIT — free and open source |

---

## Feature Highlights

- **Universal viewing** — PDF, EPUB, DOCX, Markdown, images (including PSD, TIFF, JPEG XL, HEIC), audio, video, 3D models, GPS tracks, spreadsheets, fonts, archives, torrent metadata, and more.
- **Graceful with the unknown** — unrecognized files still open as text or a raw hex view. Nothing is a dead end. Magic-byte detection even catches mislabeled files (a `.dat` that is really a PNG opens as an image).
- **Browser-style tabs** — up to 12 files open at once, with reading position and zoom remembered per tab, and optional session restore after a reload.
- **Real editing** — text-based files (code, Markdown, RTF, subtitles, contacts, playlists and more) can be edited in place and saved back to your device with `Ctrl/Cmd+S`.
- **Sandboxed code execution** — Python, JavaScript, Lua and Ruby run inside workers with no access to your data, with a REPL line and a stop button for runaway loops.
- **Full reader experience** — continuous scroll, single page or double spread, right-to-left (manga) direction, chapter lists, immersive mode, autoscroll, and theatre mode with auto-hiding controls.
- **Media tools** — playback speed and gain for audio, frame capture and audio extraction for video, rotate/flip/resize/convert for images, and in-browser MKV-to-MP4 repair.
- **Music dock** — Spotify's official embed player with Premium sign-in and search, plus an offline mini-player for local playlists.
- **Notes** — a rich-text scratchpad with autosave and HTML export, always one click away.
- **6 themes** — Light, Warm, Claude, Claude Dark, Dark Blue and OLED Dark, plus adjustable interface scale and fonts.

---

## Supported Formats

The home screen showcase and the format registry define **11 categories**:

| Category | What it opens | What you can do |
|---|---|---|
| **Documents** | PDF, EPUB, MOBI, DOCX, PPTX, Markdown, TXT, RTF, CBZ comics, SRT/VTT subtitles, ICS calendars, VCF contacts, M3U playlists, EML/MSG email, Apple iWork, OpenDocument | Read, edit (plain-text kinds), search, and export. Fixed-layout files (PDF, PPTX) keep exact page positions; reflowable files (EPUB, MOBI) adapt to any screen |
| **Code** | 32 languages / 68 extensions — Python, JavaScript, TypeScript, Java, C, C++, C#, Go, Rust, Swift, Kotlin, PHP, Ruby, Lua, R, Perl, SQL, YAML, TOML/INI, Shell, PowerShell, LaTeX, Diff/Patch, Makefile, OCaml, Objective-C, Visual Basic, Batch, HTML, CSS, JSON, XML | Syntax highlighting, in-file search, beautify. Python, JavaScript, Lua and Ruby execute live in a sandbox |
| **Images** | JPEG, PNG, WebP, AVIF, GIF, PSD, XCF, KTX, TIFF, EXR (HDR), TGA, camera RAW, JPEG XL, HEIC | Rotate, flip, resize, format conversion. PSD opens as the flattened composite |
| **Audio** | MP3, WAV, FLAC, OGG, M4A, Opus, MIDI and more | Playback with speed and gain controls, WAV export, multi-file playlists. MIDI plays through a built-in synthesizer |
| **Video** | MP4, WebM, MKV and other browser-playable containers | Frame capture as an image, audio-track extraction, and MKV-to-MP4 repair without re-encoding |
| **3D Models** | GLTF/GLB, FBX, OBJ, STL, PLY, 3MF | Interactive PBR viewport: orbit, zoom, pan, relight. Shaded, textured, matcap and wireframe views |
| **Maps & GPS** | GPX, KML, GeoJSON, TCX | Offline vector track maps with distance, elevation and timing statistics — no map tiles fetched |
| **Spreadsheets & Data** | XLSX, ODS, CSV, Parquet, Jupyter notebooks (.ipynb) | Searchable, sortable tables. Notebooks render code cells and saved outputs |
| **Fonts** | TTF, OTF, WOFF, WOFF2 | Live type specimens at five sizes with a full character map |
| **Torrents** | .torrent metainfo | Decoded offline: trackers, file trees, piece details. It never downloads torrent content |
| **Archives & Raw Data** | ZIP, TAR, GZIP, RAR, 7z; any unrecognized binary | Browse archives entry-by-entry; any member opens in its own viewer. Unknown formats fall back to text or hex view |

---

## Feature Guide

### Opening files

- **Drag and drop** files anywhere onto the window, or press **View** (the **⋯** menu on a phone).
- Open a **single file or an entire folder** at once.
- Every file gets a **tab** (up to 12; configurable). Click to switch, middle-click or **x** to close.
- **Reading position and zoom are remembered per tab.**
- With session restore enabled, files under 10 MB are offered back after a page reload.

### Editing and saving

Any text-based file — source code, Markdown, RTF, subtitles, contacts, playlists and more — gets an **Edit** button. Save the edited copy to your device with `Ctrl/Cmd+S`.

### Running code

Python, JavaScript, Lua and Ruby execute in **sandboxed Web Workers** with no access to your files or data. Output appears in a terminal below the file; the terminal keeps a **REPL line** so you can type extra code after a run, and a **Stop** button kills infinite loops.

### Live preview

HTML and CSS files render **side-by-side with their source**. Scripts inside previews are disabled by default — one click enables them.

### Reader modes

For EPUB, PDF and comics:

- **Continuous scroll**, **single page**, or **double spread** layouts
- **Right-to-left direction** for manga
- **Chapter list** navigation
- **Immersive mode** and **theatre mode** (full-viewport with auto-hiding controls)
- **Autoscroll** with adjustable speed (x1–x10)

### Media tools

- **Audio**: playback speed, gain, WAV export. Drop several audio files at once and they become a playlist.
- **Video**: capture the current frame as an image, extract the audio track. Damaged MKV files can often be remuxed to MP4 in-page — first by lossless stream copy, then by re-encoding if needed.
- **Images**: rotate, flip, resize, and convert between formats — JPEG XL included through its decoder.

### Bookmarks

Highlight text in any document or code file to save a quote; add timestamp bookmarks during media playback. On a phone, a bottom bar offers **Bookmark**, **Note** (appends to Notes) and **Copy**. Everything is listed under Bookmarks.

### Notes

The **Notes** button (always visible in the top bar, outside Settings) opens a rich-text scratchpad with autosave and HTML export. It stays put while you browse files.

### Music dock

The **Music** button opens a dock with Spotify's official embed player:

- **Premium sign-in** plays full songs; without Premium, 30-second previews play (podcasts are always full-length).
- **Search** songs, artists and albums — or simply **paste a Spotify link**.
- While a local playlist tab is playing, the same dock works as an **offline mini-player**.
- Spotify is contacted **only when you open the dock**. To sign in you supply your own free Client ID from the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard) — the app shows you the exact redirect URI to register.
- `Shift+M` toggles the dock.

---

## Settings and Customization

The Settings panel (the cog in the top bar) always opens at the top — it never resumes where you left off. All values are stored in `localStorage` and validated against a typed schema, so a corrupted entry can never break the app.

| Section | Options |
|---|---|
| **Appearance — color** | 6 themes: Light, Warm, Claude, Claude Dark, Dark Blue, OLED Dark |
| **Appearance — size** | Interface scale (smaller / larger / auto), animation speed (Instant / Normal / Smooth & slow) |
| **Appearance — font** | Interface font: System, **Google Sans Flex**, **Anthropic Serif**, **JetBrains Mono**; editor & code font size (12–22 px) |
| **Files & tabs** | Auto-group audio into playlist tabs, multiple tabs on/off, confirm before returning home, session restore on/off, tab limit (2–12) |
| **Reading & documents** | Default reader layout (Continuous / Single / Double), reading direction (LTR / RTL manga), autoscroll speed (x1–x10), PDF adaptive tint, theatre auto-hide delay (1.5 s–10 s or never) |
| **Feedback** | Toast duration (Brief 1.5 s / Normal 3 s / Long 6 s) |
| **Privacy & cookies** | Change cookie preferences at any time (see [Privacy and Security](#privacy-and-security)) |

If webfonts are blocked by your cookie preferences, the font list gracefully shrinks to the built-in trio plus System, with a note explaining why and a shortcut to re-enable them.

---

## Keyboard and Touch Reference

| Action | Shortcut |
|---|---|
| Open files | `Ctrl/Cmd + O` |
| Save edited file | `Ctrl/Cmd + S` |
| Toggle music dock | `Shift + M` |
| Turn pages (readers) | `←` / `→` |
| Advance (readers) | `Space` |
| Autoscroll speed | `+` / `-` |
| Exit immersive mode | `Escape` |

**Touch:** pinch-zoom images (double-tap toggles Fit), swipe a drawer right to close it, tap the screen edges to turn pages. On phones, individual toolbar actions live in the **⋯** overflow menu with 40 px touch targets.

---

## Privacy and Security

**The privacy model is simple: your files never leave your device.**

- **No cookies, no analytics, no accounts.** Only essential local storage is used (theme, notes, bookmarks, preferences).
- **First-visit consent banner.** Every optional network feature is off until you allow it:

| Feature | Network use | Status |
|---|---|---|
| Core file viewing (all 11 categories) | None | Always offline |
| Spotify music dock | `open.spotify.com` | Off until opened and allowed |
| Python / Lua / Ruby runtimes | CDN fetch on first run | Off until allowed |
| JPEG XL decoder, MKV repair | CDN fetch on demand | Off until allowed |
| Google webfonts | Font fetch | Off until allowed |

- **Content Security Policy** — a strict CSP sits behind the sanitizer: script sources are pinned to the exact CDN hosts used; `object-src`, `base-uri` and `form-action` are fully closed.
- **Subresource Integrity (SRI)** — every static CDN tag carries a `sha384` hash with `crossorigin="anonymous"`, so a tampered CDN file is refused by the browser instead of executing. Heavy runtimes are injected lazily by the app with the same SRI verification.
- **Sandboxed execution** — code runners execute inside Web Workers with no access to your files or data; `eval`/`wasm` permissions exist only inside those workers.
- **No referrer** — requests are sent with `referrer: no-referrer`.

Details are also available in the in-app Cookie Policy (`#/cookies`) and Privacy Policy (`#/privacy`) pages.

---

## Architecture

### Single-file design

The whole product is **one `index.html`** (~6 MB, ~46,000 lines): HTML structure, all CSS, all application logic, and most format engines are in that single file. Core dependencies are **inlined and pinned** so the app renders and functions with zero network requests:

- **Tailwind CSS 3.4.16** — inlined pinned build (with recorded integrity hash)
- **marked 14.1.2** — inlined, renders Markdown offline
- **Highlight.js 11.9.0** — inlined, powers the 32-language syntax highlighting

### The open-file pipeline

```mermaid
flowchart LR
    A["Drop · picker · View"] --> B{"Identify format"}
    B -- "extension" --> C["FileFormatRegistry"]
    B -- "MIME type" --> C
    B -- "magic bytes" --> C
    C --> D["Registered handler<br/>(render / edit hooks)"]
    D --> E["Tab view"]
    C -- "unknown" --> F["Text / hex fallback"]
    F --> E
```

1. A file arrives via drag-and-drop, the file/folder picker, or the View action.
2. `FileFormatRegistry` resolves it by **extension**, then **MIME type**, then **magic bytes** — the byte-level check catches mislabeled files and redirects them to the real viewer.
3. The matched handler renders the file into its **tab**; each handler declares how to read the file (text / arrayBuffer / file) and whether it supports editing.
4. No match? The file still opens as **plain text or a raw hex view** — never rejected.

### Lazy-loaded runtimes

Heavy or rarely needed engines are **not** inlined. They are fetched on demand, verified against pinned `sha384` hashes, and loaded at most once per session (`ViewerUtils.loadScriptOnce` / `CdnAssets`):

| Component | Library (pinned version) | Powers |
|---|---|---|
| PDF.js | `pdf.js` 3.11.174 | PDF rendering (dedicated worker) |
| Pyodide | 0.26.4 | In-browser Python |
| fengari-web | 0.1.4 | In-browser Lua |
| Opal | 1.8.2 | In-browser Ruby |
| three.js | 0.170.0 (+ Draco, EXR/TGA loaders) | 3D model viewport |
| FFmpeg.wasm | 0.12.10 / core 0.12.6 | MKV-to-MP4 repair (~32 MB core fetched only on demand) |
| @jsquash/jxl | 1.3.0 | JPEG XL decoding |
| heic2any | 0.0.4 | HEIC image support |
| UTIF | 2.0.1 | TIFF decoding |
| mammoth | 1.8.0 | DOCX rendering |
| Spotify IFrame API | official embed | Music dock |

### Security hardening

- Exact-version pinning everywhere — no `@latest`, no floating URLs.
- `sha384` Subresource Integrity + `crossorigin="anonymous"` on every static tag.
- Strict CSP with pinned hosts; `object-src 'none'`, `base-uri 'none'`.
- Sandboxed Web Workers for code execution, isolated from your data.
- Typed, validated settings schema — corrupted `localStorage` entries are dropped, not applied.

### Project structure

```
universal-viewer/
├── index.html    # The entire application (HTML + CSS + JS + format engines)
├── logo.png      # App icon / favicon
├── LICENSE       # MIT License
└── README.md     # This file
```

---

## Getting Started

### Use it now

Open **[ishaanrussel.github.io/universal-viewer](https://ishaanrussel.github.io/universal-viewer/)** in any modern browser — desktop or mobile. Drag a file in and go.

### Run it locally

```bash
git clone https://github.com/IshaanRussel/universal-viewer.git
cd universal-viewer
# then simply open index.html in your browser
```

No build step, no dependencies to install. Note that Spotify sign-in requires the app to be served over `http(s)` (Spotify does not allow `file://` redirect URIs) — a quick `python3 -m http.server` in the repo folder is enough for local testing.

### Self-host it

Deploy the files to any static host — GitHub Pages, Netlify, Cloudflare Pages, or a plain web server. There is nothing to configure.

---

## Roadmap

- **v8.9 — Mobile app experience (planned):** an installable, app-like experience with a home screen, loading screen, and dedicated pages for settings, info and supported formats — beyond a wrapped website.
- **Continuous:** new formats, tools and improvements land regularly.

---

## Contributing

Contributions are welcome — this project is MIT-licensed and built in the open.

1. Fork the repository and create your branch from `main`.
2. Make your changes — remember the whole app lives in `index.html`, and all CDN dependencies must stay **version-pinned with SRI hashes**.
3. Test on both desktop and mobile viewports.
4. Open a [pull request](https://github.com/IshaanRussel/universal-viewer/pulls) — or [open an issue](https://github.com/IshaanRussel/universal-viewer/issues) for bugs and format requests first.

---

## License

Released under the [MIT License](LICENSE). You are free to use, copy, modify, merge, publish, distribute, sublicense and sell copies of the software.

---

<div align="center">

**Universal Viewer** — built by [Ishaan](https://github.com/IshaanRussel)

If you find it useful, consider giving the repo a star.

</div>
