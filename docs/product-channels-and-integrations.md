# Product channels and integration roadmap

[Back to the project overview](../README.md) · [System architecture](architecture.md) · [Hotel operator guide](hotel-operator-guide.md)

> **Current reality:** the private engineering project contains a FastAPI hotel-bookings API and an early hotel-policy RAG assistant. It does not yet have a working website chat widget, WhatsApp Business connection, AI telephone receptionist or live hotel PMS integration. This page shows the intended product direction—not completed integrations.

## One product, several guest channels

The product is designed around one central Hotel AI Agent. Each communication channel should pass a guest's message into the same controlled assistant, rather than becoming a separate AI product.

```mermaid
flowchart TB
    subgraph Channels["Guest communication channels — staged delivery"]
        Web["Hotel website chat<br/>FIRST DEMONSTRATION"]
        WhatsApp["WhatsApp Business<br/>PLANNED"]
        Voice["Telephone / voice receptionist<br/>FUTURE"]
        Email["Email enquiries<br/>FUTURE OPTION"]
    end

    Web --> Adapters["Channel adapters<br/>identity · session · message format"]
    WhatsApp -.-> Adapters
    Voice -.-> Adapters
    Email -.-> Adapters

    Adapters --> Core["Central Hotel AI Agent"]
    Core --> Knowledge["Approved hotel information"]
    Core --> Tools["Validated hotel operations"]
    Tools --> PMS["PMS / booking system<br/>only when connected"]
    Core --> Handover["Staff handover and approval"]
    Handover --> Team["Reception / reservations / operations"]
    Core --> Reply["Channel-appropriate response"]
    Reply --> Web
    Reply -.-> WhatsApp
    Reply -.-> Voice
    Reply -.-> Email
```

Dashed lines represent future channel connections. The diagram is a target architecture, not evidence that those channels are connected today.

## What each channel is intended to do

<div align="center">
  <img src="https://commons.wikimedia.org/wiki/Special:FilePath/The_hotel_reception.jpg?width=960" alt="Hotel receptionist at a reception desk" width="100%" />
</div>

### 1. Website chat — first working demonstration

**Guest experience:** a visitor opens the hotel's website, selects the chat control and asks a question.

**Intended jobs**
- Answer questions from approved property information.
- Collect accommodation enquiry details.
- Explain when a staff member needs to check availability.
- Prepare a handover for reception or reservations.

**What must be built:** a real chat interface, a secure server-side connection to the existing assistant/API, session handling, request validation, safe error handling and staff handover.

**Status: planned.** The current API/RAG prototype is not yet a website chat product.

### 2. WhatsApp Business — second channel

<div align="center">
  <img src="https://commons.wikimedia.org/wiki/Special:FilePath/Bed_in_hotel_room.jpg?width=960" alt="Hotel guest room with a queen bed" width="100%" />
</div>

**Guest experience:** a guest messages the hotel's published WhatsApp Business number and receives a response through the same central assistant.

**Intended jobs**
- Answer common property questions.
- Capture booking enquiries and follow-up details.
- Route exceptions to the right hotel team.
- Continue a conversation within the channel's permitted messaging window and template rules.

**What must be built:** WhatsApp Business Platform/Cloud API onboarding, webhook verification, message delivery, guest consent and opt-out handling, secure channel-to-guest identity mapping, rate limits, delivery-failure handling and staff handover.

**Status: planned.** No WhatsApp account, webhook or message integration is connected.

### 3. AI telephone receptionist — later channel

<div align="center">
  <img src="https://commons.wikimedia.org/wiki/Special:FilePath/Telephone_Headset.jpg?width=960" alt="Person using a telephone headset at work" width="100%" />
</div>

**Guest experience:** a caller phones the hotel and speaks naturally to an automated receptionist.

**Intended jobs**
- Answer routine questions using approved hotel information.
- Capture booking enquiries.
- Transfer calls or arrange a staff callback when needed.
- Escalate urgent, sensitive or uncertain requests according to hotel policy.

