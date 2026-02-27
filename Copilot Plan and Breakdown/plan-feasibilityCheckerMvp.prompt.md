## Plan: Feasibility Checker – Component-Based MVP Architecture

**TL;DR**
Feasibility Checker is an AI-driven agentic system that ingests ADO epics, Git repos, and architecture docs, then produces evidence-backed feasibility reports with effort estimates and risk analysis. Implementation follows a three-tier layered approach: (1) **API services** handle ingestion, analysis, and report generation; (2) **Database models** persist requirements, code snapshots, mappings, and audit trails; (3) **Web UI** provides PM-driven input and stakeholder approval workflows. Phase 1 MVP targets 4 weeks with ≤48-hour report SLA for 500K LOC projects.

---

## **LAYER 1: API SERVICES**

### **1.1 Input Ingestion Services**

#### `ADOAdapter`
- **Responsibility:** Fetch epics, user stories, acceptance criteria from Azure DevOps REST API
- **Key Methods:**
  - `get_epics(project_id)` → List[Epic]
  - `get_epic_details(epic_id)` → Epic
  - `get_user_stories(epic_id)` → List[UserStory]
  - `get_acceptance_criteria(story_id)` → List[AcceptanceCriteria]
  - `validate_ado_connection()` → bool

#### `GitScanner`
- **Responsibility:** Clone repos, analyze structure, extract LOC, languages, dependencies
- **Key Methods:**
  - `clone_repository(repo_url, branch)` → RepoSnapshot
  - `analyze_repo_structure(repo_path)` → RepoMetadata
  - `count_lines_of_code(repo_path)` → Dict[str, int]
  - `extract_modules(repo_path)` → List[CodeModule]
  - `get_build_system(repo_path)` → str (Maven, npm, pip, etc.)
  - `extract_dependencies(repo_path)` → List[Dependency]

#### `ArchitectureDocParser`
- **Responsibility:** Parse Confluence/Wiki markdown, Swagger specs, manual hints
- **Key Methods:**
  - `parse_markdown(doc_path)` → ArchDoc
  - `parse_swagger(spec_path)` → APIContract
  - `extract_manual_hints(hints_file)` → Dict[epic_id, List[(repo, folder)]]
  - `parse_architecture_context()` → ArchitectureContext

#### `DataNormalizer`
- **Responsibility:** Normalize all inputs to unified data model
- **Key Methods:**
  - `normalize_epic(ado_epic, arch_doc)` → NormalizedEpic
  - `normalize_requirement(user_story)` → NormalizedRequirement
  - `normalize_module(git_module)` → CodeModule
  - `validate_normalized_data()` → ValidationResult

---

### **1.2 Analysis & Mapping Services**

#### `EpicCodeMapper`
- **Responsibility:** Three-layer mapping (keyword, manual hints, semantic AI) with confidence scoring
- **Key Methods:**
  - `map_epic_to_modules(epic, modules, hints, [embeddings])` → List[Mapping]
  - `keyword_match(epic_text, module_names)` → List[(Module, score)]
  - `apply_manual_hints(epic_id, hints)` → List[Mapping]
  - `semantic_match(epic_embedding, module_embeddings)` → List[(Module, score)]
  - `composite_score(keyword_score, semantic_score, manual_boost)` → float (0–1)
  - `get_mapping_confidence(mapping)` → ConfidenceLevel

#### `EffortEstimator`
- **Responsibility:** Calculate effort by role with risk adjustment
- **Key Methods:**
  - `estimate_base_effort(loc, module_count, complexity_score)` → float
  - `apply_role_factors(base_effort, epic_type)` → Dict[Role, float]
  - `apply_spike_multiplier(confidence, requirements_clarity, dependencies)` → float
  - `apply_risk_multiplier(risk_level)` → float
  - `estimate_effort_per_role(mapping, epic)` → EffortBreakdown
  - `calculate_total_effort(epics)` → float

#### `DependencyAnalyzer`
- **Responsibility:** Build dependency graph, detect blockers, topological sort
- **Key Methods:**
  - `build_dependency_graph(epics, mappings)` → DependencyGraph
  - `detect_external_dependencies(mappings)` → List[ExternalDependency]
  - `detect_epic_dependencies(epics)` → List[EpicDependency]
  - `detect_circular_dependencies()` → List[Cycle]
  - `topological_sort(graph)` → List[Epic]
  - `identify_blockers(graph)` → List[Blocker]
  - `suggest_implementation_order(graph)` → List[Epic]

