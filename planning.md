# Provenance Guard — Planning Document

## Architecture Narrative

A piece of text enters the system via `POST /submit` along with a `creator_id`. The system immediately assigns it a unique `content_id`. The text is then passed to two independent detection signals running in sequence: first the Groq LLM classifier, which reads the text holistically and returns a score reflecting how AI-like the writing feels semantically; second the stylometric heuristics function, which runs pure Python math on the text and returns a score based on measurable structural properties. Both scores are fed into the confidence scorer, which combines them into a single 0–1 confidence score using a weighted average. That score is handed to the label generator, which maps it to one of three plain-language transparency labels. Before returning the response, every detail of the decision is written to the audit log as a structured JSON entry. The response returns the `content_id`, attribution result, confidence score, and transparency label.

If a creator disputes the verdict, they call `POST /appeal` with their `content_id` and a written explanation. The system looks up the original decision, flips the status from `"classified"` to `"under_review"`, appends an appeal entry to the audit log, and returns a confirmation. No automated re-classification occurs a human reviewer would handle it from the audit log.

---

## Architecture

```
SUBMISSION FLOW
===============

POST /submit
  { text, creator_id }
        |
        v
  Assign content_id
        |
        v
  Signal 1: Groq LLM Classifier
  (sends text to Groq API → returns llm_score 0–1)
        |
        v
  Signal 2: Stylometric Heuristics
  (sentence length variance + type-token ratio + punctuation density → returns stylo_score 0–1)
        |
        v
  Confidence Scorer
  (weighted average: 0.6 * llm_score + 0.4 * stylo_score → confidence 0–1)
        |
        v
  Label Generator
  (confidence → one of three label variants)
        |
        v
  Audit Logger
  (writes structured JSON entry to log)
        |
        v
  Response
  { content_id, attribution, confidence, label }


APPEAL FLOW
===========

POST /appeal
  { content_id, creator_reasoning }
        |
        v
  Look up original decision by content_id
        |
        v
  Update status: "classified" → "under_review"
        |
        v
  Audit Logger
  (appends appeal entry: links content_id, logs creator_reasoning, timestamps appeal)
        |
        v
  Response
  { message: "Appeal received", content_id, status: "under_review" }
```

---

## Detection Signals

### Signal 1: Groq LLM Classifier

**What it measures:** Semantic and stylistic coherence holistically. The LLM reads the text the way a human editor would and assesses whether the phrasing, structure, and tone match patterns common in AI-generated writing — things like overly balanced sentences, excessive hedging language ("it is important to note"), and smooth but generic transitions.

**Output:** A float between 0 and 1, where 1 = very likely AI-generated, 0 = very likely human-written.

**Why it differs between human and AI writing:** AI models tend to produce text that is grammatically flawless, tonally consistent, and semantically coherent in ways that feel slightly "too clean." Human writing has idiosyncratic word choices, emotional inconsistency, and informal interruptions even in formal contexts.

**Blind spots:**
- Lightly edited AI output — if a human tweaks an AI draft, the LLM may not catch it
- Non-native English speakers who write formally may be flagged as AI
- Deliberately casual AI output (prompted to sound informal) can fool the classifier
- The LLM may reflect biases in its training data about what "human" writing looks like

---

### Signal 2: Stylometric Heuristics

**What it measures:** Statistical structural properties of the text — properties that differ measurably between AI and human writing without requiring any language understanding.

**Metrics computed:**
1. **Sentence length variance** — AI writing tends to have uniform sentence lengths; human writing is irregular
2. **Type-token ratio (TTR)** — unique words / total words; AI writing reuses vocabulary more uniformly
3. **Punctuation density** — human writers use more varied punctuation (dashes, ellipses, exclamation marks); AI defaults to periods and commas

**Output:** A float between 0 and 1, where 1 = structural profile matches AI writing patterns, 0 = matches human writing patterns.

**Why it differs between human and AI writing:** LLMs are trained to produce fluent, consistent text. That consistency shows up statistically — sentence lengths cluster, vocabulary repeats at predictable rates, punctuation is conservative. Human writers are noisier.

**Blind spots:**
- Academic or legal writing by humans scores "AI-like" because it is deliberately formal and uniform
- AI writing prompted to be conversational or with injected typos will score "human-like"
- Short texts (under ~100 words) produce unreliable variance statistics
- Poetry with intentional repetition may score as AI

---

## Confidence Scoring and Uncertainty

**Combination approach:** Weighted average — `confidence = 0.6 * llm_score + 0.4 * stylo_score`

The LLM signal gets more weight (0.6) because it captures semantic nuance that stylometrics cannot. Stylometrics gets 0.4 — it is a useful corroborating signal but fails on edge cases the LLM handles better.

**Score interpretation:**

| Confidence | Meaning | Label variant |
|---|---|---|
| 0.75 – 1.00 | High confidence AI | "Likely AI-generated" |
| 0.40 – 0.74 | Uncertain | "Origin unclear" |
| 0.00 – 0.39 | High confidence human | "Likely human-written" |

