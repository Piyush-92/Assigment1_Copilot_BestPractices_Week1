# Design Guidelines: Feasibility Checker MVP – Simplicity First

## **Core Principle**
Build a **minimum viable system** that solves the core problem (feasibility assessment in ≤48 hours) without over-engineering. Favor:
- **Single responsibility** per component
- **Synchronous workflows** where possible (async only for long-running jobs)
- **Flat data models** (denormalize where it reduces queries)
- **Simple scoring formulas** (transparent, not ML-heavy in MVP)
- **Kickstart with mocks** (no external APIs until proven)

---

## **1. SIMPLICITY RULES**

### **1.1 Start with Mocks, Not Real Integrations**

| System | MVP Approach | Why |
|--------|--------------|-----|
| ADO API | JSON file upload (user pastes epic list) | Skip auth/OAuth complexity. User controls input. |
| Git Repos | Parse uploaded `.txt` manifest (repo name, LOC, modules) | Avoid clone/auth overhead. Still validates estimation logic. |
| AI Embeddings | Skip in MVP. Use keyword matching + manual hints only. | Defer semantic matching to Phase 2. 80/20 rule. |
| OpenAI API | Not needed for MVP. Use simple text similarity. | Reduce external dependencies, cost, latency. |

**Trade-off:** Less "magical" but fully testable and deployable in Week 1.

---

### **1.2 Single Input Format: Structured Data Only**

**Instead of:** Parsing Confluence, Swagger, wikis (variable formats, parsing errors)

**Use:** A simple **CSV or JSON template** that user fills in:

```
epic_id,title,description,acceptance_criteria
EP-101,User Auth,"Add login page, JWT tokens","AC1: Login form\nAC2: JWT validation"
EP-102,Dashboard,"Create landing page","AC1: Charts\nAC2: Widgets"

---

repo_name,language,total_loc,module1,loc1,module2,loc2,...
backend-api,python,120000,auth,15000,dashboard,25000,...
frontend-web,typescript,80000,ui-components,30000,pages,20000,...
```

**Benefit:** No parsing complexity, fully deterministic, testable.

---

### **1.3 Effort Formula: Dead Simple**

**Current formula is overcomplicated.** Simplify to:

```python
base_effort = (total_loc_impacted / 1000) * 2  # 2 points per 1K LOC

role_allocation = {
    "backend": 0.5,
    "frontend": 0.3,
    "qa": 0.15,
    "devops": 0.05
}

confidence_multiplier = {
    "high_mapping": 1.0,
    "medium_mapping": 1.3,  # spike factor
    "low_mapping": 1.5
}

final_effort = base_effort * role_factor * confidence_multiplier
```

**No:** Complex cyclomatic complexity scanning, deprecated tech detection, team velocity curves.

**Why:** Transparent, auditable by PMs, fast to calculate.

---

### **1.4 Confidence Scoring: Three Levels Only**

```python
confidence_level = {
    "HIGH": {
        "condition": "epic_keyword_matches_module_name >= 0.8",
        "recommendation": "GO",
        "spike_needed": False
    },
    "MEDIUM": {
        "condition": "0.5 <= match_score < 0.8 OR manual_hint_provided",
        "recommendation": "SPIKE (1–2 week exploratory)",
        "spike_needed": True
    },
    "LOW": {
        "condition": "match_score < 0.5 OR no_mapping_found",
        "recommendation": "DE-SCOPE or deep analysis + 2-week spike",
        "spike_needed": True
    }
}
```

**Binary rules, no gradients. Clear decision points.**

---

## **2. SMALL, TESTABLE PIECES**

### **2.1 Decompose by Data Flow, Not Architecture**

Instead of 20+ service classes, organize by **pipeline stages**:

```
Input → Normalize → Map → Estimate → Risk Detect → Report
```

Each stage:
- Takes immutable input
- Returns immutable output
- Has ≤50 lines of logic
- Fully unit-testable with fixtures

