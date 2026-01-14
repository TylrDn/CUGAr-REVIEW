# Repository Alignment Plan

**Objective**: Align the CUGAr-REVIEW repository structure, documentation, and codebase to incorporate production-hardened features from downstream while maintaining upstream architectural patterns.

**Scope**: Directory layout, module boundaries, naming conventions, file placement, and documentation structure.

**Approach**: Staged migration with checkpoints, reversible steps, and clear acceptance criteria at each phase.

---

## 1. Current State Assessment

### 1.1 Structural Misalignments

**Entry Points**:
- Upstream uses `src/cuga/sdk.py` as primary SDK interface
- Downstream replaces with `src/cuga/agent_cli.py` and `src/cuga/backend/app.py`
- **Issue**: SDK consumers expecting `sdk.py` will face breaking changes

**Module Organization**:
- Downstream introduces parallel hierarchies: `llm/`, `memory/`, `config/`, `security/`, `tools/`, `coordinator/`
- Upstream embeds these within `backend/` or `sdk_core/`
- **Issue**: Unclear module boundaries and import paths

**Configuration**:
- Upstream has minimal configuration structure
- Downstream has extensive `configurations/policies/` and `configurations/profiles/`
- **Issue**: Configuration resolution precedence is undocumented

**Documentation**:
- Downstream has 30+ top-level documentation files
- Upstream has 3 top-level documentation files
- **Issue**: Documentation discovery is difficult; signal-to-noise ratio is low

### 1.2 Naming Conventions

**Current inconsistencies**:
- `cuga_lite_node.py` vs. `cuga_lite_graph.py` (singular vs. plural, node vs. graph terminology)
- `safe_eval.py` vs. `e2b_sandbox.py` (descriptor vs. brand name)
- `altk_components.py` (abbreviation) vs. `tool_approval_handler.py` (full words)
- `mcp_manager.py` vs. `mcp_integration.py` (manager vs. integration)

**Proposed convention**:
- Use descriptive nouns: `executor`, `handler`, `manager`, `adapter`, `client`
- Avoid abbreviations unless industry-standard (e.g., MCP, HTTP, LLM)
- Prefer `_node.py` suffix for graph nodes, `_graph.py` for graph definitions

---

## 1.3 Upstream Compatibility Matrix

This matrix shows which downstream enhancements are compatible with upstream v0.2.7 and identifies potential conflicts.

| Enhancement | Upstream Compatible | Conflicts | Resolution Strategy |
|-------------|---------------------|-----------|---------------------|
| **Infrastructure** | | | |
| CI Workflows (ci.yml, lint.yml, secret-scan.yml) | ✅ v0.2.7+ | None | Drop-in addition to .github/workflows/ |
| Test coverage config (.coveragerc) | ✅ v0.2.7+ | None | Drop-in addition to root |
| Pre-commit hooks | ✅ v0.2.7+ | None | Optional developer tool |
| **Security** | | | |
| safe_eval.py | ✅ v0.2.6+ | None | Additive module, no conflicts |
| safe_exec.py | ✅ v0.2.6+ | None | Additive module, no conflicts |
| SafeClient (http_client.py) | ✅ v0.2.7+ | None | Additive module, no conflicts |
| Guardrails framework | ⚠️ v0.2.7+ | Requires graph node hooks | Needs graph.py refactoring |
| **Configuration** | | | |
| hydra-core integration | ⚠️ v0.2.7+ | Conflicts with dynaconf | Choose one: keep dynaconf OR migrate to hydra |
| Config validators | ✅ v0.2.7+ | None | Additive, works with any config loader |
| **LLM** | | | |
| litellm integration | ⚠️ v0.2.7+ | Overlaps with backend/llm/rits/ | Merge carefully: litellm wraps RITS |
| LLM factory pattern | ✅ v0.2.7+ | None | Refactor existing LLM clients to use factory |
| Budget enforcement | ✅ v0.2.7+ | None | Additive feature |
| **Memory** | | | |
| Vector store abstraction | ⚠️ v0.2.7+ | Overlaps with existing memory/ | Merge: unify interfaces |
| Profile isolation | ✅ v0.2.7+ | None | Additive feature |
| **Observability** | | | |
| ObservabilityCollector | ✅ v0.2.7+ | None | Additive module |
| Metrics endpoint | ✅ v0.2.7+ | Requires server.py changes | Add /metrics route to FastAPI server |
| OTEL integration | ✅ v0.2.7+ | None | Optional dependency |
| **Documentation** | | | |
| SECURITY.md | ✅ v0.2.7+ | None | Standard GitHub file |
| ARCHITECTURE.md | ✅ v0.2.7+ | None | Documentation only |
| API documentation | ✅ v0.2.7+ | None | Documentation only |
| **Dependencies** | | | |
| agent-lifecycle-toolkit | ✅ v0.2.7+ | None | Optional dependency |
| respx (testing) | ✅ v0.2.7+ | None | Dev dependency |
| mypy | ✅ v0.2.7+ | May find type errors | Fix errors or add type: ignore |

### Conflict Resolution Priorities

**High Priority (Resolve First)**:
1. **hydra-core vs dynaconf**: Choose one configuration system
   - **Recommendation**: Keep upstream dynaconf (less breaking)
   - **Alternative**: Migrate to hydra if upstream agrees (provides better features)

