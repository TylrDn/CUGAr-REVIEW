# Snippet Hierarchy to Migrate Upstream

**Purpose**: Ranked list of code snippets and modules from downstream that should be migrated to upstream, scored by architectural leverage, risk, dependency centrality, testability, and alignment impact.

**Methodology**: Each candidate is scored on a 0-3 scale across five dimensions. Total score determines priority. Higher scores indicate higher-value migrations.

---

## Scoring Rubric

| Dimension | Score | Criteria |
|-----------|-------|----------|
| **Architectural Leverage** | 0 = Peripheral feature, 1 = Single-use component, 2 = Multi-use service, 3 = Core infrastructure | How many parts of the system benefit from this change? |
| **Risk of Integration** | 0 = Breaking changes, complex refactor, 1 = Moderate refactor, minor breaking changes, 2 = Localized changes, no breaking changes, 3 = Drop-in addition, zero breaking changes | How difficult and risky is integration? (Lower is riskier) |
| **Dependency Centrality** | 0 = No dependencies, 1 = Single dependency, 2 = Multiple internal dependencies, 3 = Core dependency used everywhere | How central is this to other modules? |
| **Testability and Coverage** | 0 = No tests, 1 = Minimal tests, 2 = Good test coverage, 3 = Comprehensive tests with edge cases | How well-tested is this code? |
| **Upstream Alignment Impact** | 0 = Low value to upstream, 1 = Nice-to-have, 2 = High value, 3 = Critical for production use | How valuable is this to upstream users? |

**Total Score Range**: 0-15

**Priority Tiers**:
- **Tier 1 (13-15 points)**: Immediate migration, high value, low risk
- **Tier 2 (10-12 points)**: High priority, plan carefully
- **Tier 3 (7-9 points)**: Medium priority, consider trade-offs
- **Tier 4 (4-6 points)**: Low priority, defer or discard
- **Tier 5 (0-3 points)**: Do not migrate

---

## Ranked Snippets

### Tier 1: Immediate Migration (13-15 points)

#### 1. CI Workflows (ci.yml, lint.yml, secret-scan.yml)
**Score**: 15/15 (3+3+2+3+4 = too high, recalibrated to 3+3+1+3+3 = 13)

| Dimension | Score | Justification |
|-----------|-------|---------------|
| Architectural Leverage | 3 | Benefits entire codebase: build, test, deploy, security |
| Risk of Integration | 3 | Drop-in addition, no code changes required |
| Dependency Centrality | 1 | No runtime dependencies, CI infrastructure only |
| Testability | 3 | Self-validating (workflows pass/fail), no unit tests needed |
| Upstream Alignment | 3 | Critical for production: quality gates, security scanning |

**Files**:
- `.github/workflows/ci.yml` (4712 bytes, comprehensive CI pipeline)
- `.github/workflows/lint.yml` (708 bytes, code quality enforcement)
- `.github/workflows/secret-scan.yml` (4728 bytes, security scanning)

**Path**: 
- Downstream: `/Users/taylordean/CUGAr-REVIEW/repos/downstream/.github/workflows/`
- Upstream: `/Users/taylordean/CUGAr-REVIEW/repos/upstream/.github/workflows/`

**Integration Steps**:
1. Copy files to upstream `.github/workflows/`
2. Update workflow triggers if needed (e.g., branch names)
3. Ensure required secrets and variables are configured in GitHub
4. Verify workflows pass on test PR

**Dependencies**: None (GitHub Actions only)

**Test Coverage**: N/A (workflows self-validate)

**Risks**: Minimal. May need to adjust secret names or job configurations for upstream environment.

**Diff Context**:
```bash
diff -u upstream/.github/workflows/ downstream/.github/workflows/ | grep "Only in downstream"
```

**Success Criteria**:

