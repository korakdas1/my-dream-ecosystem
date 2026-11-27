# Bud Reader Desktop

A private, offline desktop reader for EPUB and plain-text books, built with
Tauri 2 (Rust) and React/TypeScript. Books stay in a local Library on the user's
computer. There is no account, cloud sync or telemetry, and opening a book never
contacts the network.

> **About this branch.** This is a documentation-only overview of the project.
> The application source code and installers are not published here yet.

## What it does

- Imports UTF-8 `.txt` and reflowable `.epub` files. The app keeps an exact copy
  of each original and can export it again unchanged.
- Shows books in a Library with covers or a list, reading-status filters, sorting
  and shelves.
- Provides a quiet reading view with chapter navigation, paragraph bookmarks and
  notes, and a reading position that is saved automatically.
- Offers appearance settings (light/dark theme, text size, line spacing, line
  length, reduced motion), keyboard shortcuts and a command palette (`Ctrl+K`).
- Renders EPUB content through a restricted, typed renderer. Publisher scripts,
  stylesheets, frames and remote resources are never executed or loaded.

## Engineering highlights

- **Rust owns the data.** The web interface calls a fixed allowlist of IPC
  commands. It has no generic file system, shell or HTTP access.
- **Safe rendering of untrusted books.** EPUBs are bounded in size and count,
  then converted into a typed block format (`safe-blocks-v1`), under a strict
  content security policy.
- **Durable storage.** The Library is stored in SQLite with versioned schemas.
  Writes are atomic and never overwrite an existing file. Reading positions are
  tied to the exact source revision.
- **Isolated narration engine (Linux, in development).** Offline neural speech
  runs in a separate worker process inside a bubblewrap sandbox with seccomp
  and resource limits. Inputs are pinned by size and SHA-256, and voice
  downloads happen only after the user asks.
- **Tested.** 521 frontend tests (Vitest) and 361 model-free Rust tests run on
  synthetic data. Ubuntu and Windows builds are checked in CI.

More detail: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Platform status

| | Ubuntu 24.04 (x86-64) | Windows 10/11 (x64) |
| --- | --- | --- |
| Library, import, reading, notes, export | Working | Working |
| Narration and audiobooks | In development; not in installer builds | Not supported |
| Public installers | Not yet published | Not yet published |

The two platforms do not have feature parity.

## Status and limitations

- Public installers are pending: the Windows installer still needs code signing,
  and physical desktop acceptance testing is not finished.
- Narration requires a native speech runtime (sherpa-onnx and ONNX Runtime) and
  a voice model (Kokoro). Their redistribution in this project's installers has
  not been cleared, so they are not included.
- PDF and fixed-layout EPUB are not supported.

## Licence

No licence has been granted for this project yet. All rights are reserved.
