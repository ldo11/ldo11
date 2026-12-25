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
| [**enterprise-salesforce-etl-dotnet**](https://github.com/ldo11/enterprise-salesforce-etl-dotnet) | Guidewire PolicyCenter ODS to Salesforce Bulk API 2.0 Upsert ETL reference architecture with deterministic offline mock verification & reconciliation | C# / .NET 8, SQL Server, xUnit, Docker | [![CI](https://github.com/ldo11/enterprise-salesforce-etl-dotnet/actions/workflows/ci.yml/badge.svg)](https://github.com/ldo11/enterprise-salesforce-etl-dotnet/actions/workflows/ci.yml) |

> Additional showcase repositories (`ai-sdet-playwright-framework`, `ai-test-design-eval`, `api-contract-quality-lab`) are actively being built and will appear here only after their `main` CI gates are green.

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