2. **litellm vs RITS**: Unify LLM abstraction
   - **Recommendation**: Use litellm as wrapper around RITS
   - **Implementation**: `litellm.completion(model="rits/...")` can call RITS backend

**Medium Priority (Resolve During Integration)**:
3. **Guardrails graph hooks**: Add policy enforcement points
   - **Recommendation**: Add `before_tool_call` and `after_tool_call` hooks to graph nodes
   - **Implementation**: Non-breaking if hooks are optional

4. **Vector store unification**: Merge memory interfaces
   - **Recommendation**: Keep upstream base classes, add downstream implementations
   - **Implementation**: `VectorStoreBase` (upstream) + `FaissVectorStore`, `ChromaVectorStore` (downstream)

**Low Priority (Nice-to-Have)**:
5. **Documentation consolidation**: Reduce top-level clutter
   - **Recommendation**: Move detailed guides to docs/ subdirectories
   - **Timeline**: After functional code is merged

### Version Compatibility Testing

Before merging any enhancement, test against upstream v0.2.7:

```bash
# Clone fresh upstream
git clone https://github.com/cuga-project/cuga-agent.git test-upstream
cd test-upstream
git checkout v0.2.7

# Apply enhancement (example: safe_eval.py)
cp /path/to/downstream/safe_eval.py src/cuga/backend/tools_env/code_sandbox/

# Run upstream tests
uv pip install -e .
pytest tests/

# Verify no breakage
echo "Exit code: $?"
```

**Success Criteria**: All upstream tests pass (exit code 0)

---

## 2. Proposed Directory Layout

### 2.1 Unified Structure