**What must be built:** a telephony provider connection, speech recognition, spoken response generation, call-state management, interruption handling, transfer to staff, latency and failure controls, and clear call-recording/privacy arrangements where applicable.

**Status: future capability.** No telephone provider, inbound call flow or voice agent is connected.

## Shared workflow across all channels

```mermaid
sequenceDiagram
    autonumber
    actor Guest
    participant Channel as Website / WhatsApp / Phone
    participant Core as Central Hotel AI Agent
    participant KB as Approved hotel information
    participant PMS as Booking system (if connected)
    actor Staff

    Guest->>Channel: Ask a question or make an enquiry
    Channel->>Core: Send message with channel/session context
    Core->>Core: Validate, identify intent and apply limits
    Core->>KB: Find relevant approved information
    KB-->>Core: Relevant information and source
    alt Information answer is supported
        Core-->>Channel: Return a grounded response
        Channel-->>Guest: Deliver response in the same channel
    else Live operational check is needed and connected
        Core->>PMS: Request an authorised read/check
        PMS-->>Core: Return verified result or failure
        Core->>Staff: Escalate or request approval when required
        Staff-->>Core: Decision / follow-up
        Core-->>Channel: Explain verified outcome or handover
        Channel-->>Guest: Deliver accurate status
    else Not enough information or no integration
        Core->>Staff: Create or request staff handover
        Staff-->>Core: Follow-up information
        Core-->>Channel: Explain that staff will assist
        Channel-->>Guest: Deliver handover message
    end
```

The assistant must never imply that a room is available or a booking is confirmed unless the relevant live system has returned a verified result.

## Integration status

| Capability | Current evidence | Public status |
|---|---|---|
| FastAPI backend | Present in private engineering project | Prototype implemented |
| Hotel policy question answering | Early lexical retrieval plus LLM answer generation | Prototype implemented |
| Website chat interface | Not present | Planned — first demonstration |
| WhatsApp Business | No connected account or webhook | Planned — second channel |
| AI telephone receptionist | No telephony or voice integration | Future |
| Live hotel PMS / booking integration | Not connected; sample/hardcoded availability has been used in project work | Not implemented |
| Staff dashboard / handover | Product workflow documented; no complete operational dashboard demonstrated | Planned |

## Why one central agent?

- **Consistent answers:** all channels use the same approved hotel information and response rules.
- **One set of controls:** permissions, approval requirements and safety rules are enforced centrally.
- **Lower duplication:** hotel policies and agent behaviour do not need to be rebuilt for each channel.
- **Channel-specific experience:** website, messaging and voice still need their own adapters, session handling and user experience.
- **Independent delivery:** each channel can be added and tested separately without creating a separate AI product.

## Delivery order

1. Build and demonstrate website chat using the existing backend only after the assistant endpoint and safety controls are verified.
2. Add staff handover and a basic operational view.
3. Connect WhatsApp Business and test consent, webhook security and message delivery.
4. Explore a telephone/voice provider after the text channels are reliable.
5. Add a real hotel PMS integration only with an agreed vendor, test environment, permissions and transaction safeguards.

## Image credits and licences

These photographs are illustrative hospitality context, not screenshots of this product. Each is available for reuse under the licence shown on its source page.

- **The hotel reception.jpg** — The Esplanade Hotel NZ, CC BY-SA 3.0. [Source](https://commons.wikimedia.org/wiki/File:The_hotel_reception.jpg) · [Licence](https://creativecommons.org/licenses/by-sa/3.0/). No edits made.
- **Bed in hotel room.jpg** — Kurt Kaiser, CC0 1.0. [Source](https://commons.wikimedia.org/wiki/File:Bed_in_hotel_room.jpg) · [CC0 deed](https://creativecommons.org/publicdomain/zero/1.0/). No edits made.
- **Telephone Headset.jpg** — Panelxf, CC0 1.0. [Source](https://commons.wikimedia.org/wiki/File:Telephone_Headset.jpg) · [CC0 deed](https://creativecommons.org/publicdomain/zero/1.0/). No edits made.
