# Hiring Fairness Evaluation in FairLens

This document describes how FairLens currently processes candidate data, evaluates hiring fairness, identifies potential recruitment bias, and presents compliance results based on the verified implementation in the repository. It also highlights current implementation limitations and clearly separates them from proposed future improvements.

---

## 1. Overview of Hiring Fairness in FairLens

FairLens is a hiring fairness audit and compliance dashboard built with a React frontend (`frontend/`) and a Node.js + Express.js + MongoDB/Mongoose backend (`backend/`).

In the active application flow:
- Users submit hiring cycle metadata alongside candidate PDF resumes, a hiring decisions CSV file, or both via the New Audit wizard.
- An optional client-side Gemini integration extracts structured fields from PDF resumes (with a deterministic/mock fallback when no API key is configured or a request fails).
- The backend computes deterministic fairness metrics, a 0–100 **Fairness Health Score**, an overall compliance status (`compliant`, `review_required`, or `violation`), and human-readable **bias drivers**.
- Audit results are persisted in MongoDB (`Audit` and `Report` collections) scoped per authenticated company account and surfaced through the Dashboard, Continuous Bias Monitoring, Compliance Reports, AI Bias Remediation Hub, and Audit History views.

---

## 2. How Candidate Information Is Processed

### 2.1 Frontend Ingestion (`frontend/src/pages/NewAudit.jsx`, `frontend/src/services/gemini.js`)

1. **Audit Configuration**: In Step 1 of the New Audit wizard, the user provides `cycleName`, `jobRole`, and optional `department`, `startDate`, and `endDate`.
2. **Input Modes**: In Step 2, the user selects one of three upload modes: `both` (Resumes + CSV), `resumes` (Upload Resumes Only), or `csv` (Upload CSV Only).
3. **CSV Preview**: When a CSV file is selected, `PapaParse` parses it in the browser (`header: true`, `skipEmptyLines: true`, headers lowercased with spaces converted to `_`) and previews up to 5 rows (`candidate_name`, `candidate_email`, `decision`, `stage_reached`).
4. **PDF Resume Extraction**: When PDF resumes are uploaded, `geminiService.parseResumesBatch()` calls `parseResume()` for each file:
   - If `VITE_GEMINI_API_KEY` or `REACT_APP_GEMINI_API_KEY` is set, the base64-encoded PDF is sent to `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent` with a prompt requesting JSON containing `name`, `email`, `skills`, `experience`, `education`, `certifications`, `projects`, `collegeTier` (`Tier 1` | `Tier 2` | `Tier 3`), and `genderProxy` (`Female` | `Male` | `Non-Binary`). A random `skillScore` (`72–96`) is assigned client-side.
   - If the API key is missing or the request fails, `generateMockResumeExtraction()` derives a candidate name from the filename (or a fallback list) and generates placeholder `skills`, `experience`, `education`, `certifications`, `projects`, `collegeTier`, `genderProxy`, and a random `skillScore` (`70–99`).

### 2.2 Backend Parsing and Matching (`backend/services/fairnessService.js`)

The backend `calculateAuditPackage()` function processes incoming audit payloads in four stages:

1. **CSV Parsing (`parseCsvText`)**: Uses `papaparse` (`header: true`, `skipEmptyLines: true`) and normalizes headers to lowercase snake_case.
2. **Decision Normalization (`parseDecisions`)**: Maps CSV rows into structured decision records:
   - `name`: `candidate_name || name || candidate` (rows without a name are filtered out).
   - `decision`: Normalizes `hired`, `hire`, `selected`, `yes`, `pass`, `passed`, `accept`, `accepted` to `'hired'`; normalizes `rejected`, `reject`, `declined`, `no`, `fail`, `failed` to `'rejected'` (defaults to `'rejected'`).
   - `stage`: Maps values containing `screen` → `'screening'`, `tech` → `'technical'`, `final` → `'final'`, `interview` → `'interview'`, or `'unknown'`.
   - Defaults if omitted in CSV: `proxyRisk` (`'none'`), `skillScore` (random integer `60–99`), `genderProxy` (alternates `'Female'`/`'Male'` by row index), `collegeTier` (cycles `'Tier 1'`/`'Tier 2'`/`'Tier 3'` by row index), `skills`, `experience`, and `education`.
