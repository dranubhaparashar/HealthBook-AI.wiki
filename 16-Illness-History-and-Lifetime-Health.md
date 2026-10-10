This page covers how HealthBook AI (internal code name: BabyCare) puts a person's medical history in order: hospital admissions, visits and illness episodes, the grouped history timeline, the Lifetime Health module for fever and antibiotic history, and the **Ask Records** answerer. Each layer is deterministic and evidence-linked. Every count comes with the ids of the records that produced it, gaps stay visible as gaps, and no diagnosis is ever produced.

## Inputs and outputs

| Endpoint | Purpose |
|---|---|
| `POST/GET /api/patients/{pid}/admissions`, `PATCH /api/admissions/{id}` | admissions (discharge cannot precede admission) |
| `POST /api/patients/{pid}/hospital-visits`, `.../hospital-visit-series`, `POST /api/hospital-visits/{id}/reschedule` | visits; a series and a reschedule require a source document and explicit confirmation |
| `POST/GET /api/patients/{pid}/episodes` | illness episodes with `links` |
| `GET /api/patients/{pid}/history` | grouped timeline, gaps, undated documents |
| `GET /api/patients/{pid}/lifetime/{dashboard,fever,antibiotics,illnesses,ecoli,correlation,review-tables,scan,summary}` | Lifetime Health reports |
| `POST /api/patients/{pid}/lifetime/{fever,antibiotics,parent-entries,evidence,import-transcription}` | create records |
| `POST /api/lifetime/{fever,antibiotics}/{id}/verify` | verify or reject; needs `checked_against_original` |
| `POST /api/patients/{pid}/ask`, `POST /api/patients/{pid}/lifetime/ask` | Ask Records |

## Admissions, visits and episodes

- **Admission:** facility, doctor, documented diagnosis, treatment plan, admitted and discharged dates, a source document and a separate discharge document.
- **Hospital visit:** `kind` is `hospital`, `consultation`, `laboratory` or `treatment_review`, with an optional `admission_id`. Visit status describes attendance only. Appointment/attendance ≠ treatment administered (see [Medicines and Administration Model](13-Medicines-and-Administration-Model)).
- **Episode:** title, start and end, symptoms, `documented_diagnosis`, notes, and up to 400 `links` of kind `document`, `medicine`, `observation`, `admission` or `visit`. `validate_links` rejects any link to a record of another profile. Episodes can also be created from a document review.

## History timeline grouping

`GET /history` (`api/history_api.py`) builds events from admissions and discharges, medicine courses (prescribed vs inpatient), stop dates, medication events, vaccines (given vs due on card), lab groups (one event per report and date, titled "Culture: …" when relevant), visits, documented administrations, growth and dated documents. Each event carries a `certainty` such as `verified`, `unverified_draft`, `unverified_transcription`, `caregiver_report`, `document_date` or `date_inferred`.

Events are then attached to episodes:

| Order | Association | Rule |
|---|---|---|
| 1 | `explicit_link` | the record is in the episode's links, its source document is a linked document, or any lab value in the group is linked |
| 2 | `within_episode_dates` | event date within the episode's start and end; vaccines, growth and plain documents are never date-grouped |
| 3 | unassigned | listed in `events` |

Lab and culture documents already represented by their results are not listed twice. Documents without a `record_date` are returned in `undated_documents`. Intervals of 60 days or more with no dated record are returned as `gaps`, with the note "absence of records is not evidence of health or illness". The response warns that a shared organism name across episodes does not establish the same infection or reinfection.

**Diagram: Evidence flow from documents to episodes and the timeline**

```mermaid
flowchart TD
    DOC["Original document pages"] --> TR["Transcription, unverified"]
    DOC --> REV["Caregiver-confirmed records"]
    TR --> SCAN["Lifetime scan, fever and antibiotic mentions"]
    SCAN --> CAND["Candidates only"]
    CAND --> LE["LifetimeEvidence quoted text with page"]
    REV --> ADM["Admissions and visits"]
    REV --> MEDS["Medicine courses"]
    REV --> OBS["Lab and culture observations"]
    PAR["Parent entries"] --> FEV["Fever episodes"]
    PAR --> ABX["Antibiotic courses and administrations"]
    LE --> FEV
    LE --> ABX
    ADM --> EP["Illness episode with explicit links"]
    MEDS --> EP
    OBS --> EP
    FEV -->|"illness_episode_id"| EP
    ABX -->|"illness_episode_id"| EP
    EP --> TL["History timeline, explicit link first"]
    TL --> DR["Date-range grouping second"]
    TL --> GAP["Gaps and undated documents shown"]
    EP --> ASK["Ask Records citations"]
```

## Lifetime Health module

**Models (`api/lifetime_models.py`).**

