# CHANGESETS

This directory contains minimal, reviewable patches and PR-ready changes for migrating downstream enhancements to upstream. Each changeset is self-contained and can be applied incrementally.

---

## Directory Structure

```
CHANGESETS/
├── README.md                           # This file
├── 001-ci-workflow.yml                 # Comprehensive CI pipeline
├── 002-lint-workflow.yml               # Code quality enforcement
├── 003-secret-scan-workflow.yml        # Security scanning
├── 004-safe-eval.py                    # Safe expression evaluator
├── 005-safe-exec.py                    # Safe code executor
├── 006-coveragerc                      # Test coverage configuration
├── 007-pyproject-deps.patch            # Dependency additions (patch)
├── 008-security-docs.patch             # Security documentation (patch)
├── 009-readme-enhancements.patch       # README improvements (patch)
└── tests/                              # Test files for changesets
    ├── test_safe_execution.py          # Tests for safe_eval and safe_exec
    └── README.md                       # Testing instructions
```

---

## Changesets Overview

### Tier 1: Immediate Migration (Weeks 1-2)

#### Changeset 001: CI Workflow
**File**: `001-ci-workflow.yml`  
**Target**: `.github/workflows/ci.yml`  
**Description**: Comprehensive CI pipeline with build, test, and integration stages.  
**Dependencies**: None  
**Risk**: Low (drop-in addition)  
**Validation**: Push to test branch, verify workflow passes

**Apply**:
```bash
cp CHANGESETS/001-ci-workflow.yml .github/workflows/ci.yml
git add .github/workflows/ci.yml
git commit -m "ci: Add comprehensive CI pipeline"
```

---

#### Changeset 002: Lint Workflow
**File**: `002-lint-workflow.yml`  
**Target**: `.github/workflows/lint.yml`  
**Description**: Code quality enforcement (ruff, black, mypy).  
**Dependencies**: None  
**Risk**: Low (drop-in addition)  
**Validation**: Push to test branch, verify workflow passes

**Apply**:
```bash
cp CHANGESETS/002-lint-workflow.yml .github/workflows/lint.yml
git add .github/workflows/lint.yml
git commit -m "ci: Add lint workflow for code quality"
```

---

#### Changeset 003: Secret Scan Workflow
**File**: `003-secret-scan-workflow.yml`  
**Target**: `.github/workflows/secret-scan.yml`  
**Description**: Security scanning for hardcoded secrets.  
**Dependencies**: None  
**Risk**: Low (drop-in addition)  
**Validation**: Push to test branch, verify workflow passes

**Apply**:
```bash
cp CHANGESETS/003-secret-scan-workflow.yml .github/workflows/secret-scan.yml
git add .github/workflows/secret-scan.yml
git commit -m "security: Add secret scanning workflow"
```

---

#### Changeset 004: Safe Expression Evaluator
**File**: `004-safe-eval.py`  
**Target**: `src/cuga/backend/tools_env/code_sandbox/safe_eval.py`  
**Description**: AST-based safe expression evaluator (replaces eval()).  
**Dependencies**: None (uses stdlib ast, math modules)  
**Risk**: Medium (requires callsite updates)  
**Validation**: Run tests (see CHANGESETS/tests/)

**Apply**:
```bash
cp CHANGESETS/004-safe-eval.py src/cuga/backend/tools_env/code_sandbox/safe_eval.py
# Update callsites (see Changeset 007)
git add src/cuga/backend/tools_env/code_sandbox/safe_eval.py
git commit -m "security: Add safe expression evaluator"
```

**Callsite Updates Required** (see detailed patch in Changeset 007):
- `calculator_tool.py`: Replace `eval()` with `safe_eval_expression()`
- Any other modules using `eval()` for arithmetic

---

#### Changeset 005: Safe Code Executor
**File**: `005-safe-exec.py`  
**Target**: `src/cuga/backend/tools_env/code_sandbox/safe_exec.py`  
**Description**: Sandboxed code executor (replaces exec()).  
**Dependencies**: None (uses stdlib)  
**Risk**: Medium (requires callsite updates)  
**Validation**: Run tests (see CHANGESETS/tests/)

**Apply**:
```bash
cp CHANGESETS/005-safe-exec.py src/cuga/backend/tools_env/code_sandbox/safe_exec.py
# Update callsites (see Changeset 007)
git add src/cuga/backend/tools_env/code_sandbox/safe_exec.py
git commit -m "security: Add safe code executor"
```

**Callsite Updates Required** (see detailed patch in Changeset 007):
- `sandbox.py`: Replace `exec()` with `SafeCodeExecutor.execute()`
- `cuga_agent_base.py`: Replace `exec()` with `SafeCodeExecutor.execute()`

