<div align="center">

# TRICRAPER

**Autonomous Intelligence Swarm**

A multi-agent research and cybersecurity intelligence architecture for acquiring, organizing, reviewing and retrieving public technical information.

[Explore the project](https://tricraper.netlify.app/) · [Architecture](#system-architecture) · [Technology](#technology-stack) · [Project status](#project-status)

`Python` · `FastAPI` · `LangGraph` · `React` · `Qdrant` · `Redis`

</div>

---

## Overview

Tricraper is a research-oriented system for turning scattered, authorized public technical sources into a structured, searchable knowledge collection. The project explores how specialized agents, deterministic validation, human review and vector retrieval can work together without treating generated output as verified fact.

Rather than treating every collected document as equally useful, the design separates source discovery, synthesis, review and persistence. A dashboard provides a workspace for following jobs, inspecting records and managing the resulting knowledge base.

The [live project website](https://tricraper.netlify.app/) presents the project's overview, architecture, documentation, progress, preview, timeline and deployment information. This repository is a **public documentation and portfolio showcase**, not the runnable application or a release of the private source code.

## What Tricraper is designed to do

| Capability | Purpose |
| :--- | :--- |
| **Source discovery** | Identify relevant public, authorized technical resources and retain source context. |
| **Multi-agent synthesis** | Break a research workflow into distinct retrieval, writing, review and structuring responsibilities. |
| **Quality review** | Use a configurable quality threshold and a manual approval/rejection interface before accepting knowledge records. |
| **Structured knowledge** | Normalize reviewed information into JSON-compatible records and preserve provenance. |
| **Semantic and lexical retrieval** | Combine dense and sparse search using Qdrant, helping users find relevant concepts and exact terms. |
| **Dashboard and jobs** | Provide interfaces for chat, collection browsing, topics, schedules, review, dataset management and system status. |
| **Dataset maintenance** | Identify missing or invalid record fields and support reviewable cleanup and export workflows. |
| **Source discovery integration** | Explore a separate Vane-based research interface and storage integration. |

## System architecture

```mermaid
flowchart TD
    U[Researcher or scheduled topic] --> API[FastAPI gateway]
    API --> O[Workflow orchestration]
    O --> A[Scout: source discovery]
    A --> B[Scribe: synthesis]
    B --> C[Judge: quality review]
    C --> D{Review decision}
    D -->|Refine or reject| B
    D -->|Eligible| H[Human review when required]
    H --> E[Schema and storage]
    E --> Q[(Qdrant vector index)]
    E --> J[(JSONL records)]
    Q --> R[Retrieval and research chat]
    J --> R
    API <--> K[(Redis cache and job state)]
    API --> UI[React dashboard]
    R --> UI
    V[Vane research interface] -. Integration .-> API
```

This is the conceptual architecture, not a claim that every service is publicly deployed. The local implementation includes a FastAPI backend, Python agent modules, storage adapters, React interface, Vane integration and supporting service configuration.

### Agent responsibilities

| Agent / role | Input | Output |
| :--- | :--- | :--- |
| Scout / Research | Research topic | Candidate sources and extracted evidence |
| Scribe / Paper | Source material | Structured research draft |
| Judge / Reviewer | Draft and evaluation criteria | Review feedback and quality score |
| Schema | Accepted content | Validated structured record |
| Archivist / Storage | Reviewed record | Dataset entry and searchable representation |

The source configuration includes a minimum quality score of **7/10**. That threshold is an automated review aid, not a guarantee of accuracy. Final acceptance should consider source quality, freshness, provenance and human judgment.

### Data lifecycle

1. Define a research topic or question within an authorized scope.
2. Gather relevant public source material and preserve citations.
3. Synthesize a draft with clear separation between evidence and inference.
4. Review the draft using a quality rubric; reject or revise weak records.
5. Validate the accepted record's structure before storage.
6. Index approved material for search and retrieval.
7. Present results, review state and provenance to the researcher.

## Technology stack

| Layer | Technologies | Responsibility |
| :--- | :--- | :--- |
| API and data validation | Python, FastAPI, Pydantic | Service boundary, request handling and validation |
| Agent orchestration | LangGraph, Prefect | Multi-stage workflow design and execution |
| Model providers | Groq, OpenRouter, Ollama integrations | Configurable inference and synthesis |
| Source acquisition | WebClaw, Playwright, other extraction libraries | Authorized source retrieval and text extraction |
| Search and knowledge | Qdrant, FastEmbed | Dense and sparse retrieval |
| Record persistence | JSONL | Structured records, exports and archival workflows |
| Job state and cache | Redis, APScheduler | Caching, background state and scheduled work |
| Application dashboard | React 19, Vite 8, Tailwind CSS 4, Framer Motion | Research and review interfaces |
| Vane integration | Next.js, Drizzle ORM, SQLite | Complementary research and storage integration |
| Developer infrastructure | Docker Compose, pnpm, PowerShell, pytest | Local service setup, packaging and test workflows |

Third-party frameworks, libraries and tools belong to their respective authors. The project uses integrations rather than claiming authorship of those dependencies.

## Dashboard experience

The local application includes interfaces for:

- Research chat and query history
- Topic and job management
- Collection and dataset browsing
- Review and approval of knowledge records
- Scheduler, settings and system status
- Pipeline activity and source discovery

The public project website is a separate presentation of the project and its progress. The full local application's chat, inference, persistence and scheduling capabilities are not proven by the public website loading.

## Engineering principles

- **Provenance first:** retain the origin of collected material and distinguish source evidence from model-generated synthesis.
- **Review before trust:** treat model-generated summaries and quality scores as fallible; provide a review path.
- **Modular services:** isolate acquisition, reasoning, persistence and presentation so they can be maintained independently.
- **Inspectable records:** use validated structured records and traceable state transitions, not opaque ingestion.
- **Responsible research:** collect only information within an authorized scope; respect privacy, website terms and rate limits. Avoid collecting sensitive personal data or using the system to target individuals.

## Local implementation and setup notes

The separate local implementation contains a Python backend, React frontend, Vane workspace and service orchestration scripts. Its intended local workflow requires a suitable Python environment, Node.js and pnpm, configured model providers, and compatible Redis/Qdrant services. Depending on the chosen extraction and research integrations, additional local services may be required.

The source checkout defines development, backend test, frontend build and lint commands; this documentation-only repository does not contain those scripts or dependencies. Therefore cloning **this repository** does not install or run Tricraper. A runnable release, reproducible installation guide and pinned environment specification should accompany any future authorized source release.

## Verification and limitations

| Area | Evidence and status |
| :--- | :--- |
| Public project site | Home page returned HTTP 200 on 29 December 2026. |
| Application structure | Local source, agent modules, API route modules, package manifests and storage adapters inspected. |
| Research workflow | Architecture and source configuration reviewed; no new end-to-end external crawling or inference run performed for this publication. |
| Testing | Local source includes unit, integration, load and security test directories; the tests were not rerun for this README. |
| Production readiness | A successful website response does not establish the availability, scale, accuracy, security or performance of an operational research backend. |

No production-grade, accuracy, throughput or full security certification is claimed here. The system should be validated using authorized synthetic fixtures and human-reviewed research before operational reliance.

## Roadmap

- Improve reproducibility and document a reviewed local deployment baseline.
- Strengthen source attribution and transparent review evidence.
- Make evaluation and error-state tests repeatable with synthetic fixtures.
- Refine the accessible dashboard and research workflow.
- Establish an explicit source-release and data-licensing policy before publishing implementation or datasets.

## Project links

- **Project showcase:** [tricraper.netlify.app](https://tricraper.netlify.app/)
- **Project maintainer:** [Suryansh Mishra — @notrealsuryansh](https://github.com/notrealsuryansh)
- **Portfolio:** [about-suryansh.netlify.app](https://about-suryansh.netlify.app/)

---

<div align="center">

**Research · Review · Retrieve**

*This repository intentionally contains only the public project documentation.*

</div>