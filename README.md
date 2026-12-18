
# Operation Dual-Vector Crisis: AI Cyber Incident Tabletop Exercise (TTX-02)
### A 3-Hour, HSEEP-Aligned Tabletop Exercise Testing Third-Party AI Failures, Out-of-Band Endpoint Recovery, and PQC/TLS Crypto-Agility

[![NIST SP 800-84](https://csrc.nist.gov/pubs/sp/800/84/final)
[![CISA CTEP](https://www.cisa.gov/resources-tools/services/cisa-tabletop-exercise-packages)
[![NIST AI 600-1](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf)
[![NIST CSF 2.0](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf)
[![FIPS 203](https://csrc.nist.gov/pubs/fips/203/final)

---

## 📌 Executive Overview

Most enterprise cybersecurity tabletop exercises treat **IT infrastructure outages**, **AI agentic failures**, and **cryptographic migration risks** in separate silos. **Operation Dual-Vector Crisis** combines them into a single, realistic 3-hour executive and technical rehearsal.

In this scenario, a third-party AI and endpoint security vendor pushes an unvalidated update that simultaneously triggers:
1. **A kernel-level pre-connectivity boot loop** across encrypted enterprise endpoints while primary cloud identity services (IdP) degrade.
2. **A runaway AI agentic orchestration failure** and external ticket-metadata exposure.
3. **A Post-Quantum Cryptography (PQC) / TLS 1.3 failover mismatch** (`X25519MLKEM768` and `ML-DSA` X.509 certificates vs. legacy internal OpenSSL nodes), forcing leadership to weigh operational speed against unsafe cryptographic downgrades.

Designed from scratch using **NIST SP 800-84** and **CISA Tabletop Exercise Packages (CTEP)**, this repository provides every artifact required to brief, facilitate, evaluate, and close out an enterprise AI cyber incident TTX.

---

## 📂 Repository Structure

| File | Purpose | Audience |
| :--- | :--- | :--- |
| **[`docs/01_SITMAN.md`](docs/01_SITMAN.md)** | **Situation Manual (SITMAN):** Exercise scope, participant roles, ground rules, and 3-module overview. | All Participants |
| **[`docs/02_MSEL_INJECTS.md`](docs/02_MSEL_INJECTS.md)** | **Master Scenario Events List (MSEL):** 6 time-phased, consolidated injects (`INJ-1.1`–`INJ-3.2`) spanning T+00:00 to T+14:00. | Exercise Control & Facilitators |
| **[`docs/03_FACILITATOR_HANDBOOK.md`](docs/03_FACILITATOR_HANDBOOK.md)** | **Facilitator & Evaluator Handbook:** Facilitation prompts, 6 Decision Gates (`DG-1.1`–`DG-3.2`), VRA/FAIR blast-radius trade-offs, and expected outcomes. | Lead Facilitator, SMEs & Evaluators |
| **[`docs/04_AAR_IP_TEMPLATE.md`](docs/04_AAR_IP_TEMPLATE.md)** | **After-Action Report & Improvement Plan (AAR/IP):** HSEEP capability ratings (`P/S/M/U`), SLA variance metrics, gap analysis, and Corrective Action Matrix. | Evaluators & Executive Leadership |

---

## 🧭 Exercise Architecture (3 CISA CTEP Modules • 6 Injects)

| Module | Timeframe | Injects | Core Decision Gates |
| :--- | :--- | :--- | :--- |
| **Module 1: Intelligence, Detection & Information Sharing** | `Hour 1` (`T+00:00` – `T+00:50`) | `INJ-1.1`, `INJ-1.2` | **DG-1.1:** Declare incident before vendor portal confirms outage.<br>**DG-1.2:** Suspend external AI assistant & trigger OMB M-24-10 / stakeholder alerts. |
| **Module 2: Incident Response, Containment & Deactivation** | `Hour 2` (`T+01:15` – `T+02:45`) | `INJ-2.1`, `INJ-2.2` | **DG-2.1:** Authorize out-of-band BitLocker/WinPE recovery without primary IdP.<br>**DG-2.2:** Execute AI kill-switch, resolve `ML-KEM`/`ML-DSA` mTLS gap & enforce vendor SLAs. |
| **Module 3: Out-of-Band Recovery, Readiness & Continuity** | `Hour 3` (`T+04:00` – `T+14:00`) | `INJ-3.1`, `INJ-3.2` | **DG-3.1:** Prioritize critical services vs. 12-hr MTD; refuse unsafe TLS downgrades.<br>**DG-3.2:** Validate staged AI re-enablement, issue external all-clear & launch AAR. |

---

## ⚖️ Standards & Frameworks Crosswalk

| Standard / Reference | What This Exercise Tests |
| :--- | :--- |
| **NIST SP 800-84** | Full 4-phase Test, Training, and Exercise (TT&E) lifecycle: Design, Develop (MSEL), Conduct, and Evaluate (AAR/IP). |
| **CISA CTEP & JCDC.AI** | 3-module Situation Manual progression, HSEEP capability scoring (`P/S/M/U`), and multistage AI incident collaboration. |
| **NIST CSF 2.0** | `DE.AE` (Anomaly correlation & incident declaration), `RS.MA`/`RS.CO`/`RS.MI` (Triage, containment, forensics), and `RC.RP`/`RC.CO` (Prioritized restoration & closure). |
| **NIST AI 600-1** | Third-party GAI contingency & manual fallbacks (`GV-6.2`), cross-functional team coordination (`GV-2.1`), AI deactivation/re-enablement (`MG-2.4`), and near-miss retrospective learning (`MG-4.3`). |
| **OMB Memorandum M-24-10** | Rights- and safety-impacting incident triage, human oversight/fallback safeguards, and statutory escalation triggers. |
| **FIPS 203 (ML-KEM) / ML-DSA & NIST Crypto Agility** | Hybrid `X25519MLKEM768` / `ML-DSA` library readiness gaps during failover and resisting ad-hoc protocol downgrades. |
| **CrowdStrike Channel File 291 RCA (`C4`/`C5`/`C6`)** | Canary promotion failures, out-of-band recovery with encrypted disks/unavailable IdP, and service-level readiness vs. raw device counts. |

---

## 🚀 How to Run This Exercise

1. **Pre-Exercise (1 Week Prior):** Distribute [`docs/01_SITMAN.md`](docs/01_SITMAN.md) to all participating leads (SOC, Platform Engineering, CAIO/AI Governance, VRA, Legal/Privacy, Communications) so they can bring their actual runbooks and offline recovery procedures.
2. **Conduct (3 Hours):** The Lead Facilitator walks participants through [`docs/02_MSEL_INJECTS.md`](docs/02_MSEL_INJECTS.md) (~25–30 minutes per inject) using the prompts, Decision Gates, and VRA/FAIR trade-offs in [`docs/03_FACILITATOR_HANDBOOK.md`](docs/03_FACILITATOR_HANDBOOK.md).
3. **Evaluate & Close (Within 5 Business Days):** Evaluators compile capability ratings, SLA variances, and corrective action owners into [`docs/04_AAR_IP_TEMPLATE.md`](docs/04_AAR_IP_TEMPLATE.md).

---

## 🔗 Connected GRC Portfolio Ecosystem

This tabletop exercise operationalizes and stress-tests the architectures across the author's broader GRC & AI Defense portfolio:
* **[AegisProxy]([suspicious link removed]):** Runtime AI security gateway and circuit breaker enforcing CISA agentic bounds and `<30s` kill-switch severance.
* **[GenAI-Governance-and-Agentic-Defense](https://github.com/Vinnystyle1/GenAI-Governance-and-Agentic-Defense):** Operational AI risk, OWASP LLM Top 10 auditing, and OMB M-24-10 governance tooling.
* **[NIST-RMF-Enterprise-Blueprint](https://github.com/Vinnystyle1/NIST-RMF-Enterprise-Blueprint):** Enterprise Continuous Authorization (cATO) and supply-chain risk playbook.

---

## 👤 Author

* Kelvin Mramba — Cybersecurity GRC, AI Governance & Risk Advisory
* GitHub:(https://github.com/Vinnystyle1)
* LinkedIn:(https://www.linkedin.com/in/kelvinmramba)
* Email:(mailto:kelvinmramba@gmail.com)
