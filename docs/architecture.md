# System architecture

[Back to the project overview](../README.md)

> **Architecture status:** Target architecture for an active prototype. The diagram describes intended boundaries; not every component is integrated or production-ready.

## 1. Context and system boundary

The assistant sits between guest communication channels and hotel-approved information and operational systems. It should not be allowed to make unrestricted changes to hotel records.

```mermaid
flowchart LR
    Guest[Hotel guest] -->|Question| Assistant[Hotel AI assistant]
    Staff[Hotel staff] <-->|Review / approval| Assistant
    Assistant -->|Read approved content| Knowledge[(Hotel knowledge base)]
    Assistant -->|Validated request| Tools[Allowlisted application tools]
    Tools -->|Authorised operations| PMS[(Hotel system / booking data)]
    Assistant -->|Draft / response| Guest
```

The diagram is conceptual. The current prototype uses sample availability data and does not complete a confirmed booking transaction.

## 2. Logical component architecture

```mermaid
flowchart TB
    subgraph Entry["Application entry"]
        API[FastAPI routes]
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

## 3. Responsibilities

| Component | Responsibility | Control requirement |
|---|---|---|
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

## 4. Data and trust boundaries

- Guest messages and uploaded documents are untrusted input.
- Retrieved text is evidence, not executable instruction. Retrieved content must not override system policy or tool permissions.
- Tool arguments must be validated independently of the model's output.
- Every read or write must be scoped to the authenticated tenant and authorised user.
- Booking mutations require explicit business rules and, where consequential, human approval.
- Secrets must be supplied through environment configuration and never committed.

## 5. Current versus target

| Area | Current evidence | Target |
|---|---|---|
| API and database | Prototype API and database access | Migrated, tested and observable service |
| Identity | JWT and password-hashing foundations | Secure authentication plus object-level authorisation |
| Retrieval | Cleaning, chunking and embedding foundations | Evaluated semantic/hybrid retrieval |
| Agent | Tool-calling prototype | Bounded, recoverable orchestration |
| Approval | Demonstration | Durable, user-bound approval and safe resume |
| Operations | Not demonstrated | Deployment, monitoring, tracing and cost controls |

## 6. Key design decisions

1. **API-first boundary:** the model does not connect directly to the database.
2. **Allowlisted tools:** the model can request only explicitly registered operations.
3. **Validation outside the model:** server-side code validates every proposed tool payload.
4. **Human control:** irreversible or consequential actions require authorised approval.
5. **Evidence-led claims:** a component is not marked complete merely because a prototype exists.

See [Guest enquiry workflow](guest-enquiry-workflow.md) for the interaction sequence and [Engineering, testing and security](engineering-quality.md) for quality controls.
