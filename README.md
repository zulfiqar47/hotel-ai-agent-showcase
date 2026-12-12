# Hotel AI Agent

An evolving portfolio project exploring how an AI assistant can help a hotel handle guest enquiries and booking requests through a controlled, human-supervised workflow.

> **Project status:** Active development · Prototype / learning project · Not a production booking system

## What problem are we exploring?

Hotel teams receive enquiries about room availability, reservations and guest information. Responding consistently takes staff time, especially when enquiries arrive outside normal working hours.

This project explores an assistant that can understand an enquiry, retrieve relevant hotel information, use a limited set of tools and prepare an action for staff approval.

The objective is not to replace hotel staff. It is to reduce repetitive work while keeping consequential booking decisions under human control.

## What the system is intended to do

1. Receive a guest enquiry.
2. Classify the enquiry and identify its intent.
3. Retrieve relevant information from hotel documents.
4. Decide whether an approved tool is appropriate.
5. Prepare a response or proposed action.
6. Request human approval before a consequential action.
7. Return the outcome to the conversation.

The exact capabilities shown here will be updated as each feature is implemented and tested.

## Current engineering foundations

The private development workspace currently contains work on:

- A FastAPI hotel-booking API.
- PostgreSQL-backed booking data access.
- User registration, login and JWT-based authentication.
- Password hashing.
- Enquiry classification and token/cost tracking.
- Initial retrieval-augmented generation (RAG) components.
- Tool-calling and a bounded agent-loop prototype.
- A human-approval demonstration.
- Automated tests, including security-focused tests.

This list describes implementation work in the development repository. It does **not** mean every component is integrated into one production-ready application.

## Current development status

| Area | Status |
|---|---|
| Booking API and database access | Implemented prototype |
| Authentication foundations | Implemented; authorisation hardening required |
| Enquiry classification | Implemented; evaluation needs further work |
| Document cleaning and chunking | In progress |
| Embedding generation and vector storage | Foundation implemented |
| Semantic vector retrieval | Not yet complete |
| Agent tool calling | Prototype |
| Human approval workflow | Demonstration; durable, user-bound transaction handling is not complete |
| End-to-end booking completion | Not implemented |
| Production deployment and operational monitoring | Not yet demonstrated |

We will revise this table as features are built, tested and verified.

## How the agent workflow works

The intended interaction is:

```mermaid
flowchart TD
    A[Guest sends an enquiry] --> B[Classify intent]
    B --> C[Retrieve hotel information]
    C --> D{Is an approved tool needed?}
    D -- No --> E[Draft an answer]
    D -- Yes --> F[Call an allowlisted tool]
    F --> G[Prepare a proposed action]
    G --> H[Request human approval]
    H --> I{Approved?}
    I -- Yes --> J[Continue with authorised action]
    I -- No --> K[Stop or revise the proposal]
    E --> L[Return response]
    J --> L
    K --> L
```

This diagram describes the target workflow, not a claim that every step is already connected end to end.

## Important prototype limitations

- The current availability tool uses sample/hardcoded data.
- The booking agent can prepare a pending booking proposal, but it does not yet persist a confirmed booking to PostgreSQL.
- The approval/resume flow is a demonstration, not yet a durable, securely user-bound transaction.
- Retrieval work includes cleaning, chunking, embeddings and vector storage foundations; a complete semantic vector-search pipeline and end-to-end RAG evaluation remain outstanding.
- Authentication and authorisation require further hardening before real guest data could be used.
- No production deployment or live operational performance is claimed.

## What we are working towards

- Complete and evaluate the document-ingestion and RAG pipeline.
- Integrate the agent with the API and persistent application state.
- Secure tool execution and human approval.
- Add realistic automated evaluations for retrieval, tool selection and task completion.
- Improve access control, reliability, observability and deployment.
- Demonstrate the system through clear visual workflows and interactive examples.

## How progress will be shown

This public repository is the project showcase. It will contain architecture diagrams, feature explanations, workflow demonstrations, test and evaluation evidence, screenshots and a development record.

The engineering source code is maintained separately. This showcase will only publish material that is appropriate for public release; it will not expose secrets, private guest information or credentials.

## Intended users and commercial question

The potential users are independent hotels and hotel groups that handle recurring guest enquiries. The commercial hypothesis is that a controlled assistant could reduce repetitive enquiry-handling work and help staff respond more consistently.

That value has not yet been validated with customers. Pricing, measurable savings, demand and operating costs remain to be researched and tested.

## Disclaimer

This is an active engineering and portfolio project. It is not currently offered as a production service and must not be used to process real guest bookings or sensitive customer data.