```
cugar-agent/
├── src/
│   ├── cuga/
│   │   ├── __init__.py                      # Package entry point (from upstream)
│   │   ├── sdk.py                            # Public SDK interface (from upstream, preserved)
│   │   ├── cli.py                            # CLI interface (merge upstream + downstream agent_cli.py)
│   │   ├── config.py                         # Configuration loader (merge both)
│   │   ├── settings.toml                     # Default settings (from upstream)
│   │   │
│   │   ├── backend/
│   │   │   ├── server/
│   │   │   │   └── main.py                  # FastAPI server (merge both)
│   │   │   │
│   │   │   ├── cuga_graph/                  # Core orchestration graph
│   │   │   │   ├── graph.py                 # Graph definition (merge both)
│   │   │   │   ├── state/                   # State management
│   │   │   │   ├── nodes/                   # Graph nodes
│   │   │   │   │   ├── api/                 # API-related nodes
│   │   │   │   │   ├── cuga_lite/          # CugaLite nodes
│   │   │   │   │   └── human_in_the_loop/  # HITL nodes
│   │   │   │   ├── policy/                  # Policy enforcement (from upstream)
│   │   │   │   └── utils/                   # Graph utilities
│   │   │   │
│   │   │   ├── llm/                         # LLM clients and abstractions (from downstream)
│   │   │   │   ├── models.py
│   │   │   │   ├── factory.py
│   │   │   │   ├── interface.py
│   │   │   │   ├── litellm_client.py
│   │   │   │   ├── hybrid.py
│   │   │   │   ├── budget.py
│   │   │   │   └── rits/                    # RITS LLM integration (from upstream)
│   │   │   │
│   │   │   ├── memory/                      # Memory and vector stores (merge both)
│   │   │   │   ├── base.py
│   │   │   │   ├── vector.py
│   │   │   │   ├── in_memory_store.py
│   │   │   │   └── agentic_memory/          # Agentic memory system (from upstream)
│   │   │   │
│   │   │   ├── tools_env/                   # Tool execution environment
│   │   │   │   ├── registry/                # Tool registry and MCP integration
│   │   │   │   │   ├── mcp_manager/
│   │   │   │   │   └── tests/
│   │   │   │   └── code_sandbox/            # Code execution sandbox
│   │   │   │       ├── sandbox.py           # Sandbox orchestrator (merge both)
│   │   │   │       ├── safe_eval.py         # Safe expression evaluator (from downstream)
│   │   │   │       ├── safe_exec.py         # Safe code executor (from downstream)
│   │   │   │       └── e2b_sandbox.py       # E2B cloud sandbox (from upstream, optional)
│   │   │   │
│   │   │   ├── security/                    # Security and governance (from downstream)
│   │   │   │   ├── governance_loader.py
│   │   │   │   ├── http_client.py
│   │   │   │   └── guardrails/              # Guardrails implementation
│   │   │   │
│   │   │   └── observability/               # Observability and metrics (new, from downstream observability_legacy.py)
│   │   │       ├── collector.py
│   │   │       └── metrics.py
│   │   │
│   │   ├── config/                          # Configuration schemas and resolution (from downstream)
│   │   │   ├── __init__.py
│   │   │   ├── resolver.py
│   │   │   ├── validators.py
│   │   │   └── schemas/
│   │   │       ├── agent_schema.py
│   │   │       ├── registry_schema.py
│   │   │       └── guards_schema.py
│   │   │
│   │   ├── configurations/                  # Configuration files (merge both)
│   │   │   ├── policies/                    # Policy definitions (from downstream)
│   │   │   ├── profiles/                    # Agent profiles (from downstream)
│   │   │   ├── _shared/                     # Shared tool configurations (from downstream)
│   │   │   ├── instructions_manager.py
│   │   │   └── set_from_one_file.py
│   │   │
│   │   ├── sdk_core/                        # SDK core implementation (from upstream, preserved)
│   │   │
│   │   ├── evaluation/                      # Evaluation framework (from upstream)
│   │   │
│   │   └── tools/                           # Tool models and abstractions (from downstream)
│   │       ├── models.py
│   │       ├── registry.py
│   │       └── schema.py
│   │
│   ├── frontend_workspaces/                 # Frontend applications (from upstream)
│   │
│   ├── scripts/                             # Build and utility scripts (merge both)
│   │
│   └── system_tests/                        # System and integration tests (from upstream)
│
├── tests/                                   # Unit tests (merge both)
│   └── unit/
│
├── docs/                                    # Documentation (curated merge)
│   ├── architecture/                        # Architectural decision records
│   ├── agents/                              # Agent design and contracts
│   ├── guides/                              # User and developer guides (new)
│   │   ├── QUICK_START.md
│   │   ├── DEVELOPER_ONBOARDING.md
│   │   ├── TOOL_INTEGRATION_QUICK_START.md
│   │   └── TESTING.md
│   ├── security/                            # Security documentation (new)
│   │   ├── SECURITY.md
│   │   ├── SECURITY_CONTROLS.md
│   │   └── SECURITY_HARDENING_SUMMARY.md
│   ├── examples/                            # Example code (from upstream)
│   └── memory/                              # Memory system docs (from upstream)
│
├── .github/
│   ├── workflows/                           # CI/CD pipelines (merge, prefer downstream)
│   │   ├── ci.yml
│   │   ├── tests.yml
│   │   ├── lint.yml
│   │   ├── secret-scan.yml
│   │   ├── guardrails.yml
│   │   ├── stability-tests.yml
│   │   └── release.yml
│   ├── ISSUE_TEMPLATE/                      # Issue templates (merge both)
│   └── PULL_REQUEST_TEMPLATE/               # PR templates (merge both)
│
├── configurations/                          # Deployment and server configs (merge both)
│   └── server_fragments/
│
├── pyproject.toml                           # Project metadata and dependencies (merge both)
├── uv.lock                                  # Package lock file (from upstream, regenerate)
├── Makefile                                 # Build automation (from downstream)
├── Dockerfile                               # Container image (merge both)
├── .coveragerc                              # Test coverage config (from downstream)
├── .pre-commit-config.yaml                  # Pre-commit hooks (from downstream)
├── ruff.toml                                # Linter configuration (from upstream)
├── .editorconfig                            # Editor configuration (from downstream)
├── .python-version                          # Python version (from downstream)
├── .secrets.baseline                        # Secret scanning baseline (from downstream)
├── .gitignore                               # Git ignore rules (merge both)
├── .env.example                             # Environment variables template (from downstream)
├── README.md                                # Project README (merge both)
├── LICENSE                                  # License (from upstream)
├── CONTRIBUTING.md                          # Contribution guidelines (from downstream)
├── ARCHITECTURE.md                          # Architecture overview (from downstream)
├── CHANGELOG.md                             # Version history (from downstream)
├── ROADMAP.md                               # Product roadmap (from downstream)
└── SECURITY.md                              # Security policies (symlink to docs/security/SECURITY.md)
```

### 2.2 Rationale for Structure

**Preserve Upstream Public API**:
- Keep `src/cuga/sdk.py` to maintain backward compatibility
- Keep `src/cuga/sdk_core/` for SDK implementation details
- Keep `__init__.py` for package-level imports

**Promote Production Features from Downstream**:
- Elevate `llm/`, `config/`, `security/` to top-level modules under `src/cuga/`
- Keep `backend/` focused on orchestration (graph, server, tools_env)
- Separate concerns: configuration (config/), configuration files (configurations/)

**Consolidate Documentation**:
- Move operational docs to `docs/guides/`
- Move security docs to `docs/security/`
- Keep architecture docs in `docs/architecture/`
- Reduce top-level clutter by limiting to: README, LICENSE, CONTRIBUTING, ARCHITECTURE, CHANGELOG, ROADMAP, SECURITY (symlink)

**Unify Testing**:
- Merge unit tests into `tests/unit/`
- Keep system tests in `system_tests/` (from upstream structure)
- Add integration tests in `tests/integration/` (new)

---

## 3. Module Boundaries and Responsibilities

### 3.1 Core Modules

