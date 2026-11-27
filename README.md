# HireSense AI

![Streamlit](https://img.shields.io/badge/Streamlit-1.29%2B-FF4B4B?style=flat-square&logo=streamlit)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python)
![BERT](https://img.shields.io/badge/BERT-Transformers-FFD21E?style=flat-square&logo=huggingface)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3%2B-F7931E?style=flat-square&logo=scikitlearn)
![Plotly](https://img.shields.io/badge/Plotly-5.17%2B-3F4F75?style=flat-square&logo=plotly)
![License](https://img.shields.io/badge/License-MIT-8A2BE2?style=flat-square&logo=opensourceinitiative)

An intelligent recruitment automation platform that screens, audits, and ranks candidate resumes against job descriptions using BERT semantic embeddings, a 10-category skill ontology, ethical bias detection, and transparent explainable scoring.

---

## Core Capabilities

| Domain | Capability | Implementation | Module |
| :--- | :--- | :--- | :--- |
| **Semantic Matching** | Context-aware similarity scoring | `all-MiniLM-L6-v2` (384-dim BERT embeddings + cosine similarity) | [`src/embedding_engine.py`](src/embedding_engine.py) |
| **Skill Intelligence** | Categorized skill & gap analysis | 10-category JSON ontology (104 skills, 72 contextual keywords) | [`src/skill_mapper.py`](src/skill_mapper.py) |
| **Ethical AI** | Bias auditing for JDs & resumes | 4 bias dimensions with weighted 0–100 risk scoring | [`src/bias_detector.py`](src/bias_detector.py) |
| **Explainable AI** | Transparent ranking rationale | Per-component contributions, strengths & gap narratives | [`src/explainability_engine.py`](src/explainability_engine.py) |
| **Document Ingestion** | Multi-format candidate intake | PDF (`pdfplumber`/`PyPDF2`), DOCX, plain text, CSV, JSON, ZIP | [`src/text_extractor.py`](src/text_extractor.py) |
| **Interactive Analytics** | Visual insights & reporting | 8 Plotly chart builders, CSV export & ReportLab PDF reports | [`src/visualization.py`](src/visualization.py) |

---

## System Architecture

```mermaid
flowchart TB
    subgraph Input["1. Ingestion Layer"]
        JD["Job Description Text"]
        RES["Resumes (PDF, DOCX, Text, CSV, JSON, ZIP)"]
    end

    subgraph Extract["2. Extraction & Parsing"]
        TE["TextExtractor / PyPDF2 / python-docx"]
        META["Contact, Experience & Education Parser"]
    end

    subgraph Analyze["3. Parallel NLP & Analysis"]
        EMB["EmbeddingEngine (all-MiniLM-L6-v2)"]
        SKL["SkillMapper (10-Category Ontology)"]
        BIAS["BiasDetector (4 Ethical Dimensions)"]
    end

    subgraph Rank["4. Scoring & Explainability"]
        SCORE["ScoringEngine (Weighted Aggregation)"]
        XAI["ExplainabilityEngine (Breakdown & Gaps)"]
    end

    subgraph Output["5. Interactive Dashboard & Export"]
        UI["Streamlit Multi-View Workspace"]
        VIZ["Plotly Charts (8 Visualizations)"]
        EXP["CSV & ReportLab PDF Reports"]
    end

    JD --> EMB
    JD --> SKL
    JD --> BIAS
    RES --> TE
    TE --> META
    TE --> EMB
    TE --> SKL
    TE --> BIAS
    EMB --> SCORE
    SKL --> SCORE
    BIAS --> SCORE
    META --> SCORE
    SCORE --> XAI
    XAI --> UI
    UI --> VIZ
    UI --> EXP
```

<details>
<summary><strong>🔄 View Runtime Sequence Diagram & Execution Modes</strong></summary>

```mermaid
sequenceDiagram
    actor Recruiter
    participant UI as Streamlit UI (app.py)
    participant Extract as TextExtractor
    participant NLP as Embedding & Skill Engines
    participant Bias as BiasDetector
    participant Rank as Scoring & XAI Engines

    Recruiter->>UI: Submit Job Description
    UI->>NLP: Extract JD embedding & required skills
    UI->>Bias: Scan JD for bias indicators
    Bias-->>UI: JD Risk Score & Recommendations
    Recruiter->>UI: Upload Resumes (PDF/DOCX/Text/Dataset)
    UI->>Extract: Parse raw text, contact & years of experience
    UI->>NLP: Compute similarity & ontology coverage
    UI->>Bias: Audit resume content (0-100 risk)
    NLP->>Rank: Pass component scores
    Rank-->>UI: Ranked candidates + Narrative explanations
    UI-->>Recruiter: Interactive Charts, CSV & PDF Export
```

> [!NOTE]
> **Runtime Modes**: `app.py` currently ships with `USE_ORIGINAL = False` enabled (`StandaloneRanker` & `StandaloneVisualizer`) for lightweight execution without PyTorch overhead. The full modular NLP pipeline (`ScoringEngine`, `EmbeddingEngine`, `SkillMapper`, `BiasDetector`, `ExplainabilityEngine`, `ResumeVisualizer`) is implemented under `src/` for full BERT-backed inference and programmatic integration.

</details>

---

## Technology Stack

| Layer | Package | Version | Purpose |
| :--- | :--- | :--- | :--- |
| **Web Framework** | `streamlit` | `>=1.29.0` | Multi-view interactive UI, sidebar settings & caching |
| **Visualization** | `plotly`, `matplotlib` | `>=5.17.0`, `>=3.8.2` | Interactive gauges, radar charts, heatmaps & bar charts |
| **NLP & Embeddings** | `sentence-transformers` | `>=2.2.2` | `all-MiniLM-L6-v2` BERT embeddings for semantic similarity |
| **Text Processing** | `spacy`, `nltk`, `textstat` | `>=3.7.2`, `>=3.8.1`, `>=0.7.3` | Tokenization, preprocessing & readability metrics |
| **ML & Numerics** | `scikit-learn`, `pandas`, `numpy` | `>=1.3.2`, `>=2.1.4`, `>=1.24.3` | Cosine similarity, scaling & tabular candidate analytics |
| **Document Parsing** | `pdfplumber`, `PyPDF2`, `python-docx` | `>=0.10.3`, `>=3.0.1`, `>=1.1.0` | Text extraction from PDF and Word documents |
| **Reporting & UX** | `reportlab`, `tqdm` | `>=4.4.10`, `>=4.66.0` | Detailed PDF analysis report export & progress tracking |

---

## Scoring Model

The core engine (`ScoringEngine`) ranks candidates on a **0–100** scale using a weighted linear combination of four evaluation dimensions:

```text
Final Score = (0.60 × Semantic Similarity) + (0.25 × Skill Match %) + (0.10 × Experience Score) + (0.05 × Education Relevance)
```

```mermaid
pie showData
    title ScoringEngine Default Weight Distribution (%)
    "Semantic Similarity" : 60
    "Skill Match" : 25
    "Experience Score" : 10
    "Education Relevance" : 5
```

### Component Classification

| Component | `ScoringEngine` Weight | Fallback App Slider (`app.py`) | Scoring Methodology |
| :--- | :---: | :---: | :--- |
| **Semantic Similarity** | `60%` (`0.60`) | Configurable (`15%` default) | Cosine similarity of `all-MiniLM-L6-v2` vectors normalized from `[-1, 1]` to `[0, 100]` |
| **Skill Match** | `25%` (`0.25`) | Configurable (`60%` default) | Coverage ratio of matched JD skills to total required ontology skills |
| **Experience Score** | `10%` (`0.10`) | Configurable (`25%` default) | Alignment of extracted years of experience against JD minimum & preferred thresholds |
| **Education Relevance** | `5%` (`0.05`) | `10%` fixed in fallback mode | Highest degree level matched against JD minimum & preferred education requirements |

<details>
<summary><strong>📐 View Experience, Education & Verdict Tier Classifications</strong></summary>

#### Experience Scoring Tiers (`ScoringEngine._calculate_experience_score`)

| Condition | Score Assigned | Logic |
| :--- | :---: | :--- |
| `years >= preferred_years` | `100.0` | Exceeds or meets preferred experience target |
| `minimum_years <= years < preferred_years` | `50.0 – 100.0` | Linear interpolation (`75.0` if `preferred == minimum`) |
| `0 < years < minimum_years` | `0.0 – 50.0` | Proportional `(years / minimum_years) × 50.0` (`25.0` if `minimum == 0`) |
| `years == 0` | `0.0` | No matching experience stated |
| `years is None` (not detected) | `50.0` | Neutral baseline to avoid penalizing unparsed formats |

#### Education Scoring Tiers (`ScoringEngine._calculate_education_score`)

Degree hierarchy evaluated: `high school` → `bachelor` → `master` → `phd`

| Condition | Score Assigned |
| :--- | :---: |
| Candidate degree `>= preferred_level` | `100.0` |
| Candidate degree `>= minimum_level` | `75.0` |
| Candidate degree `< minimum_level` | `25.0` |
| Missing education data in resume or JD | `50.0` |

#### Overall Candidate Assessment Tiers (`ExplainabilityEngine` & `ResumeVisualizer`)

| Final Score Range | Assessment Tier | Color Indicator | Interpretation |
| :---: | :--- | :---: | :--- |
| **80.0 – 100.0** | Excellent Match | 🟢 Green | Strong alignment across semantic context, skills & qualifications |
| **65.0 – 79.9** | Good Match | 🔵 Blue | Solid qualifications with minor skill or experience gaps |
| **50.0 – 64.9** | Moderate Potential | 🟠 Orange | Partial alignment; notable gaps in key job requirements |
| **0.0 – 49.9** | Limited Alignment | 🔴 Red | Low overall fit relative to core role criteria |

</details>

---

## Skill Ontology

HireSense AI classifies technical and soft competencies using [`data/skill_ontology.json`](data/skill_ontology.json), spanning **10 categories**, **104 tracked skills**, and **72 contextual keywords** (matched via word boundaries and a 50-character context window in `SkillMapper`).

```mermaid
xychart-beta
    title "Skill Ontology Category Importance Weights (%)"
    x-axis ["Prog", "ML", "Web", "DB", "Cloud", "DataEng", "Mobile", "Sec", "PM", "Soft"]
    y-axis "Weight (%)" 0 --> 30
    bar [25, 20, 15, 10, 10, 10, 5, 3, 1, 1]
```

### Category Classification Summary

| # | Category | Importance Weight | Tracked Skills | Contextual Keywords | Representative Skills |
| :---: | :--- | :---: | :---: | :---: | :--- |
| 1 | **Programming** | `25%` | `16` | `7` | `python`, `java`, `c++`, `javascript`, `typescript`, `go`, `rust` |
| 2 | **Machine Learning** | `20%` | `10` | `8` | `tensorflow`, `pytorch`, `scikit-learn`, `keras`, `xgboost`, `pandas` |
| 3 | **Web Development** | `15%` | `12` | `9` | `react`, `angular`, `vue`, `django`, `flask`, `fastapi`, `nodejs` |
| 4 | **Databases** | `10%` | `10` | `8` | `mysql`, `postgresql`, `mongodb`, `redis`, `elasticsearch`, `dynamodb` |
| 5 | **Cloud & DevOps** | `10%` | `11` | `8` | `aws`, `azure`, `gcp`, `docker`, `kubernetes`, `terraform`, `jenkins` |
| 6 | **Data Engineering** | `10%` | `10` | `7` | `spark`, `hadoop`, `kafka`, `airflow`, `dbt`, `snowflake`, `databricks` |
| 7 | **Mobile Development** | `5%` | `9` | `6` | `react native`, `flutter`, `ios`, `android`, `swiftui`, `jetpack compose` |
| 8 | **Cybersecurity** | `3%` | `8` | `6` | `penetration testing`, `network security`, `cryptography`, `siem`, `owasp` |
| 9 | **Project Management** | `1%` | `10` | `6` | `agile`, `scrum`, `kanban`, `jira`, `confluence`, `asana` |
| 10 | **Soft Skills** | `1%` | `8` | `7` | `communication`, `leadership`, `teamwork`, `problem solving`, `adaptability` |
| | **Total** | **`100%`** | **`104`** | **`72`** | — |

<details>
<summary><strong>📖 Expand Full 104-Skill & 72-Keyword Ontology Inventory</strong></summary>

| Category | Complete Skill List | Contextual Keywords |
| :--- | :--- | :--- |
| **Programming** | `python`, `java`, `c++`, `javascript`, `typescript`, `go`, `rust`, `c#`, `php`, `ruby`, `swift`, `kotlin`, `scala`, `perl`, `r`, `matlab` | `programming`, `coding`, `software development`, `object-oriented`, `functional programming`, `algorithms`, `data structures` |
| **Machine Learning** | `tensorflow`, `pytorch`, `scikit-learn`, `keras`, `xgboost`, `lightgbm`, `pandas`, `numpy`, `jupyter`, `mlflow` | `machine learning`, `deep learning`, `neural networks`, `artificial intelligence`, `data science`, `predictive modeling`, `nlp`, `computer vision` |
| **Web Development** | `react`, `angular`, `vue`, `django`, `flask`, `fastapi`, `nodejs`, `express`, `spring boot`, `laravel`, `rails`, `asp.net` | `web development`, `frontend`, `backend`, `full-stack`, `api`, `rest`, `graphql`, `microservices`, `devops` |
| **Databases** | `mysql`, `postgresql`, `mongodb`, `redis`, `elasticsearch`, `sqlite`, `oracle`, `sql server`, `cassandra`, `dynamodb` | `database`, `sql`, `nosql`, `data modeling`, `query optimization`, `database administration`, `etl`, `data warehousing` |
| **Cloud & DevOps** | `aws`, `azure`, `gcp`, `docker`, `kubernetes`, `jenkins`, `gitlab`, `terraform`, `ansible`, `nginx`, `apache` | `cloud computing`, `devops`, `ci/cd`, `infrastructure`, `containerization`, `orchestration`, `monitoring`, `scaling` |
| **Data Engineering** | `spark`, `hadoop`, `kafka`, `airflow`, `dbt`, `snowflake`, `bigquery`, `redshift`, `databricks`, `tableau` | `data engineering`, `big data`, `data pipeline`, `stream processing`, `batch processing`, `data lakes`, `data governance` |
| **Mobile Development** | `react native`, `flutter`, `ios`, `android`, `xamarin`, `cordova`, `ionic`, `swiftui`, `jetpack compose` | `mobile development`, `ios development`, `android development`, `cross-platform`, `mobile apps`, `responsive design` |
| **Cybersecurity** | `penetration testing`, `network security`, `cryptography`, `siem`, `firewall`, `vpn`, `ssl/tls`, `owasp` | `cybersecurity`, `information security`, `network security`, `application security`, `risk assessment`, `compliance` |
| **Project Management** | `agile`, `scrum`, `kanban`, `jira`, `confluence`, `trello`, `asana`, `ms project`, `slack`, `teams` | `project management`, `product management`, `team leadership`, `stakeholder management`, `agile methodologies`, `sprint planning` |
| **Soft Skills** | `communication`, `leadership`, `teamwork`, `problem solving`, `critical thinking`, `creativity`, `adaptability`, `time management` | `soft skills`, `interpersonal skills`, `collaboration`, `presentation`, `negotiation`, `mentoring`, `decision making` |

</details>

---

## Bias Detection

[`BiasDetector`](src/bias_detector.py) audits both **resumes** and **job descriptions** across four fairness categories to flag potentially discriminatory or non-professional indicators without penalizing legitimate qualifications.

```mermaid
pie showData
    title Bias Risk Weight Distribution (%)
    "Gender Indicators" : 30
    "Age Indicators" : 30
    "Personal Attributes" : 25
    "Unnecessary Info" : 15
```

### Bias Categories & Patterns

| Bias Type (`BiasType`) | Weight | Tracked Indicators | Mitigation Guidance |
| :--- | :---: | :--- | :--- |
| **Gender** (`gender`) | `30%` | Pronouns (`he`, `she`, `him`, `her`, `his`, `hers`) & coded words (`rockstar`, `ninja`, `guru`, `dominant`, `aggressive`, `nurturing`, `supportive`) | Use gender-neutral phrasing; focus on objective skills |
| **Age** (`age`) | `30%` | Age/birth patterns (`years old`, `born in YYYY`), `recent graduate`, `young`/`mature professional`, plus JD terms (`digital native`, `energetic`, `fresh`, `seasoned`) | Remove age proxies; evaluate recency & relevance of experience |
| **Personal Attributes** (`personal_attributes`) | `25%` | Marital/family status (`married`, `single`, `children`), `religion`, `nationality`, `ethnicity`, `race`, `color`, `disability`, `health condition` | Omit protected attributes; enforce blind resume screening |
| **Unnecessary Info** (`unnecessary_info`) | `15%` | Physical descriptors (`height`, `weight`), `photo`, `portrait`, personal `hobbies`, `interests`, `sports`, `music`, `travel` | Exclude irrelevant personal details unless role-required |

### Risk Classification Matrix

| Level | Category Detections (`_assess_risk_level`) | Normalized Overall Score (`0–100`) | Recommended Action |
| :---: | :---: | :---: | :--- |
| 🟢 **Low** | `0` items | `0 – 33` | Content appears neutral; minimal or no bias indicators detected |
| 🟡 **Medium** | `1 – 2` items | `34 – 66` | Moderate indicators present; review flagged terms before evaluation |
| 🔴 **High** | `3+` items | `67 – 100` | Significant bias indicators; revise JD or anonymize resume prior to review |

---

## Interactive Visualizations

### Interactive Plotly Chart Suite (`src/visualization.py`)

| Chart | Builder Method | Visual Type | Analytical Purpose |
| :--- | :--- | :--- | :--- |
| **Candidate Rankings** | `create_ranking_bar_chart` | Horizontal Bar Chart | Ranks all candidates color-coded by performance tier (`80+`, `65+`, `50+`, `<50`) |
| **Skill Radar** | `create_skill_radar_chart` | Polar Area Chart | Overlays candidate skill coverage against 100% job requirement benchmarks |
| **Score Breakdown** | `create_score_breakdown_chart` | Component Bar Chart | Visualizes weighted point contributions per scoring dimension |
| **Bias Risk Gauge** | `create_bias_risk_gauge` | Speedometer Gauge | Displays 0–100 bias risk score across Low/Medium/High zones (threshold at `80`) |
| **Similarity Heatmap** | `create_similarity_heatmap` | Color Matrix Heatmap | Compares semantic similarity scores (`RdYlBu_r` scale) across all applicants |
| **Candidate Comparison** | `create_candidate_comparison_chart` | Grouped Bar Chart | Side-by-side comparison of Final Score, Similarity, Skill Coverage & Experience |
| **Skill Category Coverage** | `create_skill_category_chart` | Category Bar Chart | Per-category percentage coverage with `matched/required` counts |
| **Experience Distribution** | `create_experience_distribution_chart` | Histogram | Distribution of years of experience across the applicant pool |

> [!TIP]
> Charts can also be exported as standalone interactive HTML via `ResumeVisualizer.export_chart_as_html(fig, filename)`.

### Streamlit Application Views (`app.py`)

| View / Panel | Primary Function | Key Controls & Outputs |
| :--- | :--- | :--- |
| **Landing Screen** | Branded entry portal | Animated gradient header and workspace entry button |
| **Home & Ingestion** | JD analysis & resume intake | JD metric cards, required skill table, and 3 upload modes (Text / Files / Dataset) |
| **Ranking Dashboard** | Candidate leaderboard | Summary KPI bar, sortable DataFrame, Ranking Bar Chart, CSV & PDF downloads |
| **Candidate Insights** | Individual deep-dive | Candidate selector, score breakdown table, matched/missing skills & explanation |
| **Bias Analysis** | Fairness audit dashboard | JD risk cards, detected issues, actionable advice & candidate bias risk table |
| **Resume Comparison** | Head-to-head evaluation | Dual candidate selectors, grouped Plotly bar chart & score-delta winner banner |
| **Sidebar Settings** | Live configuration | Auto-normalized weight sliders, bias sensitivity (`Low`/`Medium`/`High`), display toggles & refresh |

---

## Quick Start

### 1. Prerequisites & Installation

```bash
# Clone the repository
git clone https://github.com/madhanmohanreddyperam06/HireSense-AI.git
cd HireSense-AI

# Create and activate a virtual environment
python -m venv .venv
# Linux / macOS:
source .venv/bin/activate
# Windows (PowerShell):
.venv\Scripts\Activate.ps1

# Install Python dependencies
pip install -r requirements.txt

# Download the spaCy English pipeline
python -m spacy download en_core_web_sm
```

### 2. Run the Application

```bash
streamlit run app.py
```

The interactive dashboard launches at `http://localhost:8501`.

### 3. Supported Input & Export Formats

| Direction | Format | Input Mode / Handler | Specifications |
| :--- | :--- | :--- | :--- |
| **Input** | `.pdf` | Upload Files / ZIP Dataset | Multi-page text extraction via `PyPDF2` / `pdfplumber` |
| **Input** | `.docx` | Upload Files / ZIP Dataset | Paragraph extraction via `python-docx` |
| **Input** | Plain Text | Paste Resume Texts | Multiple resumes separated by `---` on a new line |
| **Input** | `.csv` | Upload Dataset | Requires one of `resume_text`, `text`, `content`, `resume`, or `description` (+ optional `name`) |
| **Input** | `.json` | Upload Dataset | Array of objects containing one of the text fields above (+ optional `name`) |
| **Input** | `.zip` | Upload Dataset | Recursive scan for `.pdf` and `.docx` files across nested folders |
| **Export** | `.csv` | Ranking Dashboard | `ranking_results.csv` with scores, contact info, experience & bias risk |
| **Export** | `.pdf` | Ranking Dashboard | `detailed_analysis_report.pdf` formatted via `reportlab` |

<details>
<summary><strong>💻 Programmatic Python API & Dataset Schema Examples</strong></summary>

#### Using the Modular `src/` Engine Directly

```python
from src.scoring_engine import ScoringEngine
from src.text_extractor import TextExtractor

# Initialize engines
scoring_engine = ScoringEngine()
text_extractor = TextExtractor()

# 1. Analyze job description
with open("examples/sample_job_description.txt", "r", encoding="utf-8") as f:
    job_analysis = scoring_engine.analyze_job_description(f.read())

# 2. Extract text from a PDF/DOCX resume and score it
with open("candidate_resume.pdf", "rb") as f:
    extracted = text_extractor.extract_text_from_file(f.read(), "candidate_resume.pdf")

candidate = scoring_engine.analyze_resume(
    extracted["text"],
    "candidate_resume.pdf",
    job_analysis,
)

# 3. Rank candidates and generate explainable AI narratives
ranked_candidates = scoring_engine.rank_candidates([candidate], job_analysis)
print(ranked_candidates[0].rank, ranked_candidates[0].final_score)
print(ranked_candidates[0].explanation)
```

#### Customizing Scoring Weights

```python
# Weights must sum to 1.0
scoring_engine.update_weights({
    "semantic_similarity": 0.50,
    "skill_match": 0.30,
    "experience_score": 0.15,
    "education_relevance": 0.05,
})
```

#### JSON Dataset Upload Format

```json
[
  {
    "name": "Jane Doe",
    "resume_text": "Senior ML Engineer with 6 years of experience in Python, PyTorch, AWS..."
  },
  {
    "name": "John Smith",
    "resume_text": "Data Scientist skilled in scikit-learn, SQL, Docker, and NLP..."
  }
]
```

</details>

---

## Project Structure

```text
AI Powered Resume Ranking Tool/
├── app.py                          # Main Streamlit web application & multi-view UI
├── setup.py                        # Package metadata & console entry point
├── requirements.txt                # Python package dependencies
├── LICENSE                         # MIT License
├── README.md                       # Project documentation
├── data/
│   └── skill_ontology.json         # 10-category skill & keyword taxonomy
├── examples/
│   ├── sample_job_description.txt  # Sample Senior ML Engineer JD
│   ├── sample_resume_1.txt         # Sample candidate resume 1
│   ├── sample_resume_2.txt         # Sample candidate resume 2
│   └── sample_resume_3.txt         # Sample candidate resume 3
└── src/
    ├── __init__.py                 # Package exports & version metadata
    ├── embedding_engine.py         # BERT embedding generation & cosine similarity
    ├── text_extractor.py           # PDF/DOCX text & contact/experience extraction
    ├── skill_mapper.py             # Skill ontology lookup & coverage calculation
    ├── bias_detector.py            # Ethical bias detection & risk scoring
    ├── explainability_engine.py    # Score component breakdown & gap narratives
    ├── scoring_engine.py           # Weighted scoring orchestration & candidate ranking
    └── visualization.py            # Interactive Plotly chart builders & HTML export
```

### Configuration Reference

| Configuration Area | Where to Adjust | Options / Constraints |
| :--- | :--- | :--- |
| **Scoring Weights (UI)** | Sidebar → `Configuration` | Sliders (`0–100%`) auto-normalized when total ≠ `100%` |
| **Scoring Weights (API)** | `ScoringEngine.update_weights()` | Dictionary values must sum to `1.0` (±`0.01`) |
| **Bias Sensitivity** | Sidebar → `Bias Detection` | Toggle on/off; sensitivity levels: `Low`, `Medium`, `High` |
| **Skill Taxonomy** | [`data/skill_ontology.json`](data/skill_ontology.json) | Add categories, skills, or contextual keywords |
| **Category Weights** | `SkillMapper.get_skill_importance_weights()` | Per-category weights in [`src/skill_mapper.py`](src/skill_mapper.py) |

---

## Troubleshooting and Production Notes

### Performance & Security Overview

| Aspect | Practice Implemented | Details |
| :--- | :--- | :--- |
| **Caching** | `@st.cache_resource` | Caches BERT model (`EmbeddingEngine`) & JSON ontology (`SkillMapper`) across runs |
| **Batch Encoding** | `batch_size=32` | Vectorized encoding in `SentenceTransformer.encode` with fallback embedding safety |
| **Privacy** | In-memory processing | Uploaded files and parsed text stay in Streamlit `session_state` with no persistent DB |
| **Input Validation** | Strict extension checks | Accepts validated `.pdf`, `.docx`, `.csv`, `.json`, and `.zip` inputs only |

<details>
<summary><strong>🛠️ Common Issues & Fixes (Click to Expand)</strong></summary>

| Issue | Resolution |
| :--- | :--- |
| **BERT Model Loading Error** | Ensure an active internet connection on first run to download `all-MiniLM-L6-v2`, then run `pip install --upgrade sentence-transformers`. |
| **spaCy Model Not Found** | Download the English pipeline with `python -m spacy download en_core_web_sm`. |
| **PDF Extraction Errors** | Verify `pdfplumber` and `PyPDF2` are installed (`pip install pdfplumber PyPDF2`); scanned image-only PDFs require OCR before upload. |
| **Memory Constraints** | Process large candidate pools in batches of 10 or fewer resumes, or reduce `batch_size` in `src/embedding_engine.py` (recommended `8GB+` RAM). |

</details>

---

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes cleanly (`git commit -m "Add your feature"`)
4. Push to your branch (`git push origin feature/your-feature`)
5. Open a Pull Request

## License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for full terms.

---

## Contact Information

### Madhan Mohan Reddy

- **Email**: <madhanmohanreddyperam06@gmail.com>
- **Mobile**: +91 9110395993

---
<div align="center">
© 2026 HireSense AI. All rights reserved.
</div>