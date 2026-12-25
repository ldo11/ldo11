<p align="center">
  <img src="assets/hero.svg" alt="Luat Do — Senior SDET · AI-Augmented Quality Engineering" width="100%">
</p>

<h3 align="center">Senior SDET · AI-Augmented Quality Engineering · Waukee, IA · Remote US</h3>

<p align="center">
  13 years in QA and IT across regulated <strong>finance</strong> and <strong>healthcare (HIPAA)</strong> domains.<br/>
  <strong>Core principle:</strong> AI drafts test ideas and triage hypotheses; deterministic tests, requirement-to-test-to-result traceability, human review, and CI gates decide pass/fail.
</p>

---

## Quality Engineering Workflow

```mermaid
flowchart LR
  REQ["Requirements<br/>(REQ-###)"] --> DES["ISTQB Test Design<br/>(EP · BVA · DT · ST)"]
  DES --> AI["AI Draft<br/>(Human-Reviewed)"]
  AI --> AUTO["Playwright &amp; API<br/>Automation"]
  AUTO --> GATE["CI Quality Gates<br/>(Actions · Azure DevOps)"]
  GATE --> TRACE["Traceability &amp;<br/>Deterministic Triage"]
```

Every merge is backed by reproducible evidence — never by an LLM verdict.

---

## Flagship Repositories

All repositories below have verified green CI on `main`.

| Repository | Focus | Stack | CI |
|---|---|---|---|
| [**Quality-app-skill**](https://github.com/ldo11/Quality-app-skill) | Agent-agnostic QA skill pack: requirements, ISTQB test design, design reviews, tagged automation, standalone HTML traceability matrix, CI gates | Python stdlib, JSON Schema, GitHub Actions, Azure DevOps | [![CI](https://github.com/ldo11/Quality-app-skill/actions/workflows/ci.yml/badge.svg)](https://github.com/ldo11/Quality-app-skill/actions/workflows/ci.yml) |
| [**ai-sdet-playwright-framework**](https://github.com/ldo11/ai-sdet-playwright-framework) | Layered POM/component Playwright framework with API `storageState` auth, `page.route` resilience, WCAG axe a11y, sharded CI, traceability tagging, AI review checklist & deterministic failure triage | TypeScript, Playwright, axe-core, Docker, GitHub Actions | [![CI](https://github.com/ldo11/ai-sdet-playwright-framework/actions/workflows/ci.yml/badge.svg)](https://github.com/ldo11/ai-sdet-playwright-framework/actions/workflows/ci.yml) |
| [**ai-test-design-eval**](https://github.com/ldo11/ai-test-design-eval) | Deterministic rubric evaluator scoring LLM-generated test cases on coverage, ISTQB EP/BVA/DT/ST, duplicates, hallucinations & oracle quality with JSON/HTML reports | Python 3.11+, pytest, JSON/HTML, GitHub Actions | [![CI](https://github.com/ldo11/ai-test-design-eval/actions/workflows/ci.yml/badge.svg)](https://github.com/ldo11/ai-test-design-eval/actions/workflows/ci.yml) |
| [**api-contract-quality-lab**](https://github.com/ldo11/api-contract-quality-lab) | Embedded Payment Ledger API lab: JSON Schema/OpenAPI contracts, RFC 7807 errors, auth/BOLA security, idempotency, cursor pagination, WireMock faults & JMeter CI smoke gate | Java 17, Maven, JUnit 5, REST Assured, WireMock, JMeter | [![CI](https://github.com/ldo11/api-contract-quality-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/ldo11/api-contract-quality-lab/actions/workflows/ci.yml) |
| [**enterprise-salesforce-etl-dotnet**](https://github.com/ldo11/enterprise-salesforce-etl-dotnet) | Guidewire PolicyCenter ODS to Salesforce Bulk API 2.0 Upsert ETL reference architecture with deterministic offline mock verification & reconciliation | C# / .NET 8, SQL Server, xUnit, Docker | [![CI](https://github.com/ldo11/enterprise-salesforce-etl-dotnet/actions/workflows/ci.yml/badge.svg)](https://github.com/ldo11/enterprise-salesforce-etl-dotnet/actions/workflows/ci.yml) |

> **Interview Walkthrough:** See [`docs/interview-guide.md`](docs/interview-guide.md) for the 5-minute demo script, architectural trade-offs, AI guardrails, and verifiable STAR prompts.

---

## Expertise

| Area | Technologies & Practices |
|---|---|
| **Test Automation** | Playwright, Selenium, Appium (Android), REST Assured, pytest, xUnit, TestNG |
| **Languages & Data** | TypeScript, Python, Java, C#/.NET, SQL |
| **API & Performance** | REST, OpenAPI / JSON Schema, WireMock, JMeter |
| **CI/CD & Infrastructure** | GitHub Actions, Azure DevOps, Docker |
| **AI Quality Engineering** | Agent skills, LLM-output evaluation, requirement-test-result traceability, deterministic failure triage |
| **Domains & Standards** | Finance, Healthcare (HIPAA), ISTQB Advanced |

---

## How I Use AI — and Where I Don't

| Where AI Helps | Where Deterministic Engineering Decides |
|---|---|
| Drafting candidate test cases from structured requirements | **Pass/fail verdicts** — always deterministic assertions & exit codes |
| Suggesting boundary cases, negative scenarios, and test data ideas | **Traceability** — explicit `REQ-### → TC-### → result` links |
| Clustering and triaging failure signatures into hypotheses | **Review & sign-off** — human review of selectors, oracles, and risk |
| Accelerating boilerplate POM/fixture scaffolding | **Release gates** — reproducible CI checks & security scans |
| Auditing candidate LLM-generated tests with offline rubrics | **Data privacy** — never send PHI, PII, secrets, or proprietary code to external LLMs |

---

## Contact

- **GitHub:** [github.com/ldo11](https://github.com/ldo11)
- **LinkedIn:** [linkedin.com/in/luatdo](https://www.linkedin.com/in/luatdo/)
- **Location:** Waukee, IA · Remote US