---

#### Changeset 006: Test Coverage Configuration
**File**: `006-coveragerc`  
**Target**: `.coveragerc`  
**Description**: Test coverage configuration for pytest-cov.  
**Dependencies**: Requires `pytest-cov` in dev dependencies  
**Risk**: Low (testing infrastructure)  
**Validation**: Run `pytest --cov` to verify coverage report generation

**Apply**:
```bash
cp CHANGESETS/006-coveragerc .coveragerc
git add .coveragerc
git commit -m "test: Add coverage configuration"
```

---

### Tier 2: High Priority (Weeks 3-4)

#### Changeset 007: Dependency Additions (Patch)
**File**: `007-pyproject-deps.patch`  
**Target**: `pyproject.toml`  
**Description**: Add dependencies for configuration, LLM abstraction, and testing.  
**Dependencies**: None  
**Risk**: Medium (dependency changes may affect lock file)  
**Validation**: Run `uv lock` and verify tests pass

**Additions**:
- `hydra-core>=1.3.2` (configuration management)
- `jsonschema>=4.0.0` (schema validation)
- `litellm>=1.51.5` (LLM abstraction)
- `packaging>=23.2` (version utilities)
- `pydantic>=2.9.0` (data validation)
- `agent-lifecycle-toolkit` (agent orchestration)
- `tenacity>=8.2.0` (retry logic)
- `respx>=0.21.1` (HTTP mocking, dev dependency)
- `mypy>=1.13.0` (static type checking, dev dependency)

**Optional Dependencies** (vector stores):
```toml
[project.optional-dependencies]
vector-faiss = ["faiss-cpu>=1.7.4"]
vector-chroma = ["chromadb>=0.5"]
vector-qdrant = ["qdrant-client>=1.8"]
groq = ["langchain-groq>=0.3.8"]
```

**Apply**:
```bash
git apply CHANGESETS/007-pyproject-deps.patch
uv lock
git add pyproject.toml uv.lock
git commit -m "deps: Add configuration, LLM, and testing dependencies"
```

---

#### Changeset 008: Security Documentation (Patch)
**File**: `008-security-docs.patch`  
**Target**: `SECURITY.md`, `docs/security/`  
**Description**: Comprehensive security documentation.  
**Dependencies**: None  
**Risk**: Low (documentation only)  
**Validation**: Verify markdown renders correctly, no broken links

**Apply**:
```bash
git apply CHANGESETS/008-security-docs.patch
git add SECURITY.md docs/security/
git commit -m "docs: Add comprehensive security documentation"
```

---

#### Changeset 009: README Enhancements (Patch)
**File**: `009-readme-enhancements.patch`  
**Target**: `README.md`  
**Description**: Improve README with configuration table, security notice, architecture summary.  
**Dependencies**: None  
**Risk**: Low (documentation only)  
**Validation**: Verify markdown renders correctly

**Apply**:
```bash
git apply CHANGESETS/009-readme-enhancements.patch
git add README.md
git commit -m "docs: Enhance README with configuration and security sections"
```

---

## Application Order

**Recommended sequence** (can be applied independently, but this order minimizes conflicts):

1. **Changeset 001, 002, 003** (CI workflows): Apply first to enable quality gates
2. **Changeset 006** (coverage config): Apply before running tests
3. **Changeset 007** (dependencies): Apply before code changes that need new deps
4. **Changeset 004, 005** (safe execution): Apply together with callsite updates
5. **Changeset 008, 009** (documentation): Apply anytime

---

## Testing Strategy

### Before Applying Any Changeset
```bash
# Baseline tests
make test
make lint
git status  # Ensure clean working tree
```

### After Applying CI Workflows (001, 002, 003)
```bash
# Push to test branch
git checkout -b test/ci-workflows
git push origin test/ci-workflows
# Verify workflows pass in GitHub Actions
```

### After Applying Safe Execution (004, 005)
```bash
# Run safe execution tests
cp CHANGESETS/tests/test_safe_execution.py tests/unit/backend/tools_env/code_sandbox/
pytest tests/unit/backend/tools_env/code_sandbox/test_safe_execution.py -v

# Verify no unsafe eval/exec calls remain
rg "eval\(" src/ --type py | grep -v "safe_eval\|# eval OK"
rg "exec\(" src/ --type py | grep -v "safe_exec\|# exec OK"

# Run full test suite
make test
```

### After Applying Dependencies (007)
```bash
uv lock
uv pip install -e ".[dev]"
make test
```

