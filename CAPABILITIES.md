# Supported capabilities

The implementation includes 99 registered, implemented conversion routes. Not every source can convert to every target. The conversion catalog distinguishes implemented routes from planned formats.

| Input | Selected implemented outputs |
| --- | --- |
| DOCX | PDF, ODT, EPUB |
| DOC | DOCX, PDF |
| ODT | DOCX, PDF, EPUB |
| PPT / PPTX / ODP | PDF; selected modernization and Office/OpenDocument pairs |
| XLS / XLSX / ODS | PDF; selected modernization and Office/OpenDocument pairs |
| CSV / XLSX | CSV to XLSX and XLSX to CSV |
| TXT / HTML / Markdown | PDF, EPUB; Markdown also supports HTML |
| PDF | PNG, JPEG, TXT, EPUB, CBZ |
| EPUB | PDF, HTML, TXT |
| FB2 | PDF, HTML, TXT, EPUB |
| CBZ | PDF |
| Common images | Selected PNG, JPEG, WebP, BMP, TIFF, GIF, ICO and AVIF targets, and PDF |
| HEIC / HEIF and SVG | Selected image or PDF outputs |

## Additional PDF and multi-file operations

Merge PDFs, combine images into a PDF, extract or rearrange pages, rotate pages, delete pages, split documents, structurally optimize PDFs and remove selected document metadata. These operations are separate from the 99 conversion routes.

## Important limitations

- PDF text extraction and PDF-to-EPUB use selectable text, not OCR. Reflowable EPUB does not promise preservation of the original page layout or images.
- Office and ebook conversions are best-effort; complex layouts may not survive conversion unchanged.
- HEIC output, PDF-to-Office, OCR, MOBI/AZW3/KFX and audio/video conversions are not implemented.
- Password-protected documents and macro-enabled Office documents are rejected. Some animated image formats are unsupported.
- PDF optimization is structural rather than general-purpose image recompression. Metadata removal is not forensic anonymization.

The format list describes implemented software capabilities, not a promise of perfect fidelity or availability of an unrestricted public service.
