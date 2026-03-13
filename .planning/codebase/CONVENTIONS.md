# Coding Conventions

**Analysis Date:** 2026-03-13

## Naming Patterns

**Files:**
- Lowercase with underscores: `generate_adt_a04.py`, `validate_hl7.py`, `mllp_sender.py`
- Purpose-driven names matching primary function

**Functions:**
- snake_case: `build_msh()`, `timestamp()`, `message_control_id()`, `parse_segments()`, `contains_hl7_delimiter()`
- Prefix-based organization: `build_*` for constructors, `parse_*` for parsers, `validate_*` for validators
- Helper functions prefixed with underscore: `_is_numeric()`
- Grouped by functionality with comment separators: `# ── helpers ──`, `# ── MSH validation ──`

**Variables:**
- snake_case: `sending_app`, `recipient_mrn`, `filler_order_num`, `ack_data`, `msg_type`
- Constants in UPPER_SNAKE_CASE: `FIELD_SEP`, `COMPONENT_SEP`, `REPEAT_SEP`, `MLLP_START`, `MLLP_END`, `REQUIRED_SEGMENTS`, `TIMESTAMP_RE`, `PANELS`, `FIELD_NAMES`, `HL7_DELIMITERS`, `PBSC_LOINCS`

**Types:**
- PascalCase for dataclasses: `ValidationResult`
- Type hints used consistently throughout: `def timestamp(dt: datetime.datetime = None) -> str:`
- Domain-specific names: `control_id`, `donor_id`, `din` (Donation Identification Number), `mrn` (Medical Record Number)

## Code Style

**Formatting:**
- Standard Python indentation: 4 spaces
- Line length: Adheres to ~100-120 character limit with strategic breaks
- No automated formatter detected (no .flake8, .pylintrc, pyproject.toml with formatter config)
- Manual formatting maintained consistently

**Linting:**
- No linting configuration files detected (no setup.cfg, .pylintrc, tox.ini)
- Type hints present but not strictly enforced via mypy config
- Manual code review follows implicit standards

**Comments and Documentation:**
- Module docstrings present at top of each file with usage examples
- Function docstrings with parameter and return documentation: See `build_pid_anonymous()` example with regulatory context
- Inline comments sparingly used but meaningful where present
- Comment sections use visual separators: `# ── helpers ──────────────────────────────────────────`

## Import Organization

**Order:**
1. Standard library imports: `import json`, `import os`, `import sys`, `import argparse`
2. Type-related imports: `from typing import List, Optional`
3. Standard library advanced: `from dataclasses import dataclass, field`
4. Domain-specific: `import socket`, `import subprocess`, `import tempfile`

**Common Pattern:**
```python
import argparse
import datetime
import json
import random
import string
import sys
from datetime import timezone
```

**Path Aliases:**
- Not used; direct imports preferred
- Constants defined at module level: `ROOT = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))`

## Error Handling

**Patterns:**
- CLI scripts use `sys.exit()` with exit codes:
  - Exit code 0: Success
  - Exit code 1: Validation/input error (invalid DIN, missing segments, HL7 injection)
  - Exit code 2: Runtime error (connection refused, network timeout)
- Error messages printed to `sys.stderr` with `file=sys.stderr` parameter
- Error prefix: `ERROR: ` for user-facing errors, `✗` symbol for final status messages
- Input validation before processing: Check DIN format, reject HL7 delimiters in user input, validate required fields

**Example from `generate_adt_a04.py`:**
```python
if not validate_din(args.din):
    print(f"ERROR: Invalid DIN format: '{args.din}'", file=sys.stderr)
    print("DIN must be alphanumeric, 8-20 characters (ISBT-128 format)", file=sys.stderr)
    sys.exit(1)
```

## Logging

**Framework:** Console-based only (`print()` function)

**Patterns:**
- Normal output to stdout: `print(output, end="")` or `print(message)` (no `file=sys.stderr`)
- Errors/warnings to stderr: `print(f"ERROR: ...", file=sys.stderr)`
- Progress messages to stderr: `print(f"Retry {attempt}/{args.retry}...", file=sys.stderr)`
- Status indicators: `✓` for success, `✗` for failure
- Structured output: JSON format available via `--json` flag on most scripts

**Example status output:**
```
Message written to donor_reg.hl7 (control_id=MSG12345678)
DRY RUN: Would send X bytes via MLLP to host:port
✗ SEND FAILED: Connection refused to host:port
```

## Comments

**When to Comment:**
- Regulatory or compliance context: `# Per FDA 21 CFR Part 1271 and FACT/JACIE`
- Complex field construction: Comments explain each HL7 field purpose and requirements
- Non-obvious logic: `# MSH-11 is processing ID; at split index 11...`
- Field-by-field segment breakdown: Inline comments for every field assignment

**JSDoc/TSDoc:**
- Not applicable (Python codebase)
- Docstrings used for functions and dataclasses instead
- Format: Triple-quoted strings with parameter descriptions

**Example:**
```python
def build_pid_anonymous(din: str, donor_id: str, assigning_authority: str = "LSU_SCL") -> str:
    """
    Build PID (Patient Identification) segment for an anonymous donor.

    Per FDA 21 CFR Part 1271 and FACT/JACIE:
      - PID-5 Name: ANONYMOUS^DONOR (never real name)
      - PID-7 DOB:  00010101 (placeholder)
      - PID-8 Sex:  U (Unknown)
      - No SSN, no address, no contact info
    """
```

## Function Design

**Size:** Functions typically 5-30 lines; builder functions return single units (segments or complete messages)

**Parameters:**
- Explicit parameters over **kwargs
- Sensible defaults for facility/app names: `sending_app: str = "VERITAS"`
- Long parameter lists broken across multiple lines:
```python
def build_adt_a04(
    din: str,
    donor_id: str,
    sending_app: str = "VERITAS",
    sending_facility: str = "LSU_SCL",
    receiving_app: str = "SOFTBANK",
    receiving_facility: str = "LSU",
) -> dict:
```

**Return Values:**
- Single return type per function (no union types)
- Builder functions return `str` (segment) or `dict` (complete message with metadata)
- Validation functions return `bool` or `ValidationResult` dataclass
- Message functions return dict with keys: `message`, `control_id`, `segments`, `raw_message`

## Module Design

**Exports:**
- All scripts designed for CLI execution via `if __name__ == "__main__":`
- Pure functions preferred over class definitions
- No class hierarchies or OOP patterns; functional approach with helper functions

**Barrel Files:**
- Not used; each script is standalone
- Test file (`tests/test_all.py`) imports directly via subprocess, not Python imports

## Convention Enforcement

**Current State:**
- No automated enforcement (no pre-commit hooks, no linter configs)
- Manual adherence through code review based on established patterns
- Consistency high across all 6 scripts due to single-developer maintenance

---

*Convention analysis: 2026-03-13*
