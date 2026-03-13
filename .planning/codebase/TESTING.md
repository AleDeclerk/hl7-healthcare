# Testing Patterns

**Analysis Date:** 2026-03-13

## Test Framework

**Runner:**
- Python's built-in `unittest` (no pytest or external test framework)
- File: `tests/test_all.py` (1,015 lines)

**Assertion Library:**
- `unittest.TestCase` assertions: `assertEqual()`, `assertTrue()`, `assertIn()`, `assertGreater()`, etc.
- No external assertion library

**Run Commands:**
```bash
python3 tests/test_all.py                    # Run all tests (97 tests total across 6 test classes)
python3 tests/test_all.py -v                 # Verbose mode showing each test
python3 tests/test_all.py TestGenerateAdtA04 # Run single test class
python3 tests/test_all.py -k test_valid      # Run tests matching pattern
```

**Test Execution:**
- Subprocess-based: All scripts tested via `subprocess.run()` rather than direct imports
- No module imports of script code; scripts invoked as separate processes
- Exit codes, stdout, and stderr all captured and validated

## Test File Organization

**Location:**
- Single file: `tests/test_all.py`
- Co-located in `tests/` directory with scripts in `scripts/`
- No test subdirectories or separate test modules

**Naming:**
- Test classes: PascalCase prefixed with `Test`: `TestGenerateAdtA04`, `TestGenerateOrmO01`, `TestValidateHl7`, `TestParseHl7`, `TestMllpSender`, `TestGenerateOruR01`
- Test methods: snake_case prefixed with `test_`: `test_valid_stdout()`, `test_anonymous_pid()`, `test_injection_donor_id_pipe()`
- Categories within class via comments: `# --- happy path ---`, `# --- DIN validation ---`, `# --- HL7 injection ---`

**Structure:**
```
tests/
└── test_all.py
    ├── Helpers (module-level functions)
    ├── TestGenerateAdtA04 (67+ tests)
    ├── TestGenerateOrmO01 (52+ tests)
    ├── TestGenerateOruR01 (60+ tests)
    ├── TestValidateHl7 (80+ tests)
    ├── TestParseHl7 (12+ tests)
    └── TestMllpSender (36+ tests)
```

## Test Structure

**Suite Organization:**
```python
class TestGenerateAdtA04(unittest.TestCase):

    def _run(self, *args):
        return run("generate_adt_a04.py", list(args))

    # --- happy path ---

    def test_valid_stdout(self):
        out, err, rc = self._run("--din", DIN, "--donor-id", DONOR)
        self.assertEqual(rc, 0)
        self.assertTrue(out.startswith("MSH|"), f"stdout: {out[:60]}")
```

**Patterns:**
- Helper method `_run()`: Encapsulates subprocess invocation for the script
- Grouped test categories with comment dividers (happy path, validation, injection, etc.)
- Each test is independent and can run in any order
- Module-level constants used for shared test data: `DIN`, `DONOR`, `MRN`, `ORU_RESULTS_FULL`, `PBSC_LOINCS`

**Module-Level Helpers:**
```python
def run(script, args, stdin_text=None):
    """Run a script with args, return (stdout, stderr, returncode)."""
    cmd = [PYTHON, os.path.join(SCRIPTS, script)] + [str(a) for a in args]
    result = subprocess.run(cmd, input=stdin_text, capture_output=True, text=True, cwd=ROOT)
    return result.stdout, result.stderr, result.returncode

def parse_hl7(raw):
    """Split raw HL7 into segment dict: {seg_id: [line, ...]}"""
    segs = {}
    for line in raw.replace("\r\n", "\r").replace("\n", "\r").split("\r"):
        line = line.strip()
        if not line:
            continue
        sid = line[:3]
        segs.setdefault(sid, []).append(line)
    return segs

def get_field(segment, idx):
    """Get field at 1-based index from a segment string."""
    parts = segment.split("|")
    return parts[idx] if idx < len(parts) else ""
```

## Test Structure

**Setup/Teardown:**
- No class-level setUp() or tearDown() methods
- Test-level setup inline: Tests create temp files with `tempfile.NamedTemporaryFile()` and clean up in finally blocks

**Pattern:**
```python
def test_output_file(self):
    with tempfile.NamedTemporaryFile(suffix=".hl7", delete=False) as f:
        path = f.name
    try:
        out, _, rc = self._run("--din", DIN, "--donor-id", DONOR, "--output", path)
        self.assertEqual(rc, 0)
        self.assertIn("written to", out)
        with open(path) as fh:
            content = fh.read()
        self.assertIn("MSH", content)
    finally:
        os.unlink(path)
```

**Assertions:**
- Direct validation of output: Check strings present in stdout/stderr
- Exit code verification: `self.assertEqual(rc, 0)` for success, `self.assertEqual(rc, 1)` for input error
- Parsed HL7 validation: Use `parse_hl7()` helper to split segments and check presence
- Field-level assertions: Use `get_field()` to extract and validate specific fields
- Data structure validation: `json.loads()` for JSON output, check keys present

## Mocking

**Framework:** No external mocking library (no unittest.mock, pytest-mock, or monkeypatch)

**Patterns:**
- Subprocess-level testing eliminates need for mocking internal functions
- Network errors tested via real socket attempts with unreachable ports:
  ```python
  def test_connection_refused(self):
      _, err, rc = self._run("--host", "localhost", "--port", "19999",
                              "--file", self.ADT_PATH)
      self.assertEqual(rc, 2)
      self.assertIn("refused", err.lower())
  ```

