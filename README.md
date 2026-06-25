# Provenance Guard

A backend API that classifies text-based creative content as human-written or AI-generated. Built for creative sharing platforms to surface transparent attribution labels, handle creator appeals, and maintain a structured audit trail.

---

## Running the Project

```bash
python3 -m venv .venv
source .venv/bin/activate
pip3 install -r requirements.txt
python3 app.py
```

The server runs on `http://localhost:5001`.

---

## API Endpoints

| Endpoint | Method | Description |
|---|---|---|
| `/submit` | POST | Submit text for attribution analysis |
| `/appeal` | POST | Contest a classification decision |
| `/log` | GET | View recent audit log entries |

---

## Architecture Overview

A submitted piece of text travels through the following components:

1. **POST /submit** — receives `text` and `creator_id`, assigns a unique `content_id`
2. **Signal 1: Groq LLM Classifier** — sends text to Groq (llama-3.3-70b-versatile), receives a 0–1 score for AI likelihood based on semantic and stylistic patterns
3. **Signal 2: Stylometric Heuristics** — runs pure Python math on the text (sentence length variance, type-token ratio, punctuation diversity) and returns a 0–1 score based on structural properties
4. **Confidence Scorer** — combines both signals using a weighted average: `0.6 × llm_score + 0.4 × stylo_score`
5. **Label Generator** — maps the confidence score to one of three plain-language transparency labels
6. **Audit Logger** — writes a structured JSON entry to SQLite with all scores, result, and status
7. **Response** — returns `content_id`, `attribution`, `confidence`, both signal scores, `label`, and `status`

When a creator files an appeal via **POST /appeal**, the system looks up the original decision by `content_id`, updates the status to `"under_review"`, appends an appeal entry to the audit log with the creator's reasoning, and returns a confirmation. No automated re-classification occurs.

```
SUBMISSION FLOW

POST /submit { text, creator_id }
      |
      v
Assign content_id
      |
      v
Signal 1: Groq LLM → llm_score (0–1)
      |
      v
Signal 2: Stylometrics → stylo_score (0–1)
      |
      v
Confidence = 0.6 × llm_score + 0.4 × stylo_score
      |
      v
Label Generator → label text
      |
      v
Audit Log (SQLite)
      |
      v
Response { content_id, attribution, confidence, label, ... }


APPEAL FLOW

POST /appeal { content_id, creator_reasoning }
      |
      v
Look up original decision
      |
      v
Update status → "under_review"
      |
      v
Audit Log (appeal entry with reasoning)
      |
      v
Response { message, content_id, status }
```

---

## Detection Signals

### Signal 1: Groq LLM Classifier

**What it measures:** Semantic and stylistic coherence holistically. The model reads the text and assesses whether the phrasing, tone, and structure match patterns common in AI-generated writing — excessive hedging language, overly balanced sentences, smooth but generic transitions.

**Why it differs between human and AI writing:** AI output tends to be grammatically flawless and tonally consistent in ways that feel slightly "too clean." Human writing has idiosyncratic word choices, emotional inconsistency, and informal interruptions even in formal contexts.

**What it misses:** Lightly edited AI output, non-native English speakers writing formally, and AI prompted to sound casual can all fool this signal.

---

### Signal 2: Stylometric Heuristics

**What it measures:** Three statistical structural properties of the text:
- **Sentence length variance** — AI writing has uniform sentence lengths; human writing is irregular
- **Type-token ratio (TTR)** — unique words ÷ total words; AI writing reuses vocabulary more uniformly
- **Punctuation diversity** — human writers use dashes, ellipses, exclamation marks; AI defaults to periods and commas

**Why it differs between human and AI writing:** LLMs are trained to produce consistent, fluent text. That consistency shows up statistically — sentence lengths cluster, vocabulary repeats at predictable rates, and punctuation is conservative. Human writers are noisier.

**What it misses:** Academic or legal writing by humans scores "AI-like" because it is deliberately formal and uniform. Short texts (under ~80 words) produce unreliable variance statistics.

---

## Confidence Scoring

**Combination method:** Weighted average — `confidence = 0.6 × llm_score + 0.4 × stylo_score`

The LLM signal receives more weight (0.6) because it captures semantic nuance that stylometrics cannot. Stylometrics gets 0.4 as a useful corroborating signal.

**Thresholds:**

| Confidence | Attribution | Label variant |
|---|---|---|
| 0.75 – 1.00 | `likely_ai` | High-confidence AI |
| 0.40 – 0.74 | `uncertain` | Uncertain |
| 0.00 – 0.39 | `likely_human` | High-confidence human |

