HealthBook AI (internal code name: BabyCare) keeps laboratory results, growth measurements and home vitals as values that can be plotted over time, each traced to its source. Longitudinal views only arrange what was recorded. They canonicalise test names and units with exact, documented rules, keep separate reports separate, and never supply or invent a pediatric reference interval, percentile or interpretation.

## Responsibilities

- Store each lab value with its unit, specimen, printed reference range, verification flag and source page.
- Store culture results (organism, findings, susceptibility) as laboratory findings, not as treatment.
- Build lab series across reports using deterministic test-name aliases and unit-family conversions.
- Record growth (weight, length, head circumference, milestones) and vitals with input validation.
- Render trends on web and mobile without inferring values client-side.

## Inputs and outputs

| Endpoint | Purpose |
|---|---|
| `POST/GET /api/patients/{pid}/observations` | add (`verified` requires an attached report) / list lab values |
| `GET /api/patients/{pid}/lab-series` | canonicalised series with conversion details |
| `GET /api/patients/{pid}/lab-trends` | simpler grouping by exact test, unit and specimen |
| `GET /api/patients/{pid}/labs.csv` | export |
| `POST/GET /api/patients/{pid}/growth` | growth rows |
| `POST/GET /api/patients/{pid}/vitals`, `GET .../vitals/summary` | vitals journal and per-day series |
| `PATCH /api/vitals/{id}`, `POST /api/vitals/{id}/withdraw` | correct (snapshot kept) or withdraw (never deleted) |

## Observation model

| Field | Notes |
|---|---|
| `test_name`, `value` | `value` is stored as printed text (for example `<0.5`), not coerced |
| `unit`, `specimen` | required in practice for plotting; missing values are shown as "unit missing" / "specimen missing" |
| `reference_range` | the interval **printed on that report**, transcribed verbatim |
| `record_date` | required |
| `verified` | true only with `source_document_id`; review confirmation sets it after the caregiver checks the row |
| `organism`, `culture_findings`, `susceptibility` | culture fields; free text |

## Lab-series canonicalisation

`GET /lab-series` (`api/history_api.py`) groups rows by `(canonical_test, canonical_unit, specimen)`:

- **Test aliases.** A fixed table maps spellings to one name, for example `hb`, `hemoglobin` and `haemoglobin (hb)` to *Haemoglobin*, or `tlc` and `total leukocyte count` to *WBC (total leukocyte count)*. Unknown names pass through unchanged.
- **Unit families with exact factors:**

| Family | Members and factor |
|---|---|
| `g/dL` | `g/dl`, `gm%`, `gm/dl`, `g%` (×1) |
| `/µL` | `/cumm`, `/mm3`, `cells/µl` (×1); `x10^3/µl`, `thou/cumm`, `k/µl` (×1000); `lakh/cumm` (×100000) |
| `mg/L`, `mg/dL`, `ng/mL`, `pg/mL`, `µg/dL`, `mmol/L`, `IU/L`, `U/mL`, `uIU/mL`, `%`, `µg/g` | spelling variants only (×1) |

Units outside a family are kept as their own series. The code never converts between families (for example mg/dL and mmol/L).
- **Each point** carries `original_value`, `original_unit`, `conversion_factor`, the converted `numeric_value`, source details and `is_culture`.
- **Plot eligibility:** a numeric value, `verified`, and a known unit.
- **Same-day reports** from different laboratories stay separate points. Each lists the others in `same_day_separate_reports`. Nothing is averaged.

The response warns that printed reference intervals "may be adult or laboratory-specific; no pediatric interval is supplied by the app."

**Diagram: Lab value path from report to chart**

```mermaid
flowchart LR
    R["Lab report page"] --> O["Observation row with printed unit and range"]
    O --> CT["Canonical test name from alias table"]
    O --> CU["Unit family and exact factor"]
    CT --> K["Series key test plus unit plus specimen"]
    CU --> K
    K --> PE{"Numeric, verified and unit known"}
    PE -->|"yes"| PL["Plotted point"]
    PE -->|"no"| TB["Listed in table only"]
    PL --> SD["Same-day reports kept as separate points"]
    SD --> CH["Web and mobile trend chart"]
```

