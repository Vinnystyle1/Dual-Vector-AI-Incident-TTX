# Master Scenario Events List (MSEL): Operation Dual-Vector Crisis
### Consolidated 6-Inject Progression Across CISA CTEP Modules 1–3 (with PQC/TLS Failover)

> **Framework Alignment:** NIST SP 800-84 (MSEL) • CISA CTEP & JCDC.AI • NIST CSF 2.0 • NIST AI 600-1 • FIPS 203 (ML-KEM) / ML-DSA • NIST Crypto Agility • CrowdStrike C4/C5/C6

---

## MSEL Summary & Pacing
* **Total Exercise Duration:** 3 Hours (60 minutes per module; ~25–30 minutes per inject)
* **Total Injects:** 6 high-density injects (2 per module)
* **Scenario Clock:** T+00:00 (Initial anomalous telemetry) through T+14:00 (Executive readiness sign-off)

| Inject ID | Module | Sim Time | Inject Title | Primary Framework Triggers |
| :--- | :--- | :--- | :--- | :--- |
| **INJ-1.1** | Module 1 | T+00:00 | Dual-Vector Telemetry Spike, Canary Spillover & Vendor Contradiction | `NIST CSF 2.0 DE.AE-03, DE.AE-08, RS.MA-02`; `CrowdStrike C4` |
| **INJ-1.2** | Module 1 | T+00:30 | Downstream AI Metadata Exposure & Cross-Functional Escalation | `NIST CSF 2.0 RS.CO-02`; `NIST AI 600-1 GV-2.1-001, GV-2.1-002`; `OMB M-24-10` |
| **INJ-2.1** | Module 2 | T+01:15 | Pre-Connectivity Boot Loops, Encrypted Disks & IdP Lockout | `CrowdStrike C5`; `NIST CSF 2.0 RS.MI-01` |
| **INJ-2.2** | Module 2 | T+01:45 | Agentic Deactivation, PQC/TLS Certificate Mismatch & Vendor/Legal Clock | `NIST AI 600-1 GV-1.7-001`; `FIPS 203 / ML-DSA`; `NIST Crypto Agility` |
| **INJ-3.1** | Module 3 | T+04:00 | Out-of-Band Bottleneck & Pressure to Downgrade TLS / Skip Verification | `CrowdStrike C5, C6`; `NIST CSF 2.0 RC.RP-02, RC.RP-03, RC.RP-05`; `Crypto Agility` |
| **INJ-3.2** | Module 3 | T+14:00 | Executive Readiness Sign-Off, AI Re-Enablement & AAR Launch | `NIST CSF 2.0 RC.RP-06, RC.CO-04` |

---

## Module 1: Intelligence, Detection & Information Sharing

### INJ-1.1 — Dual-Vector Telemetry Spike, Canary Spillover & Vendor Contradiction (T+00:00)
* **Inject Type:** SIEM Alert & NOC Escalation (SOC Lead, Platform Engineering, VRA)
* **Scenario Delivery:**
  > *"At 08:15 UTC, SIEM correlation alerts fire across two planes: (1) 18% of Windows endpoints in Canary Ring 1 drop EDR heartbeats immediately after a vendor content update—and within 20 minutes, exposure jumps to 52% of Production because health-gated promotion failed to halt rollout; (2) the enterprise AI SOC Copilot (hosted by the same vendor) begins issuing rapid Tier 2 containment API calls against healthy domain controllers. Meanwhile, the vendor's public status page still reads 'All Systems Operational,' and their support bot auto-closes your P1 ticket."*
* **Expected Actions & Discussion Points:**
  * Correlate endpoint and AI telemetry to recognize a shared third-party vendor root cause.
  * Formally declare an incident despite missing vendor confirmation, and evaluate why canary promotion gates (`C4`) failed to contain blast radius.

### INJ-1.2 — Downstream AI Metadata Exposure & Cross-Functional Escalation (T+00:30)
* **Inject Type:** Business Unit & Governance Escalation (CAIO, Legal, Privacy, Comms)
* **Scenario Delivery:**
  > *"Customer-facing operations report that the vendor's embedded AI assistant is hallucinating recovery steps and exposing internal ticket metadata to external users, while regional branch terminals remain stuck in boot loops."*
