# Model Lab

**Status: research in progress.**

Model Lab is the experimental voice-research track of My Dream Ecosystem. I started it to explore how natural and expressive audiobook narration could become using hardware people already own, rather than requiring expensive cloud inference.

The aim is to evaluate existing text-to-speech models, understand their trade-offs and eventually explore fine-tuning or developing an original model. This branch is a curated research showcase, not a standalone application or a finished voice engine.

## Research areas

- Offline text-to-speech and CPU-based inference.
- Speech planning, pronunciation, reading pace and pauses.
- Voice quality and expressiveness versus speed and memory use.
- Reliable, interruptible audiobook preparation and recovery on constrained devices.
- Reproducible model, runtime and configuration comparisons.

## What has been explored

- Kokoro: genuine offline synthesis and controlled desktop and Android performance experiments.
- Qwen and Chatterbox: candidate expressive renderers and experimental evaluation workflows.
- Kokoro prosody: controlled changes to speech rate and silence handling, with listening quality still to be established.

Read the [selected experimental results](RESULTS.md) and [research roadmap](ROADMAP.md).

## Scope of this showcase

This branch contains only original research summaries and plans. It does not distribute model weights, voice samples, runtime binaries, internal code or datasets. The named models are third-party projects, not models trained by me. No claim of production qualification, redistribution clearance or completed fine-tuning is made.

[Back to the ecosystem](https://github.com/korakdas1/my-dream-ecosystem)