| Module | Responsibility | Public API | Internal Implementation |
|--------|---------------|------------|-------------------------|
| `cuga.sdk` | Public SDK interface | `AgentExecutor`, `CugaClient` | Delegates to `sdk_core/` |
| `cuga.cli` | Command-line interface | CLI commands, argument parsing | Uses SDK for execution |
| `cuga.backend.server` | FastAPI REST API | HTTP endpoints | Uses SDK for execution |
| `cuga.backend.cuga_graph` | Agent orchestration graph | `build_graph()`, `AgentState` | Graph nodes, edges, routing |
| `cuga.backend.llm` | LLM client abstractions | `LLMInterface`, `LLMFactory` | Provider-specific clients |
| `cuga.backend.memory` | Memory and vector stores | `MemoryBase`, `VectorStore` | Backend implementations |
| `cuga.backend.tools_env` | Tool execution environment | `ToolRegistry`, `Sandbox` | MCP manager, sandbox implementations |
| `cuga.backend.security` | Security and governance | `GuardrailPolicy`, `GovernanceLoader` | Policy enforcement, validation |
| `cuga.config` | Configuration resolution | `ConfigResolver`, `validate_config()` | Schema validation, precedence |
| `cuga.tools` | Tool models and schemas | `ToolModel`, `ToolSchema` | Pydantic models, JSON schemas |

### 3.2 Dependency Rules

**Layering (top to bottom)**:
1. Public API: `sdk.py`, `cli.py`
2. Server: `backend.server`
3. Orchestration: `backend.cuga_graph`
4. Services: `llm`, `memory`, `tools_env`, `security`
5. Core: `config`, `tools`, `configurations`

**Constraints**:
- Upper layers depend on lower layers only
- Services may depend on core modules but not on other services (loose coupling)
- `backend.cuga_graph` may depend on services for execution
- Public API layer must not expose internal implementation details (e.g., `sdk.py` should not leak `backend.cuga_graph.state.AgentState`)

### 3.3 Import Path Standards

**Public imports** (external users):
```python
from cuga import CugaClient, AgentExecutor
from cuga.cli import main as cli_main
```

**Internal imports** (within codebase):
```python
from cuga.backend.llm import LLMFactory
from cuga.backend.memory import VectorStore
from cuga.config import ConfigResolver
from cuga.tools import ToolModel
```

**Prohibited patterns**:
```python
# Bad: relative imports crossing module boundaries
from ..llm import LLMFactory

# Bad: importing private modules from public API
from cuga.sdk_core.internal import _private_function

# Bad: circular dependencies
# backend.cuga_graph imports backend.llm
# backend.llm imports backend.cuga_graph
```

---

## 4. Staged Migration Plan

### 4.1 Phase 1: Infrastructure and Tooling (Week 1)

**Objective**: Establish build, test, and CI infrastructure without code changes.

**Tasks**:
1. Merge `.github/workflows/` (adopt downstream ci.yml, lint.yml, secret-scan.yml)
2. Merge `.coveragerc`, `.pre-commit-config.yaml`, `.editorconfig`
3. Add `Makefile` from downstream
4. Merge `pyproject.toml` dependencies (add hydra-core, litellm, agent-lifecycle-toolkit, tenacity; keep optional dependencies modular)
5. Regenerate `uv.lock`
6. Merge `.gitignore` (union of both)

**Verification**:
```bash
make install          # Install dependencies
make lint             # Run linters
make test             # Run existing tests (should pass)
make coverage         # Generate coverage report
```

**Acceptance Criteria**:
- All CI workflows pass
- Test coverage baseline established (track current coverage percentage)
- Pre-commit hooks functional
- No breaking changes to existing code

**Rollback**:
```bash
git checkout HEAD~1 -- .github/workflows/ pyproject.toml .coveragerc .pre-commit-config.yaml Makefile .gitignore
uv lock
```

### 4.2 Phase 2: Documentation Consolidation (Week 1)

**Objective**: Organize documentation for discoverability and reduce top-level clutter.

**Tasks**:
1. Create `docs/guides/`, `docs/security/` directories
2. Move downstream documentation:
   - `QUICK_START.md` → `docs/guides/QUICK_START.md`
   - `SECURITY.md` → `docs/security/SECURITY.md`
   - `SECURITY_CONTROLS.md` → `docs/security/SECURITY_CONTROLS.md`
   - `SECURITY_HARDENING_SUMMARY.md` → `docs/security/SECURITY_HARDENING_SUMMARY.md`
   - `DEVELOPER_ONBOARDING.md` → `docs/guides/DEVELOPER_ONBOARDING.md`
   - `TOOL_INTEGRATION_QUICK_START.md` → `docs/guides/TOOL_INTEGRATION_QUICK_START.md`
   - `TESTING.md` → `docs/guides/TESTING.md`
3. Create symlink: `SECURITY.md` → `docs/security/SECURITY.md` (for GitHub security tab)
4. Merge `ARCHITECTURE.md` (keep as top-level, merge both versions)
5. Merge `CONTRIBUTING.md` (merge both versions)
6. Adopt `CHANGELOG.md`, `ROADMAP.md` from downstream (as top-level)
7. Merge `README.md` (merge both, prioritize upstream structure with downstream content enhancements)
8. Create `docs/INDEX.md` (navigation hub for all documentation)

**Do not migrate**:
- Status reports: `V1_0_0_SHIP_STATUS.md`, `E2E_TEST_STATUS.md`, `PRODUCTION_READINESS.md`, etc.
- Task completion reports: `TASK_*_COMPLETION.md`
- Session summaries: `SESSION_SUMMARY_*.md`
- Cleanup plans: `CLEANUP_*.md`
- Planning documents: `DETERMINISTIC_ROUTING_PLANNING_SUMMARY.md`, `HARDENING_SUMMARY.md`, `IMPLEMENTATION_CHECKLIST.md`

