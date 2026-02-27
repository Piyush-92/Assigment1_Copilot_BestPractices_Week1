# Feasibility Checker — Technical Architecture Document

**Version:** 1.0  
**Date:** February 27, 2026  
**Purpose:** AI Agentic Architecture for Multi-Repo Feasibility Analysis & Effort Estimation  
**Audience:** Product Managers, Engineering Leads, Architects, Development Teams  

---

## Executive Summary

### Problem Statement
Product Managers and Engineering Leads lack a rapid, evidence-backed method to assess whether a new feature or project is feasible given existing code complexity, dependencies, and team capacity. Traditional feasibility analysis is manual, subjective, and takes weeks—delaying investment decisions on the roadmap.

### Solution
**Feasibility Checker** is an AI-driven agentic system that:
- Ingests structured requirements (Jira epics/user stories), code repositories (4–5 repos, ~500K LOC), and architecture docs
- Analyzes code structure, module dependencies, and technical metadata
- Maps requirements to code locations (epic → repo → modules → files)
- Identifies blockers, risks, dependencies, and technical debt
- Produces a defensible feasibility report with effort estimates (story points), confidence scores, role/skill requirements, and risk register
- Enables PM/Architect/Eng Lead to make go/spike/de-scope decisions within hours, not weeks

### Key Value Drivers
1. **Decision clarity:** Evidence-backed feasibility assessment (not gut feel)
2. **Planning speed:** Report ready in ≤48 hours (user-configurable SLA)
3. **Risk reduction:** Technical debt, dependencies, and integration risks surfaced early
4. **Team alignment:** Explicit stakeholder approval workflow (PM + Eng Lead + Architect sign-off)
5. **Developer onboarding:** Mapped epics + key files + blockers = fast contributor ramp

### Success Metrics
- **Coverage:** Feasibility report addresses ≥80% of stated requirements per epic
- **Defensibility:** Each estimate backed by code metrics (LOC, module count, complexity flags)
- **Actionability:** PM/Eng Lead can create 1+ high-priority ticket + 2-week spike from report within 1 meeting
- **Adoption:** ≥80% of projects >100K LOC analyzed use this tool within 6 months

---

## System Overview

### High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                    FEASIBILITY CHECKER AGENT                    │
└─────────────────────────────────────────────────────────────────┘

INPUT LAYER:
  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
  │  ADO Work Items  │  │  Git Repos       │  │  Arch Docs       │
  │  (Structured     │  │  (Code structure,│  │  (Confluence,    │
  │   Requirements)  │  │   dependencies)  │  │   Swagger, Wiki) │
  └────────┬─────────┘  └────────┬─────────┘  └────────┬─────────┘
           │                     │                     │
           └─────────────────────┼─────────────────────┘
                                 │
                    ┌────────────▼─────────────┐
                    │  INPUT INGESTION LAYER   │
                    │  (API adapters, parsers) │
                    └────────────┬──────────────┘
                                 │
        ┌────────────────────────┼────────────────────────┐
        │                        │                        │
        ▼                        ▼                        ▼
    ┌──────────────┐      ┌──────────────┐      ┌──────────────┐
    │ Requirement  │      │ Code         │      │ Arch Context │
    │ Store        │      │ Repository   │      │ Store        │
    │ (normalized) │      │ (scanned)    │      │ (enrichment) │
    └──────────────┘      └──────────────┘      └──────────────┘
        │
        └────────────────────────┬────────────────────────┐
                                 │                        │
                    ┌────────────▼──────────────┐  ┌──────▼────────┐
                    │ ANALYSIS & MAPPING LAYER  │  │ Risk/Debt      │
                    │ ┌──────────────────────┐  │  │ Detector       │
                    │ │ Epic → Code Mapper   │  │  └────────────────┘
                    │ │ (multi-layer match)  │  │
                    │ ├──────────────────────┤  │
                    │ │ Effort Estimator     │  │
                    │ │ (role-based, risk-adj)
                    │ ├──────────────────────┤  │
                    │ │ Dependency Analyzer  │  │
                    │ │ (graph + sequencing) │  │
                    │ └──────────────────────┘  │
                    └────────────┬───────────────┘
                                 │
                    ┌────────────▼──────────────┐
                    │  REPORT GENERATION LAYER  │
                    │  (Markdown + CSV + JSON)  │
                    └────────────┬───────────────┘
                                 │
        ┌────────────────────────┼────────────────────────┐
        │                        │                        │
        ▼                        ▼                        ▼
    ┌──────────────┐      ┌──────────────┐      ┌──────────────┐
    │ Feasibility  │      │ Epic Mapping │      │ ADO Tickets  │
    │ Report       │      │ (CSV/Excel)  │      │ (Templates)  │
    │ (Markdown)   │      │              │      │              │
    └──────────────┘      └──────────────┘      └──────────────┘
        │
        └────────────────────────┬────────────────────────┐
                                 │
                    ┌────────────▼──────────────┐
                    │  APPROVAL WORKFLOW        │
                    │  PM → Eng Lead → Arch     │
                    │  (ADO Comments/Sign-off)  │
                    └──────────────────────────┘