### **2.2 Minimal Component Set for MVP**

**Keep it to 6 core modules:**

| Module | Lines | Purpose |
|--------|-------|---------|
| `inputs.py` | 150 | Load CSV/JSON, validate schema |
| `mapper.py` | 200 | Epic ↔ module matching (keyword + manual hints) |
| `estimator.py` | 100 | Formula application (LOC → effort) |
| `dependency.py` | 150 | Build simple graph, topological sort |
| `risk_flags.py` | 100 | Basic risk detection (test coverage, LOC thresholds) |
| `report.py` | 200 | Render Markdown/CSV tables |

**Total API backend: ~900 LOC for MVP.** Not 5000+.

### **2.3 No Async in Week 1**

**MVP runs synchronously:**
- User uploads CSV → POST `/analyses`
- Block for ≤30 seconds (typical analysis time)
- Return job ID + full report

**Async (Celery) only if:**
- Analysis time exceeds 60 seconds
- Scale to 100+ concurrent users
- Add in Week 3 if needed.

**Benefit:** Zero Redis/Celery complexity, easier debugging.

---

### **2.4 Database: Defer Until Week 2**

**Week 1:** All data in memory + JSON files.
- Load inputs.json
- Run pipeline
- Write outputs to `reports/job_id.json`
- User can retry/refine

**Week 2:** Add PostgreSQL for:
- Job history
- Approval audit trail
- Search/filtering

**Why:** Unblock API + report logic from DB complexity.

---

## **3. AVOID COMPLEX ARCHITECTURE**

### **3.1 No Microservices, No Event Bus**

One monolithic FastAPI app with 4 endpoints:

```python
@app.post("/analyses")
def start_analysis(config: AnalysisInput):
    """Run full analysis synchronously."""
    result = pipeline(config)
    return {"job_id": result.id, "report": result.markdown}

@app.get("/analyses/{job_id}")
def get_analysis(job_id: str):
    """Fetch prior result from JSON storage."""
    return load_report(job_id)

@app.get("/analyses/{job_id}/report/csv")
def export_csv(job_id: str):
    """Export as CSV."""
    return generate_csv(load_report(job_id))

@app.post("/approvals/{job_id}")
def submit_approval(job_id: str, approval: ApprovalInput):
    """Record approval decision."""
    return save_approval(job_id, approval)
```

**That's it. Four endpoints handle the entire MVP flow.**

### **3.2 No Semantic Matching (Layer 3) in MVP**

**Removed from Week 1:**
- OpenAI embeddings API
- Vector database (pgvector)
- Cosine similarity matching
- Model versioning

**Stays:**
- Keyword matching (simple token intersection)
- Manual hints (user-provided map)

**Re-add in Phase 2** once basic flow is validated.

### **3.3 No Web UI in Week 1**

Ship only **CLI + JSON export** in MVP:

```bash
python -m feasibility_checker analyze input.csv --output report.md
```

User:
1. Fills CSV manually
2. Runs CLI
3. Gets Markdown report
4. If happy, approves via email reply
5. If changes, re-runs with updated CSV

**Add React UI in Week 3** once API is stable.

### **3.4 No Role-Based Access Control (RBAC) in MVP**

**Skip:**
- User authentication
- PM/Eng Lead/Architect roles
- Permission matrix

**Assume:** All users trusted, small team (≤20 people).

**Add:** Simple role labels in approval JSON (no enforcement).

**Re-add Auth in Phase 2** if multi-org needed.

---

## **4. DECISION TREE: SIMPLE VS. COMPLEX**

```
Question: Should we add feature X?

Is it needed for core use case (feasibility report in ≤48h)?
├─ NO → De-scope to Phase 2
└─ YES:
    Can we do it in <40 LOC with <2 test cases?
    ├─ NO → Simplify or break into smaller pieces
    └─ YES:
        Does it require new external service/API?
        ├─ YES → Mock it, defer until Phase 2
        └─ NO → Add it
```

