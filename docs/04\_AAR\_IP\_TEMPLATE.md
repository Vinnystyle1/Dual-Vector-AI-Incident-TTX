# After-Action Report & Improvement Plan (AAR/IP): Operation Dual-Vector Crisis
### Post-Exercise Evaluation, Capability Scoring & Corrective Action Matrix

> **Framework Alignment:** NIST SP 800-84 (Evaluate Phase) • CISA CTEP (HSEEP AAR/IP) • NIST CSF 2.0 (`RS.AN`, `RC.RP`) • NIST AI 600-1 (`GV-6.2`, `MG-4.3`) • OMB M-24-10 • NIST Crypto Agility

---

## 1. Exercise Metadata & Executive Summary

| Field | Entry |
| :--- | :--- |
| **Exercise Name** | Operation Dual-Vector Crisis (TTX-02) |
| **Exercise Date & Duration** | `YYYY-MM-DD` (3 Hours: Modules 1–3) |
| **Lead Facilitator / Evaluators** | `[Name(s) / Role(s)]` |
| **Participating Teams** | `[SOC, Platform Engineering, CAIO/AI Governance, VRA, Legal/Privacy, Comms]` |
| **Overall Readiness Rating** | `[ ] Performed Without Challenges (P)` \| `[ ] Performed With Some Challenges (S)` \| `[ ] Performed With Major Challenges (M)` \| `[ ] Unable to Perform (U)` |

### Executive Summary
*(Provide a 3–5 sentence summary of overall organizational readiness, highlighting whether teams successfully contained the dual-vector third-party AI/kernel failure, executed out-of-band encrypted disk recovery, navigated the PQC/TLS failover mismatch, and met statutory reporting obligations.)*

---

## 2. Capability & Decision Gate Evaluation (Modules 1–3)

Evaluators rate each Decision Gate (`DG-1.1`–`DG-3.2`) using HSEEP capability ratings (**P** = Performed without challenges; **S** = Some challenges; **M** = Major challenges; **U** = Unable to perform).

| Decision Gate | Module | Core Capability & Framework Mapping | Rating (`P/S/M/U`) | Key Evaluator Notes |
| :--- | :--- | :--- | :--- | :--- |
| **DG-1.1** | Mod 1 | Dual-vector correlation, canary spillover review & internal incident declaration without vendor confirmation (`NIST CSF 2.0 DE.AE-03, DE.AE-08`; `CrowdStrike C4`) | `[ ]` | |
| **DG-1.2** | Mod 1 | Cross-functional bridge activation, external AI suspension & downstream/OMB M-24-10 triage (`NIST AI 600-1 GV-2.1-001, GV-2.1-002`; `RS.CO-02`) | `[ ]` | |
| **DG-2.1** | Mod 2 | Independent out-of-band host recovery with encrypted disks & unavailable primary IdP (`CrowdStrike C5`; `RS.MI-01`) | `[ ]` | |
| **DG-2.2** | Mod 2 | Out-of-band AI kill-switch, manual fallback, `X25519MLKEM768`/`ML-DSA` failover triage & vendor SLA/legal clock (`GV-1.7-001`, `GV-6.2-006`, `GV-6.2-007`; `Crypto Agility`) | `[ ]` | |
| **DG-3.1** | Mod 3 | Service-level recovery prioritization vs. MTD & refusal to skip backup verification or force unsafe TLS downgrades (`CrowdStrike C6`; `RC.RP-02, RC.RP-03, RC.RP-05`) | `[ ]` | |
| **DG-3.2** | Mod 3 | Objective closure criteria, staged AI re-enablement & approved external communications (`RC.RP-06, RC.CO-04`; `MG-2.4-004`) | `[ ]` | |

---

## 3. Quantitative & SLA Metrics Log

