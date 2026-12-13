# Selected engineering code examples

[Back to the project overview](../README.md) · [Architecture](architecture.md) · [Engineering quality](engineering-quality.md)

> **Source and status:** These are genuine, selected excerpts from the private engineering repository `zulfiqar47/hotel_bookings-api`, default branch `main`, inspected on 13 December 2026. They are published here to make engineering decisions reviewable without exposing the complete private application. The excerpts are prototype code, not production-ready components.

## 1. Policy retrieval: fail closed when evidence is weak

**Source:** `rag/retrieval.py`  
**Source blob SHA:** `64bcbeec26c2c3544019c0e45551a5c5fcd36770`

```python
MIN_SCORE = 2

def score_chunk(question_words: set[str], chunk_text: str) -> int:
    """Count how many cleaned words the question and the chunk share."""
    return len(question_words & clean_text(chunk_text))


def find_best_chunk(question: str, docs: list[dict]) -> dict | None:
    question_words = clean_text(question)
    best_score = 0
    best_chunk = None

    for doc in docs:
        score = score_chunk(question_words, doc["text"])
        if score >= MIN_SCORE and score >= best_score:
            best_score = score
            best_chunk = doc

    return best_chunk
```

**Engineering decision:** if no policy reaches the minimum lexical overlap, the function returns `None`. The calling layer can then decline to guess and route the guest to a team member.

**Trade-off:** this is keyword-overlap retrieval, not semantic search. It can miss valid questions phrased differently and must not be described as a completed vector or hybrid RAG system.

## 2. Prompt boundary handling: treat guest and policy text as data

**Source:** `rag/prompting.py`  
**Source blob SHA:** `9ca33b6c1d92bd63accdd53ef54c1ca69cacf074`

```python
ALL_MARKERS = (
    START_MARKER,
    END_MARKER,
    POLICY_START,
    POLICY_END,
)

def strip_markers(text: str) -> str:
    """Remove envelope markers so supplied text cannot close an envelope."""
    for marker in ALL_MARKERS:
        text = text.replace(marker, "")
    return text
```

**Engineering decision:** user-supplied question text and retrieved policy text are inserted into clearly delimited prompt sections. The known delimiter strings are removed from supplied content so that content cannot trivially terminate the section early.

**Security limitation:** marker removal is one defence-in-depth measure, not a complete prompt-injection solution. It does not prove resistance to every adversarial instruction or model behaviour. Tool permissions must be enforced in application code, not entrusted to prompt wording.

## 3. Mocked failure-path test: prove that a missing match does not call the model

**Source:** `test_generation.py`  
**Source blob SHA:** `2eaf03d83ca64dc8a046053c0daca984ebeec93f`

```python
class ExplodingResponses:
    def create(self, **kwargs):
        raise AssertionError("AI must not be called")


class ExplodingClient:
    responses = ExplodingResponses()

    def with_options(self, **kwargs):
        return self


def test_answer_question_return_no_match_reply(monkeypatch):
    monkeypatch.setattr(generation, "client", ExplodingClient())
    result = answer_question("is there a swimming pool n the hotel.?")
    assert result == NO_MATCH_REPLY
```

**What this test proves:** for this test input, when retrieval produces no match, the answer path returns the fixed handover reply. If the code tries to call the model anyway, the test fails immediately.

**What it does not prove:** retrieval accuracy across real hotel questions, end-to-end channel behaviour, production availability, or complete prompt-injection resistance.

## 4. Evidence and next engineering gates

| Area | Evidence available in the source snapshot | Remaining work |
|---|---|---|
| Retrieval | Lexical overlap function and threshold | Labelled dataset, semantic/hybrid retrieval, Hit Rate@k and MRR |
| Prompt construction | Delimited policy/question sections and marker stripping | Broader adversarial tests and model-version tracking |
| Failure handling | Fixed no-match and API-error responses | Structured logs, retries/timeouts policy and monitoring |
| Tests | Unit tests and mocked model responses | Run and record full suite, expand realistic evaluation |
| Guest channels | No channel adapter in the reviewed code excerpts | Build and test website chat first |
| Hotel operations | Prototype booking API | Real PMS integration, durable approval, tenant-scoped authorisation and transaction safety |

## 5. Reproducibility note

The private source repository remains the implementation source of truth. The snippets above are deliberately small, selected excerpts. They should be refreshed when the source implementation changes. Do not treat this page as a substitute for reviewing the complete code, running the tests or inspecting the security controls.
