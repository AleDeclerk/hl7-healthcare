# Technology Stack

**Analysis Date:** 2026-03-13

## Languages

**Primary:**
- Python 3.8+ - All core scripts and CLI tools

**Secondary:**
- Markdown - Documentation and references
- HL7 v2.5.1 - Healthcare message protocol (not a language, but primary data format)

## Runtime

**Environment:**
- Python 3.8+ (standard runtime, no container)

**Package Manager:**
- pip (standard Python package manager)
- Lockfile: None (no external dependencies — stdlib only)

## Frameworks

**Core:**
- None — pure Python with standard library only

**Standard Library Used:**
- `argparse` — command-line argument parsing
- `datetime`, `timezone` — timestamp handling
- `json` — JSON serialization for CLI output
- `socket` — TCP/MLLP transmission
- `subprocess` — test runner (test helper)
- `tempfile` — test fixtures
- `unittest` — testing framework
- `re` — regex validation (timestamps)
- `dataclasses` — validation result structure

**Testing:**
- `unittest` - Python standard test framework
- Run: `python3 tests/test_all.py -v`

**Build/Dev:**
- No build system (direct Python execution)

## Key Dependencies

**Critical:**
- None — this is a zero-dependency healthcare skill
- All message generation, validation, and transmission uses only stdlib

**Infrastructure:**
- Standard library only

## Configuration

**Environment:**
- No environment variables required for core functionality
- Deployment target specifies target system (e.g., `SOFTBANK`, `LSU_SCL` as facility names)
- MLLP transmission requires network connectivity (host and port specified at runtime)

**Build:**
- No build configuration files
- No linting config (convention-based)
- No package configuration (not published as installable package)

## Platform Requirements

**Development:**
- Python 3.8+
- Unix-like shell (bash/zsh) for script execution
- No virtual environment required but recommended
- Tested on Python 3.8, 3.9, 3.10, 3.11+

**Production:**
- Python 3.8+
- Network access to MLLP endpoints (SoftBank, Epic Beaker, WellSky, etc.)
- TCP socket capability
- No database required (stateless scripts)

## Message Standards

**HL7 v2.5.1:**
- Message generation strictly follows HL7 v2.5.1 specification
- Supported message types: ADT^A04, ORM^O01, ORU^R01, ACK
- MLLP (Minimal Lower Layer Protocol) framing for TCP transmission
- LOINC codes for lab test identification

**ISBT-128:**
- Donation Identification Number (DIN) format validation
- 8-20 character alphanumeric validation

---

*Stack analysis: 2026-03-13*
