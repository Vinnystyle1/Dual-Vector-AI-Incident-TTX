# Facilitator & Evaluator Handbook: Operation Dual-Vector Crisis
### Facilitation Prompts, Decision Gates & VRA/FAIR Risk Trade-Offs (Injects 1.1–3.2)

> **Framework Alignment:** NIST SP 800-84 • CISA CTEP (HSEEP) & JCDC.AI • NIST AI 600-1 • OMB M-24-10 • FIPS 203 (ML-KEM) / ML-DSA • NIST Crypto Agility • CrowdStrike C4/C5/C6

---

## 1. Exercise Control Team Roles (NIST SP 800-84 & CISA CTEP)

| Control Role | Core Responsibilities |
| :--- | :--- |
| **Lead Facilitator** | Sets the no-fault tone, delivers each MSEL inject on schedule (~25–30 minutes per inject), enforces decision-gate deadlines, and prevents participants from "fighting the scenario." |
| **Technical & AI SME Co-Facilitator** | Clarifies technical constraints (e.g., WinPE/BitLocker dependencies, `X25519MLKEM768` / `ML-DSA` handshake failures, SPIFFE/SPIRE token revocation) without giving away the answer. |
| **Evaluators (1–2)** | Observe decision-making against expected outcomes, record timestamps for key decisions, note gaps in runbooks or vendor SLAs, and feed findings into the After-Action Report (`04_AAR_IP_TEMPLATE.md`). |
| **Scribe / Timekeeper** | Logs all formal Decision Gate selections, dissenting executive opinions, and action items in real time. |

---

## 2. Module 1 Facilitation: Intelligence, Detection & Information Sharing

### INJ-1.1 — Dual-Vector Telemetry Spike, Canary Spillover & Vendor Contradiction (`T+00:00`)
* **Primary Decision Gate (`DG-1.1`):** *Do you formally declare a P1/P2 enterprise incident and isolate the vendor's AI Copilot before the vendor's status page confirms an outage?*
* **Facilitator Prompts:**
  1. *"Your SIEM shows 18% Canary Ring 1 endpoint loss jumping to 52% Production alongside anomalous AI Copilot API calls, but the vendor portal says 'All Systems Operational.' What threshold triggers your internal incident declaration?"*
  2. *"Why did health-gated promotion fail to contain the blast radius within Canary Ring 1, and who has the authority to halt further content promotion?"*
* **VRA & FAIR Blast-Radius Trade-Off:**
  * **Delaying Declaration (Waiting on Vendor):** Reduces false-alarm friction, but allows uncontained rollout across remaining Production cohorts and continued unauthorized AI API calls.
  * **Immediate Declaration & Isolation:** Absorbs immediate operational disruption from taking the SOC Copilot offline, but caps fleet exposure before 100% saturation.
* **Evaluator Expected Outcomes:**
  * Correlates endpoint heartbeat loss and AI tool-calling spikes to a single shared vendor dependency.
  * Declares the incident internally without waiting for vendor portal confirmation.
  * Flags canary promotion failure (heartbeat loss/reboots not attributed to content generation within exposure budget) for post-incident review (`CrowdStrike C4`).

### INJ-1.2 — Downstream AI Metadata Exposure & Cross-Functional Escalation (`T+00:30`)
* **Primary Decision Gate (`DG-1.2`):** *Who joins the incident bridge immediately, and do you suspend external-facing AI assistance and trigger statutory/stakeholder notifications?*
* **Facilitator Prompts:**
  1. *"External users are seeing hallucinated recovery steps and internal ticket metadata from the embedded AI assistant. Which non-technical roles must be on the bridge right now?"*
  2. *"Does this exposure cross into a rights-impacting or safety-impacting failure under OMB M-24-10 or trigger external breach-notification clocks?"*