**Verification**:
```bash
find docs -name "*.md" | wc -l  # Should have organized structure
ls -1 *.md | wc -l              # Should have ~10 top-level docs
```

**Acceptance Criteria**:
- All documentation discoverable via `docs/INDEX.md`
- Top-level directory has fewer than 12 `.md` files
- No broken internal links (verify with link checker)
- Security documentation accessible from GitHub security tab

**Rollback**:
```bash
git checkout HEAD~1 -- docs/ *.md
```

### 4.3 Phase 3: Configuration and Security Modules (Week 2)

**Objective**: Integrate configuration management and security infrastructure without disrupting existing functionality.

**Tasks**:
1. Create `src/cuga/config/` directory
2. Copy downstream modules:
   - `config/__init__.py`
   - `config/resolver.py`
   - `config/validators.py`
   - `config/schemas/`
3. Merge `src/cuga/configurations/` (union of both directories, preserve policies/ and profiles/ from downstream)
4. Create `src/cuga/backend/security/` directory
5. Copy downstream modules:
   - `security/governance_loader.py`
   - `security/http_client.py`
   - `security/guardrails/` (entire directory)
6. Update import paths in new modules to reference unified structure
7. Add configuration documentation: `docs/guides/CONFIGURATION.md`

**Verification**:
```bash
python -c "from cuga.config import ConfigResolver; print('OK')"
python -c "from cuga.backend.security import GovernanceLoader; print('OK')"
make test  # Existing tests should still pass
```

**Acceptance Criteria**:
- New modules importable without errors
- No impact on existing tests (all pass)
- Configuration resolution documented
- Guardrails schema validated

**Rollback**:
```bash
rm -rf src/cuga/config src/cuga/backend/security
git checkout HEAD~1 -- src/cuga/configurations/
```

### 4.4 Phase 4: LLM and Memory Modules (Week 2)

**Objective**: Integrate modular LLM and memory abstractions from downstream.

**Tasks**:
1. Create `src/cuga/backend/llm/` directory
2. Copy downstream modules:
   - `llm/__init__.py`
   - `llm/models.py`
   - `llm/factory.py`
   - `llm/interface.py`
   - `llm/litellm_client.py`
   - `llm/hybrid.py`
   - `llm/budget.py`
   - `llm/types.py`
   - `llm/openai_like.py`
3. Integrate upstream RITS modules:
   - Copy `upstream/src/cuga/backend/llm/rits/` → `src/cuga/backend/llm/rits/`
4. Merge `src/cuga/backend/memory/` (keep upstream agentic_memory/, add downstream base.py, vector.py, in_memory_store.py)
5. Update `backend.cuga_graph` and `backend.server` to use new LLM factory
6. Add tests for LLM factory and memory stores

**Verification**:
```bash
python -c "from cuga.backend.llm import LLMFactory; print('OK')"
python -c "from cuga.backend.memory import VectorStore; print('OK')"
make test
```

**Acceptance Criteria**:
- LLM factory can instantiate litellm clients
- Memory stores can initialize without vector DB dependencies (optional deps)
- Existing graph nodes can use LLM factory without changes
- All tests pass

**Rollback**:
```bash
rm -rf src/cuga/backend/llm
git checkout HEAD~1 -- src/cuga/backend/memory/
```

### 4.5 Phase 5: Safe Execution Sandbox (Week 3)

**Objective**: Replace eval/exec with safe execution primitives.

**Tasks**:
1. Copy safe execution modules:
   - `backend/tools_env/code_sandbox/safe_eval.py`
   - `backend/tools_env/code_sandbox/safe_exec.py`
2. Merge `backend/tools_env/code_sandbox/sandbox.py` (integrate both versions, add safe_exec as default, keep e2b_sandbox.py as optional)
3. Update callsites (based on downstream commit messages):
   - `calculator_tool.py`: `eval()` → `safe_eval_expression()`
   - `test_agent_composition.py`: `eval()` → `safe_eval_expression()`
4. Add feature flag: `ENABLE_E2B_SANDBOX` (default: False, use safe_exec; if True, use e2b_sandbox)
5. Copy test suite: `test_safe_execution.py`
6. Add documentation: `docs/security/SAFE_EXECUTION.md`

**Verification**:
```bash
rg "eval\(" src/ --type py  # Should find no unsafe eval() calls
rg "exec\(" src/ --type py  # Should find no unsafe exec() calls
python -m pytest tests/test_safe_execution.py -v
make test
```

**Acceptance Criteria**:
- No unsafe eval() or exec() calls in codebase (except in safe_eval.py, safe_exec.py themselves)
- Safe execution tests pass (30+ tests)
- Existing sandbox functionality preserved
- E2B sandbox still usable via feature flag

**Rollback**:
```bash
rm -f src/cuga/backend/tools_env/code_sandbox/safe_eval.py
rm -f src/cuga/backend/tools_env/code_sandbox/safe_exec.py
git checkout HEAD~1 -- src/cuga/backend/tools_env/code_sandbox/sandbox.py
```

### 4.6 Phase 6: Tools and Observability (Week 3)

