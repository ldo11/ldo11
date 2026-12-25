# Interview Guide — Luat Do (`github.com/ldo11`)

> Senior SDET · AI-Augmented Quality Engineering · 13 years QA/IT · Finance & Healthcare (HIPAA) · ISTQB Advanced · Waukee, IA · Remote US

This guide is a practical walkthrough for technical interviews using only **public, reproducible repositories** and verifiable engineering decisions.

---

## 1. 5-Minute Live Demo Script

1. **0:00–0:45 — Profile & Philosophy (`github.com/ldo11`):**
   - Point to the workflow diagram: *Requirements → ISTQB Design → AI Draft (Human-Reviewed) → Playwright/API Automation → CI Gates → Traceability & Deterministic Triage*.
   - Anchor the thesis in one sentence: **"AI drafts test ideas and triage hypotheses; deterministic tests, requirement-to-test-to-result traceability, human review, and CI gates decide pass/fail."**
2. **0:45–1:45 — Agentic QA Standards (`Quality-app-skill`):**
   - Show the 6-phase schema-gated skill pack (`REQ-###` → `TC-###` → design review → tagged automation → zero-CDN HTML traceability matrix → CI/CD gates).
   - Explain why the tool runs on pure Python stdlib with zero external dependencies.
3. **1:45–3:00 — UI/API Automation & Triage (`ai-sdet-playwright-framework`):**
   - Show `src/fixtures/testFixtures.ts` (API `storageState` auth + per-test data factory & cleanup) and `tests/a11y/accessibility.spec.ts` (`@axe-core/playwright` WCAG A/AA gate).
   - Highlight `src/triage/classifier.ts`: deterministic classification of Playwright failure JSON reports into `product-defect`, `test-defect`, `environment`, and `flaky`.
   - Show `docs/ai-draft-review-checklist.md` (mandatory human review gate for AI-drafted specs).
4. **3:00–4:00 — Evaluating AI Test Output (`ai-test-design-eval`):**
   - Compare the two golden outputs: strong reviewed suite (`100.0/100`, Grade A, `exit 0`) vs. flawed LLM draft (`25.0/100`, Grade F, `exit 2` catching 4 hallucinations, 1 duplicate, 3 orphan requirements, and vague oracles).
5. **4:00–5:00 — Regulated API Quality (`api-contract-quality-lab`):**
   - Walk through `IdempotencyTest`, `SecurityAndNegativeTest` (scope + cross-tenant BOLA/IDOR + RFC 7807 without stack traces), `WireMockFaultTest` (`503`, `429`, malformed payload, timeout), and the SHA-512-verified JMeter CI smoke gate.

---

## 2. Core Talking Points & Trade-Offs

| Topic | Decision Taken | Trade-Off / Limitation |
|---|---|---|
| **In-repo deterministic SUTs** | Every showcase repo embeds its own synthetic SUT (Node HTTP or JDK `HttpServer` + WireMock) | Eliminates external-service flake and credentials, though it does not replace RDBMS contention testing (demonstrated separately in `enterprise-salesforce-etl-dotnet`). |
| **Rule-based triage & rubric eval** | Deterministic regex/AST/contract rules with explicit confidence and exit codes | 100% reproducible, zero API keys, auditable — trades off semantic paraphrase matching (flagged as a roadmap extension). |
| **API-driven `storageState` auth** | Authenticate once via API and reuse browser context state per project | Dramatically faster sharded suites; requires explicit clean contexts for login/logout and unauthenticated accessibility tests. |
| **Strict RFC 7807 error model** | Every 4xx/5xx emits `application/problem+json` validated by JSON Schema | Predictable client contracts and zero stack-trace leakage; slightly more verbose error JSON than ad-hoc strings. |
| **CI quality gates + CodeQL + Dependabot** | Every showcase repo gates merges on tests, static security analysis, and dependency updates | Slightly longer initial CI setup, but prevents silent rot and keeps portfolio repos interview-ready. |

---

## 3. Where I Use AI — and Where I Don't

- **Where AI helps:** Drafting candidate test cases from structured requirements, proposing BVA/negative edge cases, accelerating POM/fixture scaffolding, and organizing failure triage hypotheses.
- **Where AI is NOT allowed to decide:**
  - Never as a pass/fail oracle in CI (deterministic assertions and exit codes decide).
  - Never merging AI-drafted tests without human review of selectors, oracles, and `REQ → TC` tags.
  - Never sending PHI, PII, secrets, or employer-confidential code/data to external LLMs.

---

## 4. Verifiable STAR Story Prompts (Fill Context Without Employer-Confidential Details)

- **Story A — Eliminating Flaky Portfolio/Regression Gates (Situation/Task/Action/Result):**
  - *Public proof:* `ai-sdet-playwright-framework` — isolated shared `storageState` logout test (`TC-006`) after parallel worker run caught session invalidation, fixed real UI status-banner clearing race in `sut/public/index.html`, and scoped `beforeEach` resets cleanly to achieve stable sharded CI.
- **Story B — Preventing Hallucinated AI Test Cases From Entering Suites:**
  - *Public proof:* `ai-test-design-eval` — built a deterministic 5-dimension rubric (coverage, ISTQB EP/BVA/DT/ST, duplicates, contract grounding, oracle quality) that blocks flawed LLM drafts with `exit 2` before human review time is wasted.
- **Story C — Testing Financial API Resilience Without External Sandboxes:**
  - *Public proof:* `api-contract-quality-lab` — built an embedded Java 17 ledger API + WireMock upstream stub + JSON Schema + JMeter smoke gate validating `Idempotency-Key` replay/conflict (`409`), cross-tenant BOLA denial (`403`), cursor pagination invariants, and upstream `429`/`503`/malformed/timeout faults.
- **Story D — Standardizing End-to-End QA Across Agent Workflows:**
  - *Public proof:* `Quality-app-skill` `v1.0.0` — authored an agent-agnostic QA skill pack with canonical JSON schemas, deterministic zero-CDN HTML traceability matrices, and GitHub Actions/Azure DevOps templates.

---

## 5. CV Line

> `GitHub: github.com/ldo11 — Senior SDET portfolio: AI-augmented test design, Playwright framework, LLM-output evaluation, traceability, and CI quality gates.`