### After Applying Documentation (008, 009)
```bash
# Verify markdown renders
markdown-link-check README.md SECURITY.md docs/security/*.md
markdownlint README.md SECURITY.md docs/security/*.md
```

---

## Rollback Instructions

### Per-Changeset Rollback
```bash
# Example: Rollback Changeset 001
git checkout HEAD~1 -- .github/workflows/ci.yml
git restore --staged .github/workflows/ci.yml
# Or if committed:
git revert <commit-sha>
```

### Global Rollback (Reset to Pre-Migration State)
```bash
git log --oneline --graph --decorate -20  # Find last commit before migration
git reset --hard <commit-sha>
git clean -fdx
make install && make test
```

---

## Verification Checklist

**After applying all Tier 1 changesets**:
- [ ] All CI workflows pass (001, 002, 003)
- [ ] Test coverage report generated (006)
- [ ] Safe execution tests pass (004, 005 + tests)
- [ ] No unsafe eval/exec calls in codebase
- [ ] All existing tests pass
- [ ] Documentation renders correctly (008, 009)
- [ ] Dependencies install cleanly (007)

---

## Creating Patches from Changesets

**For contributors**: If you need to create patch files for changesets that modify existing files:

```bash
# Example: Create patch for pyproject.toml changes
cd repos/upstream
git add pyproject.toml  # Stage your changes
git diff --cached pyproject.toml > /Users/taylordean/CUGAr-REVIEW/CHANGESETS/007-pyproject-deps.patch

# Example: Create patch for README changes
git diff --cached README.md > /Users/taylordean/CUGAr-REVIEW/CHANGESETS/009-readme-enhancements.patch
```

---

## Support

**Questions or issues?**
- Review `ANALYSIS_UPSTREAM_vs_DOWNSTREAM.md` for context
- Review `REPO_ALIGNMENT_PLAN.md` for overall strategy
- Review `SNIPPET_HIERARCHY_TO_MIGRATE.md` for prioritization rationale
- Open issue in CUGAr-REVIEW repository

---

## Emergency Rollback Procedures

If a changeset causes issues in production or breaks builds, use these procedures to quickly restore functionality.

### Rollback Strategy Overview

**General Approach**:
1. Identify problematic changeset
2. Revert specific commit (preserves subsequent commits)
3. Verify tests pass
4. Push revert immediately
5. Investigate root cause
6. Reapply with fix when ready

**Do NOT**:
- ❌ Force push to main branch
- ❌ Delete commits (breaks history)
- ❌ Edit commits directly (use revert)

---

### If CI Workflows Break Builds

**Symptoms**:
- All PRs fail CI checks
- Workflow syntax errors
- Missing secrets or variables

**Quick Fix**:
```bash
# Find the offending commit
git log --oneline .github/workflows/ | head -5

# Revert the workflow commit
git revert <commit-sha>
git push origin main

# GitHub Actions will immediately use previous workflow version
```

**Permanent Fix**:
```bash
# Fix workflow locally
vim .github/workflows/ci.yml

# Test with act (GitHub Actions local runner)
act -j build

# Commit fix
git add .github/workflows/ci.yml
git commit -m "fix(ci): Correct workflow syntax error"
git push origin main
```

**Prevention**:
- Test workflows with `act` before pushing
- Use workflow_dispatch for manual testing
- Keep workflows simple initially

---

### If safe_eval.py Causes Runtime Errors

**Symptoms**:
- Arithmetic operations fail
- Unexpected "UnsafeOperationError"
- Agent cannot execute calculations

**Temporary Hotfix** (use eval with warning):
```python
# In affected module (e.g., calculator_tool.py)
try:
    from cuga.backend.tools_env.code_sandbox.safe_eval import safe_eval_expression
    EVAL_FUNCTION = safe_eval_expression
except (ImportError, Exception) as e:
    import warnings
    warnings.warn(f"Falling back to unsafe eval(): {e}")
    EVAL_FUNCTION = eval

# Use EVAL_FUNCTION instead of direct safe_eval_expression() calls
result = EVAL_FUNCTION(expression)
```

**Revert Changeset**:
```bash
# Find safe_eval commit
git log --oneline src/cuga/backend/tools_env/code_sandbox/safe_eval.py

# Revert the changeset
git revert <commit-sha>
git push origin main
```

**Investigate and Fix**:
```bash
# Reproduce error locally
python -c "from cuga.backend.tools_env.code_sandbox.safe_eval import safe_eval_expression; print(safe_eval_expression('2+2'))"

# Check test coverage
pytest tests/unit/code_sandbox/test_safe_eval.py -v

# Add missing test case for failure scenario
vim tests/unit/code_sandbox/test_safe_eval.py

# Fix safe_eval.py
vim src/cuga/backend/tools_env/code_sandbox/safe_eval.py

# Verify fix
pytest tests/unit/code_sandbox/test_safe_eval.py

# Reapply with fix
git add src/cuga/backend/tools_env/code_sandbox/safe_eval.py tests/
git commit -m "fix(security): Handle edge case in safe_eval"
git push origin main
```

