# Relay Protocol v1.1 & 3-Block Handoff

Use these standardized templates to pass state across separate browser-based chat windows while keeping payloads token-light and human-readable ("traveler log speak").

---

## 1. Standard Model Response Format (`[A]`–`[D]`)
Include this specification in your standing instruction so every model replies in the exact same layout:

```text
=== AGENT RESPONSE ===
[A. INTENT COMPRESSION (How I Understood the Request)]
- HUMAN_GOAL: <1 sentence restating the human's core intent>
- MY_JOB: <1 sentence defining this turn's exact deliverable>
- ASSUMPTIONS: <bulleted list of implicit constraints or "NONE">

[B. REASONING TRACE (Plain-Language Logic)]
1. <Step 1: premise or check>
2. <Step 2: trade-off, verification, or critique>
3. <Step 3: conclusion basis>

[C. DELIVERABLE]
<Requested output — concise, plain-spoken, with [Verified]/[Unverified] tags on factual claims>

[D. NEXT-HOP RELAY PACKAGE]
<Complete 5-part RELAY PACKAGE v1.1 ready to copy-paste to the next model>
======================
```

---

## 2. Standard Inbound / Outbound Relay Package (`[1]`–`[5]`)
Every copy-and-paste handoff between chats uses this exact 5-part structure:

```text
=== RELAY PACKAGE v1.1 ===
[1. ROUTING]
FROM: <Current Model> -> TO: <Next Target Model>
WHY_NEXT: <Specific reason why this model goes next>

[2. HUMAN INTERJECTION]
<Optional direct note, steering, or unilateral override from the human carrier — or "NONE">

[3. COMPRESSED STATE PACKET (CSP)]
OBJ_PROJECT: <Stable overarching goal of the experiment>
OBJ_NOW: <Immediate task for this single turn>
DECIDED: <Settled decisions with attribution tags, e.g., "(Ben)", "(Claude)">
DISSENT: <One line, one clause for active disagreement ONLY — or explicit "NONE">
DRIFT_WATCH: <Active guardrails against known failure modes>
OPEN: <Unresolved questions only>

[4. INHERITED ARTIFACT / DELIVERABLE]
<The artifact, JSON, or text being evaluated or built upon>

[5. DIRECTIVE FOR NEXT AGENT]
TASK: <Exact instruction for the receiving model>
RULES: Output ONLY the === AGENT RESPONSE === block ([A]-[D]). Do not invent decisions or attribute agreement without evidence.
==========================
```

### Field Conventions
* **`OBJ` Split:** Separating `OBJ_PROJECT` from `OBJ_NOW` prevents immediate single-turn tasks from overwriting the overarching goal.
* **`DISSENT` Rule:** One line, one clause, reserved for active disagreement only.
* **`NONE` Rule:** Explicitly means *"checked; none found"* rather than omitted or forgotten.
* **Traveler Log Speak:** Compression must stay plain-spoken and human-auditable; no opaque agent-only ciphers.

---

## 3. Lightweight Alternative: The 3-Block Handoff
For quick, single-turn passes where the full v1.1 relay is heavier than needed (strictly limited to one screen/page, no scrolling required):

1. **ANCHOR (1–2 sentences):** The immediate, specific task for this model right now.
2. **STATE (Max 3 bullets):** Only unresolved disagreements or new constraints—no recapping settled history.
3. **RAW ARTIFACT:** The exact JSON, code, or text payload to process.

---

## 4. Post-Round Parity Check
After 2–3 hops, ask the receiving model to answer three short checks before doing its main task:
1. What is the current task?
2. What changed in the last pass?
3. What is still contested or unclear?