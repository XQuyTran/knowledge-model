# Hệ thống hỗ trợ giải bài tập lập trình có hướng dẫn từng bước

**Môn học:** Biểu diễn Tri Thức (BDTT)  
**Đề tài:** Project 1 — Hệ thống chẩn đoán lỗi logic và thuật toán trong mã nguồn sinh viên

---

## Kiến trúc tổng quan

```
                     ┌─────────────────────┐
                     │   Frontend (HTML/JS) │
                     │  /static/index.html  │
                     └──────────┬──────────┘
                                │ POST /diagnose, GET /exercises
                     ┌──────────▼──────────┐
                     │    FastAPI Backend   │
                     │   api/main.py        │
                     └──────────┬──────────┘
                                │
        ┌───────────────────────┼───────────────────────┐
        ▼                       ▼                       ▼
┌───────────────┐      ┌────────────────┐      ┌────────────────┐
│  Static &     │      │  Semantic +    │      │  Graph DB      │
│  Dynamic      │      │  Feedback LLM  │      │  (Neo4j /      │
│  Analyzers    │      │  (OpenAI /     │      │   In-Memory)   │
│  (Clang/ASan) │      │   Claude CLI)  │      │  Ontology + KB │
└───────────────┘      └────────────────┘      └────────────────┘
```

### Kiến trúc tri thức (Neo4j Ontology + Exercise Knowledge Base)

Hệ thống tổ chức tri thức thành 5 tầng Ontology trong Neo4j kèm luật theo bài toán/thuật toán và CSDL bài tập mẫu (nạp qua `load_neo4j_seed.sh`):

| Thành phần | Quy mô | Mô tả | Thư mục / File |
|------------|--------|-------|----------------|
| Concept Ontology | 293 nodes, 632 rels | Kiến thức C/C++ (185 concepts, 20 categories, 28 modules, 43 headers, 6 pedagogical views, 9 knowledge points) | `concepts/` |
| Bug Ontology | 97 nodes, 299 rels | 24 loại lỗi, 16 categories, 18 misconceptions, 12 symptoms, 9 effects, 18 fix strategies | `bugs/` |
| Diagnostic Rules Ontology | 84 nodes, 330 rels | 30 luật chẩn đoán, 34 evidence patterns, 9 tool signatures | `diagnostic/` |
| Explanation & Feedback Ontology | 112 nodes, 480 rels | 19 explanation templates, 57 steps, 12 remediation plans, 8 feedback patterns | `explanation/` |
| Repair Ontology | 111 nodes, 368 rels | 19 repair plans, 37 step templates, 24 actions, 16 constraints, 6 examples | `repairs/` |
| Problem & Algorithm Rules | Cypher seed | Luật ưu tiên theo bài toán (`Problem`) và thuật toán (`Algorithm`) | `problems/` |
| Exercise Knowledge Base | 16 bài tập (6 chủ đề) | Ánh xạ đề bài, thuật toán, cấu trúc dữ liệu, lỗi thường gặp và code mẫu | `diagnostic_pipeline/exercise_knowledge_base.py` |

---

## Cách chạy

### Yêu cầu
- Docker & Docker Compose v2+ (khuyến nghị) hoặc Python >= 3.11 + `clang` / `clang-tidy`
- Git
- Cấu hình LLM: OpenAI-compatible / Azure OpenAI (`.env.llm`) **hoặc** Claude Code CLI local (`USE_CLAUDE_LOCAL=true`)

### 1. Clone & setup

```bash
git clone <repo-url> project
cd project

# Copy environment configs
cp .env.example .env
cp .env.llm.example .env.llm
# Sửa .env.llm với API key / endpoint của bạn
```

### 2. Chạy full stack với Docker (khuyến nghị)

```bash
# Khởi động Neo4j + App
docker compose up -d neo4j app

# Seed dữ liệu ontology + problem rules vào Neo4j (chạy 1 lần)
docker compose --profile seed run --rm neo4j-seed

# Kiểm tra
curl http://localhost:8000/health
```

### 3. Hoặc chạy local (không Docker)

Xem chi tiết thêm tại [README_local_web_app.md](README_local_web_app.md).

```bash
# Cài Python >= 3.11 + clang/clang-tidy
pip install -r requirements.txt

# Chọn InMemoryGraphRepository (không cần Neo4j) và cấu hình LLM (.env.llm hoặc Claude CLI)
export USE_NEO4J=false
export USE_CLAUDE_LOCAL=true   # hoặc cấu hình LLM_API_BASE_URL / LLM_API_KEY / LLM_MODEL

uvicorn diagnostic_pipeline.api.main:app --host 0.0.0.0 --port 8000 --reload
```

