# Standards Engagement Traceability

Status baseline 2026-11-22, with the AIVSS entry updated 2026-12-23; each row states the body/artifact, its current state, and Zero-TAF's planned action. Engagement beyond monitoring is gated by CR (ADR-ZTAF-0004).

| Body / artifact | Status / publication | Zero-TAF action |
|---|---|---|
| NIST AI Agent Standards Initiative | Post-RFI (closed 9 Mar 2026); NCCoE concept paper closed 2 Apr 2026 with 600+ responses; SP 1800-series practice guide build starting ("iterative release model") | Participate as implementer when the build opens: nine-components ↔ ten-tenets map (this repo), mandate/evidence/grade design as implementation input |
| NIST agent-identity tenets blog | Published 27 Oct 2026 | Cite as the assertion layer; the binding is the contribution (ADR-ZTAF-0001) |
| IETF OAuth identity chaining (draft-ietf-oauth-identity-chaining) | Rev 17, RFC Editor queue, final approval pending | Track; align mandate claim vocabulary |
| IETF Transaction Tokens for Agents | Draft -03 (31 Oct 2026, Amazon) | Track; align `agentic_ctx` / `min_assurance_level` with mandate semantics; consider requirements contribution |
| IETF SCITT (RFC 9943 + receipts profiles) | Architecture published Jun 2026; CCF receipts profile at IESG telechat 17 Dec 2026 | Adopt as the C9 substrate: Signed Statement = decision record bound to mandate hash |
| OWASP GenAI / Agentic Security Initiative | Agentic Top 10 (9 Dec 2025); Agentic Threats & Mitigations (17 Feb 2025) | Threat-model hooks; mitigation crosswalk as Wave-2+ contribution candidate |
| MITRE ATLAS | Agent techniques Oct 2025 → v2026.07 (tool/context/data poisoning sub-techniques) | Threat-model traceability in `ztaf-architecture` (Wave 2) |
| CSA Agentic Trust Framework | Spec v0.9.1 public review (Apr 2026) | Crosswalk comments: ATF maturity levels ↔ Tough Grades |
| OVERT v1.1 | Published 11 Jun 2026; stewardship shared with CHAI/AIGovOps (Sep 2026) | TG ↔ AAL crosswalk candidate (Wave 5), pursued as mapping, not merger |
| Proof-of-Control | v1.0 draft in public review (from ~17 Sep 2026) | Track; authority-first vs evidence-first boundary maintained |
| MCP (SEP programme) | No SEP addressing per-task agent identity or delegation chains | Name the gap (Wave 2 landscape note); candidate SEP discussion after `ztaf-spec` stabilises |
| A2A (v1.0, 12 Mar 2026) | Signed agent cards; no delegation-chain primitive | Cite gap; mandate chain positioned as the layer above A2A |
| EU AI Act | High-risk duties deferred: 2 Dec 2027 (Annex III) / 2 Aug 2028 (Annex I) | Frame TG + evidence plane as readiness instruments (Art. 12 logging, Art. 14 oversight, Art. 43 conformity evidence) |
| MAS SAFR | Published 3 Jul 2026 | Finance exemplar alignment candidate (Wave 6) |
| Singapore MGF-Agentic | Published 22 Jan 2026 | Governance-layer alignment crosswalk candidate |
| ISO/IEC 42001 | Certification backbone live (42006:2025, ANAB) | Management-system altitude; evidence-plane crosswalk note |
