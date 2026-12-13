# Safe claims checklist

[Back to the project overview](../README.md)

Use this checklist whenever writing about the project in READMEs, pitches, LinkedIn posts, portfolios, or conversations with hotels or partners.

## Claims that are currently safe

- This is a **prototype** / active engineering portfolio project.
- It explores a **human-supervised** (approval-gated) AI agent for hotel guest enquiries.
- The private engineering repository contains a FastAPI bookings API prototype and an early lexical policy-retrieval assistant.
- Enquiry classification, tool-calling, and a human-approval demonstration exist in prototype form.
- Consequential actions are designed to require authorised staff approval.
- Status tables and limitations in this public repository are the source of truth for what is and is not implemented.

## Claims that must not be made

- Do not say the product is live, production-ready, or in use by hotels.
- Do not claim real bookings are completed or that a live hotel PMS is connected.
- Do not claim website chat, WhatsApp Business, or telephone/voice channels are implemented.
- Do not claim semantic or hybrid retrieval is complete (current retrieval is lexical word-overlap).
- Do not claim durable, secure, production-grade approval/resume is finished.
- Do not invent metrics, time savings, customer names, testimonials, pricing, or willingness-to-pay figures.
- Do not describe the agent as fully autonomous or able to act without human oversight on bookings.
- Do not upgrade any status row beyond the wording in the public status table.

## Preferred language patterns

| Prefer | Avoid |
|---|---|
| Prototype / demonstration | Production / live / fully built |
| Human-supervised / approval-gated | Autonomous / fully autonomous |
| Sample / hardcoded availability | Live inventory / real-time PMS |
| Hypothesis / potential value | Proven ROI / validated demand |
| Not implemented | Coming soon (without evidence) |
| Early lexical retrieval | Advanced RAG / semantic search (until true) |

## When status changes

Update the public status table and limitations **only** after the private repository has the corresponding verified code and tests. Do not update claims first.

## Quick self-check

Before publishing any statement, answer:

1. Which public status row or private file proves this?
2. Would a technical reviewer find the wording accurate?
3. Would a hotel operator understand the current limits?

If any answer is unclear, soften the claim or do not make it.
