# Who this is for

[Back to the project overview](../README.md)

## Target operators

This project explores a human-supervised AI agent for hotels and serviced apartments that handle recurring guest enquiries about policies, facilities, availability and reservations.

Typical settings include:

- Independent hotels
- Small and mid-size hotel groups
- Serviced-apartment operators

These operators often spend staff time answering the same questions by phone, email or messaging, especially outside normal desk hours.

## The problem it addresses

Hotel teams answer the same policy and facility questions many times a day. Guests also ask about availability and want to start a booking. A consistent, controlled assistant can help staff by preparing grounded replies and structured enquiries while keeping consequential actions under human approval.

## Value hypothesis (not validated demand)

**Potential value:** less repetitive enquiry handling, more consistent replies, and better cover outside normal working hours — with a human still in control of bookings and sensitive decisions.

This remains a hypothesis. No customer pilots, measured time savings, or willingness-to-pay data are claimed.

## What is currently real

The private engineering project contains:

- A FastAPI hotel-bookings API prototype
- Early lexical (word-overlap) policy retrieval and answer generation
- Enquiry classification and tool-calling prototypes
- A demonstration of human approval for booking proposals

It does **not** yet include live website chat, WhatsApp, voice, live PMS integration, or end-to-end confirmed bookings.

See the [Current implementation status](../README.md#current-implementation-status) table and [Prototype limitations](../README.md#prototype-limitations-and-safe-use) for the exact position.

## Who it is not for (yet)

- Hotels needing a live, production-ready booking or messaging system today
- Organisations that require fully autonomous booking without staff approval
- Any use involving real guest data or real money transactions

This is an active engineering prototype and portfolio project.