---

## **5. TEST STRATEGY: MINIMAL BUT COMPLETE**

### **Unit Tests (30–40% coverage, focus on logic)**

```python
# test_mapper.py
def test_exact_keyword_match():
    epics = [Epic(id="EP1", title="User Authentication")]
    modules = [Module(name="auth_service")]
    assert mapper.find_match(epics[0], modules) == modules[0]

def test_manual_hint_overrides_keyword():
    epics = [Epic(id="EP1", title="Dashboard")]
    modules = [Module(name="reports"), Module(name="ui")]
    hints = {"EP1": "ui"}  # PM says Dashboard → ui module
    assert mapper.apply_hints(epics[0], modules, hints) == modules[1]

# test_estimator.py
def test_base_effort_formula():
    loc = 5000
    expected = (5000 / 1000) * 2  # 10 story points
    assert estimator.estimate_base_effort(loc) == expected

# test_report.py
def test_report_includes_all_epics():
    analysis = AnalysisResult(epics=[EP1, EP2, EP3], ...)
    report = reporter.generate_markdown(analysis)
    assert "EP-101" in report
    assert "EP-102" in report
```

**No mocking of external APIs, no integration tests in Week 1.**

### **Integration Test (Week 2)**

One end-to-end test with sample data:

```python
def test_full_pipeline():
    input_csv = "test_fixtures/sample_project.csv"
    config = parse_csv(input_csv)
    result = run_analysis(config)
    assert result.total_effort > 0
    assert len(result.risks) > 0
    assert result.report_markdown is not None
```

### **Manual Smoke Test (Pilot Project)**

- 8–10 epics
- 2–3 repos
- Run analysis
- PM validates mappings match reality
- Effort estimates within 20%

---

## **6. DELIVERABLES: WEEK-BY-WEEK SIMPLICITY**

### **Week 1: Core Pipeline**
- ✓ CSV input parser
- ✓ Epic ↔ Module mapper (keyword + hints)
- ✓ Effort estimator (simple formula)
- ✓ Risk flags (test coverage %, LOC thresholds)
- ✓ Markdown report generator
- ✓ 4 REST endpoints
- ✓ Unit tests (all happy paths)
- ✓ Deploy: Docker + local PostgreSQL

**Output:** Working API, user fills CSV, gets report in 30 sec.

### **Week 2: Persistence + Workflow**
- ✓ PostgreSQL schema (minimal: jobs, approvals, reports)
- ✓ Job history (list, search)
- ✓ Approval workflow (PM → Eng Lead → Arch, simple email notifications)
- ✓ CSV/JSON export
- ✓ Integration tests

**Output:** Multi-user support, audit trail.

### **Week 3: Web UI + Polish**
- ✓ React app (ProjectSetup → Launch → Report)
- ✓ Progress indicator
- ✓ Approval UI
- ✓ Error handling + logging
- ✓ Performance optimization

**Output:** Full MVC stack, ready for beta.

### **Week 4: Testing + Hardening**
- ✓ Pilot project analysis (8–10 epics)
- ✓ Bug fixes
- ✓ Documentation
- ✓ Performance baseline (target: report in ≤24h for 500K LOC)

**Output:** MVP production-ready.

---

## **7. WHAT'S EXPLICITLY OUT OF MVP**

| Feature | Reason | Phase |
|---------|--------|-------|
| Semantic AI matching | Adds OpenAI cost + latency. Keyword matching sufficient. | Phase 2 |
| Code complexity scanning (AST parsing) | Requires language-specific parsers. Simple LOC metric enough. | Phase 2 |
| Test coverage extraction | Needs coverage tool integration (pytest, Jest). Skip for MVP. | Phase 2 |
| Deprecated tech detection | Domain-specific (Java.Struts, Node.Express). Too many rules. | Phase 2 |
| Team capacity/velocity | Needs Jira/ADO historical data. Out of scope. | Phase 2 |
| Web scraping docs | Brittle. Use structured input instead. | Never |
| Multi-language code parsing | Use LOC count, not AST. Simpler, works everywhere. | Phase 2 |
| Real-time collaboration (WebSocket) | Overkill for async approval flow. Email + polling OK. | Phase 3 |
| SSO/OAuth | Assume trusted users. Add if multi-org needed. | Phase 2 |