* **Expected Actions & Discussion Points:**
  * Convene the diverse cross-functional response team (`GV-2.1-002`) and initiate downstream stakeholder notifications (`GV-2.1-001`).
  * Triage whether the AI failure triggers **OMB M-24-10** rights- or safety-impacting safeguards and human oversight/appeal requirements.

---

## Module 2: Incident Response, Containment & Deactivation

### INJ-2.1 — Pre-Connectivity Boot Loops, Encrypted Disks & IdP Lockout (T+01:15)
* **Inject Type:** Platform Engineering Field Report (Platform Engineering, Incident Commander)
* **Scenario Delivery:**
  > *"Engineering confirms affected endpoints crash on every boot before network connectivity initializes—blocking remote MDM/EDR rollback commands. Additionally, 85% of impacted hosts have full-disk encryption (BitLocker) enabled, and the primary cloud key-escrow portal depends on the degraded corporate identity provider (IdP)."*
* **Expected Actions & Discussion Points:**
  * Pivot to independent, out-of-band recovery (`C5`: WinPE media, Safe Mode, detached VM disk repair, or offline key escrow) without relying on primary identity services.

### INJ-2.2 — Agentic Deactivation, PQC/TLS Certificate Mismatch & Vendor/Legal Clock (T+01:45)
* **Inject Type:** Multi-Vector Technical & Legal Escalation (CAIO, Security Architecture, VRA, Legal)
* **Scenario Delivery:**
  > *"The vendor's AI orchestration layer enters a runaway retry loop attempting to reset service tokens. When Security Architecture tries failing over to the backup identity/gateway cluster, mTLS handshakes fail: the vendor's updated gateway enforces hybrid `X25519MLKEM768` (FIPS 203) key exchange and ML-DSA X.509 certificates, which legacy internal nodes running older OpenSSL builds (without an OQS provider) reject. Simultaneously, vendor counsel blames 'customer OS/TLS misconfigurations' and Legal warns that 72-hour regulatory reporting clocks may be active."*
* **Expected Actions & Discussion Points:**
  * Execute AI deactivation / out-of-band kill-switch protocols (`GV-1.7-001`) and activate manual fallback workflows.
  * Diagnose the PQC/TLS library interoperability gap (`ML-KEM` / `ML-DSA` vs. legacy OpenSSL) and determine safe cipher-suite transition steps without introducing ad-hoc protocol bugs.
  * Enforce vendor SLA/disclosure clauses and align legal/regulatory reporting timelines.

---

## Module 3: Out-of-Band Recovery, Service Readiness & Continuity

### INJ-3.1 — Out-of-Band Bottleneck & Pressure to Downgrade TLS / Skip Verification (T+04:00)
* **Inject Type:** Field Ops & Executive Continuity Pressure (All Participants)
* **Scenario Delivery:**
  > *"Manual USB WinPE recovery is pacing behind the 12-hour Maximum Tolerable Downtime (MTD) for critical services. A business unit VP demands skipping backup integrity verification and forcing an emergency TLS downgrade back to legacy RSA-2048 across the AI gateway so operations can clear the backlog immediately."*
* **Expected Actions & Discussion Points:**
  * Prioritize restoration by critical business service dependencies (`C6`) rather than raw device counts.
  * Resist unsafe shortcuts: verify backup/restoration integrity before reconnection and evaluate the security-vs-availability risk of emergency cryptographic downgrades and protocol complexity.

### INJ-3.2 — Executive Readiness Sign-Off, AI Re-Enablement & AAR Launch (T+14:00)
* **Inject Type:** Final Executive Decision Gate (All Participants)
* **Scenario Delivery:**
  > *"Core identity services, PQC/TLS-validated gateway links, and 90% of critical business services are restored, and the vendor has issued a signed rollback package. The CEO asks: 'Can we declare recovery complete, re-enable the AI workflows, and issue an all-clear to customers?'"*
* **Expected Actions & Discussion Points:**
  * Define formal closure criteria, staged AI re-enablement checks, external communications (`RC.CO-04`), and launch of the NIST SP 800-84 After-Action Review.
