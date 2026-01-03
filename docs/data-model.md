# Data Model

## Core Entities
- **Student**: id, name, student_no, year (1-4), gender, discipline (e.g., Alpine, Cross), phone, email, status, height_cm, weight_kg.
- **Equipment**: id, student_id, type (ski/boots/binding/pole/helmet), brand, model, setup_notes, service_interval, last_serviced_at.
- **Event**: id, fis_id (optional), title, start_date, end_date, location, country, discipline, level (national/international), category (race/training/camp), url.
- **Entry**: id, event_id, student_id, category (e.g., SL/GS/SG/DH), bib, start_order.
- **Result**: id, entry_id, rank, fis_points, time_ms, time_diff_ms, status (Finished/DSQ/DNF/DNS), sector_times (jsonb), notes.
- **Injury**: id, student_id, start_at, end_at, description, severity, rehab_plan, status.
- **TrainingLog**: id, student_id, date, session_type, load_rpe, duration_min, notes.
- **Coach**: id, name, role, phone, email, team, notes.
- **MediaAsset**: id, student_id (optional), event_id (optional), url, type (photo/video), caption, privacy (public/team-only).
- **AccessLog**: id, actor_id, action, resource_type, resource_id, created_at, metadata.

## Relationships
- Student 1:N Equipment, Injury, TrainingLog, MediaAsset.
- Event 1:N Entry; Entry 1:1 Result.
- Coach/Student M:N through assignments table if needed (coach_athletes).
- MediaAsset may link to Student and/or Event for galleries.

## Indexing & Constraints
- Unique constraint on student_no.
- Index on event start_date and discipline for calendar queries.
- Composite index on (event_id, student_id) for entries.
- Partial indexes for results by status to speed up finished results aggregation.

## Privacy & Security
- Encrypt or mask phone/email columns at rest; apply role-based field-level filtering in API serializers.
- AccessLog captures read/write operations on PII and administrative changes.
- Soft-delete or archive personal data in line with retention policy; ensure cascade rules avoid accidental data loss.

## Sample API Shapes
- `GET /students/{id}` → profile with equipment, last 5 results, and upcoming entries.
- `GET /events?from=YYYY-MM-DD&to=YYYY-MM-DD` → calendar view with filters by discipline/category.
- `POST /events/{id}/entries` → create/update entry with validation on duplicates and roster conflicts.
- `POST /results/import` → bulk upsert from FIS sync pipeline.

## Migration Notes
- Start with foundational tables (students, events, entries, results, equipment) before layering injuries/training/media.
- Seed data with initial roster and historic events for testing dashboards and statistics.