---

### If Dependencies Break Installation

**Symptoms**:
- `uv pip install -e .` fails
- ImportError for new packages
- Version conflicts

**Quick Fix** (pin to last working version):
```bash
# Revert pyproject.toml changes
git log --oneline pyproject.toml | head -3
git revert <commit-sha>

# Reinstall with previous dependencies
uv pip install -e .

# Verify installation
python -c "import cuga; print(cuga.__version__)"

git push origin main
```

**Investigate Dependency Conflict**:
```bash
# Show dependency tree
uv pip tree

# Check for conflicts
uv pip check

# Pin problematic package
vim pyproject.toml
# Change: litellm>=1.51.5
# To: litellm>=1.51.5,<1.52.0

# Test installation in clean environment
uv venv test-env
source test-env/bin/activate
uv pip install -e .
pytest tests/
deactivate
rm -rf test-env

# Commit fix
git add pyproject.toml
git commit -m "fix(deps): Pin litellm to avoid breaking changes"
git push origin main
```

---

### If Tests Fail After Migration

**Symptoms**:
- Test suite fails with new errors
- Coverage drops significantly
- Integration tests timeout

**Identify Failing Tests**:
```bash
# Run tests with verbose output
pytest tests/ -v --tb=short

# Identify changed files
git diff HEAD~1 --name-only
```

**Selective Rollback**:
```bash
# Revert only problematic file
git checkout HEAD~1 -- src/cuga/backend/problematic_module.py
git add src/cuga/backend/problematic_module.py
git commit -m "fix: Revert problematic changes to module"

# Keep other changes from changeset
git push origin main
```

**Fix Forward**:
```bash
# Add skip marker for failing tests (temporary)
pytest.mark.skip(reason="Known issue, fix in progress")

# Or mark as xfail (expected failure)
pytest.mark.xfail(reason="Integration with new module pending")

# Commit with skip markers
git add tests/
git commit -m "test: Mark failing tests as skip pending fix"
git push origin main

# Fix tests properly in follow-up PR
```

---

### If Performance Regresses

**Symptoms**:
- Request latency increases >20%
- Memory usage spikes
- Timeouts in production

**Quick Mitigation**:
```bash
# Add performance escape hatch
# In config or environment variable
export CUGA_USE_LEGACY_EXECUTOR=true

# Code checks this flag:
if os.getenv("CUGA_USE_LEGACY_EXECUTOR") == "true":
    executor = LegacyExecutor()
else:
    executor = NewSafeExecutor()  # slower but safer
```

**Benchmark and Compare**:
```bash
# Run benchmarks before/after
pytest tests/benchmarks/ --benchmark-only

# Compare results
pytest-benchmark compare

# Identify slow function
python -m cProfile -s cumtime src/cuga/backend/tools_env/code_sandbox/safe_exec.py
```

**Optimize or Revert**:
- If fixable: Optimize hot path, add caching
- If not fixable: Revert and document performance trade-off

---

### Communication During Rollback

**Internal Team**:
1. Post in Slack/Teams: "Rolling back changeset XXX due to [issue]"
2. Create incident ticket with details
3. ETA for permanent fix

**External Users** (if applicable):
1. Post GitHub issue: "Known issue with v0.2.X"
2. Recommend downgrade: `pip install cuga-agent==0.2.Y`
3. Announce fix timeline

**Post-Mortem**:
1. Document what went wrong
2. Add test coverage for failure scenario
3. Update changeset validation checklist
4. Share learnings with team

---

### Rollback Checklist

**Before Rollback**:
- [ ] Verify issue is caused by recent changeset (not pre-existing)
- [ ] Check if hotfix is faster than rollback
- [ ] Notify team of pending rollback
- [ ] Create incident ticket

**During Rollback**:
- [ ] Use `git revert` (not force push)
- [ ] Run full test suite after revert
- [ ] Verify CI passes
- [ ] Deploy to staging first if possible
- [ ] Monitor metrics after rollback

**After Rollback**:
- [ ] Document root cause
- [ ] Add regression test
- [ ] Plan permanent fix
- [ ] Update changeset documentation
- [ ] Communicate resolution to team

---

**Last Updated**: January 13, 2026  
**Maintainer**: Taylor Dean  
**Repository**: https://github.com/TylrDn/CUGAr-REVIEW
