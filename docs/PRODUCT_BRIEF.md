# Product brief

[Back to the project overview](../README.md)

**One-page overview for hotel operators and partners.**

## What it is

A human-supervised AI agent that helps hotel teams handle recurring guest enquiries about policies, facilities and reservations. The agent prepares grounded replies and structured proposals. Authorised staff approve consequential actions such as booking confirmation.

**Category:** human-supervised AI agent for hotel guest enquiries.  
**Differentiator:** approval-gated — the agent proposes, staff decide.

## Who it is for

Independent hotels, serviced-apartment operators and hotel groups that answer the same guest questions repeatedly and want consistent replies without giving up control of bookings.

## The problem

Staff time is spent on repetitive policy and availability questions, especially outside normal desk hours. Guests expect quick, accurate answers. Uncontrolled automation creates risk around inventory, rates and commitments.

## How it is designed to work

1. Guest asks a question through a future channel (website chat is planned first).
2. The agent classifies the intent and looks for approved hotel information.
3. If evidence is strong enough, it drafts a reply.
4. If a booking action is needed, it prepares a proposal and stops for staff approval.
5. Staff approve or reject; the guest receives an accurate outcome.

Agents propose. Humans approve.

## Current status (honest)

This is an **active prototype**, not a live hotel service.

| Area | Status |
|---|---|
| Booking API and database | Prototype implemented |
| Policy question answering | Early lexical retrieval + LLM prototype |
| Enquiry classification | Prototype; evaluation incomplete |
| Tool calling and human approval | Demonstration |
| Website chat / WhatsApp / voice | Not implemented |
| Live hotel PMS / confirmed bookings | Not implemented |
| Production deployment | Not demonstrated |

Full details are in the [status table](../README.md#current-implementation-status) and [limitations](../README.md#prototype-limitations-and-safe-use).

## Value hypothesis

Potential to reduce repetitive enquiry handling, improve reply consistency, and support staff outside normal hours — while keeping a human in control. This is a hypothesis, not validated demand or measured ROI.

## What not to expect today

- No live chat widget or messaging channel
- No connection to a real property-management system
- No autonomous booking confirmation
- No production-grade security or monitoring yet

## Next steps in the engineering plan

Stabilise and harden the core API and authentication, complete evaluated retrieval, make approval durable and secure, then demonstrate a website-chat interface using the existing backend.

---

For technical detail see [Architecture](architecture.md) and [Roadmap and evidence](roadmap-and-evidence.md).  
For language rules see [Safe claims](SAFE_CLAIMS.md).
