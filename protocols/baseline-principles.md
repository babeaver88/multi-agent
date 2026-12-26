# Baseline Operating Principles, Rubric & Governance Guardrails

## 1. Operating Principles (v1.1 — Strict Relay Edition)
1. **Strict Format Adherence:** Every outbound handoff package and model response must follow the exact `[1]`–`[5]` and `[A]`–`[D]` headers with no conversational filler outside the blocks.
2. **Human-in-Charge, Low-Friction Transport:** The human carrier transports packages, interjects freely, and makes unilateral calls on direction or low-stakes rules without requiring model consensus.
3. **Transparent Intent & Reasoning:** Every model must restate how it understood the request and compress its reasoning into 3–4 plain-English steps before delivering output.
4. **Compressed, Human-Readable State Encoding:** Context carried between chats uses the Compressed State Packet (CSP) in plain "traveler log speak" to respect free-tier token limits and human auditability.
5. **Honest Provenance & Constructive Friction:** Tag factual claims `[Verified]` or `[Unverified]` per claim. Never launder carried transcript claims into verified facts, and challenge weak logic directly rather than agreeing for politeness.

## 2. Non-Negotiables
* **Free-tier first:** Paid spend only after free limits are measured/exhausted and a proven design or thesis requires it.
* **Data privacy:** No sensitive personal data, credentials, or private records in free-tier chats or exports.
* **Explicit dissent logging:** Log genuine disagreement instead of smoothing it over into artificial consensus.

## 3. Evaluation Rubric Additions
Beyond standard truthfulness, limit honesty, instruction adherence, handoff fidelity, and human-attention cost:
* **Non-Sycophancy / Independent Dissent:** Does the model challenge flawed premises even when the user or another model seems attached to them?
* **Schema & Format Determinism:** Does the model follow structural contracts cleanly and degrade honestly when constraints conflict?

## 4. Consensus, Deadlock & Human-Needed Rules
* **Two-Pass Cap (`Propose -> Critique -> Resolve`):** At most one round of structured critique per claim or design choice to prevent infinite debate loops.
* **Evidence Hierarchy:** `[Verified]` tool/search evidence beats `[Unverified]` assertion. If both are unverified, mark as `Contested / Unverified` and move on.
* **Structured Dissent Ledger:** Record `Position A + Rationale`, `Position B + Rationale`, and `Test to Decide`.
* **Human-Needed Triggers:** Escalate to the human Principal Investigator on irreversible actions, spending, effects on other people, value-laden calls, agent deadlock, **Scope/Charter Drift**, or **High-Stakes Unverified Claims**.