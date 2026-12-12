# Task 3 — Review intentionally vulnerable lab

## Project
Simulated authorized practice lab audit (synthetic data, fictional practice case — not a real client engagement).

## Inputs
- `practice-data.csv` — supplied practice input, 24 records, 6 fields: event_id, asset, service, severity, event_type, decision
- `data-dictionary.csv` — field definitions
- All inputs are synthetic / practice values; no credentials or real records included.

## Tools
- Python 3 standard library only (csv, collections). No external packages.

## Steps
1. Loaded `practice-data.csv` into memory; preserved field names exactly per data-dictionary.
2. Grouped all events by `asset` (LAB-01, LAB-02, LAB-02).
3. Identified defensive findings: `event_type = access_denied` with `decision = deny` (legitimate).
4. Identified false positives: `event_type = access_denied` with `decision = allow` — an alert flagging denied access when access was actually allowed.
5. Wrote `working-output.csv` (original-to-output workflow with defensive findings by asset + false-positive table).
6. Ran three validation cases (normal input, empty input, constraint violation) recorded in `validation-filled.csv`.

## Assumptions
- `decision = deny` means the access was denied (legitimate).
- Defensive finding = alert raised for an action that was actually denied (access_denied + decision deny).
- False positive = alert raised for an action that was actually allowed (access_denied + decision allow).
- Missing values are not silently replaced; rows are kept as-is and flagged during validation.
- Data is fictional practice data; no production systems or real accounts were accessed.

## Limitations
- Small synthetic sample (24 events); findings do not generalize to real traffic.
- False-positive rule is heuristic and documented above; tune per environment.
- External lookups (threat intel, asset ownership) not performed — not part of supplied inputs.

## Deliverables
- `working-output.csv` — defensive findings: per-asset summary and false positives
- `validation-filled.csv` — 3 validation cases with expected vs observed results and evidence
- `analyze_vulnerable_lab.py` — reproducible script (original-to-output workflow)

## False positives found
- EVENT-0001 (LAB-02): access_denied alert, but decision=allow
- EVENT-0024 (LAB-01): access_denied alert, but decision=allow

## Reproducibility
Run: `python analyze_vulnerable_lab.py` (place `practice-data.csv` in the same directory).
Outputs: `working-output.csv`, `validation-filled.csv`.
