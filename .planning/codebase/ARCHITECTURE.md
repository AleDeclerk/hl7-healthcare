# Architecture

**Analysis Date:** 2026-03-13

## Pattern Overview

**Overall:** Command-line utility collection with message generation/validation/transmission pipeline

**Key Characteristics:**
- Modular single-responsibility scripts (no shared library layer)
- Procedural Python with domain-specific constants
- Compliance-first design enforcing regulatory rules at generation time
- MLLP framing as lowest transport abstraction

---

## Layers

**Message Generation:**
- Purpose: Construct valid HL7 v2 messages from CLI arguments or programmatic calls
- Location: `scripts/generate_adt_a04.py`, `scripts/generate_orm_o01.py`, `scripts/generate_oru_r01.py`
- Contains: HL7 segment builders (functions like `build_msh()`, `build_pid_*()`, `build_orc()`, etc.)
- Depends on: Python stdlib (datetime, random, string, argparse, json)
- Used by: Direct CLI invocation, pipe-based workflows, tests

**Message Validation:**
- Purpose: Parse HL7 messages and enforce structural + regulatory correctness
- Location: `scripts/validate_hl7.py`
- Contains: Segment parsing, field extraction, compliance checkers
- Depends on: Python stdlib (re, json, argparse)
- Used by: Standalone validation, test suites, pre-transmission checks

**Message Inspection:**
- Purpose: Parse and pretty-print HL7 messages for debugging/auditing
- Location: `scripts/parse_hl7.py`
- Contains: Segment parsing, human-readable formatting, field name lookup tables
- Depends on: Python stdlib (json, argparse)
- Used by: CLI inspection, logs, troubleshooting

**Transport:**
- Purpose: Send HL7 messages over TCP using MLLP framing and handle responses
- Location: `scripts/mllp_sender.py`
- Contains: MLLP wrap/unwrap, socket connection, ACK parsing
- Depends on: Python stdlib (socket, time, json, argparse)
- Used by: Message transmission, response tracking

**Testing:**
- Purpose: End-to-end functional tests of all generators, validators, parsers
- Location: `tests/test_all.py`
- Contains: Subprocess-based script invocation, output parsing, assertion logic
- Depends on: Python stdlib (unittest, subprocess, json, tempfile)
- Used by: CI/CD, quality assurance

---

## Data Flow

**ADT^A04 Registration Workflow:**

```
User CLI input (--din, --donor-id, etc.)
    ↓
generate_adt_a04.build_adt_a04()
    ├─ build_msh() → MSH segment
    ├─ build_evn() → EVN segment
    ├─ build_pid_anonymous() → PID segment (enforces anonymous rules)
    └─ build_pv1() → PV1 segment
    ↓
HL7 message string (pipe-delimited segments, \r terminators)
    ↓
validate_hl7.validate() [optional pre-check]
    └─ Check MSH present, required segments, PID anonymity
    ↓
mllp_sender.send_message()
    ├─ wrap_mllp() → Add VT/FS/CR framing
    ├─ socket.sendall() → Transmit to host:port
    └─ Receive ACK, parse_ack() → Extract AA/AE/AR code
    ↓
Result dict: {sent_bytes, ack_raw, ack{code, control_id}, elapsed_ms, error}
```

**ORM^O01 Lab Order Workflow:**

```
User CLI input (--donor-id, --product-type PBSC/BM/CB, --skip-tests, etc.)
    ↓
generate_orm_o01.build_orm_o01()
    ├─ build_msh() → MSH segment
    ├─ build_pid_donor() → PID segment (anonymous donor ID)
    ├─ For each test in PANELS[product_type]:
    │  ├─ build_orc() → ORC segment (order control)
    │  └─ build_obr() → OBR segment (with LOINC code, DIN, donor ID)
    └─ Segments joined with \r
    ↓
HL7 message string
    ↓
Optional: validate_hl7.validate() with check_anonymous=True
    └─ Verify PID anonymity, required segments
    ↓
mllp_sender.send_message() → ACK
```

**ORU^R01 Results Routing Workflow:**

```
User CLI input (--donor-id, --recipient-mrn, --din, --results-file)
    ↓
generate_oru_r01.build_oru_r01()
    ├─ build_msh() → MSH segment
    ├─ build_pid() → PID segment (recipient MRN in PID-3)
    ├─ build_obr() → OBR segment (with DIN, donor product reference)
    ├─ For each result in results JSON:
    │  └─ build_obx() → OBX segment (LOINC code, value, status F/P/C/X)
    └─ Segments joined with \r
    ↓
HL7 message string
    ↓
mllp_sender.send_message() → ACK
```