3. **Resume Record Preparation (`parseResumeFiles`)**: Maps `candidateDetails` (or `resumeFileNames`) and extracts a numeric identifier using `/(\d+)/` (`candidateNumber`).
4. **Candidate Matching (`matchResumesToDecisions`)**:
   - **Scenario A (Resumes only)**: Creates candidate records with `matchMethod: 'resume_extracted'`. If `decision` is missing, every 3rd index defaults to `'hired'` and others to `'rejected'`.
   - **Scenario B (CSV only)**: Creates candidate records with `matchMethod: 'csv_direct'`.
   - **Scenario C (Both Resumes and CSV)**: Attempts to match each resume to a CSV decision in order of priority:
     1. `candidateNumber` (`matchMethod: 'number'`)
     2. Lowercased name (`matchMethod: 'name'`)
     3. Synthesized email `<name>@example.com` (`matchMethod: 'email'`)
     Unmatched resumes are retained as `matchMethod: 'resume_standalone'` (defaulting to `'rejected'` at `'screening'`), and unmatched CSV rows are retained as `matchMethod: 'csv_standalone'`.

---

## 3. How the Application Evaluates Hiring Fairness

Fairness evaluation is executed synchronously on the backend during `POST /api/audits` by `calculateAuditPackage()` in `backend/services/fairnessService.js`:

1. **Aggregate Statistics (`calculateBasicStats`)**: Computes `total`, `hired`, `rejected`, `hireRate` (percentage string), `rejectedAtScreening`, `rejectedAtTechnical`, `unmatchedResumes`, `genderDistribution` (`Female`, `Male`, `NonBinary`, `Unspecified`), `collegeTierDistribution` (`Tier 1`, `Tier 2`, `Tier 3`, `Other`), and `hiredCandidates` / `rejectedCandidates` lists.
2. **Fairness Metrics (`calculateAdvancedFairnessMetrics`)**: Computes selection rate, disparate impact ratio, equal opportunity difference, false positive rate difference, and proxy correlation score across the merged candidate list.
3. **Health Score & Status (`calculateFairnessHealthScore`, `determineStatus`)**: Converts the computed metrics into a `0–100` `fairnessHealthScore` and maps it to `overallStatus`:
   - `fairnessHealthScore >= 80` → `'compliant'`
   - `60 <= fairnessHealthScore < 80` → `'review_required'`
   - `fairnessHealthScore < 60` → `'violation'`

---

## 4. How Potential Recruitment Bias Is Identified

FairLens identifies potential bias through three mechanisms in the backend:

1. **Bias Driver Rules (`buildBiasDrivers` in `backend/services/fairnessService.js`)**:
   - `0 < disparateImpactRatio < 0.8`: Flags `"Disparate impact ratio fell below the 0.8 threshold (EEOC 4/5ths rule)"`.
   - `|equalOpportunityDifference| > 0.1`: Flags `"Equal opportunity gap exceeded the 0.10 threshold between candidate groups"`.
   - `|falsePositiveRateDifference| > 0.1`: Flags `"False positive rate difference exceeded the 0.10 threshold"`.
   - `proxyCorrelationScore > 0.2`: Flags `"Proxy variable correlation (college tier / geographic region) remained elevated"`.
   - `stats.unmatchedResumes > 0`: Flags `"<N> resume records required manual matching"`.
   - If none trigger: Returns `"No critical bias drivers detected; all metrics compliant."`.

2. **Monitoring Alerts (`generateAlerts` in `backend/controllers/monitoringController.js`)**:
   - Defines `currentBiasScore = 100 - fairnessHealthScore` (defaulting to `50` if missing).
   - Emits `high_bias` (`critical` if `currentBiasScore > 60`, `high` if `> 40`).
   - Emits `disparate_impact` (`high` if `0 < disparateImpactRatio < 0.8`).
   - Emits `model_drift` (`high` if `modelDrift > 10`, `medium` if `modelDrift < -10`), where `modelDrift` compares the mean `biasScore` of the last 3 audits against earlier audits.
   - Emits `proxy_correlation` (`medium` if `proxyCorrelationScore > 0.3`).
   - Emits an `info` alert (`"No Critical Alerts"`) when no thresholds are breached.

