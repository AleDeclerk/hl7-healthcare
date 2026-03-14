# Milestones

## v1.0 — Gap Closure

**Shipped:** 2026-03-14
**Phases:** 01 (1 phase, 5 gaps)
**Git range:** 6c47035 → 75b76dd

### Delivered

Closed all 5 documented gaps in the hl7-healthcare skill, making it complete
for the LSU Stem Cell Lab anonymous HSC donor workflow. The Veritas Automata
agent can now orchestrate the full intake → lab orders → results → infusion
verification workflow with zero MRN leakage.

### Accomplishments

1. **MLLP bidirectional listener** — TCP server receives ORU^R01 pushes from SoftBank (INT-05), responds with ACK (AA/AE/AR), logs structured JSON. Gap in inbound result pipeline closed.
2. **Epic/WellSky DIN OBX routing** — ORU^R01 now includes `OBX|1|ST|DIN^Donor Product Identifier^L` and NTE report header, ensuring Epic/WellSky correctly attributes results to the donor product rather than the recipient patient.
3. **SoftDonor feature flag adapter** — `donor_registration.py` routes `DONOR_BACKEND=softbank` to the existing ADT^A04 flow; `softdonor` raises NotImplementedError with the exact Phase 2 handoff message. Zero-touch migration path prepared.
4. **Product-specific LOINC panels** — `references/product_panels.md` documents PBSC, Bone Marrow, and Cord Blood panels with NMDP "do not reorder" annotations. CB adds HbF (4576-5) and TNC (26498-6). Prevents ordering wrong tests per product type.
5. **SKILL.md fully updated** — Quick Start, File Layout, Listening & ACK Processing, Phase 2 SoftDonor Migration sections all added. Inline LOINC table replaced with product_panels.md reference.
6. **Test suite expanded** — 97 → 134 tests. All gaps covered by automated tests; 3 existing ORU tests adjusted for DIN OBX set_id shift.

### Stats

| Metric | Value |
|--------|-------|
| Phases | 1 |
| Gaps closed | 5 |
| New scripts | 2 (`mllp_listener.py`, `donor_registration.py`) |
| New references | 2 (`oru_r01.md`, `product_panels.md`) |
| Tests | 134 (was 97) |
| Python LOC | ~3,580 total |
| Timeline | 3 days (2026-03-11 → 2026-03-14) |

### Archive

- `.planning/milestones/v1.0-ROADMAP.md`
- `.planning/milestones/v1.0-REQUIREMENTS.md`