**Objective**: Integrate tool abstractions and observability infrastructure.

**Tasks**:
1. Create `src/cuga/tools/` directory
2. Copy downstream modules:
   - `tools/models.py`
   - `tools/registry.py`
   - `tools/schema.py`
3. Refactor `backend/tools_env/registry/` to use `cuga.tools` models
4. Rename `observability_legacy.py` → `backend/observability/collector.py`
5. Add observability tests
6. Add documentation: `docs/guides/OBSERVABILITY.md`

**Verification**:
```bash
python -c "from cuga.tools import ToolModel; print('OK')"
python -c "from cuga.backend.observability import collector; print('OK')"
curl http://localhost:8000/metrics  # After starting server
make test
```

**Acceptance Criteria**:
- Tool models validated with pydantic
- Observability collector wired to server
- /metrics endpoint functional
- All tests pass

**Rollback**:
```bash
rm -rf src/cuga/tools src/cuga/backend/observability
git checkout HEAD~1 -- src/cuga/backend/tools_env/registry/
mv src/cuga/backend/observability/collector.py src/cuga/observability_legacy.py
```

### 4.7 Phase 7: Graph and Prompt Updates (Week 4)

**Objective**: Merge graph logic and prompt improvements.

**Tasks**:
1. Merge `backend/cuga_graph/graph.py` (128-line diff, careful review required)
2. Merge `backend/cuga_graph/state/agent_state.py`
3. Merge `backend/cuga_graph/utils/` (agent_loop.py, controller.py, nodes_names.py)
4. Merge `backend/cuga_graph/nodes/api/` (code_agent, api_code_planner_agent, shortlister_agent)
5. Merge `backend/cuga_graph/nodes/cuga_lite/` (cuga_lite_node.py, prompts/, tests/)
6. Keep upstream `policy/` directory (policy enforcement logic)
7. Integrate upstream `tool_approval_handler.py` and `prompt_utils.py`
8. Update tests to cover merged logic

**Verification**:
```bash
python -c "from cuga.backend.cuga_graph import build_graph; build_graph(); print('OK')"
make test
python -m pytest system_tests/ -v
```

**Acceptance Criteria**:
- Graph builds without errors
- All nodes reachable
- State transitions valid
- Prompt templates render correctly
- Integration tests pass

**Rollback**:
```bash
git checkout HEAD~1 -- src/cuga/backend/cuga_graph/
```

### 4.8 Phase 8: Entry Points and Server (Week 4)

**Objective**: Unify SDK, CLI, and server entry points.

**Tasks**:
1. Merge `cli.py` (upstream) and `agent_cli.py` (downstream) into unified `cli.py`
2. Preserve `sdk.py` from upstream (backward compatibility)
3. Merge `backend/server/main.py` (integrate downstream enhancements: guardrails, observability)
4. Remove `backend/app.py` (functionality absorbed into server/main.py)
5. Update documentation: `docs/guides/SDK_USAGE.md`, `docs/guides/CLI_USAGE.md`, `docs/guides/SERVER_DEPLOYMENT.md`

**Verification**:
```bash
python -m cuga.cli --help
python -c "from cuga import CugaClient; print('OK')"
uvicorn cuga.backend.server.main:app --host 0.0.0.0 --port 8000
curl http://localhost:8000/health
```

**Acceptance Criteria**:
- CLI functional with all commands
- SDK client can execute agents
- Server starts without errors
- Health and metrics endpoints functional
- All entry point tests pass

**Rollback**:
```bash
git checkout HEAD~1 -- src/cuga/cli.py src/cuga/sdk.py src/cuga/backend/server/main.py
git restore src/cuga/backend/app.py src/cuga/agent_cli.py
```

---

## 5. File Placement Rules

### 5.1 Placement Decision Tree

**For a new Python module**:
1. Is it part of the public SDK API? → `src/cuga/` (top-level)
2. Is it orchestration logic? → `src/cuga/backend/cuga_graph/`
3. Is it a service (LLM, memory, tools, security)? → `src/cuga/backend/{service_name}/`
4. Is it configuration or schema? → `src/cuga/config/`
5. Is it a utility used by multiple modules? → `src/cuga/backend/utils/` or `src/cuga/utils/`

**For a configuration file**:
1. Is it code-adjacent configuration (e.g., settings.toml)? → `src/cuga/`
2. Is it deployment configuration (e.g., server_fragments)? → `configurations/`
3. Is it policy or profile? → `src/cuga/configurations/policies/` or `src/cuga/configurations/profiles/`

**For documentation**:
1. Is it a user guide? → `docs/guides/`
2. Is it an architecture document? → `docs/architecture/`
3. Is it security-related? → `docs/security/`
4. Is it an example? → `docs/examples/`
5. Is it a top-level overview? → Keep at repo root (max 10 files)

**For tests**:
1. Is it a unit test? → `tests/unit/{module_name}/`
2. Is it an integration test? → `tests/integration/`
3. Is it a system test? → `system_tests/`

### 5.2 Naming Rules

**Python modules**:
- Use `snake_case`
- Descriptive nouns: `executor.py`, `handler.py`, `manager.py`, `adapter.py`, `client.py`
- Avoid abbreviations unless industry-standard: `llm.py` (OK), `altk.py` (BAD, use `agent_lifecycle.py`)

