# ISC2 AI Security Quick Exam-Day Triggers & Architecture Notes

> Part of the [ISC2 AI Security Study Guide](./README.md). For the full 6-domain interactive cram sheet, see [XecureKing AI Security 1-Day Cheat Sheet](https://xecureking.com/resources/ai-sec-cheat-sheets).

## Rapid Exam Triggers (Scenario -> Best Answer)

| Scenario Clue | Best Answer on the Exam |
| :--- | :--- |
| Interns query executive salaries through an internal RAG chatbot | Enforce deterministic per-user document ACL filtering in the vector retriever |
| Autonomous agent deletes production records without human approval | OWASP LLM06 (Excessive Agency) -> PoLP, scoped NHI tokens, and HITL gate |
| Deploying open-source model weights safely in production | Use `safetensors` (not `.pkl`), verify SHA-256 signatures, and inspect the signed AI-BOM |
| Hidden instructions inside a retrieved webpage exfiltrate chat history | Indirect Prompt Injection |
| Agent enters an infinite loop making 500 API calls per minute | Trigger automated circuit breaker / kill switch and revoke delegated tool tokens |
| SOC needs to map attacker TTPs across ML and GenAI kill chains | MITRE ATLAS |
| Enterprise needs third-party certification for an AI Management System | ISO/IEC 42001 (AIMS) |
| App needs to execute LLM-generated Python code safely | Ephemeral, network-restricted microVM sandbox with no host mounts |
| Forensics needs to prove which user sessions saw a poisoned RAG chunk | Immutable retrieval logs capturing document IDs and version hashes (PII-masked) |
| Team updates a system prompt template without touching Python code | Versioned AIDLC change review + automated safety regression evaluation |

## EU AI Act Risk Tiers at a Glance

- **Unacceptable Risk (Banned):** Government social scoring, subliminal manipulation, untargeted facial-recognition scraping.
- **High-Risk (Strict Compliance):** HR/hiring screening, credit scoring, medical triage, critical infrastructure, law enforcement.
- **Limited Risk (Transparency):** Customer chatbots, synthetic media and deepfake disclosure.
- **Minimal Risk:** Spam filters, basic video game AI.

## Benchmark Your Readiness (Free)
- [Take the Free 20-Question AI Security CAT Diagnostic](https://xecureking.com/resources/ai-sec)