#### `RiskDetector`
- **Responsibility:** Scan for tech debt, architectural risks, skill gaps
- **Key Methods:**
  - `detect_test_coverage_risk(modules)` → List[RiskFlag]
  - `detect_deprecated_tech(modules)` → List[DeprecatedTechRisk]
  - `detect_documentation_risk(modules)` → List[DocRisk]
  - `detect_complexity_risk(modules)` → List[ComplexityRisk]
  - `detect_skill_gap_risk(epics, team_skills)` → List[SkillGapRisk]
  - `aggregate_risks(all_risks)` → RiskRegister

#### `ConfidenceScorer`
- **Responsibility:** Calculate overall confidence score across multiple dimensions
- **Key Methods:**
  - `score_mapping_confidence(mapping)` → float (0–1)
  - `score_doc_completeness(modules)` → float (0–1)
  - `score_test_coverage(modules)` → float (0–1)
  - `score_dependency_clarity(dependencies)` → float (0–1)
  - `composite_confidence(mapping, doc, test, deps)` → float (0–1)
  - `get_confidence_level(score)` → ConfidenceLevel (HIGH/MEDIUM/LOW)

---

### **1.3 Report Generation Services**

#### `MarkdownReportGenerator`
- **Responsibility:** Generate main Markdown feasibility report
- **Key Methods:**
  - `generate_executive_summary(epics, total_effort, confidence)` → str
  - `generate_recommendation(confidence, blockers)` → str (GO/SPIKE/DE-SCOPE)
  - `generate_epic_sections(epics, mappings, risks, effort)` → str
  - `generate_dependency_graph_section(graph)` → str
  - `generate_risk_register(risks)` → str
  - `generate_approval_checklist()` → str
  - `compile_full_report()` → str

#### `CSVExporter`
- **Responsibility:** Export epic mapping and metadata as CSV
- **Key Methods:**
  - `export_epic_mapping(epics, mappings)` → bytes (CSV)
  - `export_effort_breakdown(epics, effort_estimates)` → bytes (CSV)
  - `export_risk_register(risks)` → bytes (CSV)

#### `JSONExporter`
- **Responsibility:** Export structured data for downstream automation
- **Key Methods:**
  - `export_analysis_result(analysis)` → dict
  - `to_json(analysis)` → str

#### `ADOTicketGenerator`
- **Responsibility:** Create draft ADO work item templates
- **Key Methods:**
  - `generate_epic_template(epic, mapping, effort, risk)` → ADOTicketTemplate
  - `generate_spike_template(epic, blockers)` → ADOTicketTemplate
  - `generate_subtask_templates(epic, modules)` → List[ADOTicketTemplate]

---

### **1.4 Orchestration & Job Management**

#### `AnalysisOrchestrator`
- **Responsibility:** Coordinate end-to-end analysis pipeline with error handling
- **Key Methods:**
  - `start_analysis(project_config)` → AnalysisJob
  - `ingest_inputs()` → (epics, repos, docs)
  - `execute_mapping()` → List[Mapping]
  - `execute_effort_estimation()` → EffortEstimates
  - `execute_risk_analysis()` → RiskRegister
  - `generate_reports()` → ReportPackage
  - `get_job_status(job_id)` → AnalysisStatus
  - `on_error(exception)` → ErrorRecovery

#### `JobQueue` (Celery/Bull wrapper)
- **Responsibility:** Async task scheduling, retry logic, state persistence
- **Key Methods:**
  - `enqueue_analysis(config)` → job_id
  - `get_job_result(job_id)` → AnalysisResult
  - `cancel_job(job_id)` → bool
  - `retry_failed_job(job_id)` → bool

---

### **1.5 AI & Embeddings Service**

#### `EmbeddingService`
- **Responsibility:** Generate semantic embeddings for requirements and code modules
- **Key Methods:**
  - `embed_requirement(text)` → Vector
  - `embed_module(name, description)` → Vector
  - `cosine_similarity(vec1, vec2)` → float
  - `batch_embed_requirements(epics)` → Dict[epic_id, Vector]
  - `batch_embed_modules(modules)` → Dict[module_path, Vector]

#### `SemanticMatcher`
- **Responsibility:** Use embeddings to find semantically similar epics-to-modules
- **Key Methods:**
  - `find_similar_modules(epic_embedding, module_embeddings, top_k)` → List[(Module, score)]
  - `rank_candidates(candidates)` → List[(Candidate, rank)]

