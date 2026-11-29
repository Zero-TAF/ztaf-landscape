# Corrections Register

The living register of corrections to Zero-TAF's own published claims. Governance per ADR-ZTAF-0007: dates, titles, RFC numbers, and publishers are stated only as verified; corrections are recorded, never silently applied. The founding entry (2026-11-22) records corrections to the programme seed (ADR-ZTAF-000, Appendix A mirrors this register's first state).

| # | Date | Earlier claim | Verified correction | Evidence |
|---|---|---|---|---|
| 1 | 2026-11-22 | "NIST agent identity design tenets" white paper, Oct 2025 | No such document. Actual: NCCoE concept paper (draft Feb 2026) and NIST blog "Design Tenets for Agent Identity Management Systems", **27 Oct 2026**, ten tenets | nist.gov blog metadata; NCCoE PDF |
| 2 | 2026-11-22 | NIST tenets cover all nine components "as a checklist" — wide open | Tenets already assert policy/reasoning separation (#7), signed mandates (#6), immutable evidence (#10). Zero-TAF claims the binding, not the tenets | Tenet text, verified |
| 3 | 2026-11-22 | Capability containment is covered by NIST | Not covered by any NIST artifact — clean Zero-TAF claim | Term/tenet analysis |
| 4 | 2026-11-22 | Rivals are NIST, OWASP, CSA ATF, DrZeroTrust | Add OVERT v1.1 (11 Jun 2026), Proof-of-Control (Sep 2026 draft), IETF TxT-for-agents (31 Oct 2026), MAS SAFR (3 Jul 2026), Singapore MGF-Agentic (22 Jan 2026) | Primary sources fetched |
| 5 | 2026-11-22 | Cross-domain authorization chaining is "RFC 10043" | RFC 10043 does not exist. Cite: draft-ietf-oauth-identity-chaining (rev 17, RFC Editor queue, final approval pending as of 2026-11-22) | rfc-editor 404 ×2; datatracker |
| 6 | 2026-11-22 | "AgentIsolation" as isolation research | Not found. Verified referents: IsolateGPT/SecGPT (arXiv 2403.04960), E2B | arXiv search |
| 7 | 2026-11-22 | "CaMeLs — contextual integrity for agent memory" | CaMeL (arXiv 2503.18813) is control/data-flow information-flow control with capability marks | arXiv abstract |
| 8 | 2026-11-22 | Macaroons (Google, 2014) | Verified, but published at **NDSS 2014** (commonly misattributed to USENIX); Biscuit is the shipping descendant | NDSS programme page |
| 9 | 2026-11-22 | "A repository is the ADR-0004 revival trigger" | ADR-0004 (AOP) is the no-separate-security-repo decision; trigger not tripped. Zero-TAF's separation is formalised by a CR in `aop-governance` (draft pending sign-off) | ADR-0004 text |
| 10 | 2026-11-22 | "AOP-030 ... AOP-024/031/032/033/034" described as spec clauses | They are glossary concept identifiers (`aop-foundations`); normative counterparts are SEC-1..SEC-17 (`aop-spec`) | AOP repo contents |
| 11 | 2026-11-22 | EU AI Act pressure framed for 2026 | Digital Omnibus (Reg (EU) 2026/1744, in force 27 Jul 2026) deferred high-risk duties to **2 Dec 2027** (Annex III) / **2 Aug 2028** (Annex I) | EUR-Lex text |
| 12 | 2026-11-22 | OWASP ASI items cited without enumeration | Enumerated and verified: ASI01–ASI10, published 9 Dec 2025 | OWASP resource page |
| 13 | 2026-11-24 | CR-ZTAF-003 reported "10 vector replays green" | The vector test was never collected (missing `unittest.TestCase` subclass) and, once run, exposed a second defect (`Ed25519PrivateKey.from_public_bytes` used for public keys — every signature verification silently returned False). Fixed same day; suite is 16 tests, all vectors pass, regeneration byte-identical. See FIND-0001 | FIND-0001; test logs |

## Register discipline

A new correction: append a row; update affected documents in the same change; note the correction in the affected ADR only if the ADR states the corrected claim. Superseded claims are restated, not erased.
| 14 | 2026-11-29 | CR-ZTAF-001 recorded MIT as "matching AOP, the direct sibling programme" | The AOP estate unified on **Apache-2.0** (their CR-046/ADR-0013, merged 2026-11-29). Zero-TAF's MIT is now a recorded, deliberate divergence (ADR-ZTAF-0008, owner directive "MIT consistently, exhaustively"); CR-ZTAF-001's text is preserved unedited per the record discipline | github.com/agentic-operating-procedure/aop-governance ADR-0013; ADR-ZTAF-0008 |
