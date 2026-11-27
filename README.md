# My Dream Ecosystem

A personal project to make it easier to convert, read and listen to documents across devices.

## How it started

I've loved reading fanfiction for years, but I found myself having less time to read. Text-to-speech helped, although I wanted more natural-sounding narration. When I tried running voice models on my phone, I discovered a different problem: waiting for the audio to generate.

Instead of generating narration while listening, why not prepare the audiobook beforehand? And instead of paying for expensive cloud computing, why not use the laptop I already own?

That idea gradually became an ecosystem.

[Read the full story →](PROJECT_STORY.md)

## Explore the ecosystem

| Project | What I'm building | Showcase |
| --- | --- | --- |
| **Bud Reader** | A mobile reader for books and audiobooks, with offline listening and user-owned audio as priorities. | Mobile application — showcase pending |
| **Bud Reader Desktop** | A desktop reading application that uses local computing for audiobook preparation. The Windows reader is still being qualified; desktop audiobook support is currently focused on Ubuntu. | Desktop application — showcase pending |
| **SwitchMyDoc** | A document converter with 99 implemented conversion routes, PDF tools and automatic file expiration. | [Explore SwitchMyDoc](https://github.com/korakdas1/my-dream-ecosystem/tree/document-converter) |
| **Model Lab** | Experiments with voice quality, expressiveness, inference speed and resource usage on affordable hardware. | [Explore Model Lab](https://github.com/korakdas1/my-dream-ecosystem/tree/model-lab) |

## How I imagine it working

```mermaid
flowchart TD
    D["Your documents"] --> C["SwitchMyDoc<br/>Convert"]
    D --> P["Bud Reader Desktop<br/>Read and prepare audio"]
    D --> M["Bud Reader<br/>Read and listen"]
    C -.-> P
    C -.-> M
    L["Model Lab<br/>Voice research"] -.-> P
    L -.-> M
    P -. "Portable audiobooks and future synchronization" .-> M
```

The diagram shows the intended ecosystem, not a claim that all integrations are already implemented. The individual applications and research track are at different stages of development.

## What matters to me

**Local when possible. Home computing when useful. Cloud when convenient. The choice should always belong to the user.**

I want people to be able to keep their documents and generated audio, use them offline where possible, and move them between devices without being locked into one app.

This is a work in progress. I'm excited to keep building it, improving the narration experience and exploring ways to make capable AI tools accessible on hardware people already have.

## Trying the projects

Each published showcase describes its capabilities and limitations. Demonstrations, installation instructions and downloads will be linked from the corresponding project branch when available. This portfolio is not a claim that all applications are ready for public release.