**Configuration files**:
- Use `snake_case` for YAML/TOML: `agent_profile.yaml`, `security_policy.yaml`
- Use `kebab-case` for deployment files: `local-server.yaml`, `prod-server.yaml`

**Documentation files**:
- Use `SCREAMING_SNAKE_CASE` for top-level: `README.md`, `ARCHITECTURE.md`, `CONTRIBUTING.md`
- Use `SCREAMING_SNAKE_CASE` for guides: `docs/guides/QUICK_START.md`, `docs/guides/DEVELOPER_ONBOARDING.md`

**Test files**:
- Use `test_` prefix: `test_safe_execution.py`, `test_llm_factory.py`
- Mirror source structure: `src/cuga/backend/llm/factory.py` → `tests/unit/backend/llm/test_factory.py`

---

## 6. Acceptance Criteria per Phase

### 6.1 Phase-Level Criteria

**Phase 1 (Infrastructure)**:
- [ ] All CI workflows pass
- [ ] Pre-commit hooks functional
- [ ] Dependencies installed via `make install`
- [ ] Linters pass via `make lint`
- [ ] Tests pass via `make test`
- [ ] Coverage report generated via `make coverage`

**Phase 2 (Documentation)**:
- [ ] All documentation in `docs/` subdirectories
- [ ] Fewer than 12 top-level `.md` files
- [ ] `docs/INDEX.md` created with navigation
- [ ] No broken internal links (verified with link checker)
- [ ] Security documentation accessible from GitHub security tab

**Phase 3 (Configuration and Security)**:
- [ ] `cuga.config` importable
- [ ] `cuga.backend.security` importable
- [ ] Guardrails schemas validate successfully
- [ ] Configuration resolution documented
- [ ] All existing tests pass

**Phase 4 (LLM and Memory)**:
- [ ] `cuga.backend.llm` importable
- [ ] LLM factory can instantiate clients
- [ ] Memory stores can initialize
- [ ] All existing tests pass
- [ ] New LLM and memory tests added

**Phase 5 (Safe Execution)**:
- [ ] No unsafe `eval()` or `exec()` calls (verified with grep)
- [ ] Safe execution tests pass (30+ tests)
- [ ] Existing sandbox functionality preserved
- [ ] E2B sandbox usable via feature flag
- [ ] Documentation updated

**Phase 6 (Tools and Observability)**:
- [ ] `cuga.tools` importable
- [ ] Tool models validated with pydantic
- [ ] Observability collector wired to server
- [ ] `/metrics` endpoint functional
- [ ] All tests pass

**Phase 7 (Graph and Prompts)**:
- [ ] Graph builds without errors
- [ ] All nodes reachable
- [ ] State transitions valid
- [ ] Prompt templates render correctly
- [ ] Integration tests pass

**Phase 8 (Entry Points)**:
- [ ] CLI functional with all commands
- [ ] SDK client can execute agents
- [ ] Server starts without errors
- [ ] Health and metrics endpoints functional
- [ ] All entry point tests pass

### 6.2 Global Acceptance Criteria

**After all phases**:
- [ ] All tests pass (unit, integration, system)
- [ ] Test coverage ≥ 85%
- [ ] No linter errors or warnings
- [ ] Documentation complete and navigable
- [ ] All CI workflows pass
- [ ] Docker image builds successfully
- [ ] Security scan passes (no secrets, no high-severity vulnerabilities)
- [ ] Backward compatibility preserved (SDK API unchanged)

---

## 7. Risk Mitigation

### 7.1 Identified Risks

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Breaking SDK API changes | Medium | High | Preserve `sdk.py` and `sdk_core/` from upstream; add compatibility shims if needed |
| Import path conflicts | Medium | Medium | Use absolute imports; refactor gradually with deprecation warnings |
| Test failures due to mocked dependencies | High | Medium | Use `pytest.mark.skipif` for optional dependencies; add mocks for external services |
| Configuration precedence bugs | Medium | High | Document precedence explicitly; add comprehensive config tests |
| Performance regression (e.g., safe_exec slower than exec) | Medium | Low | Benchmark before/after; add timeout escape hatch |
| Merge conflicts in graph.py | High | High | Manual review required; coordinate with upstream maintainers |
| Dependency version conflicts | Medium | Medium | Use `uv` constraint resolution; test in clean virtualenv |
| Documentation link rot | Medium | Low | Use link checker in CI; prefer relative paths |

### 7.2 Rollback Strategy

**Per-phase rollback**:
Each phase includes explicit rollback commands in Section 4 (Staged Migration Plan).

**Global rollback**:
```bash
git log --oneline --graph --decorate -20  # Identify last good commit
git reset --hard <commit-sha>              # Hard reset to last good state
git clean -fdx                             # Remove untracked files
make install && make test                  # Verify rollback successful
```

**Partial rollback** (if only one module is problematic):
```bash
git checkout <commit-sha> -- src/cuga/backend/problematic_module/
make test
```

---

## 8. Checkpoints and Validation

### 8.1 Checkpoint Schedule