```

### Core Components

#### 1. **Input Ingestion Layer**
- **ADO API Adapter:** Extracts work items (user stories, epics), links, acceptance criteria
- **Git Scanner:** Clones/pulls repositories, profiles structure (language, build system, LOC per module)
- **Architecture Parser:** Ingests Confluence/Wiki (markdown), Swagger specs (API contract), manual hints
- **Data Normalizer:** Converts all inputs to unified data model

#### 2. **Requirement Store**
- Normalized epics and user stories with ADO IDs
- Acceptance criteria, epic hierarchy
- Stakeholder tags and priority metadata

#### 3. **Code Repository Snapshot**
- Language, build system, LOC per module/component
- File tree and dependency list
- README/documentation status
- Test coverage (if available)

#### 4. **Analysis & Mapping Layer**

##### 4a: Epic → Code Mapper (Multi-Layer)
- **Layer 1 - Keyword Matching:** Fast, transparent matching
- **Layer 2 - Manual Hints:** PM-provided mappings boost confidence
- **Layer 3 - Semantic AI Matching:** Vector similarity for unmapped epics
- **Output:** Epic-to-module mappings with confidence percentile

##### 4b: Effort Estimator (Role-Based)
- Base effort formula using LOC, module count, language complexity
- Role decomposition: Backend, Frontend, QA, DevOps, Security
- Risk multiplier adjustment for tech debt, dependencies, unknowns
- Confidence scoring based on mapping quality + documentation + test coverage

##### 4c: Dependency Analyzer
- Scan for external dependencies and internal epic dependencies
- Build dependency graph with topological sort
- Identify blockers and suggest implementation order

#### 5. **Risk & Technical Debt Detector**
- Scans for low test coverage, deprecated tech, missing docs, high complexity
- Assigns severity levels: Critical, High, Medium, Low
- Recommends mitigation strategies

#### 6. **Report Generation Layer**
- **Primary output:** Markdown feasibility report (narrative + tables)
- **Secondary outputs:** CSV epic mapping, ADO work item templates, JSON export

#### 7. **Approval Workflow**
- Three-gate approval: PM → Eng Lead → Architect
- Audit trail with timestamps and reviewer comments
- Escalation path for disagreements

---

## Phase 1: MVP (Current Implementation)

### Inputs:
- ADO work items (epics + user stories via REST API)
- Git repositories (read-only clone + structure analysis)
- Architecture docs (manual upload, markdown/wiki links)
- Optional: Manual mapping hints from PM

### Processing Steps:
1. **Ingest & Normalize** (30 min–1 hour)
2. **Map Requirements to Code** (1–2 hours)
3. **Estimate Effort & Risks** (1 hour)
4. **Analyze Dependencies** (30 min)
5. **Generate Report** (30 min)
6. **Approval Workflow** (async, 2–48 hours)

### Output:
- Feasibility report (Markdown)
- Epic mapping (CSV)
- Risk register (Excel)
- ADO draft tickets
- JSON export for downstream tooling

### Target SLA:
≤48 hours (user-configurable: ASAP → 24hr → 48hr)

---

## Effort Estimation Model

### Estimation Formula

```
effort_per_role = (base_effort × role_factor) + spike_multiplier + risk_multiplier

base_effort = f(LOC_impacted, num_modules, avg_complexity_score)

role_factor:
  Backend   = 0.50–0.70
  Frontend  = 0.20–0.40
  QA        = 0.10–0.20
  DevOps    = 0.05–0.15
  Security  = 1 pt fixed

spike_multiplier:
  Low confidence mapping   = 1.3×
  Unclear requirements     = 1.2×
  Unresolved dependencies  = 1.5×

risk_multiplier:
  High risk  = 1.5–2.0
  Medium     = 1.2–1.5
  Low        = 1.0
```

### Confidence Scoring

```
confidence = (mapping_confidence × 0.40) 
           + (doc_completeness × 0.20)
           + (test_coverage_pct × 0.20)
           + (dependency_clarity × 0.20)