**What 0.6 means:** The system leans toward AI but is not confident. Both signals gave moderate AI scores — not strong enough to call it definitively. The label should communicate this ambiguity to the reader and prompt them to weigh it carefully rather than treating it as a verdict.

**Asymmetry design decision:** A false positive (labeling a human's work as AI) is worse than a false negative on a creative platform. The threshold for "Likely AI-generated" is set at 0.75, not 0.5, to reflect this — the system requires stronger evidence before making the more damaging call.

---

## Transparency Label Variants

These are the exact strings the system returns and that a platform would display to readers.

**High-confidence AI (confidence ≥ 0.75):**
> "This content was likely generated by AI. Our system analyzed the writing style and structure and found strong indicators of AI authorship. If you are the creator and believe this is incorrect, you can submit an appeal."

**Uncertain (confidence 0.40 – 0.74):**
> "The origin of this content is unclear. Our system found mixed signals — some indicators suggest AI generation, others suggest human authorship. This label reflects genuine uncertainty, not a verdict. The creator can submit an appeal to add context."

**High-confidence human (confidence < 0.40):**
> "This content appears to be human-written. Our system found strong indicators of human authorship based on writing style and structure. No further action is needed."

---

## Appeals Workflow

**Who can appeal:** Any creator who submitted content — identified by `creator_id` in the original submission.

**What they provide:** `content_id` (from the original `/submit` response) + `creator_reasoning` (free text explanation).

**What the system does on appeal:**
1. Looks up the original decision by `content_id`
2. Updates the status field from `"classified"` to `"under_review"`
3. Logs the appeal as a new audit entry that references the original `content_id` and includes the `creator_reasoning`, timestamp, and new status

**What a human reviewer sees:** The `/log` endpoint returns all entries. For a content_id under review, the reviewer sees the original decision entry (with both signal scores and confidence) and the appeal entry (with creator reasoning). They have everything needed to make a judgment call.

**Automated re-classification:** Not implemented. Appeals are a human-review queue.

---

## Anticipated Edge Cases

1. **Formal human writing (academic, legal, technical):** A PhD thesis or legal brief written by a human will have low sentence length variance and low punctuation density — both stylometric features of AI writing. The stylometric signal will score it high; the LLM signal may also flag it. The system will likely produce an "uncertain" or false-positive result. The creator's best recourse is the appeals workflow.

2. **Short texts under ~80 words:** Variance-based stylometric metrics are statistically unreliable on short texts. A two-sentence poem has no meaningful sentence length variance. The stylometric score on short texts should be treated as low-confidence, but the current system does not weight by text length. This is a known limitation.

3. **Non-native English speakers writing formally:** A writer whose second language is English may produce grammatically correct but stylistically uniform prose — which both signals could flag as AI. This is the highest-stakes false positive scenario on a creative platform.

4. **Deliberately casual AI output:** If someone prompts an AI with "write this informally, use contractions, be conversational," the stylometric signal will not catch it and the LLM signal may miss it too. The system will underestimate AI likelihood.

---

## API Surface

| Endpoint | Method | Request body | Response |
|---|---|---|---|
| `/submit` | POST | `{ text, creator_id }` | `{ content_id, attribution, confidence, label, llm_score, stylo_score, status }` |
| `/appeal` | POST | `{ content_id, creator_reasoning }` | `{ message, content_id, status }` |
| `/log` | GET | — | `{ entries: [...] }` |

---

## AI Tool Plan

### Milestone 3 — Submission endpoint + Signal 1

**Spec sections to provide:** Detection Signals (Signal 1 only) + Architecture diagram (submission flow)

**What to ask for:** Flask app skeleton with `POST /submit` route stub + a `classify_with_groq(text)` function that calls the Groq API and returns a float 0–1. Also ask for a basic audit log helper that writes a JSON entry to a file.

**How to verify:** Call `classify_with_groq()` directly with the four test inputs from the milestone instructions. Check that the score for clearly AI text is noticeably higher than clearly human text before wiring into the endpoint.

---

### Milestone 4 — Signal 2 + Confidence scoring

**Spec sections to provide:** Detection Signals (Signal 2) + Confidence Scoring section + Architecture diagram

**What to ask for:** A `compute_stylometrics(text)` function that returns a float 0–1 based on sentence length variance, TTR, and punctuation density. Then a `compute_confidence(llm_score, stylo_score)` function that applies the 0.6/0.4 weighted average.

**How to verify:** Run both signals independently on the four test inputs. Check that the combined score for clearly AI text lands in the ≥ 0.75 range and clearly human text lands in the < 0.40 range. If not, inspect which signal is misbehaving.

---

### Milestone 5 — Production layer

**Spec sections to provide:** Transparency Label Variants + Appeals Workflow + Architecture diagram (appeal flow)

**What to ask for:** A `generate_label(confidence)` function that returns the correct label string based on thresholds. Then the `POST /appeal` endpoint that updates status and logs the appeal.

**How to verify:** Submit inputs that produce all three confidence ranges to confirm all three label variants are reachable. Then submit an appeal using a real `content_id` from a prior test and check `GET /log` to confirm the status updated and `creator_reasoning` is present in the log.
