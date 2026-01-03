# KNSUSKI Data Model Draft

## Entity Relationship Overview
- **Student** — core athlete profile linked to equipment, event entries, results, injuries, and training logs.
- **Coach** — staff entity related to training logs they oversee and media they upload.
- **Equipment** — gear issued to or registered by a student.
- **Event** — competition or evaluation activity; owns event entries.
- **Entry** — junction linking a student to an event and category; feeds results.
- **Result** — performance outcomes tied to entries.
- **Injury** — tracked rehab windows per student.
- **TrainingLog** — daily/session-based training records for students, optionally authored by coaches.
- **MediaAsset** — photos/videos/documents associated with students, events, or training logs.

## Tables / Collections
### students
| Column | Type | Notes |
| --- | --- | --- |
| id (PK) | UUID | Surrogate primary key |
| name | text | Athlete full name |
| student_no | text | Unique school/athlete number (unique index) |
| year | smallint | Academic year or intake |
| gender | enum | M/F/Other |
| discipline | text | e.g., Alpine, Snowboard |
| phone | text | Encrypt at rest; mask in UI/exports |
| email | text | Encrypt at rest; mask in UI/exports |
| status | enum | active / inactive / graduated / suspended |
| created_at | timestamptz | audit |
| updated_at | timestamptz | audit |

### coaches
| Column | Type | Notes |
| --- | --- | --- |
| id (PK) | UUID | |
| name | text | |
| phone | text | Encrypt at rest; mask in UI/exports |
| email | text | Encrypt at rest; mask in UI/exports |
| role_title | text | Optional (e.g., head coach) |
| status | enum | active / inactive |
| created_at | timestamptz | |
| updated_at | timestamptz | |

### equipment
| Column | Type | Notes |
| --- | --- | --- |
| id (PK) | UUID | |
| student_id (FK) | UUID | References students.id |
| type | text | Skis, boots, poles, etc. |
| brand | text | |
| model | text | |
| setup_notes | text | Binding settings, tune notes |
| issued_at | date | Optional |
| retired_at | date | Optional |
| created_at | timestamptz | |

### events
| Column | Type | Notes |
| --- | --- | --- |
| id (PK) | UUID | |
| fis_id | text | Optional external ID |
| title | text | |
| start_date | date | |
| end_date | date | Optional |
| location | text | Venue or resort |
| type | enum | training / competition / test |
| level | enum | national / international / school |
| created_at | timestamptz | |
| updated_at | timestamptz | |

### entries
| Column | Type | Notes |
| --- | --- | --- |
| id (PK) | UUID | |
| event_id (FK) | UUID | References events.id |
| student_id (FK) | UUID | References students.id |
| category | text | Race category (e.g., SL, GS) |
| bib | text | Optional bib number |
| created_at | timestamptz | |

### results
| Column | Type | Notes |
| --- | --- | --- |
| id (PK) | UUID | |
| entry_id (FK) | UUID | References entries.id |
| rank | integer | Finish rank |
| fis_points | numeric | Optional |
| time_diff | numeric | Time behind leader |
| notes | text | |
| recorded_at | timestamptz | |

### injuries
| Column | Type | Notes |
| --- | --- | --- |
| id (PK) | UUID | |
| student_id (FK) | UUID | References students.id |
| start_at | date | |
| end_at | date | Nullable if ongoing |
| description | text | Injury summary |
| rehab_plan | text | Care/rehab notes |
| severity | enum | minor / moderate / severe |
| created_at | timestamptz | |
| updated_at | timestamptz | |

### training_logs
| Column | Type | Notes |
| --- | --- | --- |
| id (PK) | UUID | |
| student_id (FK) | UUID | References students.id |
| coach_id (FK) | UUID | References coaches.id (nullable) |
| date | date | |
| session_type | text | On-snow, S&C, recovery |
| load | integer | RPE*duration or similar metric |
| notes | text | |
| created_at | timestamptz | |
| updated_at | timestamptz | |

### media_assets
| Column | Type | Notes |
| --- | --- | --- |
| id (PK) | UUID | |
| owner_type | enum | student / event / training_log |
| owner_id | UUID | Polymorphic FK to respective table |
| coach_id (FK) | UUID | Uploader/owner (nullable) |
| url | text | Storage location |
| media_type | enum | image / video / document |
| description | text | |
| captured_at | timestamptz | Optional |
| created_at | timestamptz | |

## Relationships
- Student 1—N Equipment
- Student 1—N Entries (via events)
- Event 1—N Entries; Entry N—1 Student
- Entry 1—1 Result (optional if not yet recorded)
- Student 1—N Results (through entries)
- Student 1—N Injuries
- Student 1—N TrainingLogs; TrainingLog N—1 Coach (optional)
- MediaAsset N—1 Student/Event/TrainingLog (polymorphic)

## Privacy & Security
- **Encryption at rest**: phone and email for students and coaches stored using field-level encryption (e.g., KMS-managed AES). DB columns should be ciphertext with deterministic encryption if lookup by email/phone is needed.
- **Masking**: default UI/API responses return masked values (e.g., `010-****-1234`, `h***@domain.com`). Full values only returned to authorized roles.
- **Access logging**: audit access to decrypted PII fields.

## Roles & Permissions
- **Admin (운영자)**: full CRUD on all entities, manage roles, view unmasked PII, manage encryption keys/config.
- **Coach (코치)**: manage students they are assigned to, create/update training logs, upload media, create event entries; view masked PII by default with opt-in unmask for assigned students.
- **Athlete (선수)**: view own profile, equipment, entries, results, training logs; limited edit (e.g., training notes); always masked PII for other athletes.
- **Guest (일반 열람)**: read-only access to public event info and aggregated stats; no PII exposure.

## Indexing & Data Quality Notes
- Unique indexes: students.student_no, events.fis_id (nullable unique), entries(event_id, student_id, category) to prevent duplicates.
- Foreign key indexes on all FK columns.
- Soft status fields (students.status, coaches.status) to avoid hard deletes.

