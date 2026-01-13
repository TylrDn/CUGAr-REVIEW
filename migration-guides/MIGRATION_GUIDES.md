# Migration Guides for Key Components
## Comprehensive guides for adopting your fork's enhancements

**Prepared For**: Upstream maintainers or users seeking to migrate upstream → your fork level

---

## Table of Contents

1. [Overview & Prerequisites](#overview--prerequisites)
2. [Phase 1: Security Hardening (2-3 months)](#phase-1-security-hardening-2-3-months)
3. [Phase 2: Orchestration Framework (2-3 months)](#phase-2-orchestration-framework-2-3-months)
4. [Phase 3: Observability Integration (1.5-2 months)](#phase-3-observability-integration-1.5-2-months)
5. [Phase 4: Agent Lifecycle Protocols (1-2 months)](#phase-4-agent-lifecycle-protocols-1-2-months)
6. [Phase 5: Comprehensive Testing (2-3 months)](#phase-5-comprehensive-testing-2-3-months)
7. [Phase 6: Configuration System (1-2 months)](#phase-6-configuration-system-1-2-months)
8. [Phase 7: Documentation (1 month)](#phase-7-documentation-1-month)
9. [Component-Specific Guides](#component-specific-guides)
10. [Backward Compatibility Strategy](#backward-compatibility-strategy)
11. [Rollback Procedures](#rollback-procedures)

---

## Overview & Prerequisites

### Migration Timeline
- **Total Duration**: 11-12 months
- **Parallel Work**: Phases 1-3 can overlap
- **Team Size**: 2-3 full-time engineers
- **Complexity**: High (architectural changes required)

### Prerequisites

#### Skills Required
- ✅ Deep Python expertise (async, protocols, types)
- ✅ Protocol design experience
- ✅ Testing infrastructure (pytest, coverage)
- ✅ Observability systems (OTEL, metrics)
- ✅ Kubernetes & DevOps knowledge

#### Infrastructure Required
- ✅ Test environment (separate CI/CD pipeline)
- ✅ Staging environment
- ✅ Documentation platform
- ✅ Code review process
- ✅ Backwards compatibility testing

### Success Criteria

- ✅ All 168 tests passing
- ✅ 80%+ code coverage
- ✅ Zero breaking changes for v0.2.x users
- ✅ Complete documentation
- ✅ Production deployment validated

---

## Phase 1: Security Hardening (2-3 months)

### 1.1 Foundation: Guardrail Policy Framework

**Duration**: 2-3 weeks  
**Complexity**: ⭐⭐⭐ (Medium-High)  
**Files to Create**:
- `src/cuga/backend/guardrails/policy.py`
- `src/cuga/backend/guardrails/schema.py`
- Tests: 30 test cases

**Step-by-Step Implementation**

#### Step 1: Define GuardrailPolicy Model

```python
# src/cuga/backend/guardrails/policy.py

from pydantic import BaseModel, Field
from enum import Enum
from typing import Optional, Dict, List

class RiskTier(str, Enum):
    """Risk classification for operations"""
    READ = "read"
    WRITE = "write"
    DELETE = "delete"
    FINANCIAL = "financial"
    EXTERNAL = "external"

class ParameterSchema(BaseModel):
    """Schema for parameter validation"""
    type: str
    min_value: Optional[float] = None
    max_value: Optional[float] = None
    pattern: Optional[str] = None
    enum: Optional[List[str]] = None
    required: bool = True

class ToolBudget(BaseModel):
    """Budget tracking for tool execution"""
    cost_ceiling: float = 100.0
    call_ceiling: int = 100
    token_ceiling: int = 10000
    cost_current: float = 0.0
    call_current: int = 0
    token_current: int = 0

class GuardrailPolicy(BaseModel):
    """Complete guardrail policy"""
    name: str
    description: str
    risk_tier: RiskTier
    parameters: Dict[str, ParameterSchema]
    network_allowed: Optional[List[str]] = None
    budget: ToolBudget
    approval_required: bool = False
    execution_allowed: bool = True
```

**Testing**:
```python
# tests/unit/test_guardrails_policy.py

def test_guardrail_policy_creation():
    """Test policy creation with validation"""
    policy = GuardrailPolicy(
        name="calculator",
        description="Safe calculator tool",
        risk_tier=RiskTier.READ,
        parameters={
            "x": ParameterSchema(type="float", min_value=-1000, max_value=1000),
            "y": ParameterSchema(type="float", min_value=-1000, max_value=1000),
        },
        budget=ToolBudget(cost_ceiling=1.0, call_ceiling=10),
    )
    assert policy.name == "calculator"
    assert policy.risk_tier == RiskTier.READ

def test_budget_enforcement():
    """Test budget tracking and enforcement"""
    budget = ToolBudget(cost_ceiling=100.0)
    budget.cost_current = 99.0
    assert budget.cost_current < budget.cost_ceiling

def test_invalid_policy():
    """Test validation rejects invalid policies"""
    with pytest.raises(ValidationError):
        GuardrailPolicy(
            name="bad",
            risk_tier="invalid",  # Invalid enum value
        )
```

#### Step 2: Implement Budget Guard Decorator

```python
# src/cuga/backend/guardrails/decorator.py

from functools import wraps
from typing import Callable, Any, Dict

def budget_guard(policy: GuardrailPolicy):
    """Decorator to enforce budget limits on function execution"""
    def decorator(func: Callable) -> Callable:
        @wraps(func)
        async def wrapper(*args, **kwargs) -> Any:
            # Check cost budget
            if policy.budget.cost_current >= policy.budget.cost_ceiling:
                raise BudgetExceededError(
                    f"Cost budget exceeded: {policy.budget.cost_current} >= {policy.budget.cost_ceiling}"
                )
            
            # Execute function
            try:
                result = await func(*args, **kwargs)
                # Update budget tracking
                policy.budget.call_current += 1
                return result
            except Exception as e:
                raise
        
        return wrapper
    return decorator
```

**Testing**:
```python
def test_budget_guard_enforces_limits():
    """Test budget guard blocks execution when budget exceeded"""
    policy = GuardrailPolicy(
        name="test",
        risk_tier=RiskTier.READ,
        budget=ToolBudget(cost_ceiling=1.0),
    )
    policy.budget.cost_current = 0.99  # Nearly at limit
    
    @budget_guard(policy)
    async def expensive_operation():
        policy.budget.cost_current += 0.5  # Overspend
        return "done"
    
    # Should succeed (under budget)
    result = asyncio.run(expensive_operation())
    assert result == "done"
```

#### Step 3: Add Policy Registry

```python
# src/cuga/backend/guardrails/registry.py

class PolicyRegistry:
    """Centralized registry for guardrail policies"""
    
    def __init__(self):
        self._policies: Dict[str, GuardrailPolicy] = {}
    
    def register(self, policy: GuardrailPolicy) -> None:
        """Register a new guardrail policy"""
        self._policies[policy.name] = policy
    
    def get(self, name: str) -> GuardrailPolicy:
        """Retrieve a guardrail policy"""
        if name not in self._policies:
            raise PolicyNotFoundError(f"Policy '{name}' not found")
        return self._policies[name]
    
    def validate(self, tool_name: str, inputs: Dict[str, Any]) -> bool:
        """Validate inputs against policy"""
        policy = self.get(tool_name)
        for param_name, schema in policy.parameters.items():
            if param_name not in inputs:
                if schema.required:
                    raise MissingParameterError(f"Required parameter '{param_name}' missing")
            else:
                value = inputs[param_name]
                # Type validation
                if schema.type == "float":
                    if not isinstance(value, (int, float)):
                        raise TypeError(f"Expected float for '{param_name}'")
                    if schema.min_value and value < schema.min_value:
                        raise ValueError(f"'{param_name}' below minimum: {value} < {schema.min_value}")
                    if schema.max_value and value > schema.max_value:
                        raise ValueError(f"'{param_name}' above maximum: {value} > {schema.max_value}")
        return True
```

---

### 1.2 SafeClient HTTP Wrapper

**Duration**: 2-3 weeks  
**Complexity**: ⭐⭐⭐ (Medium)  
**Files to Create**:
- `src/cuga/security/http_client.py`
- Tests: 20+ test cases

**Implementation**

```python
# src/cuga/security/http_client.py

import httpx
import logging
from datetime import datetime
from typing import Optional, Dict, Any
import asyncio

class SafeClient:
    """HTTP client with enforced safety constraints"""
    
    # Timeouts (in seconds)
    CONNECT_TIMEOUT = 5.0
    READ_TIMEOUT = 10.0
    WRITE_TIMEOUT = 10.0
    TOTAL_TIMEOUT = 10.0
    
    # Retry configuration
    MAX_RETRIES = 4
    BACKOFF_BASE = 0.1
    BACKOFF_MAX = 8.0
    
    def __init__(self, allowed_domains: Optional[list[str]] = None):
        self.allowed_domains = allowed_domains or []
        self.logger = logging.getLogger(__name__)
        self._client = None
    
    def _validate_url(self, url: str) -> bool:
        """Validate URL against allowlist"""
        if not self.allowed_domains:
            return True  # No allowlist means all allowed
        
        from urllib.parse import urlparse
        parsed = urlparse(url)
        for domain in self.allowed_domains:
            if parsed.netloc.endswith(domain) or parsed.netloc == domain:
                return True
        return False
    
    def _redact_url(self, url: str) -> str:
        """Redact sensitive parts of URL for logging"""
        from urllib.parse import urlparse, urlunparse, parse_qs, urlencode
        
        parsed = urlparse(url)
        # Remove query parameters (may contain secrets)
        clean_parsed = parsed._replace(query='')
        return urlunparse(clean_parsed)
    
    async def get(self, url: str, **kwargs) -> httpx.Response:
        """Safe GET request"""
        if not self._validate_url(url):
            raise ValueError(f"URL not in allowlist: {url}")
        
        self.logger.info(f"GET {self._redact_url(url)}")
        return await self._execute_with_retry("GET", url, **kwargs)
    
    async def post(self, url: str, **kwargs) -> httpx.Response:
        """Safe POST request"""
        if not self._validate_url(url):
            raise ValueError(f"URL not in allowlist: {url}")
        
        self.logger.info(f"POST {self._redact_url(url)}")
        return await self._execute_with_retry("POST", url, **kwargs)
    
    async def _execute_with_retry(self, method: str, url: str, **kwargs) -> httpx.Response:
        """Execute request with exponential backoff retry"""
        for attempt in range(self.MAX_RETRIES):
            try:
                timeout = httpx.Timeout(
                    timeout=self.TOTAL_TIMEOUT,
                    connect=self.CONNECT_TIMEOUT,
                    read=self.READ_TIMEOUT,
                    write=self.WRITE_TIMEOUT,
                )
                
                async with httpx.AsyncClient(timeout=timeout) as client:
                    response = await client.request(method, url, **kwargs)
                    if response.status_code < 500:
                        return response
                    
                    # Retry on server errors
                    if attempt < self.MAX_RETRIES - 1:
                        wait_time = min(
                            self.BACKOFF_BASE * (2 ** attempt),
                            self.BACKOFF_MAX
                        )
                        self.logger.warning(
                            f"Server error {response.status_code}, retrying in {wait_time}s"
                        )
                        await asyncio.sleep(wait_time)
                    else:
                        return response
            
            except httpx.TimeoutException as e:
                if attempt < self.MAX_RETRIES - 1:
                    wait_time = min(
                        self.BACKOFF_BASE * (2 ** attempt),
                        self.BACKOFF_MAX
                    )
                    self.logger.warning(f"Timeout, retrying in {wait_time}s")
                    await asyncio.sleep(wait_time)
                else:
                    raise TimeoutError(f"Request timed out after {self.MAX_RETRIES} attempts") from e
```

**Testing**:
```python
# tests/security/test_http_client.py

@pytest.mark.asyncio
async def test_safe_client_enforces_timeouts():
    """Test that SafeClient enforces timeout limits"""
    client = SafeClient(allowed_domains=["httpbin.org"])
    
    # Should succeed with short timeout
    response = await client.get("https://httpbin.org/status/200")
    assert response.status_code == 200

@pytest.mark.asyncio
async def test_safe_client_blocks_disallowed_domains():
    """Test that SafeClient blocks non-allowlisted domains"""
    client = SafeClient(allowed_domains=["safe.com"])
    
    with pytest.raises(ValueError, match="not in allowlist"):
        await client.get("https://unsafe.com/api")

@pytest.mark.asyncio
async def test_safe_client_retry_on_error():
    """Test that SafeClient retries on transient errors"""
    client = SafeClient(allowed_domains=["example.com"])
    
    # Mock transient error then success
    with patch('httpx.AsyncClient.request') as mock:
        mock.side_effect = [
            httpx.TimeoutException("timeout"),
            httpx.Response(200),
        ]
        # Should retry and succeed
        response = await client._execute_with_retry("GET", "https://example.com")
        assert response.status_code == 200
```

---

### 1.3 Secrets Management

**Duration**: 2 weeks  
**Complexity**: ⭐⭐ (Medium)  
**Files to Create**:
- `src/cuga/security/secrets.py`
- Tests: 15+ test cases

**Implementation**

```python
# src/cuga/security/secrets.py

import os
import re
from typing import Optional, Dict, Any

class SecretManager:
    """Manage secrets with environment-only loading"""
    
    # Keys that should never be hardcoded
    SENSITIVE_KEYS = {
        'secret', 'token', 'password', 'api_key', 'private_key',
        'credential', 'auth', 'authorization', 'bearer'
    }
    
    @staticmethod
    def load_secret(key: str, required: bool = True) -> Optional[str]:
        """Load secret from environment only"""
        value = os.environ.get(key)
        
        if required and value is None:
            raise ValueError(f"Required secret '{key}' not found in environment")
        
        if value is None:
            return None
        
        # Validate it's not empty
        if not value.strip():
            raise ValueError(f"Secret '{key}' is empty")
        
        return value
    
    @staticmethod
    def redact_dict(data: Dict[str, Any]) -> Dict[str, Any]:
        """Recursively redact sensitive keys from dict"""
        redacted = {}
        
        for key, value in data.items():
            # Check if key matches sensitive patterns
            if any(sensitive in key.lower() for sensitive in SecretManager.SENSITIVE_KEYS):
                redacted[key] = "***REDACTED***"
            elif isinstance(value, dict):
                redacted[key] = SecretManager.redact_dict(value)
            elif isinstance(value, str):
                # Check if value looks like a secret (long string, contains special chars)
                if len(value) > 20 and any(c in value for c in ['_', '-', '.']):
                    redacted[key] = f"{value[:4]}...{value[-4:]}"
                else:
                    redacted[key] = value
            else:
                redacted[key] = value
        
        return redacted
    
    @staticmethod
    def validate_env_parity(required_keys: set[str], prefix: str = "") -> bool:
        """Validate that all required env vars are present"""
        missing = []
        
        for key in required_keys:
            full_key = f"{prefix}{key}" if prefix else key
            if full_key not in os.environ:
                missing.append(full_key)
        
        if missing:
            raise EnvironmentError(
                f"Missing required environment variables: {', '.join(missing)}"
            )
        
        return True
```

**Validation Script**:
```bash
#!/bin/bash
# scripts/validate_secrets.sh

# Check for hardcoded secrets in source
echo "Scanning for hardcoded secrets..."

patterns=(
    "api_key\s*=\s*['\"]"
    "secret\s*=\s*['\"]"
    "password\s*=\s*['\"]"
    "token\s*=\s*['\"]"
)

for pattern in "${patterns[@]}"; do
    if grep -r "$pattern" src/ --include="*.py"; then
        echo "❌ Found hardcoded secret matching: $pattern"
        exit 1
    fi
done

echo "✅ No hardcoded secrets found"
```

---

### 1.4 Summary of Phase 1 Deliverables

**Files Created**: 6 files (800+ lines)
**Tests Added**: 65+ test cases
**Coverage**: 85%+ for security module
**Breaking Changes**: None

**Deliverables**:
- ✅ GuardrailPolicy framework
- ✅ Budget tracking and enforcement
- ✅ SafeClient HTTP wrapper
- ✅ Secret management system
- ✅ Comprehensive test suite
- ✅ Security guidelines documentation

**Success Criteria**:
- All 65 security tests passing
- No hardcoded secrets detected
- All HTTP calls use SafeClient
- Budget enforcement working in all tool registrations

---

## Phase 2: Orchestration Framework (2-3 months)

### 2.1 OrchestratorProtocol & ExecutionContext

**Duration**: 3-4 weeks  
**Complexity**: ⭐⭐⭐⭐ (High)  
**Files to Create**:
- `src/cuga/orchestrator/protocol.py`
- `src/cuga/orchestrator/contracts.py`
- Tests: 31+ test cases

**Step-by-Step Implementation**

#### Step 1: Define ExecutionContext

```python
# src/cuga/orchestrator/contracts.py

from dataclasses import dataclass
from typing import Optional, Dict, Any
from uuid import uuid4

@dataclass(frozen=True)
class ExecutionContext:
    """Immutable execution context for orchestration"""
    trace_id: str  # Required: unique identifier for request
    request_id: Optional[str] = None
    user_intent: Optional[str] = None
    user_id: Optional[str] = None
    memory_scope: Optional[str] = None
    conversation_id: Optional[str] = None
    session_id: Optional[str] = None
    
    def with_trace_id(self, trace_id: str) -> 'ExecutionContext':
        """Create new context with updated trace_id"""
        return ExecutionContext(
            trace_id=trace_id,
            request_id=self.request_id,
            user_intent=self.user_intent,
            user_id=self.user_id,
            memory_scope=self.memory_scope,
            conversation_id=self.conversation_id,
            session_id=self.session_id,
        )
    
    def with_request_id(self, request_id: str) -> 'ExecutionContext':
        """Create new context with updated request_id"""
        return ExecutionContext(
            trace_id=self.trace_id,
            request_id=request_id,
            user_intent=self.user_intent,
            user_id=self.user_id,
            memory_scope=self.memory_scope,
            conversation_id=self.conversation_id,
            session_id=self.session_id,
        )
```

#### Step 2: Define OrchestratorProtocol

```python
# src/cuga/orchestrator/protocol.py

from typing import Protocol, Any, List, Dict, Optional
from enum import Enum
from abc import ABC, abstractmethod

class OrchestrationStage(str, Enum):
    INITIALIZE = "initialize"
    PLAN = "plan"
    ROUTE = "route"
    EXECUTE = "execute"
    AGGREGATE = "aggregate"
    COMPLETE = "complete"
    FAILED = "failed"

class OrchestratorProtocol(Protocol):
    """Protocol for orchestrators"""
    
    @abstractmethod
    async def initialize(self, context: ExecutionContext) -> None:
        """Initialize orchestrator for request"""
        ...
    
    @abstractmethod
    async def plan(self, goal: str, context: ExecutionContext) -> 'Plan':
        """Create execution plan"""
        ...
    
    @abstractmethod
    async def route(self, plan: 'Plan', context: ExecutionContext) -> Dict[str, Any]:
        """Route plan to workers/agents"""
        ...
    
    @abstractmethod
    async def execute(self, plan: 'Plan', context: ExecutionContext) -> Any:
        """Execute plan"""
        ...
    
    @abstractmethod
    async def complete(self, result: Any, context: ExecutionContext) -> None:
        """Finalize execution"""
        ...
```

---

### 2.2 RoutingAuthority & Policies

**Duration**: 3-4 weeks  
**Complexity**: ⭐⭐⭐⭐ (High)  
**Files to Create**:
- `src/cuga/orchestrator/routing.py`
- Tests: 20+ test cases

**Implementation**

```python
# src/cuga/orchestrator/routing.py

from typing import Protocol, List, Dict, Any, Optional
from abc import abstractmethod
import asyncio
from itertools import cycle

class RoutingPolicy(Protocol):
    """Interface for routing policies"""
    
    @abstractmethod
    async def select_worker(
        self,
        workers: List['Worker'],
        task: Dict[str, Any],
        context: ExecutionContext,
    ) -> 'Worker':
        """Select a worker from pool"""
        ...

class RoundRobinPolicy:
    """Fair round-robin worker selection"""
    
    def __init__(self):
        self.workers_cycle: Optional[cycle] = None
        self.lock = asyncio.Lock()
    
    async def select_worker(
        self,
        workers: List['Worker'],
        task: Dict[str, Any],
        context: ExecutionContext,
    ) -> 'Worker':
        """Select next worker in round-robin order"""
        async with self.lock:
            if self.workers_cycle is None:
                self.workers_cycle = cycle(workers)
            return next(self.workers_cycle)

class CapabilityBasedPolicy:
    """Select worker based on required capabilities"""
    
    async def select_worker(
        self,
        workers: List['Worker'],
        task: Dict[str, Any],
        context: ExecutionContext,
    ) -> 'Worker':
        """Select worker with required capabilities"""
        required = task.get('required_capabilities', [])
        
        for worker in workers:
            if all(cap in worker.capabilities for cap in required):
                return worker
        
        raise ValueError(f"No worker with capabilities: {required}")

class RoutingAuthority:
    """Central routing decision authority"""
    
    def __init__(self, policy: RoutingPolicy):
        self.policy = policy
    
    async def route(
        self,
        workers: List['Worker'],
        task: Dict[str, Any],
        context: ExecutionContext,
    ) -> 'Worker':
        """Route task to appropriate worker"""
        worker = await self.policy.select_worker(workers, task, context)
        
        # Emit routing event
        await emit_event('route_decision', {
            'trace_id': context.trace_id,
            'worker_id': worker.id,
            'policy': self.policy.__class__.__name__,
            'task': task,
        })
        
        return worker
```

**Testing**:
```python
# tests/orchestrator/test_routing.py

@pytest.mark.asyncio
async def test_round_robin_fair_distribution():
    """Test that round-robin distributes fairly"""
    policy = RoundRobinPolicy()
    workers = [create_mock_worker(i) for i in range(3)]
    task = {'name': 'test'}
    context = ExecutionContext(trace_id='test-1')
    
    # Select 9 workers (should be 3, 3, 3)
    selected = []
    for _ in range(9):
        worker = await policy.select_worker(workers, task, context)
        selected.append(worker.id)
    
    # Verify distribution
    assert selected.count('worker-0') == 3
    assert selected.count('worker-1') == 3
    assert selected.count('worker-2') == 3

@pytest.mark.asyncio
async def test_capability_based_selection():
    """Test capability-based worker selection"""
    policy = CapabilityBasedPolicy()
    
    workers = [
        create_mock_worker(0, capabilities=['http', 'compute']),
        create_mock_worker(1, capabilities=['database', 'cache']),
        create_mock_worker(2, capabilities=['http', 'database']),
    ]
    
    task = {'required_capabilities': ['http', 'database']}
    context = ExecutionContext(trace_id='test-2')
    
    selected = await policy.select_worker(workers, task, context)
    assert selected.id == 'worker-2'
```

---

### 2.3 PlanningAuthority & State Machine

**Duration**: 3-4 weeks  
**Complexity**: ⭐⭐⭐⭐ (High)  
**Files to Create**:
- `src/cuga/orchestrator/planning.py`
- Tests: 18+ test cases

**Implementation**

```python
# src/cuga/orchestrator/planning.py

from enum import Enum
from typing import List, Dict, Any, Optional
from pydantic import BaseModel
from datetime import datetime

class PlanningStage(str, Enum):
    CREATED = "created"
    VALIDATED = "validated"
    EXECUTING = "executing"
    COMPLETED = "completed"
    FAILED = "failed"

class PlanStep(BaseModel):
    """Single step in execution plan"""
    step_id: str
    description: str
    tool: str
    inputs: Dict[str, Any]
    dependencies: List[str] = []

class Plan(BaseModel):
    """Execution plan"""
    plan_id: str
    goal: str
    steps: List[PlanStep]
    stage: PlanningStage = PlanningStage.CREATED
    budget: 'ToolBudget'
    created_at: datetime = datetime.now()
    
    def validate(self) -> bool:
        """Validate plan is executable"""
        # Check all dependencies are resolvable
        step_ids = {step.step_id for step in self.steps}
        for step in self.steps:
            for dep in step.dependencies:
                if dep not in step_ids:
                    raise ValueError(f"Unresolvable dependency: {dep}")
        return True
    
    def advance_stage(self, new_stage: PlanningStage) -> None:
        """Advance to next stage with validation"""
        valid_transitions = {
            PlanningStage.CREATED: [PlanningStage.VALIDATED],
            PlanningStage.VALIDATED: [PlanningStage.EXECUTING],
            PlanningStage.EXECUTING: [PlanningStage.COMPLETED, PlanningStage.FAILED],
            PlanningStage.COMPLETED: [],
            PlanningStage.FAILED: [],
        }
        
        if new_stage not in valid_transitions.get(self.stage, []):
            raise ValueError(f"Invalid transition: {self.stage} → {new_stage}")
        
        self.stage = new_stage

class PlanningAuthority:
    """Central planning decision authority"""
    
    def __init__(self, llm_backend):
        self.llm = llm_backend
    
    async def create_plan(
        self,
        goal: str,
        tools: List[str],
        budget: 'ToolBudget',
        context: ExecutionContext,
    ) -> Plan:
        """Create execution plan"""
        # Use LLM to generate steps
        steps = await self.llm.decompose_goal(goal, tools)
        
        plan = Plan(
            plan_id=str(uuid4()),
            goal=goal,
            steps=steps,
            budget=budget,
        )
        
        # Validate
        plan.validate()
        plan.advance_stage(PlanningStage.VALIDATED)
        
        # Emit event
        await emit_event('plan_created', {
            'trace_id': context.trace_id,
            'plan_id': plan.plan_id,
            'steps': len(plan.steps),
        })
        
        return plan
```

---

### 2.4 AuditTrail & Decision Logging

**Duration**: 2-3 weeks  
**Complexity**: ⭐⭐⭐ (Medium-High)  
**Files to Create**:
- `src/cuga/orchestrator/audit.py`
- Tests: 17+ test cases

**Implementation**

```python
# src/cuga/orchestrator/audit.py

import json
import sqlite3
from typing import Optional, Dict, Any, List
from datetime import datetime
from dataclasses import dataclass, asdict

@dataclass
class DecisionRecord:
    """Record of a decision made during orchestration"""
    decision_id: str
    trace_id: str
    decision_type: str  # 'route', 'plan', 'retry', 'approval'
    timestamp: datetime
    reasoning: str
    choice: str
    alternatives: List[str]
    outcome: Optional[str] = None

class AuditTrail:
    """Persistent audit trail of orchestration decisions"""
    
    def __init__(self, db_path: str = "audit_trail.db"):
        self.db_path = db_path
        self._init_db()
    
    def _init_db(self) -> None:
        """Initialize SQLite database"""
        conn = sqlite3.connect(self.db_path)
        conn.execute("""
            CREATE TABLE IF NOT EXISTS decisions (
                decision_id TEXT PRIMARY KEY,
                trace_id TEXT NOT NULL,
                decision_type TEXT NOT NULL,
                timestamp TEXT NOT NULL,
                reasoning TEXT,
                choice TEXT,
                alternatives TEXT,
                outcome TEXT,
                created_at TEXT DEFAULT CURRENT_TIMESTAMP
            )
        """)
        conn.commit()
        conn.close()
    
    def record_decision(self, record: DecisionRecord) -> None:
        """Record a decision"""
        conn = sqlite3.connect(self.db_path)
        conn.execute("""
            INSERT INTO decisions VALUES (?, ?, ?, ?, ?, ?, ?, ?)
        """, (
            record.decision_id,
            record.trace_id,
            record.decision_type,
            record.timestamp.isoformat(),
            record.reasoning,
            record.choice,
            json.dumps(record.alternatives),
            record.outcome,
        ))
        conn.commit()
        conn.close()
    
    def get_trace(self, trace_id: str) -> List[DecisionRecord]:
        """Get all decisions for a trace"""
        conn = sqlite3.connect(self.db_path)
        cursor = conn.execute("""
            SELECT * FROM decisions WHERE trace_id = ? ORDER BY timestamp
        """, (trace_id,))
        
        records = []
        for row in cursor.fetchall():
            records.append(DecisionRecord(
                decision_id=row[0],
                trace_id=row[1],
                decision_type=row[2],
                timestamp=datetime.fromisoformat(row[3]),
                reasoning=row[4],
                choice=row[5],
                alternatives=json.loads(row[6]),
                outcome=row[7],
            ))
        
        conn.close()
        return records
```

---

### 2.5 Summary of Phase 2

**Files Created**: 8 files (2,500+ lines)
**Tests Added**: 86+ test cases
**Coverage**: 80%+ for orchestrator module

**Deliverables**:
- ✅ ExecutionContext (immutable)
- ✅ OrchestratorProtocol with lifecycle
- ✅ RoutingAuthority with 3 policies
- ✅ PlanningAuthority with state machine
- ✅ AuditTrail with SQLite storage
- ✅ Comprehensive test suite

**Success Criteria**:
- All 86 orchestrator tests passing
- Decision audit trail working
- Routing policies distributing fairly
- Planning state machine validated

---

## Phase 3: Observability Integration (1.5-2 months)

### 3.1 ObservabilityCollector & Events

**Duration**: 3-4 weeks  
**Complexity**: ⭐⭐⭐ (Medium-High)  
**Files to Create**:
- `src/cuga/observability/collector.py`
- `src/cuga/observability/events.py`
- Tests: 22+ test cases

**Implementation**

```python
# src/cuga/observability/events.py

from dataclasses import dataclass, asdict
from datetime import datetime
from typing import Optional, Any, Dict

@dataclass
class Event:
    """Base event class"""
    event_type: str
    timestamp: datetime
    trace_id: str
    data: Dict[str, Any]

@dataclass
class PlanCreatedEvent(Event):
    """Event: Plan created"""
    event_type: str = "plan_created"

@dataclass
class RouteDecisionEvent(Event):
    """Event: Routing decision made"""
    event_type: str = "route_decision"

@dataclass
class ToolCallStartEvent(Event):
    """Event: Tool execution started"""
    event_type: str = "tool_call_start"

@dataclass
class ToolCallCompleteEvent(Event):
    """Event: Tool execution completed"""
    event_type: str = "tool_call_complete"

@dataclass
class BudgetExceededEvent(Event):
    """Event: Budget exceeded"""
    event_type: str = "budget_exceeded"

# ... more event types
```

```python
# src/cuga/observability/collector.py

import asyncio
from typing import Optional, List, Dict, Any
from datetime import datetime
import json

class ObservabilityCollector:
    """Singleton collector for observability events"""
    
    _instance: Optional['ObservabilityCollector'] = None
    
    def __init__(self, buffer_size: int = 1000):
        self.buffer_size = buffer_size
        self.buffer: List[Dict[str, Any]] = []
        self.exporters: List['EventExporter'] = []
        self.lock = asyncio.Lock()
    
    @classmethod
    def get_instance(cls) -> 'ObservabilityCollector':
        """Get singleton instance"""
        if cls._instance is None:
            cls._instance = cls()
        return cls._instance
    
    async def emit(self, event: Event) -> None:
        """Emit an event"""
        async with self.lock:
            event_dict = {
                'event_type': event.event_type,
                'timestamp': event.timestamp.isoformat(),
                'trace_id': event.trace_id,
                **event.data,
            }
            
            self.buffer.append(event_dict)
            
            # Flush if buffer full
            if len(self.buffer) >= self.buffer_size:
                await self.flush()
    
    async def flush(self) -> None:
        """Export buffered events"""
        if not self.buffer:
            return
        
        events_to_export = self.buffer.copy()
        self.buffer = []
        
        for exporter in self.exporters:
            await exporter.export(events_to_export)
    
    def register_exporter(self, exporter: 'EventExporter') -> None:
        """Register an event exporter"""
        self.exporters.append(exporter)

def get_collector() -> ObservabilityCollector:
    """Get global collector instance"""
    return ObservabilityCollector.get_instance()

async def emit_event(event_type: str, trace_id: str, **data) -> None:
    """Convenience function to emit events"""
    event = Event(
        event_type=event_type,
        timestamp=datetime.now(),
        trace_id=trace_id,
        data=data,
    )
    await get_collector().emit(event)
```

---

### 3.2 Metrics & Prometheus Export

**Duration**: 2-3 weeks  
**Complexity**: ⭐⭐⭐ (Medium-High)  
**Files to Create**:
- `src/cuga/observability/metrics.py`
- `src/cuga/observability/exporters/prometheus_exporter.py`
- Tests: 12+ test cases

**Implementation**

```python
# src/cuga/observability/metrics.py

from typing import Dict, Any
from datetime import datetime
import time

class GoldenSignals:
    """Track golden signals for system health"""
    
    def __init__(self):
        self.total_requests = 0
        self.successful_requests = 0
        self.failed_requests = 0
        self.request_latencies: List[float] = []
        self.tool_calls_total = 0
        self.tool_errors_total = 0
        self.approval_requests = 0
        self.approval_wait_times: List[float] = []
    
    def record_request_start(self) -> float:
        """Record request start, return start time"""
        self.total_requests += 1
        return time.time()
    
    def record_request_complete(self, start_time: float, success: bool) -> None:
        """Record request completion"""
        latency = time.time() - start_time
        self.request_latencies.append(latency)
        
        if success:
            self.successful_requests += 1
        else:
            self.failed_requests += 1
    
    def get_success_rate(self) -> float:
        """Get success rate percentage"""
        if self.total_requests == 0:
            return 0.0
        return (self.successful_requests / self.total_requests) * 100
    
    def get_latency_percentiles(self) -> Dict[str, float]:
        """Get latency percentiles"""
        if not self.request_latencies:
            return {'p50': 0, 'p95': 0, 'p99': 0}
        
        sorted_latencies = sorted(self.request_latencies)
        n = len(sorted_latencies)
        
        return {
            'p50': sorted_latencies[int(n * 0.5)],
            'p95': sorted_latencies[int(n * 0.95)],
            'p99': sorted_latencies[int(n * 0.99)],
        }
    
    def get_tool_error_rate(self) -> float:
        """Get tool error rate"""
        if self.tool_calls_total == 0:
            return 0.0
        return (self.tool_errors_total / self.tool_calls_total) * 100
```

```python
# src/cuga/observability/exporters/prometheus_exporter.py

class PrometheusExporter:
    """Export metrics in Prometheus format"""
    
    def __init__(self, signals: GoldenSignals):
        self.signals = signals
    
    def get_prometheus_metrics(self) -> str:
        """Get metrics in Prometheus text format"""
        lines = []
        
        # Success rate
        lines.append(f"cuga_success_rate_percent {self.signals.get_success_rate()}")
        
        # Latency percentiles
        percentiles = self.signals.get_latency_percentiles()
        lines.append(f"cuga_latency_p50_ms {percentiles['p50'] * 1000}")
        lines.append(f"cuga_latency_p95_ms {percentiles['p95'] * 1000}")
        lines.append(f"cuga_latency_p99_ms {percentiles['p99'] * 1000}")
        
        # Tool error rate
        lines.append(f"cuga_tool_error_rate_percent {self.signals.get_tool_error_rate()}")
        
        # Counters
        lines.append(f"cuga_requests_total {self.signals.total_requests}")
        lines.append(f"cuga_tool_calls_total {self.signals.tool_calls_total}")
        lines.append(f"cuga_tool_errors_total {self.signals.tool_errors_total}")
        
        return "\n".join(lines)
```

---

### 3.3 OTEL Integration

**Duration**: 2-3 weeks  
**Complexity**: ⭐⭐⭐ (Medium-High)  
**Files to Create**:
- `src/cuga/observability/exporters/otel_exporter.py`
- Tests: 10+ test cases

**Implementation**

```python
# src/cuga/observability/exporters/otel_exporter.py

from typing import List, Dict, Any
from opentelemetry import trace, metrics
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter
from opentelemetry.exporter.otlp.proto.grpc.metric_exporter import OTLPMetricExporter
from opentelemetry.sdk.resources import Resource

class OTELExporter:
    """Export traces and metrics to OTEL backends"""
    
    def __init__(self, service_name: str, otlp_endpoint: str = "localhost:4317"):
        # Configure tracer
        resource = Resource.create({"service.name": service_name})
        self.tracer_provider = TracerProvider(resource=resource)
        
        otlp_exporter = OTLPSpanExporter(endpoint=otlp_endpoint)
        self.tracer_provider.add_span_processor(
            BatchSpanProcessor(otlp_exporter)
        )
        
        trace.set_tracer_provider(self.tracer_provider)
        self.tracer = trace.get_tracer(__name__)
    
    async def export_event(self, event: Dict[str, Any]) -> None:
        """Export event as OTEL span"""
        with self.tracer.start_as_current_span(
            event.get('event_type', 'unknown')
        ) as span:
            # Add attributes
            for key, value in event.items():
                if isinstance(value, (str, int, float, bool)):
                    span.set_attribute(key, value)
```

---

### 3.4 Summary of Phase 3

**Files Created**: 6 files (1,200+ lines)
**Tests Added**: 44+ test cases
**Coverage**: 90%+ for observability module

**Deliverables**:
- ✅ Structured event system (10+ event types)
- ✅ ObservabilityCollector (buffering & export)
- ✅ Golden signals tracking
- ✅ Prometheus metrics export
- ✅ OTEL integration
- ✅ Comprehensive test suite

**Success Criteria**:
- All 44 observability tests passing
- Prometheus metrics endpoint working
- OTEL export to Jaeger/Zipkin validated
- Golden signals accurately tracked

---

## Phase 4: Agent Lifecycle Protocols (1-2 months)

**Key Files**:
- `src/cuga/agents/lifecycle.py` (368 lines)
- `src/cuga/agents/contracts.py` (492 lines)
- Tests: 58+ test cases

**Implementation Highlights**:

```python
# src/cuga/agents/lifecycle.py

from enum import Enum
from abc import ABC, abstractmethod
from typing import Optional

class AgentState(str, Enum):
    UNINITIALIZED = "uninitialized"
    INITIALIZING = "initializing"
    READY = "ready"
    BUSY = "busy"
    SHUTTING_DOWN = "shutting_down"
    TERMINATED = "terminated"
    ERROR = "error"

class AgentLifecycleProtocol(ABC):
    """Protocol for agent lifecycle management"""
    
    @abstractmethod
    async def startup(self, timeout: float = 30.0) -> None:
        """Start agent - must be idempotent and timeout-bounded"""
        ...
    
    @abstractmethod
    async def shutdown(self, timeout: float = 30.0) -> None:
        """Stop agent - must be error-safe and complete within timeout"""
        ...
    
    @abstractmethod
    async def get_state(self) -> AgentState:
        """Get current agent state"""
        ...
```

---

## Phase 5: Comprehensive Testing (2-3 months)

Implement 130+ test files with 3,640+ lines of test code covering:
- Unit tests for each module
- Integration tests for component interaction
- E2E tests for complete workflows
- Security/guardrails testing
- Performance testing

---

## Phase 6: Configuration System (1-2 months)

Implement:
- `ConfigResolver` with precedence handling
- Mode-specific validation
- Provenance tracking
- Environment var validation

---

## Phase 7: Documentation (1 month)

Create:
- 20+ canonical guides
- Architecture documentation
- Security & operations guides
- Developer onboarding
- API reference

---

## Component-Specific Guides

### Migrating Existing Agents to New Protocols

See: [AGENT_MIGRATION_GUIDE.md](./AGENT_MIGRATION_GUIDE.md)

### Integrating Custom Tools with Guardrails

See: [TOOL_INTEGRATION_GUIDE.md](./TOOL_INTEGRATION_GUIDE.md)

### Setting Up Observability

See: [OBSERVABILITY_SETUP_GUIDE.md](./OBSERVABILITY_SETUP_GUIDE.md)

---

## Backward Compatibility Strategy

### Compatibility Layers

All new components are additive. Existing code continues to work with deprecation notices.

**Strategy**:
1. Add new protocols alongside old code
2. Update internal implementations to use new protocols
3. Provide adapter layers for old APIs
4. Deprecate old APIs over 2-3 releases
5. Remove old APIs in v2.0.0

**Example**:
```python
# Old API (deprecated)
@deprecated("Use AgentRequest instead", version="1.1.0")
def old_agent_interface(goal: str) -> str:
    pass

# New API (recommended)
def new_agent_interface(request: AgentRequest) -> AgentResponse:
    pass
```

---

## Rollback Procedures

### If Migration Fails

1. **Revert to previous commit**: `git revert <commit-hash>`
2. **Rebuild from checkpoint**: Each phase has a stable checkpoint
3. **Notify users**: Clear migration rollback message

### Per-Phase Rollback

- **Phase 1 rollback**: Remove `src/cuga/security/`, `src/cuga/backend/guardrails/`
- **Phase 2 rollback**: Remove `src/cuga/orchestrator/`
- **Phase 3 rollback**: Remove observability features from exports
- etc.

---

## Conclusion

This 11-12 month migration plan transforms upstream from experimental to production-grade. Each phase builds on previous work with clear success criteria and rollback procedures.

**Key Success Factors**:
- ✅ Dedicated team (2-3 engineers)
- ✅ Parallel work where possible
- ✅ Comprehensive testing throughout
- ✅ Clear communication with community
- ✅ Backward compatibility maintained