3. **Compliance Rule Evaluation (`calculateCompliance` in `backend/controllers/reportController.js` and `getFrameworkData` in `frontend/src/pages/ComplianceReports.jsx`)**:
   - Evaluates the audit's stored metrics against framework tabs (`eeoc`, `gdpr`, `ai_act`, and `ai_fairness`).

---

## 5. Implemented Fairness Metrics and Evaluation Rules

### 5.1 Active Backend Metrics (`backend/services/fairnessService.js`)

| Metric | Implementation Formula / Rule | Default / Edge Case |
| :--- | :--- | :--- |
| `selectionRate` | `hiredCount / total` (rounded to 2 decimals) | `0` when `total === 0` |
| `disparateImpactRatio` | `femaleHireRate / maleHireRate` where groups are `genderProxy === 'female'` and `genderProxy === 'male'` (rounded to 2 decimals, `>= 0`) | `1.0` if `maleHireRate === 0`; `0.85` if either group has 0 candidates; `1.0` if `total === 0` |
| `equalOpportunityDifference` | `femaleHireRate - maleHireRate` (rounded to 2 decimals) | `-0.05` if either group has 0 candidates; `0` if `total === 0` |
| `falsePositiveRateDifference` | `Math.abs(equalOpportunityDifference) * 0.8` (rounded to 2 decimals) | `0` if `total === 0` |
| `proxyCorrelationScore` | `highRiskCount / total`, counting candidates with `proxyRisk === 'high'` or `'elevated'` (rounded to 2 decimals) | `0` if `total === 0` |
| `fairnessHealthScore` | Starts at `100`, minus: `35` if `0 < DI < 0.8` (or `15` if `0.8 <= DI < 0.95`), `20` if `\|EOD\| > 0.1`, `15` if `\|FPRD\| > 0.1`, `10` if `PCS > 0.2`; clamped at `>= 0` | `100` if no deductions apply |

### 5.2 Compliance Framework Rules (`backend/controllers/reportController.js`)

- **`eeoc`**:
  - Passes *EEOC 4/5ths Rule* if `disparateImpactRatio >= 0.8`; otherwise fails.
  - Passes *Equal Opportunity Difference* if `|equalOpportunityDifference| <= 0.1`; otherwise fails.
- **`gdpr`**:
  - Always records *Data Minimization (Art. 5(1)(c))* and *Automated Decision Transparency (Art. 22)* as passed (`complianceScore: 100`).
- **`ai_act`**:
  - Passes *High-Risk AI System Compliance (EU AI Act Title III)* if `fairnessHealthScore >= 80` on the backend (`>= 75` in `ComplianceReports.jsx`).
- **`ai_fairness`** (default):
  - Passes *Overall Fairness Health* if `fairnessHealthScore >= 80` and *Proxy Variable Independence* if `proxyCorrelationScore <= 0.2`.

### 5.3 Unwired Frontend Modules

The following modules exist in `frontend/src/` and implement additional logic, but are **not imported or invoked** by any active page or route:
- `frontend/src/services/biasCalculator.js`: Implements `calculateSkillScore()`, `classifyCandidate()` (using `utils/collegeTiers.js`, `utils/cityTiers.js`, `utils/surnameMapping.js`), `calculateDisparateImpact()` (with a minimum 10-candidate-per-group guard), `calculateProxyCorrelations()`, and a weighted `getFairnessHealthScore()` (`0.4 * DIR + 0.3 * EOD + 0.2 * FPRD + 0.1 * PCS`).
- `frontend/src/services/surrogateModel.js`: Uses `ml-logistic-regression` to train a 6-feature logistic regression surrogate (`>= 50` candidates, 80/20 split) and generate single-feature counterfactual explanations for rejected candidates.