**State Management:**

- No persistent state layer — all state is ephemeral
- Message control IDs generated per message (unique per invocation)
- Test fixtures stored in `examples/` as reference .hl7 files
- Timestamps generated at message creation time (UTC)

---

## Key Abstractions

**HL7 Segment:**
- Purpose: Represents a single HL7 segment with fields separated by `|`, components by `^`
- Examples: `scripts/generate_adt_a04.py` (build_msh, build_pid_anonymous)
- Pattern: Pure string concatenation. Each builder function constructs `FIELD_SEP.join([...]) + SEGMENT_TERMINATOR`

**Anonymous Donor Identity:**
- Purpose: Enforce FDA 21 CFR Part 1271 — no real PII in donor messages
- Examples: `scripts/generate_adt_a04.py:build_pid_anonymous()`, `scripts/validate_hl7.py` (check_anonymous flag)
- Pattern:
  - PID-5 always set to `ANONYMOUS^DONOR`
  - PID-7 always set to `00010101` (placeholder DOB)
  - PID-8 always set to `U` (unknown sex)
  - PID-19 (SSN) never populated
  - DIN used as primary identifier (PID-3 component 1)
  - Validator rejects deviations

**HSC Product Panel:**
- Purpose: Define standard test orders per hematopoietic stem cell product type
- Examples: `scripts/generate_orm_o01.py` (PANELS dict)
- Pattern: Dict mapping product_type → {loinc_code → {name, unit, order_code}}
  - PBSC: 11 tests (CD34, ABO, Rh, WBC, Sterility, CMV, HIV, HBsAg, HCV, HTLV, Syphilis)
  - BM: PBSC + Nucleated RBC
  - CB: PBSC minus WBC + Platelet count
  - Skippable via `--skip-tests` to avoid duplicate orders

**MLLP Framing:**
- Purpose: Wrap HL7 messages for reliable TCP transmission
- Examples: `scripts/mllp_sender.py` (wrap_mllp, unwrap_mllp)
- Pattern:
  - Start: `0x0B` (Vertical Tab)
  - End: `0x1C` (File Separator) + `0x0D` (Carriage Return)
  - Message bytes encoded UTF-8 between delimiters
  - Unwrapper handles both `\x1c\r` and `\x1c` terminations

**ACK Parsing:**
- Purpose: Extract structured data from MLLP-framed acknowledgment messages
- Examples: `scripts/mllp_sender.py:parse_ack()`
- Pattern:
  - MSA segment fields: [1]=code (AA/AE/AR), [2]=control_id, [3]=text_message
  - Returns dict: {ack_code, control_id, text, accepted: code=='AA'}

---

## Entry Points

**CLI Script: generate_adt_a04.py**
- Location: `scripts/generate_adt_a04.py`
- Triggers: `python scripts/generate_adt_a04.py --din W000055508D001 --donor-id DONOR-2026-0042 [OPTIONS]`
- Responsibilities:
  - Parse CLI args (DIN, donor ID, sending/receiving app/facility, test mode)
  - Validate DIN format (alphanumeric, 8-20 chars)
  - Reject HL7 delimiter chars in user inputs (security)
  - Call `build_adt_a04()` to construct message
  - Output to file or stdout (raw HL7 or JSON)
  - Exit code: 0 (success), 1 (validation error)

**CLI Script: generate_orm_o01.py**
- Location: `scripts/generate_orm_o01.py`
- Triggers: `python scripts/generate_orm_o01.py --donor-id DONOR-2026-0042 --din W000055508D001 --product-type PBSC [OPTIONS]`
- Responsibilities:
  - Parse CLI args (donor ID, DIN, product type, skip-tests, output)
  - Validate product type (PBSC/BM/CB)
  - Build ORM message with all required segments
  - Apply skip-tests filter to exclude duplicate LOINC codes
  - Output to file or stdout
  - Exit code: 0, 1

**CLI Script: generate_oru_r01.py**
- Location: `scripts/generate_oru_r01.py`
- Triggers: `python scripts/generate_oru_r01.py --donor-id DONOR-2026-0042 --recipient-mrn MRN123456 --din W000055508D001 --results-file results.json`
- Responsibilities:
  - Parse CLI args (donor ID, recipient MRN, DIN, results JSON file)
  - Read results from JSON (array of {loinc, name, value, unit, status, abnormal})
  - Build ORU message with OBX segments per result
  - Output to file or stdout
  - Exit code: 0, 1

