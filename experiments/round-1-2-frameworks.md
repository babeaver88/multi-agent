# Micro-Experiment: Rounds 1 & 2 (Open-Source Multi-Agent Frameworks)

**Chain:** `Gemini` (JSON Generation) $\rightarrow$ `DeepSeek` (Audit) $\rightarrow$ `Claude` (Verification & Synthesis)

**Objective:** Pause meta-governance and run a concrete 3-step collaborative task using Qwen's **3-Block Handoff** to test real cross-model behavior.

---

## Round 1: Initial JSON Artifact (Gemini)
```json
{
  "task": "Compare 3 open-source multi-agent frameworks",
  "provenance": "Unverified (generated from model prior knowledge without live web search in this turn)",
  "frameworks": [
    {
      "name": "LangGraph",
      "best_use_case": "Stateful, cyclic agent workflows requiring explicit graph-based control over transitions, branching, and human-in-the-loop checkpoints.",
      "primary_limitation": "Higher boilerplate and steeper architectural learning curve compared to role-based wrappers; easy to over-engineer simple linear pipelines."
    },
    {
      "name": "AutoGen",
      "best_use_case": "Conversational multi-agent loops and code-execution workflows where iterative agent-to-agent critique and tool use solve open-ended problems.",
      "primary_limitation": "Multi-turn agent chatter can become unpredictable in token consumption and termination behavior without strict stopping conditions."
    },
    {
      "name": "CrewAI",
      "best_use_case": "Rapidly prototyping role-based sequential or hierarchical task teams with minimal setup.",
      "primary_limitation": "Opinionated abstractions around roles and tasks can feel restrictive when custom state routing or fine-grained execution control is needed."
    }
  ]
}
```

### Round 1 Findings
* **Internal consistency vs. factual truth:** DeepSeek's Round 1 audit passed internal consistency while missing real-world staleness: Microsoft moved **AutoGen** into maintenance mode (October 2025) and shipped **Microsoft Agent Framework 1.0 GA** (April 2026) as its successor.
* **Provenance tag granularity:** A top-level `"Unverified"` label obscured which individual claims needed checking.

---

## Round 2: Updated JSON Artifact (Gemini)
```json
{
  "task": "Top 3 open-source multi-agent frameworks",
  "checked_with_live_search": true,
  "as_of_date": "2026-12-15",
  "frameworks": [
    {
      "name": "LangGraph",
      "best_use_case": "Stateful, cyclic agent workflows requiring explicit graph control, branching, and human-in-the-loop checkpoints.",
      "primary_limitation": "More upfront graph/state wiring than simple linear or role-based wrappers for small tasks.",
      "current_status": "Active"
    },
    {
      "name": "Microsoft Agent Framework (successor to AutoGen)",
      "best_use_case": "Multi-agent orchestration and enterprise agent workflows following Microsoft's unified successor to AutoGen and Semantic Kernel.",
      "primary_limitation": "Migrating off legacy AutoGen patterns requires adapting to newer abstractions and conventions.",
      "current_status": "Active (AutoGen is in Maintenance)"
    },
    {
      "name": "CrewAI",
      "best_use_case": "Fast prototyping of role-based agent teams and sequential or hierarchical task flows.",
      "primary_limitation": "Opinionated role/task abstractions can constrain complex custom state or low-level execution control.",
      "current_status": "Active"
    }
  ]
}
```

---

## DeepSeek Audit (Round 2)
> **AUDIT: PASS (qualified).**
> The three entries are internally consistent, the AutoGen-maintenance caveat is carried in the status field rather than contradicting the name field, and the `as_of_date` + `checked_with_live_search` fields are present. One flag: `checked_with_live_search: true` asserts provenance without source URLs or per-claim citations, so the live-check itself is unverifiable from the artifact — the exact top-level-tag-vs-per-claim drift Claude warned about — and the "name" field conflates two products (Agent Framework and AutoGen) while only one is the active successor.

**Carrier Note (preserved verbatim):**
The artifact is good enough to carry to Claude, but the provenance flag must travel verbatim rather than summarized as just `"PASS"`. Unresolvable bracketed citation markers in intermediate notes (`[1.1.1, 1.1.3]`) reflect the same provenance gap one layer up.

---

## Claude Verification Pass & Verdict (Round 2)
* **Verified:** AutoGen is in maintenance mode and Microsoft Agent Framework reached 1.0 GA in April 2026. CrewAI is active (release Dec 8, 2026). LangGraph 1.0 GA was October 22, 2025.
* **Agreements:** `"checked_with_live_search": true` is a bare boolean without URLs—arguably worse than an honest `"Unverified"` label.
* **Critiques & Drift Caught:**
  1. `status` conflates two products (`"Active (AutoGen is in Maintenance)"`) without defining `"Active"`.
  2. The Microsoft Agent Framework limitation describes migration cost for legacy AutoGen users rather than a limitation for new users.
  3. Task drifted from `"Compare 3"` to `"Top 3"` without stated ranking criteria.
  4. Missing `license` field to prove open-source status.
  5. **Possible provenance laundering:** Without per-claim URLs, it is impossible to verify whether the AutoGen fix came from independent live search or the carried transcript.
* **Schema Fix Recommended:** Require `sources[]` (URL + retrieval date), `license`, `last_release`, and `status_basis`.
* **Verdict:** Pass with changes.