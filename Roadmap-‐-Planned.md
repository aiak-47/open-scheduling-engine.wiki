# 🛠️ Implementation Roadmap (v0.1)

## 🧑‍💻 Team
* part-time backend contributors
* ~4 hrs/week per member
* Weekly standups (Mon & Thu)

## 🗓️ Timeline

Phase | Milestone | Jul | Aug | Sep | Oct | Nov | Dec
-- | -- | -- | -- | -- | -- | -- | --
1️⃣ | Core Foundation (API, Mongo, Testing) | ███ | ███ |   |   |   |  
2️⃣ | Conflict Engine + ML Pipeline |   | ███ | ███ |   |   |  
3️⃣ | Plugin SDK + Sample Plugins |   |   | ███ | ███ |   |  
4️⃣ | Notifications + ML Suggestion Prototype |   |   |   | ███ | ███ |  
5️⃣ | OSE Launch Prep |   |   |   |   | ███ | ███


**Legend: Each ▓ = ~1 week of work**
- Overlaps are intentional to allow for staggered contributions and review cycles.
***
**Phase 1: Core Foundation Setup**

| Task ID | Task Name | Details |
| --- | --- | --- |
| 1.1 | Project scaffolding | Setup FastAPI app layout, CLI commands, basic route structure |
| 1.2 | Define ScheduleBlock schema | Create Pydantic model and base validations |
| 1.3 | Base Adapter interface | Define BaseAdapter with parse_request() and validate_constraints() |
| 1.4 | MongoDB Time Series configuration | Create collections, indexes, test inserts and reads |
| 1.5 | Unit test scaffolding | Set up pytest or similar framework with sample test case |

**Phase 2: Conflict Engine + ML Pipeline Setup**

| Task ID | Task Name | Details |
| --- | --- | --- |
| 2.1 | Rule-based conflict checker | Implement basic overlapping schedule checks using time comparison |
| 2.2 | Define ConflictFeatures schema | Encode features like time-of-day, duration, constraint violations |
| 2.3 | Feature extractor module | Script to transform ScheduleBlock into features |
| 2.4 | ML input validation tests | Ensure generated features conform to schema |
| 2.5 | Optional: Seed test dataset | Manually label conflict cases from sample data |

**Phase 3: Plugin SDK + Sample Plugins**

| Task ID | Task Name | Details |
| --- | --- | --- |
| 3.1 | Define plugin layout | Directory structure, metadata, mapping.jsonata, domain_adapter.py |
| 3.2 | Cookiecutter template | CLI template to scaffold a plugin quickly |
| 3.3 | School plugin | Implement mapping + adapter for school scheduling (classes, teachers, rooms) |
| 3.4 | Clinic plugin | Implement mapping + adapter for appointments, specialties |
| 3.5 | Plugin test harness | Unit tests for mappings and validations |

**Phase 4: Notifications + ML Suggestion Prototype**

| Task ID | Task Name | Details |
| --- | --- | --- |
| 4.1 | Set up Celery with Redis | Basic task queue setup, background job registration |
| 4.2 | Schedule lifecycle event hooks | Trigger notifications or hooks on create/update/delete |
| 4.3 | Train or load ML model | Train using ConflictFeatures, export as .joblib |
| 4.4 | Inference endpoint | POST /conflicts/check returns prediction + confidence |
| 4.5 | Suggest slot prototype | Rule/ML-driven free slot recommender based on constraints |

**Phase 5: OSS Launch Prep**

| Task ID | Task Name | Details |
| --- | --- | --- |
| 5.1 | Full README with example usage | Explain system goals, plugin philosophy, deployment basics |
| 5.2 | Contributor + Adapter Dev Guide | Walkthrough of creating a plugin using Cookiecutter and JSONata |
| 5.3 | CI setup with GitHub Actions | Tests, lint checks, container build pipeline |
| 5.4 | Podman manifests | For containerized local/server deployments |
| 5.5 | Initial release tag + issue board | Publish preview version, open community feature requests |

