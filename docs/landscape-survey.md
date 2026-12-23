# The Landscape Survey

Baseline survey verified 2026-11-22 against primary sources where flagged; the OWASP AIVSS v1.0 addition was verified 2026-12-23 against the [OWASP project repository](https://github.com/OWASP/www-project-artificial-intelligence-vulnerability-scoring-system) and [OWASP project site](https://owasp.org/www-project-artificial-intelligence-vulnerability-scoring-system/). Full baseline evidence: `ztaf-governance/docs/foundational-research/01-landscape-dossier.md`.

## 1. The field, in five categories

The 2025–2026 response to agentic risk spans six distinct categories. Each covers part of the problem; none, by itself, binds vulnerability severity to delegated authority, runtime enforcement, and independent decision evidence.

| Category | Examples (publisher, date) | What it does | What it lacks |
|---|---|---|---|
| Governance / maturity specs | CSA Agentic Trust Framework (2 Feb 2026); Singapore Model AI Governance Framework for Agentic AI (22 Jan 2026); OECD agentic work | Maturity levels, promotion gates, controls, accountability principles | Runtime mechanics |
| Threat catalogues | OWASP Top 10 for Agentic Applications (9 Dec 2025); MAESTRO (6 Feb 2025); MITRE ATLAS agent techniques (Oct 2025 onward); NIST AI 100-2 (Mar 2025) | Enumerate risks and adversary TTPs | Controls, architecture |
| Token / permission protocols | OAuth 2.0 Token Exchange RFC 8693 (2020); identity chaining I-D (in RFC Editor queue 2026); IETF Transaction Tokens for Agents (Oct 2026); Rich Authorization Requests RFC 9396 | Carry and scope authority per hop | Architecture, evidence, grades |
| Evidence / attestation standards | OVERT v1.1 with AAL-1..4 (11 Jun 2026); Proof-of-Control (draft, Sep 2026); IETF SCITT RFC 9943 (Jun 2026); Sigstore/Rekor | Prove controls ran; tier the verifiability of evidence | Decision architecture, mandates |
| Vulnerability severity scoring | OWASP Artificial Intelligence Vulnerability Scoring System (AIVSS) v1.0 (22 Dec 2026) | Extends CVSS v4.0 reporting for agentic-AI cybersecurity vulnerabilities through categorical agentic dimensions, Agentic Effect Classes, lookup-based results, and explicit provisional handling | Does not define delegated-authority mandates, a model-external per-action decision architecture, or Zero-TAF's independent decision-evidence regime |
| Enforcement products | Microsoft Entra Agent ID (May 2025); Palo Alto Prisma AIRS 3.0 + agent gateway + Idira (2026); Zscaler zero trust for agentic AI (Jun 2026); Okta for AI Agents (Apr 2026); agent firewalls and MCP scanners | Enforce fragments: identity, gateways, discovery, posture | Openness, mandate semantics, independence |

## 2. The assertion layer: NIST

- **SP 800-207** (Aug 2020) and the whole applied zero-trust family contain **no AI content** — SP 1800-35 (2025) has zero occurrences of "artificial intelligence". They protect resource access per session.
- **The NCCoE concept paper** *Accelerating the Adoption of Software and AI Agent Identity and Authorization* (draft Feb 2026, comments due 2 Apr 2026) poses delegation-of-authority and tamper-proof, non-repudiable agent action logging as **open questions** — our problem statement, asked back at us.
- **The ten design tenets** ("Design Tenets for Agent Identity Management Systems", NIST blog, **27 Oct 2026**): distinct agent identification; linking, delegation and attenuation; least and zero standing privilege; short-lived dynamic revocable authorization; HITL triggers; mandates and constraints (cryptographically signed mandate statements); architectural separation of policy from reasoning; deterministic access decisions; continuous monitoring; immutable evidence (tamper-evident chain of custody, append-only body of evidence).
- **AI Agent Standards Initiative** (announced 17 Feb 2026): CAISI RFI closed 9 Mar 2026; concept-paper comments closed 2 Apr 2026 with 600+ responses; next step is an SP 1800-series practice guide. No standards published as of 2026-11-22.

NIST asserts what should hold; nothing yet specifies the runtime that holds it.

## 3. OWASP AIVSS: vulnerability-severity assessment

**Status: VERIFIED — v1.0 published 22 December 2026.** OWASP AIVSS is a vulnerability-severity method for agentic-AI cybersecurity. It is complementary to the OWASP Top 10 for Agentic Applications (ASI), which is a risk taxonomy, and to Zero-TAF, which specifies decision authority, enforcement, and evidence architecture.

AIVSS retains the original FIRST CVSS v4.0 result and reports an agentic extension using five categorical dimensions: Language-mediated Control (LC), Context Persistence (CP), Agentic Control Propagation (AP), Reward Hacking (RH), and Extension Binding Surface (ES). It defines Agentic Effect Classes and lookup-based results. Agentic U is informative; it is not added to CVSS. Unknown evidence is represented explicitly and can produce provisional results rather than being silently treated as low risk.

**Zero-TAF positioning:** consume the source-native AIVSS and CVSS outputs as evidence about a specific vulnerability or exploit path. Bind the assessment to identified affected components, preserve the upstream method/version and provisional status, and make verified vulnerability posture available to policy evaluation as a bounded input. Do not recalculate AIVSS, treat it as an authority token, derive a Tough Grade from it, or assume that it alone determines permit/deny.

Primary sources:
- [OWASP AIVSS project repository and v1.0 specification pointers](https://github.com/OWASP/www-project-artificial-intelligence-vulnerability-scoring-system)
- [OWASP AIVSS project site](https://owasp.org/www-project-artificial-intelligence-vulnerability-scoring-system/)

The OWASP repository identifies its live specification as the source of truth for scoring rules. Implementations must pin the exact specification/version used by each assessment and re-check the upstream source before adopting later revisions. Superseded v0.5/v0.8 arithmetic must not be used as the v1.0 method.

## 4. The named frameworks and adjacent tools

- **OWASP Top 10 for Agentic Applications** (ASI01 Agent Goal Hijack … ASI10 Rogue Agents, 9 Dec 2025): risk catalogue.
- **CSA Agentic Trust Framework** (2 Feb 2026; spec v0.9.1 public review Apr 2026): five elements, four-level maturity (Intern → Principal), promotion gates, ~25 requirements. Governance maturity model — per-task identity explicitly an open issue; mandates named but undefined.
- **DrZeroTrust, "Agentic Zero Trust" v3.0** (May 2026, 34pp): five CISA pillars mapped to agents; PEPs "in OPA/Cedar, not in the LLM itself... outside the model's context window"; RFC 8693 delegation; token isolation; behavioural identity; adopts CSA ATF maturity wholesale. Architecture-ish whitepaper, vendor-adjacent; the protected unit remains tool/resource **access**.
- **OVERT v1.1** (11 Jun 2026, 174pp): Attestation Assurance Levels AAL-1..4, non-egress attestation, independent attestation providers. Attestation-first: verifies controls ran; does not define the decision architecture.
- **Proof-of-Control** (Advanced AI Society, Linux Foundation Decentralized Trust lab, draft Sep 2026): tamper-evident evidence an agent stayed within granted controls; evidence-first; authority grants are inputs, not per-task minted mandates.
- **IETF Transaction Tokens for Agents** (draft-03, 31 Oct 2026): `agentic_ctx` chain claims, monotonic attenuation, optional `min_assurance_level`, tokens "out of LLM reach". A token profile, not an architecture.
- **Regulatory**: MAS **SAFR** (3 Jul 2026) — the only regulator naming runtime enforcement (policy-bound execution, real-time validation, auditability), finance-specific; Singapore MGF-Agentic (22 Jan 2026) — national governance framework, voluntary; EU AI Act — binary conformity, high-risk duties deferred to 2 Dec 2027 / 2 Aug 2028 by the Digital Omnibus (Reg (EU) 2026/1744).

## 5. The verdict

See the coverage matrix: no category — and no framework within any category — binds (a) per-decision delegated authority via signed, per-task-minted mandates, (b) a model-external per-action decision point, and (c) independent append-only evidence feeding a graded assurance scheme into one runtime architecture. That binding is Zero-TAF's claim (ADR-ZTAF-0001). A June 2026 academic survey of execution provenance ("From Agent Traces to Trust", arXiv 2606.04990) independently reports that essentially no published agent-evidence work produces tamper-evident or attested traces.

## 6. Refresh discipline

This survey is refreshed **quarterly by CR** (ADR-ZTAF-0004). The moving parts to watch: the NCCoE SP 1800 build; the identity-chaining I-D (final approval pending); SCITT receipts profiles; the TxT-for-agents draft; CSA ATF's progression from v0.9.1; OVERT stewardship under CHAI/AIGovOps.