---

## 6. How Results Are Presented to Users

- **New Audit Step 4 (`frontend/src/pages/NewAudit.jsx`)**: Shows Fairness Health Score, Total Candidates, Disparate Impact Ratio, Overall Status, and the `biasDrivers` list.
- **Dashboard (`frontend/src/pages/Dashboard.jsx`)**: Displays 6 KPI cards (Total Audits, Total Candidates, Avg Fairness Score, Compliance Status, High Risk Audits, Last Audit Date) and Recharts visualizations (Fairness & Bias Trend line chart, Hiring Outcome Distribution pie chart, Gender Distribution bar chart, College Tier Distribution, and Monthly Audits).
- **Continuous Bias Monitoring (`frontend/src/pages/Monitoring.jsx`)**: Displays 6 KPI cards (`currentBiasScore`, `disparateImpactRatio`, `equalOpportunityDifference`, `selectionRate`, `riskLevel`, `modelDrift`), a longitudinal trend line chart (up to the last 12 audits), and active alerts.
- **Compliance Reports (`frontend/src/pages/ComplianceReports.jsx`)**: Provides framework tabs (`eeoc`, `ai_fairness`, `gdpr`, `ai_act`) with compliance scores, passed/failed rule cards, recommendations, and export buttons for PDF, CSV, and JSON.
- **AI Bias Remediation Hub (`frontend/src/pages/Remediation.jsx`)**: Renders remediation cards from `geminiService.generateRemediationRecommendations()` with priority badges, root-cause explanations, mitigation steps, and expected bias reduction ranges.
- **Audit History (`frontend/src/pages/AuditHistory.jsx`)**: Lists persisted audits with search, role/status filtering, sorting, pagination, duplication, deletion, and client-side PDF/CSV export (`frontend/src/services/reportGenerator.js`).

---

## 7. Backend API and Data Flow

All protected endpoints require a Bearer JWT verified by `authenticateToken` (`backend/routes/authRoutes.js`), which scopes database queries to `req.company.companyId`.

```text
[NewAudit.jsx]
   │  (optional PDF extraction via gemini.js)
   ▼
POST /api/audits  ──▶  auditController.createAudit
                           │
                           ▼
                       fairnessService.calculateAuditPackage()
                           │
                           ▼
                       MongoDB: Audit.create() + Notification.create()
                           │
        ┌──────────────────┼──────────────────┐
        ▼                  ▼                  ▼
GET /api/audits     GET /api/monitoring   POST /api/reports/generate
GET /api/audits/:id GET /api/monitoring/  GET  /api/reports/pdf/:auditId
GET /api/audits/        trends            GET  /api/reports/csv/:auditId
    latest                                GET  /api/reports/json/:auditId
```

### Primary Endpoints

- **Audits (`/api/audits`, `/api/audit`)**: `POST /`, `GET /`, `GET /latest`, `GET /:id`, `POST /:id/duplicate`, `DELETE /:id`, `DELETE /all`
- **Monitoring (`/api/monitoring`)**: `GET /` (latest metrics, `modelDrift`, `trendData`, `alerts`), `GET /trends` (monthly aggregated audit counts, hire rates, average bias scores)
- **Reports (`/api/reports`, `/api/report`)**: `POST /generate`, `GET /`, `GET /:id`, `GET /:id/download`, `DELETE /:id`, `GET /pdf/:auditId`, `GET /csv/:auditId`, `GET /json/:auditId`
- **Gemini Health (`/api/gemini`)**: Connectivity check with fallback status reporting (`backend/controllers/geminiController.js`)

### Core Data Models

- **`Audit` (`backend/models/Audit.js`)**: Stores `company`, `auditName`, `jobRole`, `department`, `uploadedCsvData` (`raw`, `headers`, `rows`, `fileName`), `fairnessMetrics`, `overallStatus`, `biasDrivers`, `stats`, and `allCandidates` (`CandidateSchema`).
- **`Report` (`backend/models/Report.js`)**: Stores `company`, `audit`, `type` (`eeoc`, `ai_fairness`, `gdpr`, `ai_act`, `custom`), `title`, `complianceScore`, `passedRules`, `failedRules`, `recommendations`, `geminiExplanation`, `format` (`pdf`, `csv`, `json`), `fileUrl`, and `status`.

