# Component Coverage Matrix

Nine components × the landscape, verified 2026-11-22. Read column-wise: no column binds all nine. Read row-wise: no row is fully served at *runtime architecture* level anywhere. Legend: ✔ substantive treatment; ◐ partial or asserted-but-unbuilt; — absent.

| Component | NIST 800-207 family | NIST agent tenets | AI RMF / 600-1 | EU AI Act | OWASP ASI | CSA ATF | DrZeroTrust | OVERT | TxT-for-agents | Vendors | Academic |
|---|---|---|---|---|---|---|---|---|---|---|---|
| C1 agent identity | stable principal | ✔ | — | implicit | ASI03 risk | stable IDs | per-instance | attested ops | proximate_agent | instance IDs | DIDs |
| C2 signed mandate chain | — | ◐ tenets 2,6 | — | — | — | named, undefined | ◐ token attenuation | ◐ attested | ◐ chain claims | — | SentinelAgent (preprint) |
| C3 zero standing privilege | per-session only | ✔ tenets 3,4 | — | — | ASI03 risk | least privilege | ✔ | — | attenuation | ◐ | MiniScope |
| C4 decision point outside model | PDP ≠ model | ◐ tenet 7 (assertion) | — | — | — | — | ✔ | — | "out of LLM reach" | gateways (decision-blind) | CaMeL / Progent / AgentSpec |
| C5 per-action enforcement | per-session access | ◐ implied by tenet 8 | — | — | — | — | ✔ | ◐ top tier (PoC) | per-token | ✔ products | ✔ papers |
| C6 capability containment | — | **—** | — | ◐ risk mgmt | ASI02/04 risk | segmentation | ✔ | ◐ capability control | — | token isolation | sandbox / IFC |
| C7 oversight w/ usable evidence | monitoring | ◐ tenet 5 | governance | Art. 14 (deferred) | ASI09 risk | HITL by level | ◐ | ◐ HITL attestation | — | approval UX | WYSIWYS |
| C8 behavioural verification | posture monitoring | ◐ tenet 9 | MEASURE (offline) | — | ASI10 risk | Behavior element | ✔ behavioral identity | ◐ drift attestation | — | ID Protection | benchmarks |
| C9 independent append-only evidence | audit logs | ◐ tenet 10 (assertion) | incident records | Art. 12 (deferred) | — | implied logs | ◐ write-once logs | ✔ core | ◐ TTS logs | — | survey-confirmed gap |

Component names: C1 agent identity; C2 delegation chain with signed mandate; C3 zero standing privilege; C4 decision point outside the model; C5 per-action enforcement; C6 capability containment; C7 oversight with usable evidence; C8 behavioural verification; C9 independent append-only evidence.

Notable absences, verified:

- **C6 (capability containment)** is the only component with no treatment anywhere in the NIST corpus.
- **C9** is unproduced in practice: the June 2026 provenance survey (arXiv 2606.04990) reports essentially no published agent-evidence work yields tamper-evident or attested traces, despite mature transparency infrastructure (RFC 9162, RFC 9943/SCITT, Rekor) waiting to be bound.
- **C2** has standards-track primitives (RFC 8693 `act`/`may_act`; identity-chaining I-D; TxT chain claims; macaroon/Biscuit attenuation) and an academic preprint (SentinelAgent), but no shipped signed-mandate chain with per-task minting and decision-record binding.