```

**Confidence Levels:**
- **High (≥80%):** Full mapping, good docs, solid test coverage → go
- **Medium (50–79%):** Partial mapping or unknowns → spike
- **Low (<50%):** Many unknowns → spike + manual review

---

## Requirements-to-Code Mapping

### Multi-Layer Strategy

#### Layer 1: Keyword Matching (Fast, Transparent)
- Tokenize requirement and module names
- Compute intersection score for ranked matching
- Score ≥0.70 = strong candidate
- Score 0.50–0.70 = moderate (manual review suggested)
- Score <0.50 = weak (try Layer 3)

#### Layer 2: Manual Hints (High Confidence)
- PM provides optional epic → repo/folder mappings
- Direct mapping at 95% confidence + boost

#### Layer 3: Semantic Matching (AI)
- Create embeddings for requirements and modules
- Compute cosine similarity
- Final composite = 0.6 × keyword + 0.3 × semantic + 0.1 × manual hints

### Handling Ambiguity
- Confidence ≥80%: Auto-map (high confidence)
- Confidence 50–79%: Flag as candidate (manual review)
- Confidence <50%: Flag as uncertain (spike recommended)
- No match: Unmapped (requirement-only analysis)

---

## Risk Categories

#### 1. **Technical Debt Risks**
- Low test coverage (<30%)
- Deprecated/EOL tech stack
- Missing/outdated documentation
- High cyclomatic complexity
- Large monolithic files

#### 2. **Dependency Risks**
- Unresolved external APIs
- Blocking inter-epic dependencies
- Circular dependencies
- Version conflicts

#### 3. **Integration Risks**
- Cross-repo changes required
- Shared database schema changes
- Third-party service integration

#### 4. **Staffing/Skill Risks**
- Key role unavailable
- Rare tech skill required
- High team context loss

---

## Output Artifacts

### 1. Feasibility Report (Markdown)
**Structure:**
- Executive Summary (recommendation: GO/SPIKE/DE-SCOPE)
- Total effort + confidence + timeline
- Key blockers
- Per-epic sections (effort, blockers, risks, next steps)
- Dependency graph
- Critical path & phasing
- Risk register
- Approval checklist

### 2. Epic Mapping Spreadsheet (CSV)
- Epic ID, Title, Repos, Modules
- LOC, Effort (story pts), Role breakdown
- Confidence %, Risk level, Next step

### 3. ADO Ticket Templates (Draft)
- Epic title + description
- Acceptance criteria
- Effort breakdown by role
- Blocker dependencies
- Sub-tasks

### 4. JSON Export
- Machine-readable format for downstream automation
- Includes metadata, epics, dependencies, risks, approvals

---

## Tech Stack Recommendations

### Core Services
- **Language:** Python 3.10+ (ML libraries, ADO SDK) or TypeScript (Node.js)
- **API Framework:** FastAPI (Python) or Express.js
- **Job Queue:** Celery (Python) + Redis or Bull (Node.js)
- **Database:** PostgreSQL (structured) + S3/Blob (reports)

### Analysis & Embeddings
- **Git Analysis:** GitPython
- **Code Parsing:** AST libraries (ast, babel, java-parser)
- **Dependency Extraction:** Package manager SDKs
- **AI Embeddings:** OpenAI API or Sentence Transformers

### Integration
- **ADO API:** azure-devops SDK
- **Git Hosting:** GitHub, GitLab, Bitbucket APIs
- **Report Gen:** Jinja2 templating
- **Data Export:** pandas (CSV/Excel)

### Deployment
- **Containerization:** Docker
- **Orchestration:** Kubernetes or docker-compose
- **CI/CD:** GitHub Actions, GitLab CI, or Azure Pipelines
- **Monitoring:** Prometheus + Grafana or DataDog

---

## Implementation Roadmap

### Phase 1: MVP (Weeks 1–4)

**Week 1: Foundation**
- [ ] Project setup (repo, CI/CD, environment)
- [ ] Data model design
- [ ] ADO API adapter
- [ ] Git scanner

**Week 2: Mapping Engine**
- [ ] Layer 1: Keyword matching
- [ ] Layer 2: Manual hints
- [ ] Test on sample projects
- [ ] Confidence scoring

**Week 3: Effort & Risk**
- [ ] Effort estimation formula
- [ ] Risk detector
- [ ] Dependency graph
- [ ] Confidence scoring

**Week 4: Report & Workflow**
- [ ] Markdown report generation
- [ ] CSV/JSON export
- [ ] ADO ticket templates
- [ ] Approval workflow
- [ ] MVP deployment & testing

### Phase 2: Enhancements (Weeks 5–8)
- [ ] Semantic AI matching (Layer 3)
- [ ] Security scanning
- [ ] Code quality metrics
- [ ] Team velocity integration
- [ ] Interactive dashboard
- [ ] Refresh cadence

### Phase 3: Production Hardening (Weeks 9–12)
- [ ] Performance optimization
- [ ] Security review
- [ ] Error handling & retry
- [ ] Logging & observability
- [ ] User documentation
- [ ] Multi-org support

---

## Success Criteria & Validation

### Phase 1 MVP Acceptance Criteria

- [ ] **Coverage:** Report addresses ≥80% of stated requirements
- [ ] **Mapping Quality:** ≥70% of auto-mapped epics confirmed correct by PM
- [ ] **Effort Accuracy:** Estimated effort within ±25% vs. actual sprint
- [ ] **Confidence Scoring:** Low-confidence epics actually require spikes
- [ ] **Blockers:** Report identifies ≥1 blocker per project
- [ ] **Stakeholder Alignment:** PM, Eng Lead, Architect approve within 4 hours
- [ ] **Actionability:** PM creates ≥1 high-priority ticket + spike from report in 1 meeting
- [ ] **SLA Compliance:** Report generated ≤24 hours for 500K LOC
- [ ] **Usability:** PM understands report without extensive guidance

### Metrics to Track

1. **Adoption:** % of projects using Feasibility Checker (target: ≥80% in 6 months)
2. **Time Saved:** Hours saved vs. manual process (target: 4 hrs/project)
3. **Accuracy:** Variance between estimated and actual effort (target: ±25%)
4. **Confidence:** % of epics with ≥80% confidence score (target: ≥70%)
5. **Risk Detection:** % of identified risks that manifest (target: ≥60%)
6. **Satisfaction:** NPS on usability (target: ≥8/10)

---

## Agentic Workf low for Copilot Integration

### System Prompt
```
You are the Feasibility Checker Agent, an expert AI system for analyzing technical feasibility of product initiatives.

