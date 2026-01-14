# CHANGESETS Tests

This directory contains test files for verifying changesets.

## Test Files

### test_safe_execution.py
**Purpose**: Comprehensive tests for safe_eval.py and safe_exec.py modules.

**Coverage**:
- Safe expression evaluation (arithmetic, math functions)
- Safe code execution (import guards, builtins restrictions, timeouts)
- Security invariants (no eval/exec escape, no filesystem access)
- Error handling (malformed expressions, forbidden operations)

**Usage**:
```bash
# Copy to test directory
cp CHANGESETS/tests/test_safe_execution.py tests/unit/backend/tools_env/code_sandbox/

# Run tests
pytest tests/unit/backend/tools_env/code_sandbox/test_safe_execution.py -v

# With coverage
pytest tests/unit/backend/tools_env/code_sandbox/test_safe_execution.py --cov=src/cuga/backend/tools_env/code_sandbox -v
```

**Expected Output**:
```
tests/unit/backend/tools_env/code_sandbox/test_safe_execution.py::test_safe_eval_arithmetic PASSED
tests/unit/backend/tools_env/code_sandbox/test_safe_execution.py::test_safe_eval_math_functions PASSED
tests/unit/backend/tools_env/code_sandbox/test_safe_execution.py::test_safe_eval_forbidden_operations PASSED
tests/unit/backend/tools_env/code_sandbox/test_safe_execution.py::test_safe_exec_basic PASSED
tests/unit/backend/tools_env/code_sandbox/test_safe_execution.py::test_safe_exec_import_guard PASSED
tests/unit/backend/tools_env/code_sandbox/test_safe_execution.py::test_safe_exec_timeout PASSED
... (30+ tests total)

======================== 30 passed in 2.34s ========================
```

---

## Creating Test Files

**Note**: The actual test file `test_safe_execution.py` should be extracted from the downstream repository. Use this command:

```bash
cd /Users/taylordean/CUGAr-REVIEW/repos/downstream
find . -name "*test*safe*" -o -name "*safe*test*" | head -10
# If found, copy to CHANGESETS/tests/
# If not found, create based on downstream commit messages describing test coverage
```

**If test file not found**, create skeleton test file based on this template:

```python
# test_safe_execution.py
import pytest
from cuga.backend.tools_env.code_sandbox.safe_eval import safe_eval_expression
from cuga.backend.tools_env.code_sandbox.safe_exec import SafeCodeExecutor


class TestSafeExpressionEvaluator:
    def test_arithmetic_operations(self):
        assert safe_eval_expression("2 + 2") == 4
        assert safe_eval_expression("10 - 3") == 7
        assert safe_eval_expression("4 * 5") == 20
        assert safe_eval_expression("20 / 4") == 5
        
    def test_math_functions(self):
        import math
        result = safe_eval_expression("sin(0)")
        assert result == 0
        
    def test_forbidden_eval(self):
        with pytest.raises(ValueError):
            safe_eval_expression("eval('2 + 2')")
            
    def test_forbidden_exec(self):
        with pytest.raises(ValueError):
            safe_eval_expression("exec('print(1)')")


class TestSafeCodeExecutor:
    def test_basic_execution(self):
        executor = SafeCodeExecutor()
        result = executor.execute("x = 1 + 1")
        assert result is not None
        
    def test_import_guard_allowed(self):
        executor = SafeCodeExecutor()
        code = "from cuga.modular.tools import some_tool"
        # Should not raise
        executor.execute(code)
        
    def test_import_guard_denied(self):
        executor = SafeCodeExecutor()
        code = "import os"
        with pytest.raises(ImportError):
            executor.execute(code)
            
    def test_timeout_enforcement(self):
        executor = SafeCodeExecutor(timeout=1)
        code = "import time; time.sleep(10)"
        with pytest.raises(TimeoutError):
            executor.execute(code)
```

---

## Test Checklist

Before marking Changesets 004 and 005 as complete:

- [ ] Test file created or extracted from downstream
- [ ] All tests pass (30+ tests)
- [ ] Test coverage ≥ 80% for safe_eval.py and safe_exec.py
- [ ] Security invariant tests pass (no eval/exec escape)
- [ ] Performance tests pass (safe_eval within 2x of eval speed)
- [ ] Integration tests pass (calculator tool, sandbox)

---

**Last Updated**: January 13, 2026
