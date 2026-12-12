# Hotel AI Agent

<p align="center">
  <img src="https://commons.wikimedia.org/wiki/Special:FilePath/Lobby_Reception.jpg" alt="Hotel lobby reception at The Peninsula Paris" width="100%" />
</p>

<p align="center">
  <strong>An engineering portfolio project exploring safer, more efficient hotel enquiry handling with AI.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-active%20development-orange" alt="Active development" />
  <img src="https://img.shields.io/badge/project-prototype-blue" alt="Prototype" />
  <img src="https://img.shields.io/badge/Python-FastAPI-3776AB" alt="Python and FastAPI" />
  <img src="https://img.shields.io/badge/database-PostgreSQL-336791" alt="PostgreSQL" />
</p>

> **Project status:** Active development · Prototype · Not a production booking system.  
> This repository is the public project showcase. The engineering source code is maintained separately.

## The problem

Hotels handle a steady stream of questions about rooms, facilities, policies, reservations and guest services. Repetitive enquiries take staff time, and unanswered messages can mean a poor guest experience or a missed booking opportunity.

This project explores an AI assistant that can understand a guest's question, find relevant information, and prepare a response or proposed action—while keeping consequential decisions under staff control.

## What the assistant is being designed to do

1. Receive a guest enquiry.
2. Identify the enquiry's intent.
3. Retrieve relevant information from approved hotel documents.
4. Decide whether an approved tool is needed.
5. Prepare a response or proposed action.
6. Ask a member of staff to approve consequential actions.
7. Return the result to the conversation.

The goal is to support hotel teams, not to remove human oversight.

## System architecture

The diagram shows the intended system boundaries and control flow. It is an architectural target, not a claim that every component is already integrated.

```mermaid
flowchart TD
    G[Guest enquiry] --> API[FastAPI application]
    API --> AUTH[Authentication and access control]
    API --> AGENT[Agent orchestration]
    AGENT --> INTENT[Intent classification]
    AGENT --> RAG[Hotel knowledge retrieval]
    RAG --> DOCS[(Hotel documents and vector index)]
    AGENT --> TOOLS[Allowlisted tools]
    TOOLS --> DB[(PostgreSQL)]
    AGENT --> APPROVAL{Human approval required?}
    APPROVAL -- Yes --> STAFF[Hotel staff review]
    APPROVAL -- No --> RESPONSE[Prepare response]
    STAFF --> RESPONSE
    RESPONSE --> G
```

## Engineering foundations

The private development workspace contains implementation work across these areas:

| Component | Technology / approach |
|---|---|
| API layer | Python, FastAPI, Pydantic |
| Application data | PostgreSQL |
| Authentication | JWT-based authentication and password hashing |
| AI capabilities | LLM-based enquiry classification and tool calling |
| Knowledge pipeline | Document cleaning, chunking and embedding foundations |
| Retrieval | pgvector storage groundwork; semantic retrieval still outstanding |
| Agent workflow | Bounded tool-calling prototype |
| Human oversight | Approval demonstration |
| Quality | Automated test suite under development |

This table describes work present in the development workspace. It does not mean all components are connected into a complete, production-ready service.

## Development approach and engineering practice

Development includes focused experiments, isolated exercises and test cases used to understand individual concepts and validate behaviour before integrating changes into the main application.

Not every working file belongs in the main application or the public showcase:

- Scratch files and one-off experiments are kept separate from the core application.
- Practice exercises are used to test concepts without adding unrelated code to the product.
- Relevant automated tests are maintained with the development codebase; temporary test scripts and exploratory checks are not treated as the formal test suite.
- Changes are reviewed and tested before they are promoted into the main application.
- The public showcase contains selected architecture, progress and evidence—not private development files or the complete source repository.

This separation is intentional. It keeps the main application focused while allowing experimentation and learning to happen safely. As the project matures, the development repository will retain a structured automated test suite that can be run consistently.

## Implementation status

| Capability | Current status |
|---|---|
| Hotel booking API and database access | Prototype implemented |
| Registration and login foundations | Implemented; security hardening required |
| Enquiry classification | Prototype implemented; evaluation incomplete |
| Document cleaning and chunking | In progress |
| Embedding generation and vector storage | Foundation implemented |
| Semantic vector retrieval | Not complete |
| Agent tool calling | Prototype |
| Human approval | Demonstration; durable transaction handling not complete |
| End-to-end booking completion | Not implemented |
| Production deployment and monitoring | Not demonstrated |

We will only mark a capability complete when its implementation and evidence have been checked.

## Important limitations

- The current availability tool uses sample or hardcoded data.
- The agent can prepare a pending booking proposal, but does not yet persist a confirmed booking to PostgreSQL.
- The approval/resume flow is a demonstration, not yet a durable, securely user-bound transaction.
- A complete semantic retrieval pipeline and realistic RAG evaluation are still outstanding.
- Authentication and authorisation need further hardening before real guest data can be processed.
- No production deployment, live customer use, or operational performance is claimed.

**Do not use this prototype to process real guest bookings or sensitive customer information.**

## What comes next

- Complete semantic retrieval and measure retrieval quality.
- Integrate the agent with the API and persistent application state.
- Enforce tool allowlists, execution limits and secure approval ownership.
- Add realistic evaluations for answer quality, retrieval, tool selection and task completion.
- Strengthen authorisation, error handling, observability and deployment.
- Publish genuine screenshots and demonstrations only when the relevant functionality is working.

## Commercial hypothesis

**Potential buyers:** independent hotels and hotel groups with recurring guest-enquiry workloads.

**Potential value:** reduce repetitive manual enquiry handling, improve response consistency and help staff deal with enquiries outside normal working hours.

This is a hypothesis, not a validated business case. Customer demand, measurable time savings, willingness to pay, competitors and operating costs still need to be researched and tested.

## Evidence and project transparency

As the project develops, this showcase will publish:

- Architecture and workflow diagrams.
- Genuine screenshots of implemented features.
- Test and evaluation results, including limitations.
- Security decisions and known risks.
- Development milestones and release notes.

No secrets, credentials, private guest information or private source code will be published here.

## Image credit

The hotel-lobby photograph is **“Lobby Reception” by Marketingppr**, sourced from [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Lobby_Reception.jpg). The photographer released it under the [Creative Commons CC0 1.0 Universal Public Domain Dedication](https://creativecommons.org/publicdomain/zero/1.0/), which permits reuse, including commercial reuse. The photograph depicts the interior of The Peninsula Paris; it is illustrative only and is not a screenshot of this project or an endorsement.

---

*Built as part of an ongoing Agentic AI engineering portfolio. Prototype status and implementation claims will be updated as work is verified.*
