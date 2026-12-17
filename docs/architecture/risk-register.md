# Risk Register

**Scale**: Severity and likelihood are qualitative planning ratings; no quantitative probability is
claimed. Owners are roles to assign, not named people.

| ID | Risk | Severity / likelihood | Mitigation / gate | Owner |
|---|---|---|---|---|
| R1 | Incorrect cost basis, fee or corporate-action treatment produces misleading returns | Critical / High | Approve domain policy with qualified finance/tax input; independent test vectors; gate dependent calculations | Product + Finance |
| R2 | No lawful or affordable EGX/fund data source with required coverage/display/redistribution rights | Critical / High | Provider diligence and legal review before source commitment; manual entry/fallback; record rights and freshness; no presumed free source | Product + Legal |
| R3 | Cross-user exposure of portfolio data, imports, or reports | Critical / Medium | Threat model; server-side tenant authorization for all sync/async/export paths; adversarial IDOR tests; least privilege and audit | Security + Engineering |
| R4 | Applicable Egyptian privacy, financial, consumer, marketing, or localization obligations are misunderstood | Critical / Medium | Local qualified counsel assesses product classification, processing, retention, cross-border, consent, and marketing before launch | Legal + Product |
| R5 | Stale/misaligned prices or NAV cause users to treat estimates as current value | High / High | Source/as-of/fetch time and quality state; asset-specific freshness policy; explicit unavailable/stale UI; source outage tests | Product + Data |
| R6 | Duplicate or partial statement imports double-post trades or lose rejected rows | High / Medium | Staged preview, source-row provenance, idempotency, conservative duplicate review, DB transaction, retry/partial-import tests | Engineering |
| R7 | Instrument identifier changes or ticker collisions map transactions to wrong asset | High / Medium | Canonical identity separate from symbol; effective-dated provider mappings; human review on ambiguity | Product + Data |
| R8 | Future multi-currency support or inconsistent EGP precision makes totals misleading | Medium / Low for v1 | V1 is EGP-only with two-decimal money; defer FX until explicit product decision and source/policy approval | Finance + Engineering |
| R9 | XLSX parser or uploaded content causes resource exhaustion, injection, or sensitive-file leak | High / Medium | Quarantine, size/row/decompression limits, untrusted content, no macro/formula execution, isolated worker, short retention, security tests | Security + Engineering |
| R10 | Managed-infrastructure choice (Supabase PostgreSQL/Auth/Storage, ADR-006) conflicts with data residency, cost, MFA, or exit needs | High / Medium | Supabase selected; legal/security review of data processing, region/residency, subprocessors, cost, MFA/assurance, and exit portability before production; keep standard PostgreSQL + Alembic for exit | Product + Security |
| R11 | Unbounded early architecture increases cost and slows delivery | Medium / Medium | Modular monolith, no cache/microservices until evidence; ADR review; delete unused abstractions | Tech Lead |
| R12 | No scale, latency, recovery, or uptime objectives make production readiness unverifiable | High / High | Collect forecast and budget; approve SLO, RPO/RTO, restore cadence before production | Product + Operations |
| R13 | Arabic/RTL, localized digits, calendars, or formatting alter financial meaning or exclude users | Medium / Medium | Locale-aware presentation separate from canonical storage; RTL/accessibility tests; confirm language defaults with users | Product + Design |
| R14 | Transaction correction/deletion obligations conflict with audit and legal retention | High / Medium | Legal retention policy; correction/reversal semantics; access/deletion workflow design and audit | Legal + Product |
| R15 | No named representative statements or provider API contracts means import roadmap is speculative | Medium / High | Obtain authorized sample files and user research; choose first provider only after field mapping, coverage, and permission review | Product |

## Human decisions before production behavior

1. Financial policy sign-off (R1, R8, R14).
2. Data-source rights, coverage, budget, and freshness (R2, R5, R7).
3. Local legal/privacy product classification and data-processing review (R4, R14).
4. Identity/MFA/account recovery and hosting/residency/exit-portability decisions for the Supabase selection (R3, R10).
5. Initial language/currency expectations and accessibility acceptance (R13).
6. Capacity, SLO, backup, disaster-recovery objectives and operating budget (R12).
7. Real statement samples and import-provider priority (R6, R9, R15).
