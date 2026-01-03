# knsuski

Korea National Sport University Ski Team Platform.

## Overview
This repository houses the planning and documentation for a platform that centralizes athlete profiles, equipment tracking, schedules, and race results for the KNSU ski team. The goal is to connect to FIS schedules/results, give coaches and athletes actionable dashboards, and maintain strong privacy controls.

## Documentation
- [Architecture Overview](docs/architecture.md)
- [Data Model](docs/data-model.md)
- [Korean Summary](docs/version-summary-ko.md)

## Next Steps
- Define tech stack (Django/DRF or FastAPI) and bootstrap the API/Frontend skeletons.
- Implement authentication/authorization (RBAC) and baseline database migrations for students, events, entries, results, and equipment.
- Prototype the FIS sync pipeline for events and results, with scheduled jobs and audit logging.