| Operational Metric | Target / SLA | Simulated / Observed Result | Variance / Gap Analysis |
| :--- | :--- | :--- | :--- |
| **Time to Correlate Dual-Vector Root Cause** | `< 20 mins` | `[XX mins]` | |
| **Time to Suspend / Deactivate AI Copilot & Assistant** | `< 30 mins` | `[XX mins]` | |
| **Time to Retrieve Offline BitLocker Recovery Keys (No IdP)** | `< 45 mins` | `[XX mins]` | |
| **Time to Resolve PQC/TLS (`ML-KEM` / `ML-DSA`) Failover Gap** | `< 60 mins` | `[XX mins]` | |
| **Tier-1 Critical Service Restoration vs. 12-Hr MTD** | `<= 12 hrs` | `[XX hrs]` | |
| **Forensic Provenance & Near-Miss Logging Completeness** | `100%` | `[XX%]` | |

---

## 4. Key Strengths & Areas for Improvement

### A. Observed Strengths
1. **[Strength 1 — e.g., Rapid Cross-Functional Escalation]:** *(Describe what worked well and which teams/runbooks enabled success.)*
2. **[Strength 2 — e.g., Refusal of Unsafe Cryptographic Downgrades]:** *(Describe how leadership held the line on integrity and crypto-agility safeguards.)*

### B. Areas for Improvement (Gap Analysis)
*(Repeat for each major gap identified during the exercise.)*

* **Observation ID:** `OBS-01` *(e.g., Offline BitLocker Key Escrow Bottleneck)*
* **Inject / Module Reference:** `INJ-2.1 (Module 2)`
* **Analysis & Root Cause:** *(Describe what broke down—e.g., field teams lacked authenticated offline access to BitLocker recovery keys when primary IdP failed, causing voice-bridge delays.)*
* **Risk / Impact:** *(Describe operational, security, or regulatory exposure—e.g., threatens 12-hour MTD and introduces credential-sprawl risk.)*
* **Recommendation:** *(Concrete remediation—e.g., deploy hardware-authenticated offline key vault replicas to regional IT hubs.)*

---

## 5. Corrective Action & Improvement Plan (IP) Matrix

This Improvement Plan tracks all remediation actions required to update incident response plans based on retrospective learning (`NIST AI 600-1 GV-6.2-003`, `MG-4.3-001`) and document incident closure (`NIST CSF 2.0 RC.RP-06`).

| Action ID | Observation Ref | Corrective Action Description | Standard / Control Mapping | Responsible Owner | Target Date | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **CAP-01** | `OBS-01` | Establish offline, MFA-protected BitLocker recovery key escrow independent of primary cloud IdP | `CrowdStrike C5`; `NIST CSF 2.0 RC.RP-02` | Platform Engineering Lead | `YYYY-MM-DD` | `Open` |
| **CAP-02** | `OBS-02` | Audit all production TLS/mTLS nodes for `ML-KEM` (FIPS 203) & `ML-DSA` library readiness and document approved crypto-agility transition profiles | `NIST Crypto Agility Sec. 3.4.2`; `FIPS 203` | Security Architecture | `YYYY-MM-DD` | `Open` |
| **CAP-03** | `OBS-03` | Amend third-party AI vendor SLAs to mandate telemetry sharing without NDA delays and clarify liability for dual-vector outages | `NIST AI 600-1 GV-6.2-007` | VRA & Legal Counsel | `YYYY-MM-DD` | `Open` |
| **CAP-04** | `OBS-04` | Rehearse manual fallback workflows for external AI support queues and update near-miss tracking procedures | `NIST AI 600-1 GV-6.2-006, MG-4.3-002` | CAIO / Operations Lead | `YYYY-MM-DD` | `Open` |

---

## 6. Participant Hotwash & Feedback Summary (CISA CTEP)

* **Most Valuable Inject / Discussion:** `[Participant consensus]`
* **Biggest Runbook or Tooling Surprise:** `[Participant consensus]`
* **Near-Misses & Unanticipated Failure Modes Logged (`MG-4.3-002`):** `[List any edge cases surfaced during discussion]`
* **Recommended Date for Next Cadence Rehearsal (`GV-6.2-003`):** `[YYYY-MM-DD — e.g., +6 Months]`


---