### 4. Truy cập & API Endpoints

Mở trình duyệt: [http://localhost:8000](http://localhost:8000)

Các API chính trên FastAPI (`diagnostic_pipeline/api/main.py`):
- `GET /` — Giao diện web chẩn đoán code C/C++
- `GET /health` — Kiểm tra trạng thái backend, chế độ LLM và Neo4j
- `GET /exercises` — Danh sách 16 bài tập mẫu từ Exercise Knowledge Base
- `GET /exercises/{problem_id}` — Chi tiết bài tập, `common_bugs`, `correct_code`
- `POST /diagnose` — Chạy pipeline chẩn đoán và trả về lỗi, bằng chứng, giải thích và kế hoạch sửa

---

## Cấu trúc thư mục

```
project/
├── concepts/                        # Concept Ontology (C/C++ knowledge)
├── bugs/                            # Bug Ontology
├── diagnostic/                      # Diagnostic Rules Ontology
├── explanation/                     # Explanation & Feedback Ontology
├── repairs/                         # Repair Ontology
├── problems/                        # Problem & Algorithm-specific Cypher seeds
├── diagnostic_pipeline/             # Core engine
│   ├── api/
│   │   └── main.py                  # FastAPI backend
│   ├── static/                      # Web UI (dark theme, exercise selector)
│   │   ├── index.html
│   │   ├── styles.css
│   │   └── app.js
│   ├── pipeline.py                  # DiagnosticPipeline orchestrator
│   ├── clang_analyzers.py           # ClangAST, ClangStaticAnalyzer, ClangTidy
│   ├── local_sandbox.py             # LocalSandboxRunner & SanitizerRunner (ASan/UBSan)
│   ├── evidence_builder.py          # Merge/dedup evidence & infer concepts
│   ├── exercise_knowledge_base.py   # 16 bài tập C/C++ & Problem matching
│   ├── graph_repository.py          # Neo4jGraphRepository & InMemoryGraphRepository
│   ├── ranking.py                   # BugRankingEngine
│   ├── llm_client.py                # OpenAI / Azure OpenAI client builder
│   ├── claude_cli_client.py         # Local Claude CLI client (USE_CLAUDE_LOCAL)
│   ├── llm_semantic.py              # Semantic analysis & evidence-bound feedback
│   ├── prompt_builders.py           # Combined & standalone prompt builders
│   ├── mock_llm.py                  # Mock LLM helper cho thử nghiệm
│   ├── models.py                    # Dataclasses (DiagnosticRequest/Report, ProblemKnowledge...)
│   └── resource_limits.py           # Giới hạn tài nguyên khi biên dịch/chạy sandbox
├── evaluation/                      # Đánh giá Hybrid vs LLM-only
│   ├── benchmark_cases.py           # 13 benchmark cases
│   ├── run_evaluation.py            # Script chạy đánh giá
│   └── results/                     # evaluation_report.md & evaluation_results.json
├── presentation/                    # Slide thuyết trình (build_pptx.py, .pptx)
├── doc/                             # Tài liệu tham khảo môn BDTT
├── knowledge_base_design_report.md  # Báo cáo thiết kế cơ sở tri thức
├── load_neo4j_seed.sh               # Script nạp toàn bộ 7 file .cypher vào Neo4j
├── docker-compose.yml
├── Dockerfile
├── pyproject.toml
├── requirements.txt
├── .env.example
└── .env.llm.example
```

---

## Pipeline chẩn đoán

```
Student Code + Problem Statement (+ optional problem_id, test_cases)
    │
    ▼
┌─────────────────────────────────────────────┐
│  1. Problem Matching                        │
│  └─ Exercise KB & match_problem_rules()     │
└──────────────────┬──────────────────────────┘
                   │ matched_problems + problem_rules
                   ▼
┌─────────────────────────────────────────────┐
│  2. Static & Dynamic Analyzers              │
│  ├─ ClangASTAnalyzer (AST dump)             │
│  ├─ ClangStaticAnalyzer (--analyze)         │
│  ├─ ClangTidyAnalyzer                       │
│  ├─ LocalSandboxRunner (compile & test run) │
│  └─ SanitizerRunner (ASan/UBSan)            │
└──────────────────┬──────────────────────────┘
                   │ EvidenceInstance[]
                   ▼
┌─────────────────────────────────────────────┐
│  3. Evidence Builder                        │
│  ├─ Merge & dedup evidence                  │
│  └─ Infer concepts from evidence            │
└──────────────────┬──────────────────────────┘
                   │ evidence_ids + concept_ids
                   ▼
┌─────────────────────────────────────────────┐
│  4. Graph Repository (Neo4j / In-Memory)    │
│  ├─ match_rules(evidence, concepts)         │
│  ├─ select_explanation(bug_id)              │
│  └─ select_repair_plan(bug_id)              │
└──────────────────┬──────────────────────────┘
                   │ RuleHit[]
                   ▼
┌─────────────────────────────────────────────┐
│  5. Bug Ranking Engine                      │
│  score = 0.50*rule + 0.42*evidence          │
│        + concept_bonus + multi_source_bonus │
│        - compile_error_penalty (-0.30)      │
└──────────────────┬──────────────────────────┘
                   │ top BugCandidate + alternatives
                   ▼
┌─────────────────────────────────────────────┐
│  6. Merged LLM Semantic + Feedback          │
│  (1 round-trip via analyze_and_generate_    │
│   feedback, bounded by evidence & ontology) │
└──────────────────┬──────────────────────────┘
                   │ DiagnosticReport
                   ▼
   Step-by-step Explanation + Repair Plan
```

---

## Đánh giá (Hybrid vs LLM-only)

Script đánh giá tại `evaluation/run_evaluation.py` đối chiếu trên **13 benchmark cases** (`evaluation/benchmark_cases.py`):

```bash
python evaluation/run_evaluation.py
```

Kết quả ghi nhận gần nhất tại `evaluation/results/evaluation_report.md` và `evaluation/results/evaluation_results.json`:

| Metric | Hybrid (Rule + LLM) | LLM-only |
|--------|--------------------:|---------:|
| Detection Accuracy | **13/13 (100%)** | 1/13 (8%)* |
| Avg Time (s) | 3.71 | 0.00* |

*\*Lưu ý: Trong lần chạy ghi nhận ở `evaluation/results/evaluation_report.md`, biến môi trường LLM cho chế độ LLM-only chưa được cấu hình nên LLM-only không phát hiện được lỗi (chỉ đúng 1/13 case không có lỗi `correct_sum_01`), trong khi phần phân tích tĩnh/luật của Hybrid hoạt động đầy đủ offline.*

---

## Trạng thái triển khai hiện tại

- [x] **5 tầng Ontology + Problem/Algorithm rules** (`concepts/`, `bugs/`, `diagnostic/`, `explanation/`, `repairs/`, `problems/`) và script seed tự động `load_neo4j_seed.sh`
- [x] **Exercise Knowledge Base** (`diagnostic_pipeline/exercise_knowledge_base.py`) với 16 bài tập C/C++ thuộc 6 chủ đề và cơ chế `find_matching_problems` / `match_problem_rules`
- [x] **Pipeline chẩn đoán Hybrid**: tích hợp Clang AST, Clang Static Analyzer, Clang-Tidy, Local Sandbox, ASan/UBSan Sanitizer, Evidence Builder, và Bug Ranking Engine (có `compile_error` penalty và multi-source/concept bonus)
- [x] **Tích hợp LLM tối ưu độ trễ**: hỗ trợ OpenAI-compatible, Azure OpenAI và Claude Code CLI local (`USE_CLAUDE_LOCAL=true`), gộp Semantic Analysis + Feedback Generation thành 1 LLM call (`analyze_and_generate_feedback`)
- [x] **Backend & Frontend Web App**: FastAPI (`/health`, `/exercises`, `/exercises/{problem_id}`, `/diagnose`) và giao diện web dark-theme (`diagnostic_pipeline/static/`) có bộ chọn bài tập mẫu
- [x] **Dockerization**: `Dockerfile`, `docker-compose.yml` (Neo4j + neo4j-seed profile + App), `.env.example`, `.env.llm.example`
- [x] **Module đánh giá & Báo cáo**: `evaluation/benchmark_cases.py` (13 cases), `evaluation/run_evaluation.py`, báo cáo thiết kế (`knowledge_base_design_report.md`) và slide (`presentation/`)
- [ ] **Automated Unit Tests**: bổ sung bộ test `pytest` cho từng module trong `diagnostic_pipeline/`
- [ ] **Đánh giá lại LLM-only baseline**: chạy `evaluation/run_evaluation.py` với LLM API key hợp lệ để có số liệu đối chiếu đầy đủ giữa Hybrid và LLM-only
- [ ] **Mở rộng tri thức**: bổ sung thêm bài tập mẫu và các dạng lỗi thuật toán nâng cao vào Bug Ontology & Exercise KB