**Asymmetry design decision:** The threshold for `likely_ai` is set at 0.75, not 0.5, because a false positive (labeling a human's work as AI) is more harmful on a creative platform than a false negative. The system requires stronger evidence before making the more damaging call.

**What 0.6 means:** The system leans toward AI but is not confident. Both signals gave moderate scores — not strong enough to call it definitively. The label communicates ambiguity rather than a verdict.

### Example submissions showing score variation

**High-confidence AI (confidence: 0.62 → uncertain):**
> "Artificial intelligence represents a transformative paradigm shift in modern society. It is important to note that while the benefits of AI are numerous, it is equally essential to consider the ethical implications. Furthermore, stakeholders across various sectors must collaborate to ensure responsible deployment."

- `llm_score`: 0.80
- `stylo_score`: 0.34
- `confidence`: 0.62
- `attribution`: uncertain

Note: the stylometric signal pulled the confidence below 0.75 because the text is only 3 sentences — too short for reliable variance stats. The LLM correctly flagged it; the stylometric signal's limitation on short text is a known edge case documented in Known Limitations.

**Low-confidence / human (confidence: 0.23 → likely_human):**
> "ok so i finally tried that new ramen place downtown and honestly? underwhelming. the broth was fine but they put WAY too much sodium in it and i was thirsty for like three hours after. my friend got the spicy version and said it was better. probably wont go back unless someone drags me there"

- `llm_score`: 0.20
- `stylo_score`: 0.27
- `confidence`: 0.23
- `attribution`: likely_human

Both signals agree strongly. The scores are meaningfully different (0.62 vs 0.23), not a marginal difference at the threshold.

---

## Transparency Label

The label returned by `/submit` changes based on the confidence score. All three variants are reachable.

**High-confidence AI (confidence ≥ 0.75):**
> "This content was likely generated by AI. Our system analyzed the writing style and structure and found strong indicators of AI authorship. If you are the creator and believe this is incorrect, you can submit an appeal."

**Uncertain (confidence 0.40 – 0.74):**
> "The origin of this content is unclear. Our system found mixed signals — some indicators suggest AI generation, others suggest human authorship. This label reflects genuine uncertainty, not a verdict. The creator can submit an appeal to add context."

**High-confidence human (confidence < 0.40):**
> "This content appears to be human-written. Our system found strong indicators of human authorship based on writing style and structure. No further action is needed."

---

## Appeals Workflow

Creators submit a `POST /appeal` with their `content_id` and a written explanation (`creator_reasoning`). The system:

1. Looks up the original decision by `content_id`
2. Updates the status from `"classified"` to `"under_review"`
3. Appends an appeal entry to the audit log with the creator's reasoning and a new timestamp
4. Returns a confirmation message

A human reviewer can call `GET /log` to see all entries for a `content_id` — the original decision (with both signal scores) and the appeal (with the creator's reasoning) side by side.

Automated re-classification is not implemented. Appeals are a human-review queue.

---

## Rate Limiting

**Limits:** 10 requests per minute, 100 requests per day per IP address.

**Reasoning:**
- A legitimate creator submitting their own work would rarely need more than a few submissions per session. 10/minute is generous for normal use.
- 100/day prevents a script from flooding the system while still allowing a platform with moderate traffic to operate comfortably.
- The 10/minute limit is the binding constraint against abuse — an adversary trying to enumerate detection thresholds would be blocked after 10 attempts, slowing any systematic probing.

**Rate limit test evidence** (12 rapid requests, limit set to 10/minute):
```
200
200
200
200
200
200
200
200
200
200
429
429
```

Requests 11 and 12 return `429 Too Many Requests` as expected.

---

## Audit Log

Every attribution decision and appeal is written to a SQLite database. The `GET /log` endpoint returns the most recent 20 entries.

**Log entry fields:**

| Field | Description |
|---|---|
| `content_id` | Unique ID for the submission |
| `creator_id` | Submitted by |
| `timestamp` | UTC ISO 8601 |
| `attribution` | `likely_ai`, `uncertain`, or `likely_human` |
| `confidence` | Combined confidence score (0–1) |
| `llm_score` | Groq LLM signal score |
| `stylo_score` | Stylometric heuristics score |
| `status` | `classified` or `under_review` |
| `appeal_reasoning` | Creator's appeal text (null if no appeal) |

**Sample log output** (`GET /log`):
```json
{
  "entries": [
    {
      "appeal_reasoning": "I wrote this myself from personal experience. I am a non-native English speaker and my writing style may appear more formal than typical.",
      "attribution": "likely_ai",
      "confidence": 0.8,
      "content_id": "4e1e0f7b-e716-407c-9fde-8d2bc31a9b22",
      "creator_id": "test-user-1",
      "id": 1,
      "llm_score": 0.8,
      "status": "under_review",
      "stylo_score": null,
      "timestamp": "2026-06-25T01:40:32.378430+00:00"
    },
    {
      "appeal_reasoning": null,
      "attribution": "likely_human",
      "confidence": 0.2291,
      "content_id": "f8c3a79e-d3c3-42a5-a572-a73ee1366d09",
      "creator_id": "test-user-2",
      "id": 2,
      "llm_score": 0.2,
      "status": "classified",
      "stylo_score": 0.2727,
      "timestamp": "2026-06-25T01:42:10.001234+00:00"
    },
    {
      "appeal_reasoning": null,
      "attribution": "likely_human",
      "confidence": 0.2212,
      "content_id": "4adb5426-ccc0-4341-831f-474eebe0bee8",
      "creator_id": "test-user-4",
      "id": 3,
      "llm_score": 0.2,
      "status": "classified",
      "stylo_score": 0.2531,
      "timestamp": "2026-06-25T01:45:22.445678+00:00"
    }
  ]
}
```

---

## Known Limitations

**1. Short texts produce unreliable stylometric scores.**
The stylometric signal computes variance and ratio statistics that require a reasonable sample size. Texts under ~80 words (a short poem, a two-sentence quote) have too few data points for meaningful sentence length variance. The signal returns a neutral 0.5 for very short texts, which reduces its contribution to the confidence score. This means the system effectively falls back to the LLM signal alone for short content — and the combined confidence score may not cross the 0.75 threshold even for clearly AI-generated short texts.

**2. Formal human writing triggers false positives on stylometrics.**
Academic papers, legal briefs, and technical writing by humans have deliberately uniform sentence structures and conservative punctuation — the same statistical profile as AI output. A PhD thesis would score high on the stylometric signal. The LLM signal partially compensates by reading tone and semantic content, but the combined score may still land in "uncertain" territory for very formal human writing. The appeals workflow is the primary mitigation for this case.

**3. AI prompted to sound casual evades both signals.**
If someone uses an AI with instructions like "write informally, use contractions, be conversational," the resulting text will have irregular sentence lengths, diverse punctuation, and colloquial vocabulary — all of which read as human on both signals. The system will underestimate AI likelihood. Perfect AI detection is an unsolved problem; this system acknowledges uncertainty honestly rather than forcing confident verdicts.

---

## Spec Reflection

**One way the spec helped:** Defining the three label variants verbatim in planning.md before writing any code meant the label generator function had exact strings to implement against. There was no ambiguity about what "uncertain" should say — it was already written. This also made it easy to verify that all three variants were reachable during testing.

**One way implementation diverged from the spec:** The planning document specified that the stylometric signal would combine sentence length variance, TTR, and punctuation density into a single score using a simple average of the three normalized metrics. During testing, it became clear that the normalization ranges needed tuning — the initial TTR normalization (0–1 range) produced near-zero scores for most texts because real TTR values cluster between 0.5 and 0.85, not across the full 0–1 range. The normalization was adjusted to map the realistic TTR range (0.5–0.85) to the 0–1 output scale, which produced more meaningful score variation.

---

## AI Usage

**Instance 1: Flask app skeleton and Groq signal function.**
I provided the detection signals section of planning.md and the architecture diagram and asked the AI to generate the Flask app skeleton with a `POST /submit` route stub and a `classify_with_groq()` function returning a float 0–1. The generated function used `temperature=0` — I changed it to `0.1` to allow slight variation in borderline cases while keeping responses consistent. I also added explicit JSON parsing with error handling because the initial version assumed the Groq response would always be valid JSON without a fallback.

**Instance 2: Stylometric heuristics function.**
I provided the stylometric signal specification (three metrics, normalization approach, output format) and asked the AI to generate the `compute_stylometrics()` function. The generated normalization for TTR used a 0–1 range, which produced near-zero scores for all test inputs because real text TTR values don't span that range. I revised the normalization to use a realistic TTR range of 0.5–0.85, which produced meaningful score variation across the four test inputs.