---

## **8. ANTI-PATTERNS: WHAT TO AVOID**

| Anti-Pattern | Why It Fails | Alternative |
|--------------|-------------|-------------|
| Build all layers in parallel | Integration hell, unclear dependencies | Layer by layer: API → DB → UI |
| Use fancy ML in MVP | Reduces interpretability, adds cost/latency | Simple keyword matching + manual hints |
| Async from day 1 | Debugging nightmare, hidden bugs | Sync until >60 sec runtime |
| Complex ORM (SQLAlchemy) in Week 1 | Overkill for 8 tables, slow to test | Raw SQL or lightweight ORM in Week 2 |
| Docker/K8s setup on Day 1 | Distraction from logic | Single Docker image, scale in Phase 2 |
| 100% test coverage mandate | False sense of security, slows development | 40–50% coverage, focus on logic paths |
| Enum/Union types for everything | Over-specification, rigidity | Dicts and strings, add validation layer |

---

## **9. CODE STYLE RULES**

### **Python**
```python
# ✓ GOOD: Flat, transparent
def estimate_effort(loc: int, confidence: str) -> float:
    base = (loc / 1000) * 2
    multiplier = {"HIGH": 1.0, "MEDIUM": 1.3, "LOW": 1.5}[confidence]
    return base * multiplier

# ✗ BAD: Nested, obscure
def estimate_effort(loc, confidence, **kwargs):
    return (loc / 1000) * 2 * (
        1.0 if confidence == "HIGH" else
        (1.3 if confidence == "MEDIUM" else 1.5 if not kwargs.get("skip_multiplier") else ...)
    )
```

### **Type Hints (Always)**
```python
# Input/output types explicit
def map_epic_to_modules(epic: Epic, modules: List[Module], hints: Dict[str, str]) -> List[Mapping]:
    ...
```

### **No Deep Nesting**
```python
# ✗ BAD
for epic in epics:
    for module in modules:
        if condition1:
            if condition2:
                for dependency in get_deps(module):
                    ...

# ✓ GOOD
candidates = [(epic, module) for epic in epics for module in modules if condition1 and condition2]
for epic, module in candidates:
    process(epic, module, get_deps(module))
```

---

## **10. SUCCESS CRITERIA (SIMPLIFIED)**

At end of Week 4 MVP, measure:

1. **Functionality:**
   - [ ] Report generated in ≤24 hours for 500K LOC
   - [ ] ≥80% of epics mapped (auto or manual hint)
   - [ ] Effort estimates within ±25% of expert review

2. **Code Quality:**
   - [ ] Zero critical bugs
   - [ ] ≤3 P1 bugs acceptable
   - [ ] 40%+ unit test coverage (happy paths)
   - [ ] <1000 LOC per module

3. **Usability:**
   - [ ] PM can run analysis without dev support
   - [ ] Report decision (GO/SPIKE/DE-SCOPE) clear within 5 min of reading

4. **Operations:**
   - [ ] Deployable via single Docker command
   - [ ] Zero external API dependencies (all mocked/local)
   - [ ] Logs show analysis pipeline clearly

---

## **SUMMARY: THREE LAWS OF MVP SIMPLICITY**

1. **If you can't explain it in 2 sentences, simplify it.**
2. **If it requires a new external service, defer it to Phase 2.**
3. **If the test is harder than the code, your code is too complex.**

Build fast, validate quickly, iterate based on user feedback. **Complexity can wait.**