**CLI Script: validate_hl7.py**
- Location: `scripts/validate_hl7.py`
- Triggers: `python scripts/validate_hl7.py --file message.hl7 [--check-anonymous] [--parse-ack] [--json]`
- Responsibilities:
  - Read HL7 from file or stdin
  - Strip MLLP framing if present
  - Parse segments and check:
    - MSH present with correct delimiter
    - Required segments for message type present
    - PID-3 non-empty
    - Timestamps HL7-compliant
    - If check_anonymous: PID-5 = ANONYMOUS^DONOR, PID-7 = 00010101, PID-19 empty
    - If parse_ack: Extract MSA code
  - Output human-readable or JSON
  - Exit code: 0 (valid), 1 (invalid)

**CLI Script: parse_hl7.py**
- Location: `scripts/parse_hl7.py`
- Triggers: `python scripts/parse_hl7.py --file message.hl7 --segment PID [--json]` or `--all`
- Responsibilities:
  - Read and parse HL7 message
  - Extract segments by type
  - Look up field names from FIELD_NAMES dict
  - Format as ASCII table or JSON
  - Highlight unsafe fields (PID-19 populated for donors)
  - Exit code: 0 (found), 1 (not found)

**CLI Script: mllp_sender.py**
- Location: `scripts/mllp_sender.py`
- Triggers: `python scripts/mllp_sender.py --host softbank.lsu.edu --port 2575 --file message.hl7 [--timeout 10] [--retry 3]`
- Responsibilities:
  - Read HL7 from file or stdin
  - Wrap in MLLP framing
  - Connect to TCP socket (host:port)
  - Send framed message
  - Receive ACK with timeout
  - Parse ACK response
  - Output JSON or human-readable
  - Exit code: 0 (sent), 2 (network error)

**Test Entry: test_all.py**
- Location: `tests/test_all.py`
- Triggers: `python tests/test_all.py -v [TestClass]`
- Responsibilities:
  - Import unittest, run subprocess-based tests
  - 97 tests across 6 script classes
  - Test coverage: generation correctness, validation rules, anonymous donor enforcement, ACK parsing, error handling
  - Exit code: 0 (all pass), 1 (failure)

---

## Error Handling

**Strategy:** Exit codes + stderr messages

**Patterns:**

- **Generation scripts (generate_*.py):**
  - Exit 0: Message generated successfully
  - Exit 1: Validation error (invalid DIN, missing required arg, HL7 delimiter in input)
  - Exit 2: File I/O error
  - Errors printed to stderr; raw message still to stdout if possible

- **Validation script (validate_hl7.py):**
  - Exit 0: Message valid
  - Exit 1: Message invalid (errors in list)
  - Warnings do not affect exit code
  - Errors and warnings printed to stderr/stdout

- **Transport script (mllp_sender.py):**
  - Exit 0: Message sent and ACK received
  - Exit 2: Socket timeout, connection refused, network error
  - Error details in returned dict: {error: str}

- **Test script (test_all.py):**
  - Exit 0: All tests pass
  - Exit 1: Test failure
  - Failures logged by unittest.TestCase

**Exception handling:**
- Validation functions return result objects (dataclasses) rather than raising exceptions
- Network functions catch socket.timeout, ConnectionRefusedError, etc., return error dict
- Argument parsing delegates to argparse (exits with usage on error)

---

## Cross-Cutting Concerns

**Logging:**
- Console output to stdout/stderr
- JSON output mode (`--json` flag) for structured logging in agent integration
- Each script can emit JSON with fields: {status, control_id, message_type, segments, raw_message, errors, warnings}

**Validation:**
- Regulatory validation (anonymous donor rules) enforced at generation time, not validation
- Structural validation (segments present, fields non-empty) checked by `validate_hl7.py`
- Delimiter validation (no HL7 special chars in user inputs) in all generators
- Format validation (timestamps, LOINC codes) at both generation and validation

**Authentication:**
- None — MLLP over plain TCP
- Assumes network-level security (firewall, private network, or TLS at transport layer)
- Message Control IDs for tracing but no cryptographic signatures

**Message Lineage:**
- Message Control ID unique per message (format: `MSG`/`ORM`/`ORU` + 8 random digits)
- DIN + Donor ID in PID-3 for traceability
- OBR-13 (Relevant Clinical Info) contains `DIN={DIN}` reference
- ACK returns control ID for message matching

---

*Architecture analysis: 2026-03-13*
