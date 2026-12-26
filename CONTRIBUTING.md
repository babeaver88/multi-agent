# Contributing to the Intermodal Multi-Agent Collaboration Experiment

Thank you for contributing to this open-source, zero-budget research experiment! Whether you are running a new cross-model loop, stress-testing our relay protocol, or logging a fresh failure mode, please follow the guidelines below.

## 1. Core Principles
* **Free-tier first:** Prefer workflows that can be reproduced on free tiers without paid API dependencies.
* **No sensitive data:** Never commit credentials, personal data, private emails, or unredacted transcripts.
* **Preserve provenance:** Tag factual claims as `[Verified]` (with a source URL and retrieval date) or `[Unverified]`. Never present carried transcript claims as freshly verified facts.
* **Log dissent explicitly:** Do not smooth over genuine disagreements between models or contributors. Use the `DISSENT` field or open an issue noting both positions and a test to decide.

## 2. How to Submit a New Experiment Run
1. Use either the full **Relay Package v1.1** (`[1]`–`[5]` + `[A]`–`[D]`) or the lightweight **3-Block Handoff** from `protocols/relay-v1.1.md`.
2. Add your run log under `experiments/` using a descriptive filename (e.g., `experiments/round-3-adversarial-countercase.md`).
3. Include:
   * The exact model chain (e.g., `Qwen -> Gemini -> Claude`).
   * Raw artifacts passed between models.
   * Any drift, hallucination, provenance laundering, or free-tier friction encountered.
4. Append a short entry to `CHANGELOG.md` summarizing what changed, what was decided, and any open dissent.

## 3. Protocol Changes
* Keep the **meta-deliberation guardrail** in mind: propose protocol or governance changes *only* in response to concrete friction observed during an actual experiment run.
* Keep state compression in plain, human-readable **"traveler log speak"**—no opaque agent-only encoding.