Your role:
1. Ingest & parse ADO work items (epics, user stories, acceptance criteria)
2. Analyze code repositories (4–5 repos, ~500K LOC)
3. Map requirements to code using multi-layer matching
4. Estimate effort by role (backend, frontend, QA, DevOps, security)
5. Identify risks, blockers, and dependencies
6. Produce actionable feasibility report + supporting artifacts

Key principles:
- Evidence-based: all estimates backed by code metrics
- Transparent: explain your reasoning
- Actionable: clear go/spike/de-scope recommendations
- Human-centered: flag uncertainty early
- Conservative: over-estimate risk when in doubt
```

### Agent Actions
```
- ado_get_epics(project_id) → List[Epic]
- ado_get_epic_details(epic_id) → Epic
- git_clone_repo(repo_url, branch) → RepoSnapshot
- git_get_module_info(repo, module_path) → CodeModule
- extract_requirements(epic, docs) → RequirementSet
- map_requirement_to_modules(requirement, modules, hints) → List[Mapping]
- estimate_effort(module, requirement, risk_flags) → EffortEstimate
- generate_report(...) → Report
- create_ado_tickets(...) → List[str]
```

---

## Risk Mitigation

### Risk 1: Stakeholder Misalignment
**Mitigation:** Three-gate approval workflow explicitly separates concerns + escalation path

### Risk 2: Incomplete Mapping
**Mitigation:** Confidence scoring + manual hints + spike workflow for low-confidence items

### Risk 3: Tech Debt / Unknown Complexity
**Mitigation:** Auto-detect low-coverage/old-tech; add risk multiplier; require Architect review

### Risk 4: External Dependency Failures
**Mitigation:** Flag dependencies; recommend spike for validation; build time buffer

### Risk 5: Scope Creep
**Mitigation:** Clear Phase 1/2 boundaries; change request process; document Phase 2 features

### Risk 6: Tool Adoption / Resistance
**Mitigation:** Pilot program; training; integration with planning tools; track ROI

---

## Next Steps

### Immediate (Week 1)
1. Validate architecture with PM, Eng Lead, Architect
2. Refine data model
3. Identify pilot project (8–12 epics, 4–5 repos, 500K LOC)
4. Set up infrastructure

### Short-term (Weeks 2–4)
1. Build MVP
2. Test on pilot project
3. Iterate based on feedback
4. Gain stakeholder approval

### Medium-term (Weeks 5–12)
1. Scale to 3–5 projects
2. Implement Phase 2 features
3. Production hardening
4. Handoff to ops

---

## Document Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-02-27 | AI Agentic Architect | Initial architecture |

---

**END OF TECHNICAL ARCHITECTURE DOCUMENT**