| Model | Holds |
|---|---|
| `FeverEpisode` | first and last documented dates, `documented_fever_days`, `duration_text`, `date_certainty` (`exact`, `approximate`, `unknown`), highest temperature and unit, diagnosis, hospitalised flag, antipyretics |
| `AntibioticCourse` | generic and brand, class, route, prescribed and actual dates, durations, `administration_status`, `setting`, `continuation_of_id` |
| `AntibioticAdministration` | one dated dose, from a nursing chart, discharge summary or caregiver report |
| `LifetimeEvidence` | quoted passage, document, page, `source_ref`, date and certainty for any of these entities |
| `ParentHealthEntry` | raw parent reports; corrected via snapshots, withdrawn but never deleted |

Field values used across these models:

| Field | Values |
|---|---|
| `administration_status` | `prescribed_only`, `scheduled`, `confirmed_administered`, `unknown`, `not_received` |
| `setting` | `inpatient`, `outpatient`, `discharge_prescription`, `unknown` |
| `origin` | `clinician_document`, `parent_report`; shown as "Clinician-documented" or "Parent-reported" |
| `verification_status` | `needs_verification`, `verified`, `rejected` |

**Lifecycle rules.**

- Any edit resets `verification_status` to `needs_verification`.
- Verifying requires `checked_against_original`.
- Parent entries create derived rows labelled `parent_report` with `needs_verification`; withdrawing an entry marks its derived rows `rejected`.
- `classify_drug` checks names against a table of verified active ingredients and brands. A known non-antibiotic is refused. An unrecognised name needs an explicit `allow_unrecognised_ingredient`, is stored as `unclassified`, and is excluded from every count.
- Administrations cannot be added to `not_received` courses. Non-caregiver sources need the chart page attached.
- The guardian-only transcription import is idempotent through `import_key`.

**Metrics (`api/lifetime.py`).** Each report can be computed over `all` records (rejected rows excluded) or `verified` records only. Every metric lists its contributing record ids.

| Metric | Rule |
|---|---|
| A: distinct antibiotics | normalised active ingredients |
| B: courses | primary courses only; renewals and IV-to-oral switches (`continuation_of_id`) are merged |
| C: exposure days | calendar days with a **confirmed** administration only; an undated inpatient stay is reported as an upper-bound window, not a count |
| D: documented administrations | count of `AntibioticAdministration` rows |
| E: status breakdown | courses per `administration_status` |

Fever reports return the number of episodes, uncertain-date and hospitalised episodes, documented fever days, the highest temperature (comparing F and C), the longest episode and the number pending verification. Fever is never inferred from an antipyretic or antibiotic prescription. Review flags cover possible duplicates, "confirmed without dates", undated prescriptions, uncertain transcriptions and classification checks. All totals are "documented in available records", never a claimed lifetime total.

## Ask Records (`api/intelligence.py`)

The answerer does **extractive retrieval without a language model**. Routing order:

1. vitals journal;
2. Daily Health journal;
3. if the question passes `LIFETIME_GUARD` (fever, antibiotic, "how many" and similar, and "compare" only with a fever or antibiotic term), `lifetime_answer`, which handles fever and antibiotic questions only;
4. the general record-grounded answerer.

`/lifetime/ask` tries the Lifetime answerer first and then the general answerer.

The general answerer removes stop words and requires every specific remaining term to match. It then collects evidence from medicines, events, vaccines, lab values, visits, administrations, admissions, episodes and their links, and at most three matching transcription lines per document, which are labelled "Unverified OCR transcription". Each evidence item has a `citation` (`kind:id`), a `verified` flag, and the source document and page. For culture questions it returns a **comparison table** of S/I/R results per antibiotic across reports, with the differing antibiotics highlighted and a note that the same organism name does not establish the same infection. Fixed warnings state that no diagnosis or treatment change is inferred.

## Clinical safety rules

- Prescribed ≠ Scheduled ≠ Given/Administered; exposure counts use confirmed administration only.
- Culture susceptibility ≠ antibiotic actually received.
- Parent-entered vs clinician-documented stays distinguishable on every row and answer.
- The app makes no diagnosis, no appropriateness judgement and no treatment advice.

## Implementation

`api/workflows.py` (admissions, visits, episodes, `ask`), `api/history_api.py` (`history`), `api/lifetime.py`, `api/lifetime_api.py`, `api/lifetime_models.py`, `api/intelligence.py`, `api/reporting.py`, `web/lifetime.js`, `mobile/LifetimeScreen.tsx`.

## Related pages

[Medicines and Administration Model](13-Medicines-and-Administration-Model) · [Labs, Growth and Longitudinal Health](15-Labs-Growth-and-Longitudinal-Health) · [OCR and Human Verification Workflow](11-OCR-and-Human-Verification-Workflow) · [Share With Doctor Architecture](19-Share-With-Doctor-Architecture) · [Limitations](30-Limitations)
