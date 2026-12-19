# ISC2 AI Security Study Guide & Exam Notes (2026–2027)

Concise, practitioner-written study notes, domain weights, experience waiver rules, and high-yield comparison tables for the **ISC2 AI Security Certification** (aligned with the October 2026 Pilot Exam Outline).

---

## Exam Snapshot & Official Experience Rules

| Metric | Official ISC2 Value |
| :--- | :--- |
| **Questions & Time** | 160 Multiple-Choice Questions • 3 Hours (180 Minutes) |
| **Passing Score** | 700 / 1000 |
| **Experience Requirement** | 4 years cumulative paid full-time work (at least 2 years in cybersecurity + 1 year across 2+ AI Security domains) |
| **Credential Waiver** | Active **CISSP** (incl. ISSAP/ISSEP/ISSMP), **CCSP**, or **CSSLP** substitutes for the **entire 4-year requirement** |
| **Education Waiver** | Qualifying STEM / CS / IT degree waives up to **1 year** |

---

## 6 Exam Domains & Official Weights

| Domain | Topic Area | Weight | Core Focus |
| :--- | :--- | :---: | :--- |
| **Domain 1** | AI Concepts and Security Fundamentals | 10% | ML paradigms, transformers, RAG, LoRA/PEFT, drift, guardrails |
| **Domain 2** | AI Governance, Ethics, Risk, and Compliance | 17% | EU AI Act risk tiers, NIST AI RMF, ISO/IEC 42001, shadow AI, HITL |
| **Domain 3** | AI Data Management, Privacy, and Model Security | **19%** | Data lineage, differential privacy, poisoning defense, safetensors vs. pickle |
| **Domain 4** | Secure AI Architecture, Engineering, and IAM | 18% | AI Zero Trust, Non-Human Identities (NHI), MCP/A2A security, MLOps CI/CD |
| **Domain 5** | Secure AI Operations and Incident Response (IR) | **19%** | Prompt/tool telemetry, privacy-masked SIEM logs, circuit breakers, kill switches |
| **Domain 6** | AI Threats, Testing, and Lifecycle Management | 17% | MAESTRO/STRIDE/PASTA threat modeling, MITRE ATLAS, OWASP LLM Top 10, AI Red Teaming |

> **Study Priority:** Domains 3, 4, and 5 make up **56%** of the entire exam.

---

## High-Yield Framework Matrix

| Framework / Law | Type | Quick Exam Trigger |
| :--- | :--- | :--- |
| **EU AI Act** | Binding Law | 4 Risk Tiers (Unacceptable, High-Risk, Limited, Minimal); legal bans & transparency labels |
| **NIST AI RMF** | Voluntary Framework | 4 Functions: Govern, Map, Measure, Manage |
| **ISO/IEC 42001** | Certifiable Standard | Enterprise AI Management System (AIMS) with third-party certification |
| **MITRE ATLAS** | Adversary TTP Matrix | SOC threat hunting, kill-chain reconstruction, adversarial ML case studies |
| **OWASP LLM Top 10** | AppSec Risk List | Prompt Injection (LLM01), Info Disclosure (LLM02), Excessive Agency (LLM06) |
| **MAESTRO** | Threat Modeling | Multi-agent AI, MCP tool chains, and A2A delegation trust boundaries |

---

## High-Confusion Look-Alike Pairs

| Pair | Exact Difference on the Exam |
| :--- | :--- |
| **Direct vs. Indirect Prompt Injection** | Direct comes from the user prompt; Indirect hides malicious instructions inside retrieved PDFs, web pages, or emails. |
| **RAG vs. Fine-Tuning (LoRA/PEFT)** | RAG grounds answers in fresh external documents without altering weights; LoRA/PEFT adapts model behavior with frozen base weights. |
| **Data Poisoning vs. Evasion** | Poisoning corrupts training data or weights; Evasion crafts adversarial inputs at inference time without touching training data. |
| **Model Inversion vs. Model Extraction** | Inversion reconstructs sensitive training data; Extraction clones a surrogate copy of the proprietary model via API queries. |
| **safetensors vs. pickle (.pkl)** | `safetensors` stores weights safely as tensors; untrusted `.pkl` files can execute arbitrary OS code on load. |
| **System Prompts vs. Deterministic ACLs** | System prompts are probabilistic and can be jailbroken; deterministic vector-store ACLs and scoped NHI tokens enforce real access control. |

---

## Free Interactive Practice & Deep-Dive Guides (No Login Required)

- [Free 20-Question ISC2 AI Security Adaptive CAT Diagnostic](https://xecureking.com/resources/ai-sec) — 30-minute timed diagnostic with instant 700/1000 estimate and domain proficiency report.
- [ISC2 AI Security 1-Day Before Exam Cheat Sheet (All 6 Domains)](https://xecureking.com/resources/ai-sec-cheat-sheets) — Complete 24-hour cram sheet covering all 6 domains, look-alike traps, and rapid triggers.
- [MITRE ATLAS vs. OWASP LLM Top 10: Exam Comparison](https://xecureking.com/blog/mitre-atlas-vs-owasp-llm-top-10)
- [Non-Human Identities, MCP & A2A Security Architecture Guide](https://xecureking.com/blog/non-human-identity-mcp-a2a-security-guide)
- [EU AI Act vs. NIST AI RMF vs. ISO/IEC 42001 Governance Matrix](https://xecureking.com/blog/eu-ai-act-nist-ai-rmf-iso-42001-comparison)
- [ISC2 AI Security Experience Requirements & Full CISSP/CCSP/CSSLP Waiver](https://xecureking.com/blog/ai-security-experience-waiver-cissp-ccsp)

---

## Contributing

Pull requests with verified study notes, framework updates, or errata corrections are welcome.

*Disclaimer: Independent open-source educational notes maintained by [XecureKing](https://xecureking.com). Not affiliated with, sponsored by, or endorsed by ISC2, Inc.*