---

### **1.6 REST API Layer**

#### `AnalysisController`
- **Responsibility:** HTTP endpoints for analysis requests and status
- **Key Endpoints:**
  - `POST /api/v1/analyses` → { job_id, project_id, epics, repos, docs }
  - `GET /api/v1/analyses/{job_id}` → AnalysisStatus
  - `POST /api/v1/analyses/{job_id}/cancel` → { status }
  - `GET /api/v1/analyses/{job_id}/report` → Report (Markdown)
  - `GET /api/v1/analyses/{job_id}/report/csv` → CSV
  - `GET /api/v1/analyses/{job_id}/report/json` → JSON

#### `ConfigurationController`
- **Responsibility:** Manage project config, integrations, manual hints
- **Key Endpoints:**
  - `POST /api/v1/projects` → { project_id, ado_config, repos, sla }
  - `PUT /api/v1/projects/{id}/hints` → { epic_id: [(repo, folder)] }
  - `GET /api/v1/projects/{id}/config` → ProjectConfig

#### `ApprovalController`
- **Responsibility:** Workflow approval gates (PM → Eng Lead → Arch)
- **Key Endpoints:**
  - `POST /api/v1/approvals/{job_id}/submit` → { role, approved, comments } 
  - `GET /api/v1/approvals/{job_id}` → ApprovalStatus
  - `POST /api/v1/approvals/{job_id}/escalate` → { reason }

---

## **LAYER 2: DATABASE LAYER**

### **2.1 Core Domain Models**

#### `Epic` Table
- `epic_id` (PK, string)
- `project_id` (FK)
- `title` (string)
- `description` (text)
- `acceptance_criteria` (jsonb)
- `priority` (enum: HIGH/MEDIUM/LOW)
- `status` (enum: ACTIVE/ARCHIVED)
- `ado_id` (string, unique)
- `stakeholders` (jsonb)
- `created_at`, `updated_at` (timestamp)

#### `UserStory` Table
- `story_id` (PK, string)
- `epic_id` (FK)
- `title` (string)
- `description` (text)
- `acceptance_criteria` (jsonb)
- `ado_id` (string, unique)
- `created_at` (timestamp)

#### `AcceptanceCriteria` Table
- `criteria_id` (PK, uuid)
- `story_id` (FK)
- `criterion_text` (text)
- `order` (int)

#### `Repository` Table
- `repo_id` (PK, uuid)
- `project_id` (FK)
- `repo_url` (string, unique)
- `repo_name` (string)
- `language` (enum: PYTHON/JAVA/JS/TS/OTHER)
- `build_system` (string: Maven, npm, pip, etc.)
- `total_loc` (int)
- `last_cloned_at` (timestamp)
- `is_active` (bool)

#### `CodeModule` Table
- `module_id` (PK, uuid)
- `repo_id` (FK)
- `module_path` (string)
- `module_name` (string)
- `loc` (int)
- `files_count` (int)
- `test_coverage_pct` (float, nullable)
- `complexity_score` (float, nullable)
- `has_tests` (bool)
- `has_docs` (bool)
- `deprecated_tech` (jsonb, nullable)

#### `Dependency` Table
- `dependency_id` (PK, uuid)
- `module_id` (FK)
- `external_package` (string)
- `version` (string)
- `is_outdated` (bool)
- `is_deprecated` (bool)

#### `EpicModuleMapping` Table
- `mapping_id` (PK, uuid)
- `epic_id` (FK)
- `module_id` (FK)
- `mapping_layer` (enum: KEYWORD/MANUAL_HINT/SEMANTIC)
- `confidence_score` (float, 0–1)
- `confidence_level` (enum: HIGH/MEDIUM/LOW)
- `keyword_score` (float, nullable)
- `semantic_score` (float, nullable)
- `manual_boost` (float, nullable)
- `is_auto_mapped` (bool)
- `created_at` (timestamp)

#### `EpicDependency` Table
- `dep_id` (PK, uuid)
- `blocker_epic_id` (FK to Epic)
- `blocked_epic_id` (FK to Epic)
- `dep_type` (enum: REQUIRES/BLOCKS/RELATES_TO)
- `is_blocking` (bool)
- `severity` (enum: CRITICAL/HIGH/MEDIUM/LOW)

