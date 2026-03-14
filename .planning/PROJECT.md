# hl7-healthcare Skill — Gap Closure

## What This Is

A Claude skill (SKILL.md + Python scripts) that teaches Claude how to build,
validate, and transmit HL7 v2 messages for the LSU Stem Cell Lab HSC
orchestration project (Veritas Automata). **v1.0 ships the complete skill**
for the full anonymous-donor workflow including MLLP receive, Epic/WellSky
DIN routing, SoftDonor migration path, and product-specific order panels.

## Core Value

The skill must be complete enough that Claude can orchestrate the full
HSC intake → lab orders → results → bedside infusion verification workflow
with zero recipient MRN leakage into any HL7 segment.

## Requirements

### Validated

- ✓ ADT^A04 donor registration message generation — v1.0 (`generate_adt_a04.py`)
- ✓ ORM^O01 lab order generation — v1.0 (`generate_orm_o01.py`)
- ✓ ORU^R01 result message generation (base) — v1.0 (`generate_oru_r01.py`)
- ✓ HL7 message parsing — v1.0 (`parse_hl7.py`)
- ✓ HL7 message validation — v1.0 (`validate_hl7.py`)
- ✓ MLLP outbound sending — v1.0 (`mllp_sender.py`)
- ✓ MLLP bidirectional listener with ACK handling — v1.0 (`mllp_listener.py`)
- ✓ ORU^R01 custom OBX fields for Epic/WellSky DIN routing — v1.0
- ✓ SoftDonor feature flag adapter for Phase 2 migration — v1.0 (`donor_registration.py`)
- ✓ Product-specific order panels for PBSC, Bone Marrow, Cord Blood — v1.0 (`product_panels.md`)
- ✓ SKILL.md updated to document all new components — v1.0
- ✓ Test suite with 134 passing tests — v1.0

### Active

*(No active requirements — v1.0 shipped all gaps)*

Next milestone targets:
- [ ] SoftDonor Phase 2 implementation (pending SCC Soft Computer API spec, post October 2026)
- [ ] MLLP listener integration test with live SoftBank (requires lab environment access)
- [ ] Cord Blood–specific result routing edge cases

### Out of Scope

- Recipient MRN in any HL7 segment — never; SHA-256 hash only
- Modifying existing script interfaces (`mllp_sender.py`, `generate_adt_a04.py`, etc.)
- New dependencies outside the Python standard library (unless essential)
- SoftDonor full implementation — Phase 2 post October 2026; stub only
- Production deployment — this is a reference skill, not production code

## Context

- **Domain:** HL7 v2 healthcare messaging for HSC (hematopoietic stem cell) workflows
- **Anonymous donor constraint:** Federal regulation (FDA 21 CFR Part 1271, FACT/JACIE)
  requires strict donor anonymity — donors registered as phantom patients in SoftBank
  with no real MRN; recipient MRN stored as SHA-256 in audit logs only
- **Systems:** SoftBank (LIS), Epic Beaker (lab orders/results), Epic (patient chart),
  WellSky (HL7 middleware between agent and Epic)
- **Codebase map:** `.planning/codebase/` — architecture, stack, testing patterns
- **Current state:** v1.0 shipped. 8 scripts, 4 references, 3 examples, 134 tests.
  Python ~3,580 LOC. All 5 gaps closed and UAT verified.

## Constraints

- **Tech Stack:** Python standard library only (no new third-party deps without strong justification)
- **Interface stability:** Existing script CLI interfaces must not change
- **Anonymity:** Recipient MRN must never appear in ADT or ORM segments
- **Timeline:** SoftDonor Phase 2 target is post October 2026 — stub only now

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| GAP 1–4 parallel, GAP 5 last | Gaps 1–4 have no dependencies on each other; GAP 5 documents them | ✓ Worked well — 5 atomic commits |
| Tests required for each new file | Existing suite had 97 tests; new files must maintain that standard | ✓ 134 tests, all passing |
| SoftDonor as NotImplementedError stub | Phase 2 API spec not yet available from SCC Soft Computer | ✓ Clean migration path ready |
| DIN in OBX-3 with local code `DIN^Donor Product Identifier^L` | WellSky/Epic routing requirement for donor result attribution | ✓ Verified in UAT |
| Result OBX set_ids start at 2 (DIN OBX is set_id=1) | DIN OBX prepended before result OBXs | ✓ Tests updated; breaking change contained |

---
*Last updated: 2026-03-14 after v1.0 milestone*