---

## 8. Current Implementation Limitations

1. **Synthetic Defaults for Missing Attributes**: In `backend/services/fairnessService.js`, omitted `skillScore` values are filled with `Math.random()`, omitted `genderProxy` values alternate `'Female'`/`'Male'` by row index, and omitted `collegeTier` values cycle `'Tier 1'`/`'Tier 2'`/`'Tier 3'`. Similarly, `frontend/src/services/gemini.js` assigns random `skillScore` values and falls back to mock candidate extraction when `GEMINI_API_KEY` is absent or errors occur.
2. **Simplified Fairness Metric Approximations**:
   - `disparateImpactRatio` only compares `female` vs. `male` `genderProxy` and defaults to `0.85` when either group is empty.
   - `equalOpportunityDifference` compares overall group hire rates rather than true positive rates among qualified candidates.
   - `falsePositiveRateDifference` is approximated as `Math.abs(equalOpportunityDifference) * 0.8` instead of computing false positive rates from qualified/unqualified outcomes.
3. **Frontend-to-Backend Upload Serialization Gap**: `NewAudit.jsx` passes `csvFile` (a browser `File` object) and `resumeFiles` (an array of `File` objects) to `createAudit()` in `frontend/src/services/api.js`, which sends `JSON.stringify(auditData)` without converting `csvFile` into `csvText` or `resumeFiles` into `resumeFileNames`.
4. **Static Compliance & Remediation Text**: `generateGeminiExplanation()` in `backend/controllers/reportController.js` and `generateBiasFinding()` / `generateRemediationRecommendations()` in `frontend/src/services/gemini.js` return deterministic template strings rather than calling the Gemini API. Additionally, GDPR compliance checks always evaluate to 100% passed.
5. **Unwired Modules & Placeholder Files**: `biasCalculator.js`, `surrogateModel.js`, `collegeTiers.js`, `cityTiers.js`, `surnameMapping.js`, `CandidateDetail.jsx`, and `hooks/useAudit.js` are not connected to the active UI or backend pipeline.
6. **No Automated Fairness Test Suite**: Neither `backend/package.json` nor `frontend/package.json` defines an automated test suite verifying fairness metric calculations or API behavior.

---

## 9. Possible Future Improvements

*(The following items are proposed enhancements and are not currently implemented.)*

1. **Fix Upload Payload Serialization**: Update `NewAudit.jsx` or `api.js` to read `csvFile` text into `csvText` (`csvFileName`) and map `resumeFiles` to `resumeFileNames` before calling `POST /api/audits`.
2. **Eliminate Synthetic Fallback Data**: Replace `Math.random()` scores and index-based demographic defaults with explicit missing-data handling (such as `"insufficient_data"` states) so audits never report metrics derived from fabricated attributes.
3. **Compute True Confusion-Matrix & Multi-Group Metrics**: Calculate `equalOpportunityDifference` and `falsePositiveRateDifference` using actual qualification thresholds, and extend disparate impact checks across additional attributes (e.g., `collegeTier`, `cityTier`, `NonBinary` / `Unspecified` cohorts).
4. **Integrate Counterfactual & Candidate-Level Views**: Wire `biasCalculator.js` and `surrogateModel.js` (or backend equivalents) into `CandidateDetail.jsx` to surface per-candidate feature contributions and counterfactual explanations.
5. **Ground Compliance & Remediation in Live AI / Real Rules**: Connect `backend/services/geminiService.js` to `reportController.js` for contextualized explanations (with explicit labeling when fallback templates are used) and replace static GDPR rules with verifiable data-retention and consent checks.
6. **Add Automated Unit & Integration Tests**: Add tests covering `parseDecisions`, `matchResumesToDecisions`, `calculateAdvancedFairnessMetrics`, `calculateFairnessHealthScore`, and `/api/audits` endpoints.
