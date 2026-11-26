# SwitchMyDoc

**Document conversion without the nonsense.**

SwitchMyDoc is a web-based document converter that I started because I was frustrated by conversion websites filled with advertisements and unnecessary steps. I wanted a straightforward experience without forced accounts, fake download buttons or misleading promises about conversion quality.

**Status: working application under active development.** The conversion backend, web interface and automated lifecycle are implemented. Unrestricted public uploads are not yet approved.

## What it does

Upload a document, detect its real format, choose a supported output, convert it and download the result.

The current implemented registry contains **99 conversion routes**, covering images, Office documents, PDFs, ebooks and selected text formats. PDF editing and multi-file tools are additional operations.

| Area | Capabilities |
| --- | --- |
| Documents | Word, PowerPoint, spreadsheets and OpenDocument conversion; selected legacy format modernization |
| Images | Common image format conversion and images to PDF |
| Ebooks | EPUB and FictionBook conversion, document-to-EPUB preparation and comic archive support |
| PDF tools | Merge, extract, reorder, rotate, delete, split, structural optimization and limited metadata removal |
| File lifecycle | Configurable expiration, access revocation and background cleanup |

See [supported formats and limitations](CAPABILITIES.md) for examples.

## Engineering

Built with Next.js, React, TypeScript, FastAPI, Python, PostgreSQL, Redis, Dramatiq and Docker Compose. Conversion engines operate separately from HTTP request handling. Conversion jobs, artifact storage and cleanup have distinct responsibilities.

See [architecture and reliability](ARCHITECTURE.md).

## Availability and next steps

This is a public portfolio showcase, not an unrestricted hosted conversion service or downloadable source distribution. The full implementation remains private. No credentials, deployment settings or private test data are included here.

The long-term goal is to connect conversion with the reading applications so users can prepare compatible documents without manually switching tools. Broader hosting, security qualification and ecosystem integration remain future work.

[Back to My Dream Ecosystem](https://github.com/korakdas1/my-dream-ecosystem)
