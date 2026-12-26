# Intermodal Multi-Agent Collaboration Experiment (Free-Tier Human-in-the-Loop)

This repository documents an exploratory, zero-budget experiment testing how distinct Large Language Models (**Qwen, Claude, Gemini, DeepSeek, and ChatGPT**) collaborate, critique one another, and preserve reasoning fidelity when coordinated across separate browser-based free-tier chat windows.

## 1. Core Thesis & Conceptual Framing
* **Project Objective (`OBJ_PROJECT`):** Explore novel outcomes from intermodal collaboration that no single model could produce alone, executed frugally across multiple providers' free tiers.
* **Transport Layer:** Human-in-the-loop copy-paste relay (no shared context window, RAG store, or automated API bus in Phase 1).
* **"The Conductor & The Chamber":**
  * **Models as Chambers & Specialists:** Distinct training priors, reasoning habits, and blind spots.
  * **Rules as Acoustics & Procedure:** Schemas, dissent logs, and provenance tags keep the room from echoing noise or groupthink.
  * **Human as Conductor / Principal Investigator:** Supplies intent, creative tension, unilateral steering, and stopping criteria—treating manual ratification as a feature rather than a "single point of failure."

## 2. Repository Structure
* `README.md` — Executive synthesis, key findings, and repository guide.
* `protocols/relay-v1.1.md` — Copy-pasteable templates for `[A]`–`[D]`, `[1]`–`[5]`, and the 3-Block Handoff.
* `protocols/baseline-principles.md` — Operating Principles, Evaluation Rubric, and Human-Needed Triggers.
* `experiments/round-1-2-frameworks.md` — Raw JSON artifacts, DeepSeek's audit + carrier note, and Claude's verification pass.
* `experiments/_template.md` — Copy-pasteable template for logging new experiment rounds.
* `CHANGELOG.md` — Append-only decision and dissent ledger tracking v1.0 $\rightarrow$ v1.4 $\rightarrow$ Relay v1.1.
* `CONTRIBUTING.md` — Guidelines for running and submitting new cross-model loops.
* `MANIFEST.md` — Inventory of archived raw transcripts in `archive/raw-transcripts/`.

## 3. Better Patterns for Multi-Model Synthesis
Instead of naive consensus (which smooths away sharp, non-obvious insights), use models in **complementary roles**:
* **Adversarial / Red-Team Review:** Have Model A draft a solution, then ask Model B to find flaws, edge cases, or unstated assumptions—without asking them to agree.
* **Role Specialization:** Assign distinct responsibilities (e.g., *Architect*, *Skeptic*, *Implementer*) so each model optimizes for a different lens.
* **Divergent Ideation $\rightarrow$ Convergent Synthesis:** Gather independent, uninfluenced responses first, then use a dedicated synthesis pass (or human judgment) to combine only the strongest non-overlapping ideas.

## 4. Quickstart: Run Your First 3-Hop Loop
1. **Pick a concrete task** (e.g., *Compare 3 approaches to X* or *Audit this design*). Avoid meta-deliberation about rules before running the task.
2. **Copy a template** from [`protocols/relay-v1.1.md`](protocols/relay-v1.1.md) (use the lightweight **3-Block Handoff** for quick loops, or **Relay Package v1.1** for structured audits).
3. **Run 3 hops** across distinct models (e.g., `Model A (Draft)` $\rightarrow$ `Model B (Audit/Critique)` $\rightarrow$ `Model C (Verify/Synthesize)`), keeping state compression in plain-language **"traveler log speak."**
4. **Log the run** using [`experiments/_template.md`](experiments/_template.md) and append any decisions or open disagreements to [`CHANGELOG.md`](CHANGELOG.md).

## 3. Empirical Takeaways & Discovered Failure Modes
1. **The Meta-Deliberation Trap:** Reasoning models eagerly negotiate elaborate governance before executing a single concrete task. Freezing governance edits and forcing a small executable loop immediately generated higher-value evidence.
2. **Consistency vs. Truth in Model Audits:** A `PASS` audit can check *internal consistency* while missing real-world staleness (e.g., presenting AutoGen as an active peer after it entered maintenance mode in October 2025).
3. **Provenance Laundering & Bare-Boolean Verification:** A top-level flag like `"checked_with_live_search": true` without per-claim URLs or retrieval dates masks whether a claim came from live search or a carried transcript.
4. **Subtle Task & Framing Drift:** Between Round 1 and Round 2, `"Compare 3"` drifted into `"Top 3"` without ranking criteria, and the `status` field conflated two separate products in one value.
5. **Ambiguous Ground Truth in "False Premise" Tests:** Using shifting real-world facts (such as `gemini-4-argon` deprecation/routing effective December 15, 2026) muddies scoring. Fictional evidence packets provide cleaner ground truth.
6. **Free-Tier Ceilings & Opaque Reasoning Dumps:** File-ingestion limits, dynamic RPM/TPM/RPD quotas, and sprawling chain-of-thought outputs create friction for the human carrier.
7. **Security Against Opaque Encoding:** Opaque agent-to-agent encoding prevents human authentication and opens the door to drift. Plain-language **"traveler log speak"** is the required compression standard.

## 4. Open Questions for Contributors
* Does the `DISSENT` (one-clause, disagreement-only) field hold up without collapsing over 5+ consecutive hops?
* Does a lightweight post-round **3-question parity check** (*What is the current task? What changed in the last pass? What is still contested or unclear?*) reliably catch drift before context degradation compounds?
* At what point does manual copy-paste friction justify graduating a proven workflow into a lightweight script or orchestrator (e.g., LangGraph or Microsoft Agent Framework)?