| Checkpoint | After Phase | Validation Criteria | Sign-off Required |
|------------|------------|---------------------|-------------------|
| CP1 | Phase 1 | CI green, dependencies installed, linters pass | Tech Lead |
| CP2 | Phase 2 | Documentation organized, links valid | Tech Lead + Product |
| CP3 | Phase 3 | Config and security modules functional | Security Lead + Tech Lead |
| CP4 | Phase 4 | LLM and memory modules functional | Tech Lead |
| CP5 | Phase 5 | Safe execution verified, no unsafe code | Security Lead |
| CP6 | Phase 6 | Tools and observability functional | Tech Lead + SRE |
| CP7 | Phase 7 | Graph logic merged, prompts updated | Tech Lead |
| CP8 | Phase 8 | All entry points functional | Tech Lead + QA |
| Final | All phases | All acceptance criteria met | Tech Lead + Security Lead + Product |

### 8.2 Validation Commands

**At each checkpoint**:
```bash
make install         # Install dependencies
make lint            # Run linters (should pass)
make test            # Run tests (should pass with coverage ≥ current baseline)
make coverage        # Generate coverage report (should not decrease)
git status           # Verify clean state (no unexpected changes)
```

**At final checkpoint**:
```bash
make install
make lint
make test
make coverage        # Coverage ≥ 85%
make docker-build    # Docker image builds
make docker-test     # Docker image functional
python -m cuga.cli --help
python -c "from cuga import CugaClient; print('OK')"
uvicorn cuga.backend.server.main:app --host 0.0.0.0 --port 8000 &
sleep 5
curl http://localhost:8000/health
curl http://localhost:8000/metrics
kill %1
```

---

## 9. Communication and Documentation

### 9.1 Stakeholder Communication

**Before migration**:
- Notify downstream maintainer (TylrDn) of alignment plan
- Notify upstream maintainers (cuga-project) of proposed contributions
- Create GitHub Discussion or RFC issue with this plan for feedback

**During migration**:
- Create feature branch: `alignment/production-hardening`
- Open draft PR after each phase
- Tag reviewers: Tech Lead, Security Lead, Product
- Update project board or issue tracker with checkpoint progress

**After migration**:
- Open final PR with full changeset
- Request reviews from all stakeholders
- Update README with migration notes
- Publish release notes in CHANGELOG.md

### 9.2 Documentation Updates

**Required documentation**:
1. `docs/INDEX.md` (navigation hub)
2. `docs/guides/MIGRATION_GUIDE.md` (for users upgrading from upstream)
3. `docs/architecture/ALIGNMENT_RATIONALE.md` (architectural decisions)
4. `CHANGELOG.md` (version entry with breaking changes and new features)
5. `ROADMAP.md` (update with completed and future work)

**Template for migration guide**:
```markdown
# Migration Guide: Upstream to Aligned CUGAr

## Overview
This guide helps users migrate from the upstream cuga-agent to the aligned CUGAr repository.

## Breaking Changes
1. Configuration precedence updated (see docs/guides/CONFIGURATION.md)
2. Sandbox default changed from E2B to safe_exec (set ENABLE_E2B_SANDBOX=true to revert)

## New Features
1. Safe execution (no eval/exec)
2. Guardrails and policy enforcement
3. Enhanced observability (/metrics endpoint)
4. Modular LLM clients (litellm support)

## Step-by-Step Migration
1. Update dependencies: `pip install cuga[vector-faiss,groq]`
2. Update configuration files (see examples in configurations/)
3. Update code (see code snippets below)
4. Run tests: `make test`

## Code Updates
...
```

---

## 10. Summary and Next Steps

### 10.1 Summary

This plan provides a staged, reversible approach to aligning the CUGAr-REVIEW repository by:
1. Adopting production-hardened features from downstream (safe execution, guardrails, observability)
2. Preserving upstream architectural patterns (SDK, graph, policy framework)
3. Consolidating documentation for discoverability
4. Establishing clear module boundaries and import conventions
5. Validating at each phase with explicit acceptance criteria

### 10.2 Immediate Next Steps

1. **Review and Feedback** (1-2 days): Share this plan with stakeholders for feedback
2. **Branch Creation** (1 day): Create feature branch `alignment/production-hardening`
3. **Phase 1 Execution** (3 days): Implement infrastructure and tooling changes
4. **Checkpoint 1** (1 day): Validate Phase 1, obtain sign-off
5. **Phase 2 Execution** (3 days): Consolidate documentation
6. **Checkpoint 2** (1 day): Validate Phase 2, obtain sign-off
7. Continue through remaining phases...

### 10.3 Long-Term Maintenance

**After alignment**:
1. Establish upstream sync cadence (e.g., weekly rebase from cuga-project/cuga-agent)
2. Maintain feature parity tracking (compare versions, API surfaces)
3. Contribute high-value features back to upstream (e.g., safe execution, guardrails)
4. Document divergence points in `docs/architecture/DIVERGENCE.md`

**Proposed upstream contributions**:
1. Safe execution modules (safe_eval.py, safe_exec.py) with tests
2. Enhanced CI workflows (lint.yml, secret-scan.yml, guardrails.yml)
3. Security documentation (docs/security/)
4. Observability enhancements (/metrics endpoint)

---

**End of Alignment Plan**
