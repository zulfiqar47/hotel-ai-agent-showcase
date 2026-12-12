# Hotel AI Agent

<p align="center">
  <img src="https://commons.wikimedia.org/wiki/Special:FilePath/Lobby_Reception.jpg?width=960" alt="Hotel lobby reception at The Peninsula Paris" width="100%" />
</p>

<p align="center">
  <strong>A human-supervised AI assistant for hotel guest enquiries — explored through an engineering portfolio project.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-active%20development-orange" alt="Active development" />
  <img src="https://img.shields.io/badge/stage-prototype-blue" alt="Prototype" />
  <img src="https://img.shields.io/badge/Python-FastAPI-3776AB" alt="Python and FastAPI" />
  <img src="https://img.shields.io/badge/database-PostgreSQL-336791" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/AI-tool%20calling%20%7C%20RAG-purple" alt="Tool calling and RAG" />
</p>

> **Status:** Active development. This is a prototype, not a live hotel service or production booking system.  
> This public repository is the project showcase. The application source code is maintained in a separate private development repository.

## The opportunity

Hotel teams answer recurring questions about room availability, facilities, policies, reservations and guest services. An assistant that can find approved information and prepare consistent replies could reduce repetitive work and help staff respond more quickly.

The product direction is deliberately **human-supervised**: the assistant may prepare an action, but consequential booking operations must remain subject to authorised staff approval.

## Intended guest-enquiry journey

```mermaid
flowchart LR
    A[Guest enquiry] --> B[Understand intent]
    B --> C[Find approved hotel information]
    C --> D{Tool or action needed?}
    D -- No --> E[Draft response]
    D -- Yes --> F[Prepare proposed action]
    F --> G[Staff approval]
    G --> H[Authorised next step]
    E --> I[Reply to guest]
    H --> I
```

This is the target journey. It does not imply that all steps are currently integrated.

## Engineering at a glance

| Layer | Current approach |
|---|---|
| API | Python, FastAPI and Pydantic |
| Data | PostgreSQL |
| Identity | JWT authentication and password hashing foundations |
| AI | Enquiry classification and tool-calling prototypes |
| Knowledge | Document cleaning, chunking and embedding foundations |
| Retrieval | pgvector storage groundwork; semantic retrieval incomplete |
| Control | Bounded agent-loop and human-approval demonstrations |
| Quality | Automated tests and evaluation work in progress |

## Current implementation status

| Capability | Status |
|---|---|
| Booking API and database access | Prototype implemented |
| Registration and login | Implemented foundations; security hardening required |
| Enquiry classification | Prototype implemented; evaluation incomplete |
| Document ingestion | Cleaning and chunking in progress |
| Embeddings and vector storage | Foundation implemented |
| Semantic vector retrieval | Not complete |
| Tool calling | Prototype |
| Human approval | Demonstration; durable transaction handling incomplete |
| End-to-end booking completion | Not implemented |
| Production deployment and monitoring | Not demonstrated |

## Explore the project

The technical detail is split into focused pages so the README stays quick to scan while the engineering decisions remain inspectable.

| Guide | What it covers |
|---|---|
| [Hotel operator guide](docs/hotel-operator-guide.md) | Agent jobs, guest workflows, staff handover and hotel value in hospitality language |
| [System architecture](docs/architecture.md) | Components, boundaries, data flow and trust boundaries |
| [Guest enquiry workflow](docs/guest-enquiry-workflow.md) | Intent handling, retrieval, tool decisions and human approval |
| [Engineering, testing and security](docs/engineering-quality.md) | Scratch work, formal tests, quality gates, security and evaluation |
| [Roadmap and evidence](docs/roadmap-and-evidence.md) | What is built, what remains, and what evidence is required |

## Development discipline

Experiments and isolated practice exercises are kept separate from the core application. Temporary scratch scripts are not presented as the formal test suite. Relevant automated tests belong with the development codebase, and changes should be reviewed and tested before integration. See [Engineering, testing and security](docs/engineering-quality.md).

## Commercial hypothesis

**Potential buyers:** independent hotels and hotel groups with recurring guest-enquiry workloads.

**Potential value:** reduce repetitive manual enquiry handling, improve response consistency and support staff outside normal working hours.

This is a hypothesis, not validated demand. Customer discovery, measurable time savings, willingness to pay, competitor analysis and operating costs still need evidence.

## Prototype limitations and safe use

- Availability currently relies on sample or hardcoded data.
- A pending booking proposal is not yet persisted as a confirmed PostgreSQL booking.
- Approval/resume is a demonstration, not a durable, securely user-bound transaction.
- Complete semantic retrieval and realistic RAG evaluation remain outstanding.
- Authentication and authorisation require further hardening.
- No production deployment or live customer use is claimed.

**Do not use this prototype to process real guest bookings or sensitive guest information.**

## Image credit

The cover photograph, **“Lobby Reception” by Marketingppr**, depicts the interior of The Peninsula Paris. It is dedicated under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) and sourced from [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Lobby_Reception.jpg). The image is requested at 960 pixels wide to avoid loading the 10.06 MB original. It is illustrative only and does not depict this software or imply endorsement.

---

*An ongoing Agentic AI engineering portfolio project. Implementation claims and status will be updated only when verified.*