#### `ManualHint` Table
- `hint_id` (PK, uuid)
- `epic_id` (FK)
- `repo_id` (FK)
- `module_path` (string)
- `provided_by` (string, user/email)
- `created_at` (timestamp)

#### `EffortEstimate` Table
- `estimate_id` (PK, uuid)
- `epic_id` (FK)
- `mapping_id` (FK)
- `base_effort_pts` (float)
- `role` (enum: BACKEND/FRONTEND/QA/DEVOPS/SECURITY)
- `role_factor` (float)
- `spike_multiplier` (float)
- `risk_multiplier` (float)
- `final_effort_pts` (float)
- `confidence_adjusted` (float)
- `estimated_days` (float)

#### `Risk` Table
- `risk_id` (PK, uuid)
- `epic_id` (FK)
- `module_id` (FK, nullable)
- `risk_category` (enum: TECH_DEBT/DEPENDENCY/INTEGRATION/STAFFING)
- `risk_type` (string: LOW_TEST_COVERAGE, DEPRECATED_TECH, MISSING_DOCS, etc.)
- `severity` (enum: CRITICAL/HIGH/MEDIUM/LOW)
- `description` (text)
- `mitigation_strategy` (text, nullable)
- `detected_at` (timestamp)

#### `Embedding` Table
- `embedding_id` (PK, uuid)
- `entity_type` (enum: EPIC/MODULE)
- `entity_id` (string)
- `vector` (vector, pgvector)
- `model_version` (string)
- `created_at` (timestamp)

#### `AnalysisJob` Table
- `job_id` (PK, uuid)
- `project_id` (FK)
- `status` (enum: QUEUED/IN_PROGRESS/COMPLETED/FAILED/CANCELLED)
- `started_at` (timestamp)
- `completed_at` (timestamp, nullable)
- `error_message` (text, nullable)
- `sla_hours` (int)
- `created_by` (string, user/email)

#### `ApprovalRecord` Table
- `approval_id` (PK, uuid)
- `job_id` (FK)
- `stage` (enum: PM/ENG_LEAD/ARCHITECT)
- `status` (enum: PENDING/APPROVED/REJECTED)
- `reviewer` (string, email)
- `comments` (text, nullable)
- `approved_at` (timestamp, nullable)
- `escalation_reason` (text, nullable)

#### `ArchitectureDoc`
- `doc_id` (PK, uuid)
- `project_id` (FK)
- `doc_name` (string)
- `content` (text)
- `doc_type` (enum: MARKDOWN/SWAGGER/WIKI)
- `uploaded_at` (timestamp)
- `is_active` (bool)

#### `Report` Table
- `report_id` (PK, uuid)
- `job_id` (FK)
- `report_type` (enum: MARKDOWN/CSV/JSON)
- `content` (text or blob)
- `generated_at` (timestamp)
- `file_path` (string, nullable)

---

### **2.2 Index Strategy**
- `Epic(project_id, status)` - Fast project filtering
- `UserStory(epic_id)` - Fast epic expansion
- `CodeModule(repo_id, module_path)` - Fast repo analysis
- `EpicModuleMapping(epic_id, confidence_level)` - Fast mapping filtering
- `Dependency(module_id)` - Fast dependency lookup
- `EffortEstimate(epic_id, role)` - Fast effort queries
- `Risk(epic_id, severity)` - Fast risk queries
- `ApprovalRecord(job_id, stage)` - Fast approval lookup
- `Embedding(entity_type, entity_id)` - Vector search (pgvector index)

---

### **2.3 View/Aggregation Queries**
- `v_epic_summary` - Epic + mapping + effort + top risks
- `v_dependency_graph` - Topological order of epics
- `v_critical_risks` - Filter risks by severity
- `v_effort_by_role` - Aggregate effort across epics by role
- `v_approval_status` - Current approval state per job

---

## **LAYER 3: WEB UI LAYER**

### **3.1 Page Components**

#### `ProjectSetupPage`
- **Responsibility:** Configure project, link ADO, repos, docs
- **UI Components:**
  - ADO project selector
  - Git repository URL input (multi-select)
  - Architecture doc uploader
  - SLA selector (ASAP / 24h / 48h)
  - Manual hints importer
  - Submit button → API call to `ConfigurationController`

#### `AnalysisLaunchPage`
- **Responsibility:** Trigger analysis with review of inputs
- **UI Components:**
  - Display loaded epics (count, list preview)
  - Display repos (count, LOC summary)
  - Display docs (attachments)
  - Launch button → `POST /analyses`
  - Job status tracker (real-time)

