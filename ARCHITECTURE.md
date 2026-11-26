# Architecture and reliability

SwitchMyDoc separates the web experience, durable conversion-job state, document processing and temporary file cleanup.

```mermaid
flowchart TD
    U[Browser] --> W[Next.js web interface]
    W --> A[FastAPI]
    A --> D[(PostgreSQL job metadata)]
    A --> S[(Document and artifact storage)]
    A --> Q[Redis / Dramatiq]
    Q --> C[Conversion worker]
    C --> S
    C --> D
    T[Lifecycle scheduler] --> Q
    Q --> L[Lifecycle cleaner]
    L --> S
    L --> D
```

## Responsibilities

| Component | Responsibility |
| --- | --- |
| Web interface | File selection, supported targets, conversion controls, status and downloads |
| API | Upload validation, format detection, job creation, status and artifact access |
| Conversion registry | Explicit supported source-to-target routes and engine selection |
| PostgreSQL | Durable conversion metadata and job state |
| Redis / Dramatiq | Background task delivery |
| Conversion worker | Document processing using appropriate engines, including LibreOffice, Pillow, PDFium, pypdf and openpyxl |
| Storage | Input documents, outputs and generated artifacts |
| Cleaner and scheduler | Expiration, cleanup and recovery independently of document processing |

The upload and conversion actions are distinct: selecting a file does not itself authorize conversion. The worker claims a queued job before processing. Conversion engines execute outside the web API.

## Privacy and reliability

Files have configurable retention windows. Download access can expire before physical deletion finishes; cleanup is reconciled in the background. A delete request revokes access and requests cleanup, which may be delayed by active writes or storage failures. Limited job metadata has a separate retention policy.

The system treats uploaded documents as untrusted input, with format checks, resource limits and isolated processing paths. These measures reduce risk but are not a complete security guarantee. General malware scanning is not implemented, and unrestricted public uploads require further security qualification.

## Validation and status

The private implementation includes unit tests, frontend quality checks, container integration tests and browser end-to-end tests. The selected private source checkpoint passed its recorded GitHub Actions run. No fresh conversion tests or deployment verification were performed for this public documentation snapshot.

The future goal is to reuse compatible document-conversion capabilities in the reading ecosystem. Cross-product integration and broader hosting remain separate development phases.
