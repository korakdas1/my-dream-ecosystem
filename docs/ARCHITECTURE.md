# Architecture

Bud Reader Desktop is a Tauri 2 application. A React/TypeScript interface runs
in the system web view (WebKitGTK on Linux, WebView2 on Windows). A Rust core
owns storage, validation and file access.

```
┌──────────────────────── Web view (strict CSP) ────────────────────────┐
│ React UI: Library · Reader · Settings · Audiobooks/Voices (Linux)      │
└───────────────┬────────────────────────────────────────────────────────┘
                │ allowlisted IPC commands only
┌───────────────▼──────────────── Rust core ─────────────────────────────┐
│ Library (SQLite) · original bytes · EPUB/TXT parsing to safe blocks    │
│ reading positions · notes/bookmarks · shelves · native file dialogs    │
│ Linux only: audio service ──► isolated audio worker process            │
└────────────────────────────────────────────────────────────────────────┘
```

## Key design decisions

- **Rust owns the data.** The interface never touches the file system. It calls
  a fixed list of IPC commands. There is no generic file, shell or HTTP access
  from the web view.
- **Originals are kept exactly.** Imported files are stored byte for byte and can
  be exported unchanged, without overwriting an existing file.
- **Safe rendering.** Books are converted into `safe-blocks-v1`: a bounded, typed
  block representation. Publisher HTML, scripts, CSS, frames and remote resources
  are never executed or loaded. The content security policy allows only the
  app's own scripts and styles and blocks remote connections.
- **Stable positions.** A reading position is tied to the source revision,
  representation and paragraph index. Appearance changes never rewrite it. Saves
  carry increasing sequence numbers so that a stale session cannot overwrite a
  newer one.
- **Bounded input.** EPUB archives are size- and count-limited, including the
  expanded size of the reading order, before anything is parsed.
- **Isolated audio (Linux).** Speech synthesis runs in a separate worker process
  inside a bubblewrap sandbox with seccomp and resource limits. Model files and
  runtime libraries are verified against pinned sizes and SHA-256 hashes before
  use. Listening position is stored separately from reading position. Other
  platforms report audio as unsupported instead of failing.

## Voice setup (Linux, in development)

Nothing is downloaded automatically, and opening the app or a book is always
silent.

1. The user explicitly chooses to download a voice. The app fetches one pinned
   archive from the official sherpa-onnx release (Kokoro English v0.19, Bella
   voice).
2. The archive must match a pinned size and SHA-256. It is extracted in a
   bubblewrap sandbox, and every file must match a pinned inventory.
3. The user previews the voice before selecting it. An unavailable engine is
   reported as unavailable; it never silently falls back to another voice.

## Storage and testing

- The Library and audio stores are separate SQLite databases with versioned
  schemas, kept in the per-user application data folder.
- Frontend: 35 Vitest files (521 tests) covering the Library, Reader, selection,
  notes, command palette and audio interface states.
- Rust: 361 library tests that need no model. They use synthetic data and
  temporary directories.