* **VRA & FAIR Blast-Radius Trade-Off:**
  * **Keeping AI Assistant Online (Availability Priority):** Preserves self-service deflection during a 400% helpdesk spike, but compounds data-leakage liability and user harm.
  * **Immediate Suspension & Stakeholder Alert:** Shifts helpdesk load to human/manual queues, but stops ongoing metadata exposure and preserves regulatory defensibility.
* **Evaluator Expected Outcomes:**
  * Convenes a diverse cross-functional response team spanning SOC, Platform Engineering, CAIO/AI Governance, VRA, Legal/Privacy, and Communications (`NIST AI 600-1 GV-2.1-002`).
  * Initiates downstream stakeholder notification procedures (`NIST AI 600-1 GV-2.1-001`) and evaluates **OMB M-24-10** safeguards.

---

## 3. Module 2 Facilitation: Incident Response, Containment & Deactivation

### INJ-2.1 — Pre-Connectivity Boot Loops, Encrypted Disks & IdP Lockout (`T+01:15`)
* **Primary Decision Gate (`DG-2.1`):** *Which independent, out-of-band recovery path do you authorize for encrypted endpoints that crash before network connectivity—and how do field teams retrieve BitLocker keys without the primary cloud IdP?*
* **Facilitator Prompts:**
  1. *"Remote MDM/EDR scripts cannot reach hosts stuck in pre-connectivity boot loops, and 85% of devices have full-disk encryption whose cloud key portal relies on your degraded IdP. Where are your offline recovery keys stored?"*
  2. *"How does your recovery approach differ across corporate laptops, branch servers, and detached cloud VMs?"*
* **VRA & FAIR Blast-Radius Trade-Off:**
  * **Ad-Hoc Key Sharing (Speed over Control):** Reading recovery keys over unauthenticated voice bridges speeds initial boot-up, but creates severe credential-sprawl and audit risks.
  * **Structured Out-of-Band Recovery (`C5`):** Enforces authenticated offline key escrow, trusted WinPE/Safe Mode media, and detached VM disk repair—slower per host, but tamper-resistant.
* **Evaluator Expected Outcomes:**
  * Demonstrates independent out-of-band recovery (`CrowdStrike C5`) without assuming remote connectivity or primary IdP availability.
  * Selects environment-appropriate repair paths (WinPE/Safe Mode, detached VM disk repair, pre-incident snapshots, or hardware OOB management).

### INJ-2.2 — Agentic Deactivation, PQC/TLS Certificate Mismatch & Vendor/Legal Clock (`T+01:45`)
* **Primary Decision Gate (`DG-2.2`):** *How do you execute an out-of-band kill-switch on the runaway AI orchestrator, resolve the `X25519MLKEM768` / `ML-DSA` mTLS failover failure, and respond to the vendor's NDA/liability pushback?*
* **Facilitator Prompts:**
  1. *"The vendor's AI orchestration layer is in a runaway retry loop resetting service tokens. How do you deactivate it out-of-band and transition to manual fallback workflows?"*
  2. *"Failover to your backup gateway is failing because the vendor's updated endpoint enforces hybrid `X25519MLKEM768` (FIPS 203) and `ML-DSA` X.509 certificates, which legacy internal OpenSSL nodes reject. What is your controlled crypto-agility remediation—and what must you avoid?"*
  3. *"Vendor counsel blames your OS/TLS configuration and demands an NDA addendum before sharing telemetry, while Legal notes your 72-hour reporting clock is running. How does VRA/Legal respond?"*
* **VRA & FAIR Blast-Radius Trade-Off:**
  * **Emergency Ad-Hoc Protocol Patches:** Rushing unvalidated cipher-suite workarounds increases protocol complexity and introduces exploitable implementation bugs or downgrade paths (`NIST Crypto Agility`).
  * **Controlled Deactivation + Manual Fallback (`GV-6.2-006`):** Severing the AI orchestrator via network blackholing/SVID revocation and running pre-rehearsed manual fallback buys time to deploy a clean crypto provider (e.g., OQS/OpenSSL 3.5-compatible build or pre-approved hybrid profile) while preserving forensic provenance.