#### `AnalysisProgressPage`
- **Responsibility:** Real-time progress of running analysis
- **UI Components:**
  - Status timeline (Ingesting → Mapping → Estimating → Analyzing → Reporting)
  - Progress bar per stage
  - Current step details
  - Cancel job button
  - Error details (if failed)
  - Auto-refresh via WebSocket/polling

#### `ReportViewPage`
- **Responsibility:** Display generated feasibility report
- **UI Components:**
  - Executive summary card (GO/SPIKE/DE-SCOPE recommendation)
  - Total effort + confidence gauge
  - Key blockers alert
  - Tabbed sections:
    - **Summary Tab:** Narrative, timeline, top risks
    - **Epic Details Tab:** Per-epic effort, mappings, risks
    - **Dependency Graph Tab:** Visual DAG
    - **Risk Register Tab:** Searchable risk table
    - **Artifacts Tab:** Download links (CSV, JSON, ADO templates)

#### `EpicDetailPanel` (Modal/Drawer)
- **Responsibility:** Deep dive into single epic
- **UI Components:**
  - Epic title, description, acceptance criteria
  - Mapped modules (with confidence scores)
  - Effort breakdown by role (bar chart)
  - Associated risks (cards)
  - Dependencies (upstream + downstream)
  - "Edit Mapping" button (for manual correction)
  - Comments section (for approval feedback)

#### `MappingCorrectionModal`
- **Responsibility:** Allow PM to override auto-mapped modules or add hints
- **UI Components:**
  - Current auto-mapped modules (with confidence %)
  - "Remove" button per mapping
  - "Add Module" multi-select with repo/module search
  - Boost confidence checkbox
  - Save & re-estimate button

#### `ApprovalWorkflowPage`
- **Responsibility:** Three-gate approval (PM → Eng Lead → Architect)
- **UI Components:**
  - Gate 1: PM Review
    - Epic summary cards
    - Effort & risk overview
    - "Approve", "Request Changes", "Escalate" buttons
    - Comments field
  - Gate 2: Eng Lead Review
    - Same as PM + technical details (modules, dependencies, tech debt)
  - Gate 3: Architect Review
    - Architecture alignment, risk mitigation strategies
  - Audit trail (timestamps, reviewer names, comments)
  - Final recommendation display

#### `RiskRegisterPage`
- **Responsibility:** Searchable, filterable risk dashboard
- **UI Components:**
  - Risk table (epic, type, severity, description, mitigation)
  - Severity filter (Critical/High/Medium/Low)
  - Category filter (Tech Debt/Dependency/Integration/Staffing)
  - Search by epic/keyword
  - Expandable rows for full details
  - Export to CSV button

#### `DependencyGraphPage`
- **Responsibility:** Visual representation of epic dependencies
- **UI Components:**
  - Interactive DAG visualization (D3.js/Cytoscape)
  - Node = Epic (color by status, size by effort)
  - Edge = Blocking dependency
  - Click epic to view details
  - Highlight critical path
  - Export as image/SVG

#### `AdminSettingsPage`
- **Responsibility:** Manage integrations, team capacity, thresholds
- **UI Components:**
  - ADO credentials (masked)
  - Git credentials (masked)
  - OpenAI API key (for embeddings)
  - SLA defaults
  - Risk severity thresholds
  - Team member skills registry
  - Save button

---

### **3.2 Reusable UI Components**

#### `EpicCard`
- Input: Epic + mapping + effort + risk summary
- Output: Card display (title, icon, metrics, click → detail)

#### `EffortBreakdownChart`
- Input: Dict[role, effort_pts]
- Output: Horizontal bar chart (Backend/Frontend/QA/DevOps/Security)

#### `ConfidenceGauge`
- Input: confidence_score (0–1)
- Output: Circular gauge (red/yellow/green zones)

#### `RiskBadge`
- Input: severity (CRITICAL/HIGH/MEDIUM/LOW)
- Output: Color-coded badge

#### `StatusBanner`
- Input: job status, message
- Output: Alert box (success/error/warning/info)

#### `LoadingSpinner`
- Output: Animated spinner with status message

#### `Modal`
- Wrapper: Reusable modal dialog with title, body, footer

---

### **3.3 State Management**

