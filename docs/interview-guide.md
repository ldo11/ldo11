# Interview Guide — Luat Do (`github.com/ldo11`)

> Senior SDET · AI-Augmented Quality Engineering · 13 years QA/IT · Finance & Healthcare (HIPAA) · ISTQB Advanced · Waukee, IA · Remote US

This guide provides a structured walkthrough for technical interviews anchored exclusively to **public, reproducible repositories** and verifiable engineering decisions.

---

## 1. 5-Minute Live Demo Script

1. **0:00–0:45 — Profile & Engineering Principle (`github.com/ldo11`):**
   - Walk through the end-to-end quality workflow: *Requirements → ISTQB Design → AI Draft (Human-Reviewed) → Playwright & API Automation → CI Quality Gates → Traceability & Deterministic Triage*.
   - State the core boundary: **"AI drafts test ideas and triage hypotheses; deterministic tests, requirement-to-test-to-result traceability, human review, and CI gates decide pass/fail."**
2. **0:45–1:45 — Agentic QA Standards (`Quality-app-skill`):**
   - Show the schema-gated skill pack (`REQ-###` → `TC-###` → design review → tagged automation → zero-CDN HTML traceability matrix → CI/CD gates).
   - Explain why the validation and matrix engine runs on the Python standard library with zero external runtime dependencies.
3. **1:45–3:00 — Full-Stack UI/API Automation & Triage (`ai-sdet-playwright-framework`):**
   - Show `src/fixtures/testFixtures.ts` (API-driven `storageState` auth + per-test data factory and teardown) and `tests/a11y/accessibility.spec.ts` (`@axe-core/playwright` WCAG 2.1 A/AA gate).
   - Show `src/triage/classifier.ts` (deterministic failure classification into `product-defect`, `test-defect`, `environment`, and `flaky`) and the CI sharded blob-merge traceability gate (`6/6` requirements covered, `0` orphans).
   - Highlight `docs/ai-draft-review-checklist.md` (mandatory human review gate before merging AI-drafted specs).
4. **3:00–4:00 — Evaluating LLM Test Cases (`ai-test-design-eval`):**
   - Contrast the two offline golden suites: reviewed suite (`100.0/100`, Grade A, `exit 0`) vs. flawed LLM draft (`25.0/100`, Grade F, `exit 2` catching hallucinated endpoints/fields/states/status codes, duplicate cases, weak BVA tagging, orphan requirements, and vague oracles).
5. **4:00–5:00 — Regulated API Contract & Resilience (`api-contract-quality-lab`):**
   - Walk through `IdempotencyTest` (replay vs. `409 Conflict`), `SecurityAndNegativeTest` (`401` missing/tampered token, `403` scope & cross-tenant BOLA/IDOR, `413` oversized body, strict RFC 7807 without stack traces), `WireMockFaultTest` (`503`, `429`, malformed JSON/HTML `502`, timeout), and the SHA-512-verified JMeter CI smoke gate.

---

## 2. Core Talking Points & Trade-Offs

| Topic | Decision Taken | Trade-Off / Limitation |
|---|---|---|
| **In-repo deterministic SUTs** | Each showcase repo embeds a self-contained synthetic SUT (Node HTTP or JDK `HttpServer` + WireMock) | Eliminates third-party demo flake and credential setup; does not replace RDBMS lock/contention testing (demonstrated separately in `enterprise-salesforce-etl-dotnet`). |
| **Rule-based triage & rubric eval** | Deterministic contract/regex/similarity rules with explicit confidence levels and CI exit codes | 100% reproducible, zero API keys, auditable deductions — trades off deep paraphrase matching (tracked on the roadmap). |
| **API-driven `storageState` auth** | Authenticate once via API and reuse browser state across UI specs, while isolating sign-out/unauthenticated specs in clean contexts | Fast sharded execution without session-revocation races across parallel workers. |
| **Strict RFC 7807 error model** | Every 4xx/5xx emits `application/problem+json` validated against JSON Schema | Uniform client error handling and zero stack-trace leakage; slightly larger error payloads than plain strings. |
| **Container + CI parity** | `Dockerfile` installs locked dependencies (`npm ci`) and runs the full suite inside GitHub Actions | Prevents version drift between `package-lock.json` and prebuilt base images. |

---

## 3. Where I Use AI — and Where I Don't

- **Where AI helps:** Drafting candidate test cases from structured requirements, suggesting BVA/negative edge cases, accelerating POM/fixture scaffolding, and clustering failure triage hypotheses.
- **Where AI is NOT allowed to decide:**
  - Never as a pass/fail oracle in CI (deterministic assertions and exit codes decide).
  - Never merging AI-drafted tests without human review of selectors, oracles, and `REQ → TC` tags.
  - Never sending PHI, PII, secrets, or employer-confidential code/data to external LLMs.

---

## 4. Verifiable STAR Story Prompts

- **Story A — Hardening Parallel Playwright Suites Against Shared-State Flake:**
  - *Public proof (`ai-sdet-playwright-framework`):* Separated API `storageState` setup from isolated sign-out contexts so parallel workers never invalidate active sessions, enforced sharded blob-report merging into a CI traceability gate (`exit 2` on orphan requirements or failed requirement rows), and verified containerized execution in CI.
- **Story B — Blocking Hallucinated AI Test Cases Before Human Review:**
  - *Public proof (`ai-test-design-eval`):* Built a 5-dimension deterministic rubric evaluator (requirement coverage, ISTQB EP/BVA/DT/ST with concrete boundary-evidence checks, Jaccard duplicate detection, contract grounding across structured and free-text routes, and oracle verifiability) producing standalone zero-CDN HTML/JSON scorecards.
- **Story C — Validating Financial API Resilience & Security Without Shared Sandboxes:**
  - *Public proof (`api-contract-quality-lab`):* Built an embedded Java 17 payment ledger SUT + WireMock fault injector + JSON Schema + JMeter smoke gate verifying `Idempotency-Key` replay/conflict (`409`), cross-tenant BOLA denial (`403`), cursor pagination invariants, and upstream `429`/`503`/non-JSON `502`/timeout handling.
- **Story D — Standardizing End-to-End QA Across Coding Agents:**
  - *Public proof (`Quality-app-skill`):* Built an agent-agnostic QA skill pack with canonical JSON schemas, deterministic standalone HTML traceability matrices, and GitHub Actions / Azure DevOps quality-gate templates.

---

## 5. CV Line

> `GitHub: github.com/ldo11 — Senior SDET portfolio: AI-augmented test design, Playwright framework, LLM-output evaluation, traceability, and CI quality gates.`
