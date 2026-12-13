# Hotel AI Agent

<p align="center">
  <img src="https://commons.wikimedia.org/wiki/Special:FilePath/Lobby_Reception.jpg?width=960" alt="Hotel lobby reception at The Peninsula Paris" width="100%" />
</p>

<p align="center">
  <strong>A human-supervised AI agent for hotel guest enquiries — explored through an engineering portfolio project.</strong>
</p>

Autonomy level: approval-gated. The agent uses tools, retrieval and persisted state, but consequential actions (booking confirmation, guest-facing sends) require authorised human approval. Autonomy expands only as evaluation evidence supports it.

<p align="center">
  <img src="https://img.shields.io/badge/status-active%20development-orange" alt="Active development" />
  <img src="https://img.shields.io/badge/stage-prototype-blue" alt="Prototype" />
  <img src="https://img.shields.io/badge/Python-FastAPI-3776AB" alt="Python and FastAPI" />
  <img src="https://img.shields.io/badge/database-PostgreSQL-336791" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/AI-tool%20calling%20%7C%20RAG-purple" alt="Tool calling and RAG" />
</p>

> **Status:** Active development. This is a prototype, not a live hotel service or production booking system.  
> This public repository is the product and engineering showcase. The application source code is maintained in a separate private development repository.

## The product direction

One central Hotel AI Agent is being designed to support guest enquiries across multiple communication channels. The first planned demonstration is website chat, followed by WhatsApp Business. An AI telephone receptionist is a later capability.

**Important:** none of those guest-facing channel integrations is currently complete. The private engineering project contains a FastAPI hotel-bookings API and an early hotel-policy RAG agent (human-supervised). See [Product channels and integrations](docs/product-channels-and-integrations.md) for the exact current position and staged plan.

## The opportunity

Hotel teams answer recurring questions about room availability, facilities, policies, reservations and guest services. A human-supervised agent that can find approved information and prepare consistent replies could reduce repetitive work and help staff respond more quickly.

The product direction is deliberately **human-supervised**: the agent may prepare an action, but consequential booking operations must remain subject to authorised staff approval.

## Intended guest-enquiry journey

```mermaid
flowchart LR
    A[Guest enquiry] --> B[Channel adapter]
    B --> C[Understand intent]
    C --> D[Find approved hotel information]
    D --> E{Tool or action needed?}
    E -- No --> F[Draft response]
    E -- Yes --> G[Prepare validated action]
    G --> H[Staff approval where required]
    H --> I[Authorised next step]
    F --> J[Reply through original channel]
    I --> J
```

Agents propose, humans approve.

This is the target journey. It does not imply that all steps are currently integrated.

## Communication channels

| Channel | Intended role | Current status |
|---|---|---|
| Website chat | First guest-facing demonstration | Planned — no chat widget connected |
| WhatsApp Business | Messaging channel using the same central agent | Planned — no account or webhook connected |
| AI telephone receptionist | Voice channel with staff transfer | Future — no telephony integration |
| Email enquiries | Optional additional channel | Future option |

The goal is one human-supervised agent with separate channel adapters—not three separate AI products or repositories.

## Engineering at a glance

| Layer | Current approach |
|---|---|
| API | Python, FastAPI and Pydantic |
| Data | PostgreSQL |
| Identity | JWT authentication and password hashing foundations |
| AI | Enquiry classification and tool-calling prototypes |
| Knowledge | Document cleaning, chunking and embedding foundations |
| Retrieval | Lexical policy retrieval prototype; pgvector storage groundwork; semantic retrieval incomplete |
| Control | Bounded agent-loop and human-approval demonstrations |
| Quality | Automated tests and evaluation work in progress |

## Current implementation status

| Capability | Status |
|---|---|
| Booking API and database access | Prototype implemented |
| Registration and login | Implemented foundations; security hardening required |
| Enquiry classification | Prototype implemented; evaluation incomplete |
| Hotel policy question answering | Early lexical retrieval + LLM answer prototype |
| Document ingestion | Cleaning and chunking in progress |
| Embeddings and vector storage | Foundation implemented |
| Semantic vector retrieval | Not complete |
| Tool calling | Prototype |
| Human approval | Demonstration; durable transaction handling incomplete |
| Website chat | Not implemented |
| WhatsApp Business | Not implemented |
| AI telephone receptionist | Not implemented |
| Live hotel PMS integration | Not implemented |
| End-to-end booking completion | Not implemented |
| Production deployment and monitoring | Not demonstrated |

## Explore the project

| Guide | What it covers |
|---|---|
| [Product channels and integrations](docs/product-channels-and-integrations.md) | Website chat, WhatsApp and voice channel strategy, visual workflows, current status and image credits |
| [Hotel operator guide](docs/hotel-operator-guide.md) | Agent jobs, guest workflows, staff handover and hotel value in hospitality language |
| [System architecture](docs/architecture.md) | Components, boundaries, data flow and trust boundaries |
| [Guest enquiry workflow](docs/guest-enquiry-workflow.md) | Intent handling, retrieval, tool decisions and human approval |
| [Engineering code examples](docs/engineering-code-examples.md) | Selected real code excerpts and tests from the private engineering project |
| [Engineering, testing and security](docs/engineering-quality.md) | Scratch work, formal tests, quality gates, security and evaluation |
| [Roadmap and evidence](docs/roadmap-and-evidence.md) | What is built, what remains, and what evidence is required |

## Development discipline

Experiments and isolated practice exercises are kept separate from the core application. Temporary scratch scripts are not presented as the formal test suite. Relevant automated tests belong with the development codebase, and changes should be reviewed and tested before integration. See [Engineering, testing and security](docs/engineering-quality.md).

## Commercial hypothesis

**Potential buyers:** independent hotels, serviced-apartment operators and hotel groups with recurring guest-enquiry workloads.

**Potential value:** reduce repetitive manual enquiry handling, improve response consistency and support staff outside normal working hours.

This is a hypothesis, not validated demand. Customer discovery, measurable time savings, willingness to pay, competitor analysis and operating costs still need evidence.

## Prototype limitations and safe use

- The existing agent uses lexical word-overlap retrieval; it is not yet semantic or hybrid retrieval.
- Availability has relied on sample or hardcoded data; no live hotel PMS is connected.
- A pending booking proposal is not yet a confirmed, persisted booking transaction.
- Approval/resume is a demonstration, not a durable, securely user-bound transaction.
- No website chat, WhatsApp Business or telephone channel is connected.
- Authentication and authorisation require further hardening.
- No production deployment or live customer use is claimed.

**Do not use this prototype to process real guest bookings or sensitive guest information.**

## Image credit

The cover photograph, **“Lobby Reception” by Marketingppr**, depicts the interior of The Peninsula Paris. It is dedicated under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) and sourced from [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Lobby_Reception.jpg). The image is requested at 960 pixels wide to avoid loading the 10.06 MB original. It is illustrative only and does not depict this software or imply endorsement.

---

*An ongoing Agentic AI engineering portfolio project. Implementation claims and status will be updated only when verified.*