**What to Test (Without Mocking):**
- Exit codes (success vs. failure scenarios)
- Output content (validation of generated HL7 or error messages)
- Actual subprocess behavior (realistic process simulation)

**What NOT to Test (Not Mocked):**
- Internal function logic (tested indirectly through CLI)
- Database or external services (none present in scripts)
- Network timeouts (could add real socket tests but currently only tests refuse-to-connect)

## Fixtures and Factories

**Test Data:**
Located at module level as constants:
```python
DIN    = "W000055508D001"
DONOR  = "DONOR-2026-0042"
MRN    = "MRN123456"

ORU_RESULTS_FULL = json.dumps([
    {"loinc": "18207-3", "name": "CD34+ count",    "value": "3.2",          "unit": "10*6/kg", "status": "F", "abnormal": False},
    {"loinc": "883-9",   "name": "ABO group",       "value": "O",            "unit": None,       "status": "F", "abnormal": False},
    ...
])

PBSC_LOINCS = ["18207-3","883-9","10331-7","6690-2","600-7","13949-3","7917-8","5196-1","16128-1","31201-7","20507-0"]
```

**Example HL7 Messages:**
Embedded in tests as raw strings:
```python
msg = ("MSH|^~\\&|VERITAS|LSU_SCL|SOFTBANK|LSU|20260311120000||ADT^A04|MSG004|P|2.5.1\r"
       "EVN|A04|20260311120000\r"
       "PID|1||W000055508D001^^^LSU_SCL^DIN||ANONYMOUS^DONOR^^^^^L||00010101|U\r"
       "PV1|1|O\r")
```

**Example Files:**
Stored in `examples/` directory:
- `examples/anonymous_donor_registration.hl7` (ADT^A04 message)
- `examples/results_routing_to_epic.hl7` (ORU^R01 message)

## Coverage

**Requirements:** None enforced
- No coverage.py config or CI check
- Manual inspection of test categories suggests good coverage of:
  - Happy path (valid inputs)
  - Validation errors (invalid DIN, empty fields, missing segments)
  - Security/injection (HL7 delimiter rejection)
  - Output formats (raw HL7, JSON, file output)
  - Network scenarios (connection errors via real attempts)

**View Coverage:**
Not available. No coverage measurement infrastructure.

## Test Types

**Unit Tests:** ~70%
- Scope: Individual script functionality (message generation, parsing, validation)
- Approach: Subprocess invocation testing, output validation, exit code verification
- Examples: `test_valid_stdout()`, `test_anonymous_pid()`, `test_invalid_din_short()`

**Integration Tests:** ~25%
- Scope: Multi-script workflows (generate message, then validate it)
- Approach: Run generation script, capture output, validate with validation script
- Example:
  ```python
  def test_validate_generated_message(self):
      out, _, rc = self._run("--din", DIN, "--donor-id", DONOR)
      self.assertEqual(rc, 0)
      with tempfile.NamedTemporaryFile(mode="w", suffix=".hl7", delete=False) as f:
          f.write(out)
          path = f.name
      try:
          vout, _, vrc = run("validate_hl7.py", ["--file", path, "--check-anonymous"])
          self.assertEqual(vrc, 0, f"validate_hl7 failed: {vout}")
          self.assertIn("VALID", vout)
      finally:
          os.unlink(path)
  ```

**E2E Tests:** ~5%
- Framework: Not a dedicated E2E test framework; manual MLLP sender dry-run tests
- Example: `test_dry_run()` simulates network send without actual TCP connection

**Network/Protocol Tests:**
- MLLP framing: `test_wrap_mllp()`, `test_unwrap_mllp()` with direct function imports
- ACK parsing: `test_parse_ack_aa()`, `test_parse_ack_ae()` with sample ACK messages
- Connection handling: `test_connection_refused()` with unreachable port

## Common Patterns

**Async Testing:**
- Not applicable (no async code in codebase)

**Error Testing:**
```python
def test_invalid_din_short(self):
    _, _, rc = self._run("--din", "ABC123", "--donor-id", DONOR)
    self.assertEqual(rc, 1)

def test_injection_donor_id_pipe(self):
    _, err, rc = self._run("--din", DIN, "--donor-id", "DONOR|X")
    self.assertEqual(rc, 1)
    self.assertIn("delimiter", err)
```

**Parametric Testing:**
- Not used (no parameterized test decorators)
- Test cases handle multiple scenarios: For example, `test_injection_*` tests cover different injection vectors

**File I/O Testing:**
```python
def test_output_file(self):
    with tempfile.NamedTemporaryFile(suffix=".hl7", delete=False) as f:
        path = f.name
    try:
        out, _, rc = self._run("--din", DIN, "--donor-id", DONOR, "--output", path)
        self.assertEqual(rc, 0)
        with open(path) as fh:
            content = fh.read()
        self.assertIn("MSH", content)
    finally:
        os.unlink(path)
```

**MLLP-Specific Tests:**
- Frame wrapping: Verify MLLP start/end bytes (0x0B, 0x1C, 0x0D)
- Frame unwrapping: Round-trip test: `unwrap(wrap(msg)) == msg`
- ACK code parsing: Test AA (accepted), AE (error), AR (reject) handling

---

*Testing analysis: 2026-03-13*
