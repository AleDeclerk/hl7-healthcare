# Codebase Structure

**Analysis Date:** 2026-03-13

## Directory Layout

```
hl7-healthcare/
├── README.md                                    # User-facing overview
├── SKILL.md                                     # Claude skill manifest + instructions
├── scripts/                                     # Executable Python scripts
│   ├── generate_adt_a04.py                     # ADT^A04 donor registration generator
│   ├── generate_orm_o01.py                     # ORM^O01 lab order generator
│   ├── generate_oru_r01.py                     # ORU^R01 results routing generator
│   ├── validate_hl7.py                         # HL7 message validator
│   ├── parse_hl7.py                            # HL7 message parser/inspector
│   └── mllp_sender.py                          # MLLP TCP transport
├── tests/
│   └── test_all.py                             # Comprehensive test suite (97 tests)
├── examples/
│   ├── anonymous_donor_registration.hl7        # Sample ADT^A04 message
│   ├── lab_order_panel_pbsc.hl7                # Sample ORM^O01 message
│   └── results_routing_to_epic.hl7             # Sample ORU^R01 message
├── references/
│   ├── adt_a04.md                              # ADT^A04 field reference
│   └── orm_oru_reference.md                    # ORM^O01 + ORU^R01 field reference
└── .planning/
    └── codebase/                               # GSD codebase analysis (this directory)
```

---

## Directory Purposes

