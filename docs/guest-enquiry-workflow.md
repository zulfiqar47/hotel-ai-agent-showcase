# Guest enquiry workflow

[Back to the project overview](../README.md) · [System architecture](architecture.md)

> **Workflow status:** Intended product workflow. The current prototype does not yet complete this journey end to end.

## 1. Guest interaction

```mermaid
sequenceDiagram
    autonumber
    actor Guest
    participant API as FastAPI
    participant Agent as Agent
    participant KB as Hotel knowledge
    participant Tool as Approved tool
    actor Staff

    Guest->>API: Submit enquiry
    API->>API: Validate request and identity
    API->>Agent: Pass authorised enquiry context
    Agent->>Agent: Classify intent
    Agent->>KB: Retrieve relevant approved content
    KB-->>Agent: Relevant passages and metadata
    Agent->>Agent: Decide answer or tool proposal
    alt Information-only response
        Agent-->>API: Draft answer with source references
        API-->>Guest: Return response
    else Consequential operation
        Agent->>Tool: Request validated operation
        Tool-->>Agent: Availability / proposed action
        Agent->>Staff: Request approval with action details
        Staff-->>Agent: Approve or reject
        Agent->>Tool: Continue only after verified approval
        Tool-->>Agent: Operation result
        Agent-->>API: Result and audit details
        API-->>Guest: Return outcome
    end
```

The sequence shows the desired control flow. In the current prototype, sample availability and demonstration approval are not equivalent to a real booking operation.

## 2. Agent decision path

```mermaid
flowchart TD
    Start[Receive enquiry] --> Validate[Validate request and caller]
    Validate --> Intent[Classify intent]
    Intent --> Retrieve[Retrieve permitted hotel information]
    Retrieve --> Enough{Sufficient reliable evidence?}
    Enough -- No --> Clarify[Ask a clarifying question or hand off]
    Enough -- Yes --> Action{Does this require an operational action?}
    Action -- No --> Draft[Draft answer with evidence]
    Action -- Yes --> Allow{Tool is allowlisted and caller authorised?}
    Allow -- No --> Handoff[Escalate to staff]
    Allow -- Yes --> ValidateArgs[Validate tool arguments]
    ValidateArgs --> Consequence{Consequential or irreversible?}
    Consequence -- Yes --> Approval[Obtain explicit staff approval]
    Consequence -- No --> Execute[Execute within limits]
    Approval --> Decision{Approved and still valid?}
    Decision -- No --> Stop[Stop and explain / escalate]
    Decision -- Yes --> Execute
    Execute --> Verify[Verify operation result]
    Verify --> Respond[Respond and record audit event]
    Draft --> Respond
    Clarify --> Respond
    Handoff --> Respond
    Stop --> Respond
```

## 3. Example enquiry categories

| Guest asks | Likely intent | Safe response pattern |
|---|---|---|
| “What time is breakfast?” | Hotel information | Retrieve the approved policy and answer with its source |
| “Do you have parking?” | Facilities information | Retrieve current hotel-specific information |
| “Can I check in early?” | Policy plus availability | Explain policy; escalate if a decision is needed |
| “Can I book a double room?” | Availability / booking | Check authorised availability, then follow approval rules |
| “Please cancel my reservation.” | High-impact account action | Verify identity, reservation ownership and cancellation policy; require approval where configured |

These are example categories, not claims that all corresponding tools currently exist.

## 4. Failure and recovery behaviour

| Failure | Expected behaviour |
|---|---|
| Intent is unclear | Ask one focused clarification or hand off |
| No relevant source found | Say the information could not be verified; do not invent an answer |
| Retrieval returns conflicting content | Surface the conflict and escalate |
| Tool payload is invalid | Reject it; do not execute |
| Tool times out | Stop safely, report uncertainty and avoid duplicate execution |
| Approval is rejected or expires | Do not execute the proposed action |
| Database operation fails | Roll back the transaction and record the failure |
| Model attempts an unapproved tool | Deny the request and log the policy violation |

## 5. Non-negotiable controls

- The model never receives unrestricted SQL or database credentials.
- Tool names and arguments are checked server-side.
- Approval is bound to a specific action, actor, tenant and expiry.
- Repeated requests must not create duplicate bookings; idempotency is required for write operations.
- A successful tool response must be verified before telling the guest that an operation is complete.
