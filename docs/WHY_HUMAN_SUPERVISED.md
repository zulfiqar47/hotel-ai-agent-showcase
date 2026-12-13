# Why human-supervised?

[Back to the project overview](../README.md)

## The design choice

The agent is deliberately **approval-gated**. It can retrieve approved hotel information, classify enquiries, check sample availability, and draft a booking proposal. Consequential actions — confirming a booking or sending a guest-facing commitment — require authorised staff approval.

Agents propose. Humans approve.

## Why hotels usually prefer this

Hotels are responsible for guest experience, inventory, and revenue. Full autonomy on bookings creates risk: wrong rates, double bookings, policy mistakes, or commitments the property cannot honour.

An approval gate gives:

- **Control** — staff decide what is confirmed
- **Auditability** — a clear record of what was proposed and who approved it
- **Safety** — the system fails closed when evidence is weak or the action is consequential

This is treated as a product feature, not a temporary limitation.

## What the prototype currently demonstrates

In the private engineering code:

- A tool can draft a booking proposal and return a `pending_approval` status
- The agent loop stops and hands the proposal to a human decision path
- Resume continues only after an explicit approve or reject signal

This is a **demonstration**. Durable, user-bound, expiring approval with secure identity and transactional safety is not yet complete.

See the status table: *Human approval | Demonstration; durable transaction handling incomplete*.

## What this means in practice

1. Guest asks a policy question → agent answers from approved text when evidence is strong enough, otherwise hands over.
2. Guest asks about availability → agent can check sample data and report status.
3. Guest wants to book → agent can prepare a structured proposal; staff must approve before anything is treated as confirmed.

No live hotel system is connected. Sample data is used. No real booking is completed by the agent alone.

## Future autonomy

Autonomy may expand only when evaluation evidence (accuracy, safety, cost, and operational reliability) supports it. The default remains human control for consequential actions.