**scripts/**
- Purpose: Executable CLI utilities for HL7 message workflows
- Contains: 6 Python scripts, each a single entry point
- Key files:
  - `generate_adt_a04.py`: 280 lines — message construction + anonymity enforcement
  - `generate_orm_o01.py`: ~400 lines — multi-segment message with product-specific test panels
  - `generate_oru_r01.py`: ~350 lines — results message with multiple OBX segments
  - `validate_hl7.py`: 255 lines — structural and regulatory validation
  - `parse_hl7.py`: 182 lines — pretty-printing and inspection
  - `mllp_sender.py`: ~250 lines — TCP transport and ACK parsing

**tests/**
- Purpose: Functional test suite for all scripts
- Contains: Single `test_all.py` (1,100+ lines)
- 97 tests organized into 6 classes: TestGenerateAdtA04, TestGenerateOrmO01, TestGenerateOruR01, TestValidateHl7, TestParseHl7, TestMllpSender
- Tests use subprocess to invoke scripts, parse output, assert correctness

**examples/**
- Purpose: Sample HL7 messages for reference and testing
- Contains: 3 .hl7 files
  - `anonymous_donor_registration.hl7`: Valid ADT^A04 with anonymous donor (PID-5: ANONYMOUS^DONOR)
  - `lab_order_panel_pbsc.hl7`: Valid ORM^O01 with PBSC panel tests
  - `results_routing_to_epic.hl7`: Valid ORU^R01 with CD34+, ABO, Rh results

**references/**
- Purpose: Field-by-field documentation for each message type
- Contains:
  - `adt_a04.md`: MSH/EVN/PID/PV1 segments, anonymous donor rules, regulatory notes
  - `orm_oru_reference.md`: ORC/OBR segments for orders, OBX for results, LOINC panels by product type

**Root**
- `README.md`: Quick start, file layout, requirements, examples
- `SKILL.md`: Claude skill metadata (name, description, supported message types)

---

## Key File Locations

**Entry Points:**
- `scripts/generate_adt_a04.py`: Main function starts at line 214; constructs ADT messages
- `scripts/generate_orm_o01.py`: Main function starts at ~line 300; constructs ORM messages
- `scripts/generate_oru_r01.py`: Main function; constructs ORU messages
- `scripts/validate_hl7.py`: `validate()` function at line 88; called by main() at line 212
- `scripts/parse_hl7.py`: `parse_message()` at line 104; called by main() at line 143
- `scripts/mllp_sender.py`: `send_message()` at line 88; core transport logic
- `tests/test_all.py`: unittest.TestCase classes start at line 78

**Configuration:**
- **HL7 Delimiters:** Defined in all scripts as module constants:
  - `FIELD_SEP = "|"`
  - `COMPONENT_SEP = "^"`
  - `REPEAT_SEP = "~"`
  - `ESCAPE_CHAR = "\\"`
  - `SUBCOMPONENT_SEP = "&"`
  - `SEGMENT_TERMINATOR = "\r"`

- **MLLP Framing:** `mllp_sender.py` lines 39-40:
  - `MLLP_START = b"\x0b"` (VT — Vertical Tab)
  - `MLLP_END = b"\x1c\r"` (FS + CR)

- **HSC Test Panels:** `generate_orm_o01.py` lines 41-92 (PANELS dict):
  - PBSC: 11 tests (CD34, ABO, Rh, WBC, Sterility, CMV, HIV, HBsAg, HCV, HTLV, Syphilis)
  - BM: PBSC + Nucleated RBC
  - CB: PBSC minus WBC + Platelet

- **Field Name Lookup:** `parse_hl7.py` lines 19-101 (FIELD_NAMES dict):
  - Maps segment type + field number to human-readable label
  - Used by `format_segment()` for pretty-printing

- **Required Segments per Message Type:** `validate_hl7.py` lines 33-38:
  - `REQUIRED_SEGMENTS["ADT^A04"] = ["MSH", "EVN", "PID", "PV1"]`
  - `REQUIRED_SEGMENTS["ORM^O01"] = ["MSH", "PID", "ORC", "OBR"]`
  - `REQUIRED_SEGMENTS["ORU^R01"] = ["MSH", "PID", "OBR", "OBX"]`

**Core Logic:**
- **Message generation:** `scripts/generate_*.py` — functions named `build_*()` (build_msh, build_pid_anonymous, build_orc, build_obr, build_obx, etc.)
- **Message validation:** `scripts/validate_hl7.py:validate()` — segment parsing, field extraction, compliance checks
- **Message parsing:** `scripts/parse_hl7.py:parse_message()` — segment splitting, field name lookup
- **Transport:** `scripts/mllp_sender.py:send_message()` — socket connection, MLLP wrap/unwrap, ACK parsing

**Testing:**
- `tests/test_all.py`: Helper functions at lines 19-73 (run(), parse_hl7(), get_field())
- Test classes at lines 78+, covering:
  - Happy path (valid message generation)
  - Error cases (invalid DIN, missing fields)
  - Anonymous donor enforcement
  - ACK code parsing
  - Exit code validation

---

## Naming Conventions

**Files:**
- Scripts: `generate_*.py` (generators), `validate_*.py`, `parse_*.py`, `mllp_sender.py`
- Tests: `test_all.py` (single test file)
- Examples: `*_registration.hl7`, `*_panel_*.hl7`, `*_routing_*.hl7`
- References: `*_reference.md` or bare message type (`adt_a04.md`)

**Functions:**
- Builders: `build_*()` — build_msh, build_pid_anonymous, build_orc, build_obr, build_obx
- Validators: `validate()`, `validate_din()`
- Parsers: `parse_*()`, `parse_message()`, `parse_ack()`
- Formatters: `format_segment()`
- Wrappers: `wrap_mllp()`, `unwrap_mllp()`
- Main: `main()`

**Variables:**
- Message control IDs: `MSG`, `ORM`, `ORU` prefix + 8 random digits (e.g., `MSG12345678`)
- Order numbers: `ORD` prefix + 6 random digits (e.g., `ORD123456`)
- Timestamps: `YYYYMMDDHHMMSS` format (e.g., `20260313144500`)
- Donor identifiers: Format `DONOR-YYYY-NNNN` (e.g., `DONOR-2026-0042`)
- DIN: ISBT-128 format, 8-20 chars alphanumeric (e.g., `W000055508D001`)

**Types:**
- HL7 message type: `ADT^A04`, `ORM^O01`, `ORU^R01`, `ACK`
- Product types: `PBSC`, `BM`, `CB`
- Order status: `NW` (New), `SC` (Scheduled)
- Patient class: `O` (Outpatient)
- Processing ID: `P` (Production), `T` (Test)
- ACK codes: `AA` (Accept), `AE` (Error), `AR` (Reject)
- OBX status: `F` (Final), `P` (Preliminary), `C` (Corrected), `X` (X — Expired), `R` (Results Remark), `S` (Sent), `U` (Unknown), `W` (In Process)

---

## Where to Add New Code

**New Message Generator (e.g., ADT^A28 — add person):**
- Primary code: `scripts/generate_adta28.py`
- Structure: Follow `generate_adt_a04.py` pattern
  - Import constants (FIELD_SEP, etc.)
  - Define builder functions for each segment (build_msh, build_pid, build_pv1, etc.)
  - Define main `build_adta28()` function returning dict with {message, control_id, segments}
  - Add argparse CLI, validate inputs, call builder, output to file or stdout
  - Exit code: 0 (success), 1 (validation error)
- Tests: Add class `TestGenerateAdtA28` to `tests/test_all.py`
- References: Add `adt_a28.md` to `references/` (or extend existing `adt_a04.md`)

**New Validation Rule:**
- Primary code: `scripts/validate_hl7.py` — extend `validate()` function
- Add check inside appropriate conditional (e.g., after line 182 for anonymous donor checks)
- Add error to `result.errors` or warning to `result.warnings`
- Return ValidationResult with updated state
- Tests: Add test method to `TestValidateHl7` class

**New Transport Protocol (e.g., HTTP REST instead of MLLP):**
- Primary code: `scripts/http_sender.py` (new file)
- Structure: Follow `mllp_sender.py` pattern
  - Define `send_message()` with same signature: (message: str) → dict
  - Return dict with {sent_bytes, response, elapsed_ms, error}
  - Add CLI wrapper with --host, --port, --timeout, etc.
- Tests: Add class `TestHttpSender` to `tests/test_all.py`

**New HL7 Message Type (e.g., ORU^R02 for Unsolicited):**
- Primary code: `scripts/generate_oru_r02.py`
- Reuse: `build_msh()`, `build_pid()` from existing generators, or extract to shared module
- New builders: `build_oru_r02()` with ORU-specific segments
- Tests: `TestGenerateOruR02` in test suite
- References: `references/oru_r02.md` (new file)

**New Utility Function (e.g., batch message generation):**
- Location: Cannot use existing scripts directly (each is a single entry point)
- Approach:
  - Add function to relevant script (e.g., `generate_*.py`) but keep it internal
  - Or create new script `scripts/batch_generator.py` that imports and calls functions from multiple generators
  - Test in `test_all.py` by subprocess invocation

**Test Coverage Gaps:**
- Add test methods to relevant TestClass in `tests/test_all.py`
- Use helper `run()` function: `stdout, stderr, rc = run("script_name.py", ["--arg1", "val1"])`
- Parse output with `parse_hl7()` helper, assert fields with `get_field()`
- Check exit code with `self.assertEqual(rc, expected_code)`

---

## Special Directories

**__pycache__/**
- Purpose: Compiled Python bytecode cache
- Generated: Yes (by Python runtime)
- Committed: No (in .gitignore)

**.planning/codebase/**
- Purpose: GSD codebase analysis documents (ARCHITECTURE.md, STRUCTURE.md, etc.)
- Generated: Yes (by GSD mapper agent)
- Committed: Yes (useful for other agents)

**.git/**
- Purpose: Git repository metadata
- Generated: Yes (by git)
- Committed: N/A

---

*Structure analysis: 2026-03-13*