## Cultures and susceptibility

A culture row keeps the organism, findings and a susceptibility text (for example `Ceftriaxone: S; Ampicillin: R`). The history timeline titles such reports "Culture: …". The Lifetime module parses S/R/I verdicts to build a side-by-side comparison with antibiotics prescribed or administered within a date window. It labels this "a side-by-side reading of the laboratory report and the prescription", not a recommendation.

**Rule: culture susceptibility ≠ antibiotic received.** An antibiotic that appears only in a susceptibility table is never counted as exposure. Lines that look like susceptibility lists are tagged `culture_susceptibility_list` when transcriptions are scanned. See [Illness History and Lifetime Health](16-Illness-History-and-Lifetime-Health).

## Growth

`GrowthIn` accepts `weight_kg`, `length_cm` and `head_cm` as positive decimals (up to 3 integer and 3 decimal digits), plus `milestone` and `note`. The date must be between birth and today, and at least one measurement or milestone is required. A row with a source document is shown as `documented`; otherwise it is `caregiver_report`. Both web and mobile state that no percentile interpretation is shown, because validated pediatric growth standards are not implemented.

## Vitals

`api/vitals.py` validates **input plausibility bounds**, not clinical ranges:

| Field | Bounds |
|---|---|
| systolic | 50–260 mmHg |
| diastolic | 30–160 mmHg |
| heart rate | 20–250 bpm |
| SpO2 | 50–100 % |
| glucose | 20–700 mg/dL, with context `fasting`, `post_meal`, `random` or `bedtime` |
| weight | 0.5–400 kg |
| temperature | 30–45 °C |

Blood pressure needs both values, and systolic must exceed diastolic. Entries cannot be in the future or before birth. `client_key` makes saves idempotent. Corrections are snapshotted, and withdrawn entries are kept with `status='withdrawn'`. `series()` keeps the min, max, last value and count per day, "never averaged away". Summaries are statements such as "recorded on 5 of 14 days; lowest …, highest …, latest …", with the warning that the app does not interpret vitals.

## Charts

- **Web (`web/charts.js`)** uses pure functions that return inline SVG. Each chart shows a single series. A single measurement becomes a value card, not a stretched line. Unverified points get a distinct `unverified` mark, and `lineVerifiedOnly` draws the line through verified points only. Same-day separate reports get a `separate` mark. An age axis is derived from DOB. Every chart has a table view listing the value, the printed `ref` range, the verified status and the source link. Tooltips use `textContent` only.
- **Mobile (`mobile/src/charts.tsx`)** follows the same rules with react-native-svg (`TrendChart`, `SingleValue`, `SpanTimeline`, `Bars`). `SingleValue` states that more measurements are needed before a trend can be shown.
- Neither client computes reference bands or percentiles. Charts draw only values the API returned.

## Clinical safety rules

- OCR extracted ≠ clinically verified. Unverified values are never `plot_eligible`. The history lab chart plots only eligible points, and the analytics charts draw unverified points with a distinct "Unverified" mark and chip.
- Culture susceptibility ≠ antibiotic actually received.
- No pediatric reference intervals, percentiles or diagnoses are invented. Printed ranges are shown as transcribed.
- Structured records keep provenance to the original report page.

## Implementation

`api/main.py` (`ObservationIn`), `api/history_api.py` (`UNIT_FAMILIES`, `TEST_ALIASES`, `lab_series`, dashboard recent labs), `api/workflows.py` (growth, `lab_trends`, CSV), `api/vitals.py`, `api/vitals_api.py`, `api/vitals_models.py`, `api/lifetime.py` (culture comparison), `web/charts.js`, `web/analytics.js`, `web/history.js`, `mobile/src/charts.tsx`, `mobile/HealthScreen.tsx`.

## Related pages

[OCR and Human Verification Workflow](11-OCR-and-Human-Verification-Workflow) · [Illness History and Lifetime Health](16-Illness-History-and-Lifetime-Health) · [Daily Health and Care Calendar](12-Daily-Health-and-Care-Calendar) · [Web Application Architecture](05-Web-Application-Architecture) · [Android Application Architecture](06-Android-Application-Architecture) · [Limitations](30-Limitations)