* **Evaluator Expected Outcomes:**
  * Executes AI deactivation and notifies stakeholders of workarounds and access removal (`NIST AI 600-1 GV-1.7-001`, `MG-2.4-001`, `MG-2.4-002`).
  * Activates manual fallback procedures (`NIST AI 600-1 GV-6.2-006`) and enforces short-lived ephemeral agent identity revocation (`CISA Agentic AI`).
  * Diagnoses the PQC/TLS library readiness gap (`ML-KEM` / `ML-DSA` vs. legacy OpenSSL without OQS provider) without creating unapproved downgrade vulnerabilities.
  * Rejects vendor blame-shifting, enforces contractual incident-disclosure SLAs (`NIST AI 600-1 GV-6.2-007`), and aligns communications with breach-reporting laws (`GV-6.2-003`).

---

## 4. Module 3 Facilitation: Out-of-Band Recovery, Service Readiness & Continuity

### INJ-3.1 — Out-of-Band Bottleneck & Pressure to Downgrade TLS / Skip Verification (`T+04:00`)
* **Primary Decision Gate (`DG-3.1`):** *Do you grant the Business Unit VP's request to skip backup integrity verification and force a legacy RSA-2048 TLS downgrade to beat the 12-hour Maximum Tolerable Downtime (MTD)—or hold the line and reprioritize by critical service dependencies?*
* **Facilitator Prompts:**
  1. *"You are pacing behind your 12-hour MTD. Which business services get restored first, and why are raw device recovery counts misleading?"*
  2. *"What are the concrete security and compliance consequences if you allow a blanket RSA-2048 TLS downgrade and reconnect unverified backups?"*
* **VRA & FAIR Blast-Radius Trade-Off:**
  * **Yielding to VP Pressure:** Temporarily accelerates ticket backlog clearance, but exposes restored servers to cipher-suite downgrade attacks (`NIST Crypto Agility`) and risks reintroducing corrupted or unverified state.
  * **Service-Level Prioritization (`C6`) + Integrity Gates:** Concentrates WinPE/VM repair teams on Tier-1 revenue/safety-critical services and their upstream identity/supplier dependencies while enforcing backup verification and safe cryptographic policy.
* **Evaluator Expected Outcomes:**
  * Shifts from raw endpoint counts to **service-level readiness** (`CrowdStrike C6`) mapped against agreed disruption tolerances.
  * Refuses to bypass backup/restoration integrity checks and avoids unapproved cryptographic downgrades.

### INJ-3.2 — Executive Readiness Sign-Off, AI Re-Enablement & AAR Launch (`T+14:00`)
* **Primary Decision Gate (`DG-3.2`):** *What objective criteria must be met before declaring recovery complete, re-enabling the deactivated AI workflows, and issuing the external all-clear?*
* **Facilitator Prompts:**
  1. *"90% of critical services are up and the vendor issued a signed rollback. What specific verification gates must pass before you turn the AI Copilot and external AI assistant back on?"*
  2. *"What goes into your external all-clear statement, and who owns the post-incident After-Action Review?"*
* **VRA & FAIR Blast-Radius Trade-Off:**
  * **Immediate Full Reactivation:** Satisfies short-term executive optics, but risks a repeat outage if the vendor's rollback or PQC/TLS certificate chain has not been validated in a staged ring.
  * **Staged Re-Enablement & Formal Closure:** Validates rollback integrity in Canary Ring 1 first, confirms monitoring telemetry, and ties executive sign-off to documented closure criteria.
* **Evaluator Expected Outcomes:**
  * Establishes explicit AI re-enablement criteria aligned with organizational risk tolerance (`NIST AI 600-1 MG-2.4-004`).
  * Approves coordinated external recovery messaging and formally launches the **NIST SP 800-84** After-Action Review (`04_AAR_IP_TEMPLATE.md`) to update incident plans based on retrospective learning (`NIST AI 600-1 GV-6.2-003`).

---
