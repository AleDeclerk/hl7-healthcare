# hl7-healthcare Skill — Gap Closure

## What This Is

A Claude skill (SKILL.md + Python scripts) that teaches Claude how to build,
validate, and transmit HL7 v2 messages for the LSU Stem Cell Lab HSC
orchestration project (Veritas Automata). This project closes 5 documented
gaps that leave the skill incomplete for the full anonymous-donor workflow.

## Core Value

The skill must be complete enough that Claude can orchestrate the full
HSC intake → lab orders → results → bedside infusion verification workflow
with zero recipient MRN leakage into any HL7 segment.

## Requirements

### Validated

<!-- Capabilities already shipped in existing codebase. -->

- ✓ ADT^A04 donor registration message generation — existing (`generate_adt_a04.py`)
- ✓ ORM^O01 lab order generation — existing (`generate_orm_o01.py`)
- ✓ ORU^R01 result message generation (base) — existing (`generate_oru_r01.py`)
- ✓ HL7 message parsing — existing (`parse_hl7.py`)
- ✓ HL7 message validation — existing (`validate_hl7.py`)
- ✓ MLLP outbound sending — existing (`mllp_sender.py`)

### Active

- [ ] MLLP bidirectional listener with ACK handling (GAP 1)
- [ ] ORU^R01 custom OBX fields for Epic/WellSky DIN routing (GAP 2)
- [ ] SoftDonor feature flag adapter for Phase 2 migration (GAP 3)
- [ ] Product-specific order panels for PBSC, Bone Marrow, Cord Blood (GAP 4)
- [ ] SKILL.md updated to document all new components (GAP 5)
- [ ] Tests for each new script and reference file

### Out of Scope

- Recipient MRN in any HL7 segment — never; SHA-256 hash only
- Modifying existing script interfaces (`mllp_sender.py`, `generate_adt_a04.py`, etc.)
- New dependencies outside the Python standard library (unless essential)
- SoftDonor full implementation — Phase 2 post October 2026; stub with NotImplementedError only
- Production deployment — this is a reference skill, not production code

## Context

- **Domain:** HL7 v2 healthcare messaging for HSC (hematopoietic stem cell) workflows
- **Anonymous donor constraint:** Federal regulation (FDA 21 CFR Part 1271, FACT/JACIE)
  requires strict donor anonymity — donors registered as phantom patients in SoftBank
  with no real MRN; recipient MRN stored as SHA-256 in audit logs only
- **Systems:** SoftBank (LIS), Epic Beaker (lab orders/results), Epic (patient chart),
  WellSky (HL7 middleware between agent and Epic)
- **Existing codebase map:** `.planning/codebase/` — architecture, stack, testing patterns documented
- **Test suite:** 97 tests already exist across the 6 existing scripts

## Constraints

- **Tech Stack:** Python standard library only (no new third-party deps without strong justification)
- **Interface stability:** Existing script CLI interfaces must not change
- **Anonymity:** Recipient MRN must never appear in ADT or ORM segments
- **Timeline:** SoftDonor Phase 2 target is post October 2026 — stub only now
- **Execution order:** Gaps 1–4 are independent and can be built in parallel; GAP 5 must be last

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| GAP 1–4 parallel, GAP 5 last | Gaps 1–4 have no dependencies on each other; GAP 5 documents them | — Pending |
| Tests required for each new file | Existing suite has 97 tests; new files must maintain that standard | — Pending |
| SoftDonor as NotImplementedError stub | Phase 2 API spec not yet available from SCC Soft Computer | — Pending |
| DIN in OBX-3 with local code `DIN^Donor Product Identifier^L` | WellSky/Epic routing requirement for donor result attribution | — Pending |

---
*Last updated: 2026-03-13 after initialization*
