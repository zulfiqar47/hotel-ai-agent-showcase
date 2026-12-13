# System architecture

[Back to the project overview](../README.md) · [Product channels and integrations](product-channels-and-integrations.md)

> **Architecture status:** Target architecture for an active prototype. The diagrams describe intended boundaries; not every component is integrated or production-ready.

## 1. Context and system boundary

The assistant sits between guest communication channels and hotel-approved information and operational systems. It should not be allowed to make unrestricted changes to hotel records.

```mermaid
flowchart LR
    Guest[Hotel guest] --> Channels[Website / WhatsApp / Voice adapters]
    Channels --> Assistant[Central Hotel AI assistant]
    Staff[Hotel staff] <-->|Review / approval| Assistant
    Assistant -->|Read approved content| Knowledge[(Hotel knowledge base)]
    Assistant -->|Validated request| Tools[Allowlisted application tools]
    Tools -->|Authorised operations| PMS[(Hotel system / booking data)]
    Assistant -->|Channel-specific reply| Channels
```

**Current implementation:** the private project contains a FastAPI backend and an early hotel-policy RAG assistant. The website, WhatsApp and voice adapters shown above are not yet implemented. The prototype uses sample availability data and does not complete a confirmed booking.

## 2. Channel adapter pattern

Each channel should translate its incoming message into a common internal request and deliver the response back in the channel's required format.

| Adapter | Channel-specific responsibilities | Delivery status |
|---|---|---|
| Website chat | Web widget, browser session, secure API request, typing/error states | Planned first |
| WhatsApp Business | Verified webhook, message IDs, consent/opt-out, delivery receipts and template rules | Planned second |
| Telephone / voice | Call session, speech input/output, interruptions, call transfer and call termination | Future |
| Email (optional) | Message parsing, threading, sender verification and reply delivery | Future option |

The central agent should own shared hotel knowledge, intent handling, tool permissions, safety rules and escalation policy. Channel adapters should not duplicate those rules.

## 3. Logical component architecture

```mermaid
flowchart TB
    subgraph Entry["Channel and application entry"]
        Web[Website chat adapter]
        WA[WhatsApp adapter — planned]
        Voice[Voice adapter — future]
        API[FastAPI application]
        Schemas[Pydantic request and response schemas]
        Auth[Authentication and authorisation]
    end

    subgraph Intelligence["AI orchestration"]
        Classifier[Intent classification]
        Agent[Bounded agent loop]
        Policy[Tool policy and execution limits]
        RAG[Retrieval pipeline]
        Prompt[Prompt and context assembly]
    end

    subgraph Data["Persistence and knowledge"]
        PG[(PostgreSQL)]
        Vector[(pgvector index)]
        Docs[Approved hotel documents]
    end

    subgraph Human["Human control"]
        Approval[Approval request]
        Staff[Authorised staff decision]
    end

    Web --> API
    WA -.-> API
    Voice -.-> API
    API --> Schemas
    API --> Auth
    API --> Classifier
    Classifier --> Agent
    Agent --> RAG
    Docs --> RAG
    RAG --> Vector
    RAG --> Prompt
    Prompt --> Agent
    Agent --> Policy
    Policy --> PG
    Agent --> Approval
    Approval --> Staff
    Staff --> Agent
    Auth --> PG
```

Dashed connectors represent planned or future channel adapters, not completed integrations.

## 4. Responsibilities

| Component | Responsibility | Control requirement |
|---|---|---|
| Channel adapter | Receive and deliver messages for one channel | Verify sender/session and normalise message input |
| FastAPI | Expose application endpoints | Validate input and enforce access controls |
| Pydantic | Validate request, response and tool payloads | Reject malformed or out-of-range data |
| Authentication | Identify the caller | Verify token and identity |
| Authorisation | Decide what the caller may access | Enforce ownership and role checks |
| Intent classifier | Identify the enquiry type | Handle uncertainty and unknown intents |
| Retrieval | Find relevant approved hotel content | Respect source, tenant and document permissions |
| Agent loop | Decide the next bounded step | Maximum iterations, timeout and termination |
| Tool policy | Restrict available actions | Allowlist, schema validation and least privilege |
| Approval | Obtain staff authorisation | Bind approval to user, action and expiry |
| PostgreSQL | Persist application records | Constraints, transactions and migrations |

## 5. Data and trust boundaries

- Guest messages and uploaded documents are untrusted input.
- Retrieved text is evidence, not executable instruction. Retrieved content must not override system policy or tool permissions.
- Tool arguments must be validated independently of the model's output.
- Every read or write must be scoped to the authenticated tenant and authorised user.
- Booking mutations require explicit business rules and, where consequential, human approval.
- Channel webhooks must be authenticated and protected against replay and duplicate delivery.
- Secrets must be supplied through environment configuration and never committed.

## 6. Current versus target

| Area | Current evidence | Target |
|---|---|---|
| API and database | Prototype API and database access | Migrated, tested and observable service |
| Guest channels | No public channel adapter connected | Website first, then WhatsApp, then voice |
| Identity | JWT and password-hashing foundations | Secure authentication plus object-level authorisation |
| Retrieval | Lexical policy matching; cleaning, chunking and embedding foundations | Evaluated semantic/hybrid retrieval |
| Agent | Tool-calling prototype | Bounded, recoverable orchestration |
| Approval | Demonstration | Durable, user-bound approval and safe resume |
| Hotel systems | Sample availability only | Secure PMS integration with transactional controls |
| Operations | Not demonstrated | Deployment, monitoring, tracing and cost controls |

## 7. Key design decisions

1. **One central agent:** all channels reuse the same approved hotel knowledge and operational policies.
2. **Channel adapters:** channel-specific session, identity and delivery logic stays outside the core agent.
3. **API-first boundary:** the model does not connect directly to the database.
4. **Allowlisted tools:** the model can request only explicitly registered operations.
5. **Validation outside the model:** server-side code validates every proposed tool payload.
6. **Human control:** irreversible or consequential actions require authorised approval.
7. **Evidence-led claims:** a component is not marked complete merely because a prototype exists.

See [Product channels and integrations](product-channels-and-integrations.md) for the staged channel plan, [Guest enquiry workflow](guest-enquiry-workflow.md) for the interaction sequence and [Engineering, testing and security](engineering-quality.md) for quality controls.
