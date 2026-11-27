# Evidence scope

Submission snapshot: 27 November 2026. The installed candidate includes BR-A2.1, BR-A2.2 and the R1 preparation-start correction.

The correction moves WebView authority checks to the UI thread and retires a failed setup acknowledgement before claiming a job. Five focused JVM regressions passed; the corrected application assembled and package isolation passed. Seventy-eight host safety/authority tests passed. A preceding broader test attempt was stopped because whole-book fixtures were incompatible with the intentionally chapter-only private variant; it is not counted as a pass.

Both application and retained instrumentation APK identities matched after the safe application-only update. This proves artifact identity, not audible playback or export success. Owner reports preparation is progressing. Prepared listening, completed chapter export, integrated Stop/Continue and broader lifecycle acceptance remain pending.

The earlier Q3 physical pilot used a 512-unit synthetic snapshot repeating three original warm passages, completed 232 units in the bounded window and drain, and produced 622.732583 seconds of audio. Native synthesis total was 1,098.975 seconds; pipeline wall time was 1,209.168 seconds. Native RTF: 1.764762; pipeline RTF: 1.941713. Peak sampled PSS: 656.833 MiB. All recorded audio samples were finite; clipped sample count was zero. These numerical checks do not replace listening review or establish performance on arbitrary books.

Screenshots were visually reviewed: only original synthetic book content and voice-installation status are included. No new phone operation, build, model download or benchmark was performed for publication. No downloadable binary passed the distribution gate; no release or fabricated download link is provided.
