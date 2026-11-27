# Bud Reader

A privacy-conscious Android document reader with on-device narration and audiobook preparation.

Built to make reading and listening feel like one experience, while keeping documents and generated audio under the reader’s control. **Active prototype · live demonstration available · public APK distribution pending compliance.**

[Actual app screenshots](screenshots/) · [Validation and limitations](evidence/VALIDATION.md) · [Ecosystem story](PROJECT_STORY.md)

## Read, listen, prepare

- **Read locally:** EPUB, PDF and plain-text import, chapter navigation, bookmarks and reading progress. PDF text quality depends on the document; scanned/image-only pages are not guaranteed to provide readable text. Complex layouts and DRM-protected books are outside this demonstration.
- **Choose a reading atmosphere:** Rubric and Hearth visual editions, with light/dark appearance and reading controls in the existing WebView interface.
- **Listen now:** Android system TTS remains the baseline speech path; local neural audiobook preparation is a separate capability.
- **Download a voice deliberately:** the private prototype downloads the Bella English pack, checks its exact inventory and integrity, and installs it in app-controlled storage before use.
- **Prepare a chapter:** frozen spoken-text snapshots, durable passage audio and recoverable job state keep expensive synthesis separate from live playback. Prepared listening and chapter WAV export are implemented; their final UI acceptance is listed below.

## Actual application

These are genuine Pixel 6 captures of the private application, using **The Garden Lantern**, an original synthetic demonstration book. They are not design mockups. Captured before the subsequent preparation-start correction; these reading and voice surfaces were unchanged by that correction. No personal books or private network details are shown.

<p>
<img src="screenshots/reader.png" width="260" alt="Bud Reader showing The Window, the first chapter of the original synthetic book The Garden Lantern, with chapter progress and reading tools">
<img src="screenshots/voice-installed.png" width="260" alt="Voices and downloads showing Bella English US verified and installed on the phone">
</p>

## Demonstration status — 27 November 2026

| Journey | Evidence / acceptance |
| --- | --- |
| Real Bella download and verified installation | Physically verified; retained on demo phone |
| Synthetic EPUB import and opening | Physically verified |
| Chapter preparation | Owner confirms preparation is progressing after the start correction; completion not yet confirmed |
| Prepared listening | Implemented; final owner listening confirmation pending |
| Save chapter as WAV | Implemented; final owner export confirmation pending |
| Stop / Continue and broader lifecycle | Foundation checks exist; integrated UI, long background operation and process-death acceptance remain pending |

For the live demonstration: open the imported book → Reading tools → More options → Audiobook → Prepare this chapter. Once ready, use Listen and Save chapter as WAV. Keep the prototype open during preparation. Do not present pending steps as completed tests.

## Architecture and engineering

```mermaid
flowchart LR
    A[Local EPUB / PDF / text] --> B[Kotlin import and reader model]
    B --> C[WebView reading UI: Rubric / Hearth]
    B --> D[Frozen spoken-text snapshot]
    V[Explicit voice download] --> I[Verified app-owned pack]
    I --> N[Serialized native inference]
    D --> J[Durable chapter job]
    J --> N
    N --> P[Validated durable passage audio]
    P --> L[Prepared playback]
    P --> W[Chapter WAV export]
    C --> T[Android system TTS]
```

Kotlin coordinates Android lifecycle, storage and a restricted UI bridge. Kokoro through Sherpa-ONNX runs on a single native owner thread. Stop prevents further work and lets an active native call drain safely. Snapshot and render identities prevent stale text or changed voice settings from silently reusing incompatible audio. Writes are validated before completion is recorded; resource gates protect memory, storage and thermal headroom.

Local reading requires no mandatory account. The neural path synthesizes on the phone after an explicit voice download; book text is not uploaded for that synthesis. Optional network features are separate from this local workflow. Export uses Android’s destination picker; a selected cloud provider controls its own upload.

## Measured, with limits

A prior **Pixel 6, charging, Kokoro INT8 / Bella** qualification used a 20-minute generation window repeating three original short synthetic passages. It durably produced **232 passages / 622.73 seconds of audio** in **1,209.17 seconds including drain**, with pipeline real-time factor **1.94** (lower is faster; this is slower than real time). Peak sampled PSS was **656.83 MiB**, including final integrity/drain checks. Model initialization was excluded.

This is a bounded native foundation measurement, **not a whole-book benchmark or a measurement of the final integrated UI**. [Evidence scope and validation](evidence/VALIDATION.md).

## Availability and current limits

The working private neural prototype is available for a live demonstration. **No APK or GitHub Release is offered here.** The retained Sherpa-ONNX 1.13.0 runtime contains GPL-covered eSpeak components; combined distribution terms, corresponding-source delivery and complete notices remain unresolved. Removing weights alone does not resolve the embedded runtime obligations. No eligible alternative reading-demo APK was established for this submission.

The current neural demonstration is one bounded chapter, one qualified English voice and app-open operation. Whole-book/background reliability, broader device coverage, complete accessibility/perceptual acceptance and final playback/export acceptance remain work in progress. This showcase contains documentation and genuine screenshots, not the proprietary application implementation, model binaries or signing material.
