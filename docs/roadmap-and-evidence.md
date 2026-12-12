# Roadmap and evidence

[Back to the project overview](../README.md)

## 1. Verified project position

This page distinguishes implementation foundations from integrated, verified product capabilities.

| Workstream | Current position | Evidence still required |
|---|---|---|
| API and database | Prototype endpoints and data access | Repeatable integration tests and migrations |
| Authentication | JWT and password-hashing foundations | Security review and object-level authorisation tests |
| Classification | Working prototype | Labelled evaluation set and per-intent metrics |
| Document pipeline | Cleaning, chunking and embedding groundwork | Reproducible ingestion and update handling |
| Retrieval | Vector storage foundation | Semantic retrieval plus Hit Rate@k and MRR |
| Tool calling | Bounded prototype | Allowlist, validation, termination and misuse tests |
| Human approval | Demonstration | Durable, authorised, expiring approval and safe resume |
| Booking completion | Not implemented end to end | Transactional persistence, idempotency and integration tests |
| Deployment | Not demonstrated | Deployed environment, CI/CD and operational checks |

## 2. Delivery sequence

```mermaid
flowchart TD
    A[Stabilise API, data model and migrations] --> B[Harden authentication and authorisation]
    B --> C[Complete document ingestion and semantic retrieval]
    C --> D[Build labelled RAG evaluation]
    D --> E[Harden bounded agent and tool policy]
    E --> F[Implement durable human approval]
    F --> G[Integrate booking workflow transactionally]
    G --> H[Deploy and observe]
    H --> I[Customer validation and commercial test]
```

The sequence may change as test results and customer discovery reveal risks. Security and testing are continuous, not final-stage tasks.

## 3. Portfolio evidence to publish

As features become real and verified, add:

- Screenshots captured from the running application.
- API request and response examples with test data.
- Architecture changes that reflect the implementation, not just the target.
- Test commands and actual test output.
- Evaluation dataset description and measured results.
- Security tests and documented limitations.
- Deployment and monitoring evidence.

Do not use fabricated screenshots, synthetic performance figures or diagrams that imply unfinished functionality is complete.

## 4. Commercial validation

The commercial hypothesis is that hotels may pay for a reliable assistant that reduces repetitive enquiry handling without compromising guest experience or booking control.

Before making a pricing or ROI claim, gather:

1. Enquiry volumes by channel and time of day.
2. Staff time spent answering recurring questions.
3. Current unanswered or delayed enquiry rate.
4. Existing booking and messaging systems.
5. The cost of operating the assistant, including model, hosting and support.
6. Pilot evidence showing whether staff time or response quality improves.

No demand, revenue, savings or willingness-to-pay claim has been validated yet.
