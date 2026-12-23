# Requirements Risk Assessment — MVP v0.2

## Run
Open `index.html` in any modern browser. No server, installation, or internet connection is required for the application itself.

## Features
- Requirement text and identifier
- Ten contextual questions, including Unknown states
- Deterministic legal/ethical screening rules (R1–R6 plus provider/bias subrules)
- Explanations, references, and recommended follow-up actions
- Two built-in illustrative scenarios
- Plain-text report export and browser print-to-PDF

## Important limitations
This is an educational screening prototype. It does not establish legal compliance. All user-provided questionnaire answers are treated as assertions, not verified facts. It does not automatically extract meaning from requirements. AI Act applicability, exceptions, commencement dates, and the precise conditions of GDPR Articles 22/35 require independent legal verification. Do not enter real applicant personal data.

## Next iterations
1. Import actual HR requirements once the source document is available.
2. Add a test matrix with expected findings and false-positive/false-negative analysis.
3. Refine legal applicability and version the rules against authoritative text.
4. Add JSON export and support for multiple requirements.


## Evidence register (v0.2)
Open Evidence & Documentation to record a justification, document reference and self-declared status for each answer. Legal findings remain separate from evidence review. References are not validated; planned evidence is not proof of implementation. No files are uploaded or persisted; export the report before closing. Changing an answer clears its evidence; changing requirement or loading an example clears all evidence.

## Deployment
Upload index.html and README.md to a new branch, test locally, then merge into the GitHub Pages publishing branch. Preserve v0.1 with a tag.
