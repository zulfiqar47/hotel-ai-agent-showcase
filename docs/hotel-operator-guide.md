# Hotel operator guide: what the assistant does

[Back to the project overview](../README.md)

This page explains the product in hospitality language. It is written for hotel owners, general managers, serviced-apartment operators, front-office teams and accommodation providers—not software engineers.

> **Important:** This describes the proposed jobs and operating model. The project is still a prototype. The examples below are intended workflows, not claims that every job is currently available or connected to a live hotel system.

## Meet the digital hotel assistant

Think of the assistant as a digital member of the guest-services team. It can handle suitable routine enquiries, find answers in information approved by the property, collect details and prepare work for a member of staff.

It does not replace the front desk, make up hotel policies, or independently make important decisions about a guest's reservation.

## The jobs it is being designed to perform

| Job | What the guest or staff member gets | When a person is involved |
|---|---|---|
| Answer property questions | Answers about facilities, parking, breakfast, check-in, check-out, accessibility and house rules using the property's approved information | When the information is missing, unclear or conflicting |
| Handle room and apartment enquiries | Collects dates, number of guests, room or apartment preferences and other relevant details | Staff step in if availability or suitability cannot be confirmed |
| Check availability | Requests availability from the property's authorised booking system | Only when a live, connected system is available; staff handle exceptions |
| Prepare a booking request | Collects the guest's details and prepares the proposed reservation | Staff approval is required before a booking is confirmed in the prototype's intended safe workflow |
| Explain booking policies | Explains approved cancellation, deposit, check-in and other policies | Staff handle exceptions or disputes |
| Handle changes and cancellation requests | Collects the reservation reference and details of the requested change | Identity, ownership, policy and approval checks are required before any change |
| Pass enquiries to the right team | Organises a request for reception, housekeeping, maintenance or management | The responsible team takes ownership and completes the task |
| Support out-of-hours enquiries | Provides approved information and captures requests when the team is unavailable | Urgent, sensitive or uncertain matters are escalated using the property's agreed process |

The exact jobs enabled at a property will depend on its systems, policies, staff processes and the permissions granted to the assistant.

## How a job gets done: a guest asks about booking

**Example:** “Do you have a one-bedroom apartment for two people next Friday?”

<ol>
  <li><strong>Understand the request.</strong> The assistant identifies that the guest wants accommodation and captures the dates, guest count and apartment type.</li>
  <li><strong>Check what is missing.</strong> If the date is ambiguous or the length of stay is missing, it asks the guest to clarify.</li>
  <li><strong>Look in the property's approved system.</strong> If a live booking connection has been configured, it requests availability. It must not guess or invent availability.</li>
  <li><strong>Explain the options.</strong> It presents only options returned by the connected system, along with relevant property-approved terms.</li>
  <li><strong>Prepare the next step.</strong> If the guest wants to proceed, it collects the required details and prepares a booking request.</li>
  <li><strong>Ask for staff approval where required.</strong> The assistant does not claim a reservation is confirmed until the authorised booking operation succeeds.</li>
  <li><strong>Confirm accurately.</strong> The guest receives a confirmation only after the booking system verifies that the reservation was actually created.</li>
</ol>

```mermaid
flowchart TD
    A[Guest asks about an apartment] --> B[Collect dates, guests and preferences]
    B --> C{Are the details clear?}
    C -- No --> D[Ask guest to clarify]
    D --> B
    C -- Yes --> E{Is a live availability connection enabled?}
    E -- No --> F[Explain that staff must check availability]
    E -- Yes --> G[Request availability]
    G --> H{Availability returned?}
    H -- No --> I[Explain no verified option and offer staff follow-up]
    H -- Yes --> J[Present verified options and terms]
    J --> K{Guest wants to proceed?}
    K -- No --> L[Answer further questions or close enquiry]
    K -- Yes --> M[Collect booking details]
    M --> N[Prepare booking request]
    N --> O[Staff approval / authorised booking process]
    O --> P{Booking system confirms success?}
    P -- No --> Q[Explain that booking is not confirmed]
    P -- Yes --> R[Send verified confirmation]
```

This is the intended safe workflow. The current project does not yet perform a complete live availability-to-confirmed-booking journey.

## How staff stay in control

The property decides what the assistant is allowed to do. A sensible starting arrangement is:

| Activity | Suggested operating rule |
|---|---|
| Answer a standard facilities question | Assistant can answer from approved property information |
| Explain a published policy | Assistant can explain; unusual exceptions go to staff |
| Collect guest details | Assistant can collect only the details needed for the enquiry |
| Check live availability | Only through a property-authorised booking connection |
| Confirm, amend or cancel a reservation | Follow the property's identity, permission and approval rules |
| Handle complaints, refunds or sensitive situations | Refer to an appropriate member of staff |
| Handle emergencies or safety concerns | Follow the property's emergency procedure; do not rely on the assistant as the responder |

## What happens when the assistant is unsure?

A trustworthy assistant should know when not to answer.

- **It cannot find the answer:** it says it cannot verify the information and offers a staff handover.
- **Property information conflicts:** it does not choose one version silently; it flags the conflict.
- **The guest's request is unclear:** it asks a focused follow-up question.
- **A system is unavailable:** it explains that the action has not been completed and avoids claiming success.
- **The request is sensitive or exceptional:** it routes the matter to an appropriate person.
- **A booking action fails:** it does not send a false confirmation.

## What a hotel operator needs to provide

Before the assistant can work reliably, the property needs to agree and supply:

1. Accurate property information: facilities, room or apartment types, access, parking and guest policies.
2. Approved answers: the wording and rules staff want the assistant to use.
3. Enquiry routes: which team handles reservations, reception, housekeeping, maintenance and complaints.
4. Escalation rules: what is urgent, what must go to a person and how handover happens.
5. System access: which booking, property-management or messaging systems may be connected, and what the assistant is allowed to do.
6. Data rules: what guest information is necessary, who may see it and how long it is retained.

## Business value to measure

The project will not claim savings or revenue without evidence. A hotel pilot should measure:

- Number of enquiries handled and successfully resolved.
- Average first-response time.
- Percentage of enquiries handed to staff.
- Staff time spent on repetitive questions.
- Enquiry-to-booking conversion, where reliable tracking is available.
- Incorrect answers, failed actions and guest complaints.
- Operating cost per successfully handled enquiry.

## Current prototype versus future capability

At present, the project has API, database, classification, knowledge-processing and agent/tool-calling foundations. Live property integrations, reliable semantic knowledge retrieval, durable staff approval and end-to-end booking confirmation remain incomplete.

The purpose of this page is to explain the intended product in operational terms while being transparent about what has and has not been built.
