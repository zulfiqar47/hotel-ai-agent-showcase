# Engineering, testing and security

[Back to the project overview](../README.md) · [System architecture](architecture.md)

## 1. Development workflow

The project uses separate spaces for experimentation and the core application. This is intentional, not a sign that temporary exercises are production code.

```mermaid
flowchart LR
    Idea[New concept or requirement] --> Scratch[Isolated practice / experiment]
    Scratch --> Review[Review result and failure cases]
    Review --> Test[Add or update formal automated tests]
    Test --> Integrate[Integrate into application branch]
    Integrate --> Verify[Run tests and review]
    Verify --> Main[Promote reviewed change]
    Review -->|Not useful / unsafe| Discard[Keep out of core application]
```

### What belongs where

| Work type | Purpose | Where it belongs |
|---|---|---|
| Scratch scripts | Explore a language feature or API | Separate practice area |
| One-off experiments | Test an approach or hypothesis | Separate experiment area |
| Temporary test scripts | Investigate a failure quickly | Kept separate or removed after investigation |
| Formal automated tests | Protect application behaviour over time | Development repository, alongside the code |
| Application modules | Implement supported product behaviour | Core application |
| Documentation | Explain setup, design, limitations and evidence | Relevant project docs |

A scratch file is not a substitute for a repeatable test. The development repository should contain a maintainable test suite that can run consistently in a clean environment.

## 2. Test strategy

The minimum meaningful test layers are:

| Layer | What it proves | Example |
|---|---|---|
| Unit tests | Individual logic behaves correctly | Intent mapping and tool argument validation |
| API tests | Endpoints validate requests and responses | Invalid email returns validation error |
| Database integration tests | Persistence and constraints work | Duplicate or invalid booking is rejected |
| Agent tests | The agent chooses safe actions | Unknown tool request is denied |
| Evaluation dataset | Model behaviour is useful across realistic cases | Retrieval relevance and task completion |

Tests should be deterministic where possible. LLM-dependent tests should use mocks for control-flow tests and a separately managed evaluation set for model quality.

## 3. Agent evaluation

Passing unit tests does not prove that an AI assistant gives useful or safe answers. The evaluation plan should measure:

- **Intent classification:** accuracy and per-class precision/recall.
- **Retrieval:** Hit Rate@k and MRR on labelled questions.
- **Answer quality:** groundedness, completeness and correct refusal when evidence is missing.
- **Tool use:** correct tool selection, valid arguments and rejection of unauthorised calls.
- **Task completion:** whether the intended workflow reached a verified outcome.
- **Operations:** latency, token usage and cost per completed task.

Results should be recorded against the model, prompt and evaluation-set version. Do not publish a metric until it has actually been measured.

## 4. Security controls

| Risk | Required control |
|---|---|
| Broken object-level authorisation | Check tenant and record ownership on every relevant operation |
| Prompt injection in guest input or documents | Treat all external content as untrusted data; enforce policy outside the model |
| Tool misuse | Allowlist tools, validate arguments and apply least privilege |
| Excessive agent execution | Set iteration, time, token and cost limits |
| Unauthorised booking change | Require identity, authorisation and explicit approval |
| Duplicate write after retry | Use idempotency keys and transactional constraints |
| Secret leakage | Environment variables, secret management and repository scanning |
| Sensitive data exposure | Minimise data, redact logs and define retention controls |

## 5. Definition of done

A feature is not complete because it works once on a developer's machine. Before promotion, verify:

- [ ] Functional behaviour and edge cases
- [ ] Automated tests pass
- [ ] Relevant agent evaluations are recorded
- [ ] Authentication and authorisation are checked
- [ ] Errors, timeouts and retries fail safely
- [ ] Logs do not expose secrets or unnecessary guest data
- [ ] Documentation and known limitations are updated
- [ ] The change is reviewed and committed through the agreed Git workflow

## 6. Current quality position

The public showcase is not claiming that all these controls are complete. Authentication hardening, durable approval, full retrieval evaluation, operational monitoring and production deployment remain work items. See [Roadmap and evidence](roadmap-and-evidence.md).