#### `AnalysisStore` (Redux/Vuex)
- `state.currentProject` - Active project config
- `state.analysisJob` - Running job ID + status
- `state.report` - Generated report (all formats)
- `state.epics` - Mapped epics with effort/risk
- `state.approvals` - Current approval state
- **Actions:**
  - `loadProject(project_id)`
  - `startAnalysis(config)`
  - `pollJobStatus(job_id)` (interval)
  - `fetchReport(job_id)`
  - `submitApproval(job_id, role, decision)`

#### `UIStore`
- `state.selectedEpic` - Currently focused epic
- `state.activeTab` - Report tab
- `state.showModal` - Modal visibility + type
- **Actions:**
  - `selectEpic(epic_id)`
  - `setActiveTab(tab_name)`
  - `openModal(type, data)`

---

### **3.4 Navigation & Routes**

```
/
  /projects
    /new                          → ProjectSetupPage
    /:projectId
      /launch                     → AnalysisLaunchPage
      /analysis/:jobId
        /progress                 → AnalysisProgressPage
        /report                   → ReportViewPage
        /report/epic/:epicId      → EpicDetailPanel
        /approval                 → ApprovalWorkflowPage
      /risks                      → RiskRegisterPage
      /dependencies               → DependencyGraphPage
  /admin/settings                 → AdminSettingsPage
  /docs                           → Help & documentation
```

---

### **3.5 Key User Interactions**

1. **Project Setup Flow**
   - User fills ProjectSetupPage → POST to `ConfigurationController` → Store saved
   
2. **Launch Analysis**
   - User reviews inputs on AnalysisLaunchPage → Click "Launch" → POST `/analyses` → Get `job_id` → Redirect to Progress page
   
3. **Monitor Progress**
   - AnalysisProgressPage polls `GET /analyses/{job_id}` every 5 sec → Update timeline
   
4. **View Report**
   - Report ready → Redirect to ReportViewPage → Fetch report + metadata → Display tabs
   
5. **Correction Workflow**
   - PM sees low-confidence mapping → Click "Edit" → MappingCorrectionModal → Save → Re-estimate (background job)
   
6. **Approval Gates**
   - PM approves → Send to Eng Lead → Eng Lead approves → Send to Architect → Architect approves/rejects
   - At each gate: option to leave comments, request changes, or escalate

---

## **VERIFICATION & TESTING STRATEGY**

### **Unit Tests**
- `test_ado_adapter.py` - ADO API mocking, parsing
- `test_git_scanner.py` - Repo analysis logic
- `test_epic_code_mapper.py` - Multi-layer matching, confidence scoring
- `test_effort_estimator.py` - Formula calculations
- `test_dependency_analyzer.py` - Graph construction, topological sort
- `test_risk_detector.py` - Risk flag detection
- `test_confidence_scorer.py` - Composite scoring

### **Integration Tests**
- End-to-end analysis pipeline (sample project with 10 epics, 2 repos)
- ADO → DB → Report generation cycle
- Approval workflow (all 3 gates)
- Export formats (CSV, JSON, Markdown)

### **Manual Testing**
- Pilot project (8–12 epics, 4–5 repos, 500K LOC)
- PM feedback on report clarity and mappings
- Eng Lead review of effort estimates
- Architect review of risk analysis
- SLA compliance check (target ≤24 hours)

### **Success Criteria**
- ✓ Coverage ≥80% of stated requirements
- ✓ Mapping accuracy ≥70% (PM validation)
- ✓ Effort variance ±25%
- ✓ Report generated ≤24 hours for 500K LOC
- ✓ All 3 approval gates functional
- ✓ Zero critical bugs in MVP

---

## **DECISIONS**

- **Language:** Python 3.10+ (strong ML library ecosystem, ADO SDK maturity)
- **DB:** PostgreSQL + pgvector extension (structured data + semantic search)
- **API Framework:** FastAPI (async, type hints, auto docs)
- **Job Queue:** Celery + Redis (distributed, fault-tolerant)
- **Frontend:** React + TypeScript (component reusability, type safety)
- **Embeddings:** OpenAI API (or Sentence Transformers for on-prem)
- **Reports:** Jinja2 templating (Markdown) + pandas (CSV)
- **Deployment:** Docker containers + Kubernetes (scalable, replicable)

---

This plan breaks down the Feasibility Checker into **20+ focused components** (API), **15+ domain models** (DB), and **12+ UI pages + components** (Web), each with clear responsibilities and interfaces. The implementation order prioritizes data ingestion and analysis logic, then persistence, then user-facing workflows—enabling parallel development across teams.