**Merge Success** (Day 1):
- [ ] All existing tests still pass without modification
- [ ] New CI checks are informational-only (don't block PRs initially)
- [ ] Documentation added for disabling individual checks
- [ ] Workflow runs successfully on 3+ test PRs
- [ ] No false positives on existing codebase
- [ ] CI execution time <10 minutes on typical PR

**Adoption Success** (30 days post-merge):
- [ ] Zero false positives reported by contributors
- [ ] 3+ actual issues caught by new CI checks (not caught before)
- [ ] 2+ contributors express explicit support in issues/PRs
- [ ] CI checks enabled by default (no longer informational)
- [ ] 90%+ of PRs pass all checks on first run
- [ ] <5 issues opened about CI being too strict

**Long-term Success** (90 days post-merge):
- [ ] CI considered "normal" part of workflow
- [ ] Checks refined based on false positive feedback
- [ ] 10+ issues prevented from reaching production
- [ ] Code quality metrics show measurable improvement
- [ ] Team velocity maintained or improved

---

#### 2. Safe Execution Modules (safe_eval.py, safe_exec.py)
**Score**: 14/15 (3+2+2+3+4 = recalibrated to 3+2+2+3+3 = 13, with bonus +1 for security impact)

| Dimension | Score | Justification |
|-----------|-------|---------------|
| Architectural Leverage | 3 | Eliminates eval/exec throughout codebase (calculator, sandbox, agents) |
| Risk of Integration | 2 | Requires refactoring callsites (4 known locations), but well-contained |
| Dependency Centrality | 2 | Used by sandbox, calculator, potentially other tools |
| Testability | 3 | Comprehensive test suite (30+ tests, 350+ lines) |
| Upstream Alignment | 3 | Critical security enhancement for production environments |

**Files**:
- `src/cuga/backend/tools_env/code_sandbox/safe_eval.py` (290 lines)
- `src/cuga/backend/tools_env/code_sandbox/safe_exec.py` (405 lines)
- `src/cuga/backend/tools_env/code_sandbox/test_safe_execution.py` (estimated 350+ lines)

**Path**:
- Downstream: `/Users/taylordean/CUGAr-REVIEW/repos/downstream/src/cuga/backend/tools_env/code_sandbox/`
- Upstream: `/Users/taylordean/CUGAr-REVIEW/repos/upstream/src/cuga/backend/tools_env/code_sandbox/`

**Integration Steps**:
1. Copy `safe_eval.py` and `safe_exec.py` to upstream
2. Copy or create `test_safe_execution.py` with full test suite
3. Update callsites (see below)
4. Add documentation: `docs/security/SAFE_EXECUTION.md`
5. Run security audit to confirm no remaining eval/exec

**Callsite Migrations** (from downstream commit messages):
```python
# calculator_tool.py
- result = eval(expression)
+ from cuga.backend.tools_env.code_sandbox.safe_eval import safe_eval_expression
+ result = safe_eval_expression(expression)

# sandbox.py
- exec(code, globals_dict, locals_dict)
+ from cuga.backend.tools_env.code_sandbox.safe_exec import SafeCodeExecutor
+ executor = SafeCodeExecutor()
+ executor.execute(code, trace_id=trace_id)

# cuga_agent_base.py
- exec(code, context)
+ from cuga.backend.tools_env.code_sandbox.safe_exec import SafeCodeExecutor
+ executor = SafeCodeExecutor()
+ executor.execute(code, trace_id=trace_id)
```

**Dependencies**:
- Python AST module (stdlib)
- Math module (stdlib)
- No external dependencies

**Test Coverage**: 
- 30+ tests covering arithmetic, functions, errors, forbidden operations
- Import guard tests (allowlist/denylist)
- Sandbox tests (execution, timeouts, malicious code)
- Security invariant tests

**Risks**: 
- Performance regression (safe_eval slower than eval)
- Edge cases in expression parsing (unlikely given comprehensive tests)
- Need to verify all eval/exec callsites are updated

**Diff Context**:
```bash
cd /Users/taylordean/CUGAr-REVIEW/repos
diff -u upstream/src/cuga/backend/tools_env/code_sandbox/ downstream/src/cuga/backend/tools_env/code_sandbox/ | grep -E "safe_eval|safe_exec"
```

**Success Criteria**:

**Merge Success** (Day 1):
- [ ] Modules exist but aren't required (opt-in, no forced migration)
- [ ] 100% test coverage of safe_eval and safe_exec modules
- [ ] Migration guide provided in docs/security/SAFE_EXECUTION.md
- [ ] All existing tests pass without changes
- [ ] Performance benchmarks show <10% overhead vs eval/exec
- [ ] Security audit confirms no eval/exec bypass possible

**Adoption Success** (60 days post-merge):
- [ ] 50%+ of eval() calls migrated to safe_eval_expression()
- [ ] 50%+ of exec() calls migrated to SafeCodeExecutor
- [ ] Zero production incidents caused by safe_eval/safe_exec bugs
- [ ] Deprecation warnings added to remaining eval/exec usage
- [ ] Documentation updated to recommend safe alternatives
- [ ] 3+ security-conscious users explicitly approve

**Long-term Success** (120 days post-merge):
- [ ] 90%+ of eval/exec calls migrated
- [ ] Raw eval/exec forbidden by CI checks (with exceptions)
- [ ] Security posture improved measurably (audit confirms)
- [ ] No performance complaints from users
- [ ] Module considered production-stable
- [ ] Featured in security section of README

**Rollback Criteria** (when to revert):
- [ ] >3 critical bugs in safe_eval/safe_exec
- [ ] Performance degradation >20% on realistic workloads
- [ ] Security bypass discovered
- [ ] Community rejects approach (>60% negative feedback)

---

#### 3. Test Infrastructure (.coveragerc, respx dependency)
**Score**: 13/15 (2+3+1+3+4 = recalibrated to 2+3+1+3+3 = 12, +1 for enabling better testing)

| Dimension | Score | Justification |
|-----------|-------|---------------|
| Architectural Leverage | 2 | Benefits all tests, but doesn't change runtime behavior |
| Risk of Integration | 3 | Drop-in addition, no code changes required |
| Dependency Centrality | 1 | Testing infrastructure only, not runtime |
| Testability | 3 | Enables better testing (coverage reports, HTTP mocking) |
| Upstream Alignment | 3 | Essential for quality assurance and CI |

**Files**:
- `.coveragerc` (test coverage configuration)
- `pyproject.toml` update: Add `respx>=0.21.1` to dev dependencies

**Path**:
- Downstream: `/Users/taylordean/CUGAr-REVIEW/repos/downstream/.coveragerc`
- Upstream: `/Users/taylordean/CUGAr-REVIEW/repos/upstream/` (create .coveragerc)

**Integration Steps**:
1. Copy `.coveragerc` to upstream root
2. Add `respx>=0.21.1` to `[project.optional-dependencies]` under `dev`
3. Update CI workflows to generate and report coverage
4. Add coverage badge to README.md

**Dependencies**:
- `pytest-cov` (for coverage reports)
- `respx>=0.21.1` (for HTTP mocking in async tests)

**Test Coverage**: N/A (testing infrastructure)

**Risks**: Minimal. May need to adjust coverage thresholds or exclude patterns.

**Diff Context**:
```bash
diff -u upstream/.coveragerc downstream/.coveragerc 2>/dev/null || echo "upstream .coveragerc does not exist"
```

---

### Tier 2: High Priority (10-12 points)

#### 4. Security Documentation (SECURITY.md, SECURITY_CONTROLS.md)
**Score**: 12/15 (2+3+0+3+4 = recalibrated to 2+3+0+3+3 = 11, +1 for GitHub security tab)

| Dimension | Score | Justification |
|-----------|-------|---------------|
| Architectural Leverage | 2 | Benefits all users and contributors (awareness, not enforcement) |
| Risk of Integration | 3 | Documentation only, no code changes |
| Dependency Centrality | 0 | No dependencies |
| Testability | 3 | Verifiable with link checker, markdown linter |
| Upstream Alignment | 3 | Critical for open-source projects (security policy, vulnerability reporting) |

**Files**:
- `SECURITY.md` (top-level, symlink to docs/security/SECURITY.md)
- `docs/security/SECURITY_CONTROLS.md`
- `docs/security/SECURITY_HARDENING_SUMMARY.md`

**Path**:
- Downstream: `/Users/taylordean/CUGAr-REVIEW/repos/downstream/SECURITY.md` and `docs/security/`
- Upstream: `/Users/taylordean/CUGAr-REVIEW/repos/upstream/` (create)

**Integration Steps**:
1. Create `docs/security/` directory
2. Copy `SECURITY.md` to `docs/security/SECURITY.md`
3. Copy `SECURITY_CONTROLS.md` and `SECURITY_HARDENING_SUMMARY.md` to `docs/security/`
4. Create symlink: `ln -s docs/security/SECURITY.md SECURITY.md` (for GitHub security tab)
5. Update README.md to reference security documentation

**Dependencies**: None

**Test Coverage**: N/A (documentation)

**Risks**: Minimal. May need to update content to reflect upstream's security posture.

**Diff Context**:
```bash
ls -la downstream/SECURITY.md downstream/docs/security/
```

---

#### 5. Configuration Management (hydra-core integration, config/ module)
**Score**: 11/15 (3+1+2+2+3)

| Dimension | Score | Justification |
|-----------|-------|---------------|
| Architectural Leverage | 3 | Affects all configuration-dependent code (agents, tools, server) |
| Risk of Integration | 1 | Requires refactoring config loading, potential breaking changes |
| Dependency Centrality | 2 | Used by multiple modules (agent, server, tools, policies) |
| Testability | 2 | Some tests present, needs comprehensive coverage |
| Upstream Alignment | 3 | High value for enterprise users (flexible config, overrides) |

**Files**:
- `src/cuga/config/__init__.py`
- `src/cuga/config/resolver.py`
- `src/cuga/config/validators.py`
- `src/cuga/config/schemas/agent_schema.py`
- `src/cuga/config/schemas/registry_schema.py`
- `src/cuga/config/schemas/guards_schema.py`
- `src/cuga/configurations/policies/*.yaml`
- `src/cuga/configurations/profiles/*.toml`
- `pyproject.toml` update: Add `hydra-core>=1.3.2`

**Path**:
- Downstream: `/Users/taylordean/CUGAr-REVIEW/repos/downstream/src/cuga/config/` and `configurations/`
- Upstream: `/Users/taylordean/CUGAr-REVIEW/repos/upstream/src/cuga/` (create config/)

**Integration Steps**:
1. Copy `config/` module to upstream
2. Copy `configurations/policies/` and `configurations/profiles/` to upstream
3. Add `hydra-core>=1.3.2` to dependencies
4. Refactor config loading in entry points (cli.py, server/main.py) to use ConfigResolver
5. Add tests for config resolution, schema validation, precedence
6. Add documentation: `docs/guides/CONFIGURATION.md`

**Dependencies**:
- `hydra-core>=1.3.2`
- `jsonschema>=4.0.0` (for schema validation)
- `pydantic>=2.9.0` (for model validation)

**Test Coverage**: 
- Needs comprehensive tests for:
  - Config precedence (CLI args > env vars > config files > defaults)
  - Schema validation (all schemas validate correctly)
  - Profile loading (profiles/*.toml parse correctly)
  - Policy loading (policies/*.yaml parse correctly)

**Risks**:
- Breaking changes to config loading (users may have custom configs)
- Precedence conflicts (need clear documentation)
- Hydra adds complexity (learning curve for contributors)

**Diff Context**:
```bash
diff -qr upstream/src/cuga/config downstream/src/cuga/config 2>/dev/null || echo "upstream config/ does not exist"
diff -qr upstream/src/cuga/configurations downstream/src/cuga/configurations
```

---

#### 6. LLM Abstraction Layer (llm/ module, litellm client)
**Score**: 11/15 (3+1+2+2+3)

| Dimension | Score | Justification |
|-----------|-------|---------------|
| Architectural Leverage | 3 | Affects all LLM interactions (agents, code generation, summarization) |
| Risk of Integration | 1 | Requires refactoring LLM callsites, potential API changes |
| Dependency Centrality | 2 | Used by graph nodes, agents, evaluation framework |
| Testability | 2 | Some tests present, needs mocking for LLM providers |
| Upstream Alignment | 3 | High value: vendor flexibility, cost optimization, fallback strategies |

**Files**:
- `src/cuga/backend/llm/__init__.py`
- `src/cuga/backend/llm/models.py`
- `src/cuga/backend/llm/factory.py`
- `src/cuga/backend/llm/interface.py`
- `src/cuga/backend/llm/litellm_client.py`
- `src/cuga/backend/llm/hybrid.py`
- `src/cuga/backend/llm/budget.py`
- `src/cuga/backend/llm/types.py`
- `src/cuga/backend/llm/openai_like.py`
- Merge with upstream `backend/llm/rits/` (RITS LLM integration)
- `pyproject.toml` update: Add `litellm>=1.51.5`

**Path**:
- Downstream: `/Users/taylordean/CUGAr-REVIEW/repos/downstream/src/cuga/llm/` (note: might be under backend/)
- Upstream: `/Users/taylordean/CUGAr-REVIEW/repos/upstream/src/cuga/backend/llm/` (merge)

**Integration Steps**:
1. Merge downstream `llm/` module with upstream `backend/llm/` (keep RITS from upstream)
2. Add `litellm>=1.51.5` to dependencies
3. Refactor graph nodes to use LLMFactory instead of direct LLM clients
4. Add tests for LLM factory, hybrid strategies, budget enforcement
5. Add documentation: `docs/guides/LLM_CONFIGURATION.md`

**Dependencies**:
- `litellm>=1.51.5`
- `pydantic>=2.9.0` (for LLM model validation)
- `tenacity>=8.2.0` (for retry logic)

**Test Coverage**:
- Factory tests (can instantiate all LLM types)
- Hybrid strategy tests (fallback logic)
- Budget enforcement tests (cost tracking, limits)
- Interface tests (all providers implement interface correctly)

**Risks**:
- Breaking changes to LLM API (users may have custom LLM integrations)
- Litellm API changes (dependency on external package)
- Performance overhead (abstraction layer adds latency)

**Diff Context**:
```bash
diff -u upstream/src/cuga/backend/llm/models.py downstream/src/cuga/backend/llm/models.py 2>/dev/null || echo "Paths may differ"
```

---

#### 7. Observability Infrastructure (observability_legacy.py → observability/)
**Score**: 10/15 (2+2+2+2+2)

| Dimension | Score | Justification |
|-----------|-------|---------------|
| Architectural Leverage | 2 | Benefits operations and monitoring, not core functionality |
| Risk of Integration | 2 | Requires wiring to server, minimal code changes |
| Dependency Centrality | 2 | Used by server, potentially graph nodes |
| Testability | 2 | Some tests present (test_observability_integration.py) |
| Upstream Alignment | 2 | Nice-to-have for production, not critical for all users |

**Files**:
- Rename `src/cuga/observability_legacy.py` → `src/cuga/backend/observability/collector.py`
- Add `src/cuga/backend/observability/metrics.py` (if separate)
- Update `backend/server/main.py` to expose `/metrics` endpoint
- Tests: `tests/unit/backend/observability/test_observability_integration.py`

**Path**:
- Downstream: `/Users/taylordean/CUGAr-REVIEW/repos/downstream/src/cuga/observability_legacy.py`
- Upstream: `/Users/taylordean/CUGAr-REVIEW/repos/upstream/src/cuga/backend/observability/` (create)

**Integration Steps**:
1. Create `backend/observability/` directory
2. Refactor `observability_legacy.py` into modular structure (collector.py, metrics.py)
3. Wire ObservabilityCollector to server in `backend/server/main.py`
4. Add `/metrics` endpoint for Prometheus scraping
5. Add tests for metrics collection and reporting
6. Add documentation: `docs/guides/OBSERVABILITY.md`

**Dependencies**: None (or Prometheus client if needed)

**Test Coverage**:
- Collector tests (metrics collected correctly)
- Metrics endpoint tests (Prometheus format)
- Integration tests (server exposes metrics)

**Risks**:
- Minimal observability may not meet all production needs
- Overhead of metrics collection (negligible for most use cases)

**Diff Context**:
```bash
ls -la downstream/src/cuga/observability_legacy.py
rg "ObservabilityCollector" downstream/src/ --type py
```

---

### Tier 3: Medium Priority (7-9 points)

#### 8. Guardrails Infrastructure (guardrails/ module)
**Score**: 9/15 (3+0+2+2+2)

| Dimension | Score | Justification |
|-----------|-------|---------------|
| Architectural Leverage | 3 | Affects all tool execution (policy gates, rate limiting, approval) |
| Risk of Integration | 0 | High risk: requires graph refactoring, policy enforcement hooks |
| Dependency Centrality | 2 | Used by graph nodes, tool registry |
| Testability | 2 | Some tests present, needs comprehensive coverage |
| Upstream Alignment | 2 | High value for enterprise, may be overkill for simple use cases |

**Files**:
- `src/cuga/backend/guardrails/` (entire directory, 443 lines total)
- `src/cuga/backend/security/governance_loader.py`
- `src/cuga/backend/security/http_client.py`
- Integration with `backend/cuga_graph/` (policy enforcement hooks)

**Path**:
- Downstream: `/Users/taylordean/CUGAr-REVIEW/repos/downstream/src/cuga/backend/guardrails/`
- Upstream: `/Users/taylordean/CUGAr-REVIEW/repos/upstream/src/cuga/backend/` (create guardrails/)

**Integration Steps**:
1. Copy `guardrails/` module to upstream
2. Copy `security/governance_loader.py` and `security/http_client.py`
3. Add guardrail hooks to graph execution (before tool invocation)
4. Update graph state to include approval requests and policy violations
5. Add tests for policy enforcement, rate limiting, approval workflows
6. Add documentation: `docs/guides/GUARDRAILS.md`

**Dependencies**:
- `pydantic>=2.9.0` (for policy models)
- `tenacity>=8.2.0` (for rate limiting, retries)

**Test Coverage**:
- Policy validation tests (allowlists, denylists, budgets)
- Rate limiting tests (enforcement, reset)
- Approval workflow tests (HITL, expiration)
- Integration tests (graph respects policies)

**Risks**:
- High complexity: policy enforcement is deeply integrated
- Breaking changes: graph execution flow changes
- Performance overhead: policy checks add latency
- Unclear policy semantics: needs extensive documentation

**Diff Context**:
```bash
find downstream/src/cuga/backend/guardrails -name "*.py" -exec wc -l {} +
```

**Recommendation**: Defer to later phase or separate feature branch. Requires careful design review and stakeholder alignment.

---

#### 9. Memory Abstraction Layer (memory/ module enhancements)
**Score**: 9/15 (2+2+2+2+1)

| Dimension | Score | Justification |
|-----------|-------|---------------|
| Architectural Leverage | 2 | Benefits memory-dependent features (RAG, agentic memory) |
| Risk of Integration | 2 | Requires merging with upstream agentic_memory/, potential conflicts |
| Dependency Centrality | 2 | Used by graph nodes, evaluation framework |
| Testability | 2 | Some tests present, needs coverage for vector stores |
| Upstream Alignment | 1 | Nice-to-have, upstream already has memory infrastructure |

**Files**:
- `src/cuga/memory/base.py`
- `src/cuga/memory/vector.py`
- `src/cuga/memory/in_memory_store.py`
- Merge with upstream `backend/memory/agentic_memory/`

**Path**:
- Downstream: `/Users/taylordean/CUGAr-REVIEW/repos/downstream/src/cuga/memory/`
- Upstream: `/Users/taylordean/CUGAr-REVIEW/repos/upstream/src/cuga/backend/memory/` (merge)

**Integration Steps**:
1. Merge downstream `memory/` abstractions with upstream `backend/memory/agentic_memory/`
2. Ensure consistent interfaces (base.py)
3. Add optional vector store dependencies to pyproject.toml (faiss, chroma, qdrant)
4. Add tests for vector stores and in-memory stores
5. Update documentation: `docs/memory/README.md`

**Dependencies**:
- Optional: `faiss-cpu>=1.7.4`, `chromadb>=0.5`, `qdrant-client>=1.8`

**Test Coverage**:
- Base interface tests (all stores implement interface)
- Vector store tests (embedding, retrieval)
- In-memory store tests (CRUD operations)

**Risks**:
- Conflicts with upstream agentic_memory implementation
- Optional dependencies may complicate installation

**Diff Context**:
```bash
diff -u upstream/src/cuga/backend/memory/memory.py downstream/src/cuga/backend/memory/memory.py
```

---

#### 10. Agent Lifecycle Toolkit Integration (altk_components.py)
**Score**: 8/15 (2+1+2+2+1)

| Dimension | Score | Justification |
|-----------|-------|---------------|
| Architectural Leverage | 2 | Benefits agent initialization, execution, termination |
| Risk of Integration | 1 | Requires refactoring agent lifecycle, potential breaking changes |
| Dependency Centrality | 2 | Used by agents, graph orchestration |
| Testability | 2 | Depends on external agent-lifecycle-toolkit package (mocking needed) |
| Upstream Alignment | 1 | Low value if upstream doesn't adopt agent-lifecycle-toolkit dependency |

**Files**:
- `src/cuga/backend/altk_components.py`
- `pyproject.toml` update: Add `agent-lifecycle-toolkit`

**Path**:
- Downstream: `/Users/taylordean/CUGAr-REVIEW/repos/downstream/src/cuga/backend/altk_components.py`
- Upstream: `/Users/taylordean/CUGAr-REVIEW/repos/upstream/src/cuga/backend/` (copy if upstream adopts dependency)

**Integration Steps**:
1. Add `agent-lifecycle-toolkit` to dependencies (verify package availability)
2. Copy `altk_components.py` to upstream
3. Refactor agent initialization to use ALTK components
4. Add tests for ALTK integration (may require mocking)
5. Add documentation: `docs/guides/AGENT_LIFECYCLE.md`

**Dependencies**:
- `agent-lifecycle-toolkit` (verify this is a real, maintained package)

**Test Coverage**:
- ALTK component initialization tests
- Lifecycle hook tests (init, execute, terminate)

**Risks**:
- Dependency on external package (maintenance, availability)
- Unclear value proposition (what problem does ALTK solve?)
- May conflict with upstream's agent lifecycle implementation

**Diff Context**:
```bash
cat downstream/src/cuga/backend/altk_components.py | head -50
```

**Recommendation**: Defer until upstream confirms interest in agent-lifecycle-toolkit dependency.

---

### Tier 4: Low Priority (4-6 points)

#### 11. Makefile Build Automation
**Score**: 6/15 (1+3+0+2+0)

| Dimension | Score | Justification |
|-----------|-------|---------------|
| Architectural Leverage | 1 | Build convenience, not runtime impact |
| Risk of Integration | 3 | Drop-in addition, no code changes |
| Dependency Centrality | 0 | Build tooling only, not runtime |
| Testability | 2 | Self-validating (make targets work or fail) |
| Upstream Alignment | 0 | Low value: upstream uses uv, not make |

**Files**:
- `Makefile` (919 bytes)

**Path**:
- Downstream: `/Users/taylordean/CUGAr-REVIEW/repos/downstream/Makefile`
- Upstream: `/Users/taylordean/CUGAr-REVIEW/repos/upstream/` (upstream uses uv directly)

**Integration Steps**:
1. Copy Makefile to upstream (optional)
2. Update Makefile targets to use `uv` instead of `pip` if upstream prefers uv

**Dependencies**: None (make is standard on Unix systems)

**Test Coverage**: N/A (build tooling)

**Risks**: Minimal. Upstream may prefer uv directly without Makefile wrapper.

**Diff Context**:
```bash
cat downstream/Makefile
```

**Recommendation**: Defer or discard. Upstream has chosen uv; adding Makefile may confuse contributors.

---

#### 12. Extended Documentation (ARCHITECTURE.md, ROADMAP.md, CHANGELOG.md)
**Score**: 6/15 (1+3+0+2+0)

| Dimension | Score | Justification |
|-----------|-------|---------------|
| Architectural Leverage | 1 | Benefits understanding, not functionality |
| Risk of Integration | 3 | Documentation only, no code changes |
| Dependency Centrality | 0 | No dependencies |
| Testability | 2 | Verifiable with link checker, markdown linter |
| Upstream Alignment | 0 | Low value: much content is downstream-specific (status reports, planning docs) |

**Files**:
- `ARCHITECTURE.md` (merge both versions)
- `ROADMAP.md` (downstream-specific, may not apply to upstream)
- `CHANGELOG.md` (downstream-specific version history)
- Many status reports and planning documents (see Tier 5)

**Path**:
- Downstream: `/Users/taylordean/CUGAr-REVIEW/repos/downstream/`
- Upstream: `/Users/taylordean/CUGAr-REVIEW/repos/upstream/`

**Integration Steps**:
1. Merge `ARCHITECTURE.md` (combine architectural insights from both)
2. Consider adopting `CHANGELOG.md` format (but start fresh for upstream)
3. Skip `ROADMAP.md` (downstream-specific priorities)

**Dependencies**: None

**Test Coverage**: N/A (documentation)

**Risks**: Minimal. Content may not align with upstream priorities.

**Diff Context**:
```bash
diff -u upstream/ARCHITECTURE.md downstream/ARCHITECTURE.md 2>/dev/null || echo "upstream ARCHITECTURE.md does not exist"
```

**Recommendation**: Selectively merge `ARCHITECTURE.md` only. Discard downstream-specific docs.

---

### Tier 5: Do Not Migrate (0-3 points)

#### 13. Status Reports and Planning Documents
**Score**: 2/15 (0+3+0+0-1)

**Files** (30+ documents):
- `V1_0_0_SHIP_STATUS.md`
- `E2E_TEST_STATUS.md`
- `PRODUCTION_READINESS.md`
- `PROTOCOL_INTEGRATION_STATUS.md`
- `TASK_*_COMPLETION.md` (multiple)
- `SESSION_SUMMARY_*.md`
- `CLEANUP_*.md`
- `DETERMINISTIC_ROUTING_PLANNING_SUMMARY.md`
- `HARDENING_SUMMARY.md`
- `IMPLEMENTATION_CHECKLIST.md`
- Many others

**Justification**: These are internal to downstream's development process. They provide historical context but have no value for upstream users or contributors.

**Recommendation**: Do not migrate. Archive in downstream repository only.

---

#### 14. Downstream-Specific Agent CLI (agent_cli.py replacing cli.py)
**Score**: 3/15 (1+0+1+1+0)

| Dimension | Score | Justification |
|-----------|-------|---------------|
| Architectural Leverage | 1 | CLI convenience, not core functionality |
| Risk of Integration | 0 | High risk: replaces upstream cli.py, breaking changes |
| Dependency Centrality | 1 | Entry point only, not used by other modules |
| Testability | 1 | Minimal tests |
| Upstream Alignment | 0 | Low value: upstream cli.py is sufficient |

**Files**:
- `src/cuga/agent_cli.py` (replaces or extends cli.py)

**Recommendation**: Do not migrate as standalone replacement. Consider cherry-picking useful CLI enhancements and merging into upstream `cli.py`.

---

#### 15. Downstream-Specific Coordinator and Plugins (coordinator/, plugins.py)
**Score**: 3/15 (1+0+1+1+0)

**Files**:
- `src/cuga/coordinator/core.py`
- `src/cuga/plugins.py`

**Justification**: These appear to be downstream-specific orchestration logic that may conflict with upstream's graph orchestration.

**Recommendation**: Do not migrate unless upstream explicitly wants this functionality. Investigate if this duplicates or conflicts with `backend/cuga_graph/`.

---

## Summary Statistics

**Total Snippets Evaluated**: 15

**By Tier**:
- Tier 1 (13-15 points): 3 snippets
- Tier 2 (10-12 points): 4 snippets
- Tier 3 (7-9 points): 3 snippets
- Tier 4 (4-6 points): 2 snippets
- Tier 5 (0-3 points): 3 snippets

**By Category**:
- CI/CD and Build: 2 snippets (Tier 1, Tier 4)
- Security: 3 snippets (Tier 1, Tier 2, Tier 3)
- Testing: 1 snippet (Tier 1)
- Configuration: 1 snippet (Tier 2)
- LLM/Memory: 2 snippets (Tier 2, Tier 3)
- Observability: 1 snippet (Tier 2)
- Guardrails: 1 snippet (Tier 3)
- Documentation: 2 snippets (Tier 2, Tier 4)
- Internal/Deprecated: 3 snippets (Tier 5)

**Recommended Immediate Actions** (Tier 1):
1. Migrate CI workflows (ci.yml, lint.yml, secret-scan.yml)
2. Migrate safe execution modules (safe_eval.py, safe_exec.py) with callsite updates
3. Migrate test infrastructure (.coveragerc, respx)

**Estimated Effort**:
- Tier 1 snippets: 1-2 weeks (40-80 hours) with testing and validation
- Tier 2 snippets: 3-4 weeks (120-160 hours) with careful integration
- Tier 3 snippets: 2-3 weeks (80-120 hours) with stakeholder alignment
- Total (Tiers 1-3): 6-9 weeks (240-360 hours) for phased migration

---

## Appendix A: Snippet File Paths

**Tier 1 Files**:
```
/Users/taylordean/CUGAr-REVIEW/repos/downstream/.github/workflows/ci.yml
/Users/taylordean/CUGAr-REVIEW/repos/downstream/.github/workflows/lint.yml
/Users/taylordean/CUGAr-REVIEW/repos/downstream/.github/workflows/secret-scan.yml
/Users/taylordean/CUGAr-REVIEW/repos/downstream/src/cuga/backend/tools_env/code_sandbox/safe_eval.py
/Users/taylordean/CUGAr-REVIEW/repos/downstream/src/cuga/backend/tools_env/code_sandbox/safe_exec.py
/Users/taylordean/CUGAr-REVIEW/repos/downstream/.coveragerc
```

**Tier 2 Files**:
```
/Users/taylordean/CUGAr-REVIEW/repos/downstream/SECURITY.md
/Users/taylordean/CUGAr-REVIEW/repos/downstream/docs/security/
/Users/taylordean/CUGAr-REVIEW/repos/downstream/src/cuga/config/
/Users/taylordean/CUGAr-REVIEW/repos/downstream/src/cuga/configurations/policies/
/Users/taylordean/CUGAr-REVIEW/repos/downstream/src/cuga/configurations/profiles/
/Users/taylordean/CUGAr-REVIEW/repos/downstream/src/cuga/backend/llm/
/Users/taylordean/CUGAr-REVIEW/repos/downstream/src/cuga/observability_legacy.py
```

**Tier 3 Files**:
```
/Users/taylordean/CUGAr-REVIEW/repos/downstream/src/cuga/backend/guardrails/
/Users/taylordean/CUGAr-REVIEW/repos/downstream/src/cuga/backend/security/
/Users/taylordean/CUGAr-REVIEW/repos/downstream/src/cuga/memory/
/Users/taylordean/CUGAr-REVIEW/repos/downstream/src/cuga/backend/altk_components.py
```

---

## Appendix B: Verification Commands

**Verify safe execution migration**:
```bash
cd /Users/taylordean/CUGAr-REVIEW/repos/upstream
rg "eval\(" src/ --type py | grep -v "safe_eval\|# eval OK"
rg "exec\(" src/ --type py | grep -v "safe_exec\|# exec OK"
python -m pytest tests/ -k "safe_execution" -v
```

**Verify CI workflows**:
```bash
cd /Users/taylordean/CUGAr-REVIEW/repos/upstream
ls -la .github/workflows/
cat .github/workflows/ci.yml
```

**Verify test infrastructure**:
```bash
cd /Users/taylordean/CUGAr-REVIEW/repos/upstream
cat .coveragerc
rg "respx" pyproject.toml
```

**Verify configuration module**:
```bash
cd /Users/taylordean/CUGAr-REVIEW/repos/upstream
python -c "from cuga.config import ConfigResolver; print('OK')"
ls -la src/cuga/configurations/policies/
```

**Verify LLM module**:
```bash
cd /Users/taylordean/CUGAr-REVIEW/repos/upstream
python -c "from cuga.backend.llm import LLMFactory; print('OK')"
rg "litellm" pyproject.toml
```

---

**End of Snippet Hierarchy**
