# Situation Manual (SITMAN): Operation Dual-Vector Crisis
### Third-Party AI & Kernel Update Cascading Outage Tabletop Exercise

> **Framework Alignment:** NIST SP 800-84 • CISA CTEP & JCDC.AI • NIST CSF 2.0 • NIST AI 600-1 • OMB M-24-10


## 1. Exercise Overview & Scope
* **Exercise Name:** Operation Dual-Vector Crisis (TTX-02)
* **Format:** Discussion-based Tabletop Exercise (TTX) structured across **three progressive CISA CTEP modules**.
* **Scenario Premise:** A third-party AI security and endpoint vendor pushes an unvalidated update that simultaneously introduces (1) a kernel-level boot loop across enterprise endpoints and (2) corrupted model/agentic behavior that disables primary identity services and forces manual operational fallbacks.
* **Core Objectives:**
  1. **Validate Third-Party AI Contingency Plans:** Rehearse incident response and manual fallback procedures for third-party generative/agentic AI failures (`NIST AI 600-1 GV-6.2-003`, `GV-6.2-006`).
  2. **Test Out-of-Band & Independent Recovery:** Evaluate enterprise ability to recover endpoints when disks are encrypted, networks are degraded, and primary identity services are inaccessible (`CrowdStrike C5` & `C6`).
  3. **Exercise Cross-Functional Governance & Escalation:** Coordinate diverse response teams (`NIST AI 600-1 GV-2.1-002`) across technical containment (`NIST CSF 2.0 RS.MI`), executive VRA/vendor escalation, and statutory stakeholder reporting (`RS.CO`, `RC.CO`).


## 2. Participant Roles & Responsibilities
Per **NIST AI 600-1 (`GV-2.1-002`, `GV-2.1-003`)** and **NIST SP 800-84**, this exercise requires a diverse, cross-functional response team:

| Role | Primary Exercise Focus |
| :--- | :--- |
| **Incident Commander (CISO / SOC Lead)** | Incident triage (`RS.MA-02`), severity classification (`RS.MA-03`), and containment authorization (`RS.MI-01`). |
| **Chief AI Officer (CAIO) / AI Governance** | System disengagement/deactivation decisions (`MG-2.4`), OMB M-24-10 impact triage, and downstream disclosures (`GV-2.1-001`). |
| **Platform & Endpoint Engineering** | Out-of-band host recovery, BitLocker/encryption key retrieval, and last-known-good state verification (`C5`). |
| **Third-Party Risk / Vendor Management (VRA)** | Vendor SLA enforcement (`GV-6.2-007`), supplier dependency mapping (`C6`), and external vendor coordination (`RS.MA-01`). |
| **Legal, Privacy & Communications** | Regulatory breach/incident reporting alignment (`GV-6.2-003`) and approved public/stakeholder messaging (`RC.CO-04`). |


## 3. Exercise Ground Rules (NIST SP 800-84 & HSEEP)
1. **No-Fault Learning Environment:** This is an open, blameless forum designed to uncover gaps in plans, not to grade individuals.
2. **Play the Scenario as Written:** Treat injects as real-time operational facts. Do not "fight the scenario" by assuming a magic patch or unaffected backup exists unless stated.
3. **Reference Actual Procedures:** Base decisions on your organization's existing runbooks, vendor SLAs, and recovery key repositories.


## 4. Exercise Modules (CISA CTEP 3-Module Structure)

### Module 1: Intelligence, Detection & Information Sharing
* **Focus:** Early warning signals, third-party vendor advisories, cross-team triage, and initial stakeholder notification (`NIST CSF 2.0 RS.MA`, `RS.CO`; `NIST AI 600-1 GV-2.1`).
* **Key Tension:** Telemetry shows anomalous AI agent tool-calling alongside sudden endpoint heartbeats dropping across Canary Ring 1 and Production. Vendor status pages still report "All Systems Operational."

### Module 2: Incident Response, Containment & Deactivation
* **Focus:** Isolating the dual-vector failure, disengaging compromised AI workflows (`MG-2.4`), executing manual fallback procedures (`GV-6.2-006`), and preserving forensic provenance (`RS.AN-06`, `RS.AN-07`).
* **Key Tension:** Primary cloud identity (IdP) is unreachable for affected hosts, and automated remote remediation cannot reach endpoints stuck in pre-connectivity boot loops (`C5`).

### Module 3: Out-of-Band Recovery, Service Readiness & Continuity
* **Focus:** Executing out-of-band host repair with encrypted disks (`C5`), verifying backup/restoration integrity (`RC.RP-03`), restoring critical business services against disruption tolerances (`C6`), and declaring recovery complete (`RC.RP-06`).
* **Key Tension:** Leadership must balance speed of restoration against re-exposing the environment to unpatched threats or unverified third-party AI outputs (`V-D` / `RC.RP-05`).


