# Multi-Source Candidate Data Transformer

A Python pipeline that ingests candidate data from **multiple sources**, normalizes and merges it, resolves conflicts using source confidence scoring, and outputs clean **canonical candidate profiles** validated against a JSON schema.

Built as the **Eightfold Engineering Intern (Jul–Dec 2026)** assignment.

---

## Table of Contents

1. [Supported Sources](#supported-sources)
2. [Pipeline Stages](#pipeline-stages)
3. [Matching & Merging](#matching--merging)
4. [Confidence & Provenance](#confidence--provenance)
5. [Normalization](#normalization)
6. [Projection Config](#projection-config)
7. [Canonical Profile Schema](#canonical-profile-schema)
8. [Running the Application](#running-the-application)
9. [Running Tests](#running-tests)
10. [Project Structure](#project-structure)

---

## Supported Sources

| Source Type          | Format       |
|-----------------------|--------------|
| Recruiter CSV         | Structured   |
| ATS JSON               | Structured   |
| Resume (PDF/DOCX/TXT)  | Unstructured |
| Recruiter Notes        | Unstructured |
| GitHub Profile URL     | Live/Mock    |
| LinkedIn Profile URL   | Live/Mock    |

All extractors return a common internal `dict` format before normalization, keeping the pipeline source-agnostic from the merge stage onward.

---

## Pipeline Stages

```
Input Sources → Detect Type → Parse/Extract → Normalize → Match/Cluster
   → Merge → Resolve Conflicts → Score Confidence → Track Provenance
   → Generate Canonical Profile → Apply Projection → Validate Schema → Output
```

---

## Matching & Merging

**Matching**: two records represent the same candidate if they share **at least one** strong identifier, checked in priority order: `candidate_id` → `email` → `phone` → LinkedIn URL → GitHub URL → full name. Records sharing no identifier are **never merged**.

**Merging** (`CandidateMerger.merge()`):
- **Single-value fields** (`full_name`, `location`, `headline`, `years_experience`): resolved by highest source confidence.
- **List fields** (`emails`, `phones`, `skills`, `experience`, `education`, `certifications`, `projects`): unioned with case-insensitive dedup (skills by canonical name, experience by `(company, title)`, education by `institution`).

### Source Confidence

| Source           | Confidence |
|-------------------|------------|
| ATS JSON           | 0.95       |
| Recruiter CSV       | 0.90       |
| GitHub Profile      | 0.75       |
| LinkedIn Profile    | 0.70       |
| Resume / Text        | 0.50       |
| Recruiter Notes     | 0.40       |

---

## Confidence & Provenance

Overall profile confidence = weighted combo of **source agreement (50%)**, **data completeness (30%)**, **skills cross-source verification (20%)**.

Skill confidence scales with how many sources mention it (1.0 for 3+, 0.85 for 2, down to 0.40 for a single unstructured mention).

Every field carries a provenance entry:
```json
{ "field": "emails[]", "source": "ats_json", "method": "extraction_union", "confidence": 0.95 }
```

---

## Normalization

| Field     | Applied Rule                                             |
|-----------|-------------------------------------------------------------|
| emails    | Lowercase, trimmed, regex-validated                          |
| phones    | E.164 via `phonenumbers` or regex fallback                   |
| dates     | `YYYY-MM`, `"present"` for open roles                        |
| location  | `{city, region, country}`, ISO-3166-1 alpha-2                |
| company   | Strip Inc/LLC/Corp/Ltd, resolve synonyms                     |
| skills    | Canonical name map (js → JavaScript, k8s → Kubernetes)       |
| links     | `{linkedin, github, portfolio, other[]}`                     |
| names     | Title-case, whitespace collapsed                              |

---

## Projection Config

Reshape output at runtime without code changes:

```json
{
  "fields": [
    { "path": "full_name", "type": "string", "required": true },
    { "path": "primary_email", "from": "emails[0]", "type": "string" },
    { "path": "phone", "from": "phones[0]", "type": "string", "normalize": "E.164" }
  ],
  "include_confidence": true,
  "include_provenance": false,
  "on_missing": "null"
}
```

`on_missing` accepts `null`, `omit`, or `error` (globally or per-field).

---

## Canonical Profile Schema

```json
{
  "candidate_id": "C001",
  "full_name": "John Doe",
  "emails": ["johndoe@example.com"],
  "phones": ["+15550192834"],
  "location": { "city": "San Francisco", "region": "CA", "country": "US" },
  "links": { "linkedin": "...", "github": "...", "portfolio": null, "other": [] },
  "headline": "Senior Software Engineer",
  "years_experience": 7,
  "skills": [{ "name": "Python", "confidence": 1.0, "sources": ["ats_json", "recruiter_csv"] }],
  "experience": [{ "company": "Google", "title": "Senior Software Engineer", "start": "2018-06", "end": "present" }],
  "education": [{ "institution": "MIT", "degree": "Bachelor's", "field": "Computer Science", "end_year": 2017 }],
  "projects": [],
  "certifications": [],
  "provenance": [{ "field": "full_name", "source": "ats_json", "method": "highest_confidence_select", "confidence": 0.95 }],
  "overall_confidence": 0.87
}
```

Multiple candidates → array of profiles. Unrelated candidates are never merged.

---

## Running the Application

### Install

```bash
pip install -r requirements.txt
```
> `phonenumbers` and `pycountry` are optional; regex fallbacks apply if missing.

### Web UI

```bash
python app.py
```
Open **http://localhost:5000** — upload sources, configure projection, click **Load Mock Data** or **Consolidate & Transform**.

### CLI

```bash
python -c "
import json
from transformer.pipeline import CandidateTransformerPipeline
p = CandidateTransformerPipeline()
results = p.process(['sample_inputs/recruiter.csv', 'sample_inputs/ats_blob.json'])
print(json.dumps([r['default_output'] for r in results], indent=2))
"
```

### API

```bash
curl -X POST http://localhost:5000/api/transform \
  -F "recruiter_csv=@sample_inputs/recruiter.csv" \
  -F "ats_json=@sample_inputs/ats_blob.json"
```

---

## Running Tests

```bash
python -m pytest tests/ -v
python -m pytest tests/ --cov=transformer --cov-report=term-missing
```

| Module               | Coverage                                          |
|----------------------|-----------------------------------------------------|
| test_pipeline.py     | End-to-end: matching, merging, projection, validation |
| test_merger.py       | Conflict resolution, dedup, provenance               |
| test_normalizers.py  | Phone, date, skills, location, company, email        |
| test_projector.py    | Field selection, path resolution, missing policies   |

---

## Project Structure

```
EightFold Assignment/
├── app.py
├── requirements.txt
├── README.md
├── transformer/
│   ├── detectors.py
│   ├── pipeline.py
│   ├── merger.py
│   ├── scorer.py
│   ├── projector.py
│   ├── validator.py
│   ├── extractors/          # csv, ats_json, text, github, linkedin
│   └── normalizers/         # email, phone, date, location, company, skills
├── schema/candidate_schema.json
├── configs/custom_config.json
├── templates/index.html
├── sample_inputs/           # recruiter.csv, ats_blob.json, notes, resume
├── sample_outputs/
└── tests/
```
