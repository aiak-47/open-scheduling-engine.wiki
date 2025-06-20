# 📦 Core Modules

Module | Purpose | Tech | Extensibility
-- | -- | -- | --
Scheduler API Service | CRUD interface for schedules | FastAPI + Pydantic | Routes are dynamically mounted per domain (/schedule/{domain})
Adapter & Mapping Layer | Maps external payloads to internal schema | JSONata + Python | Custom .jsonata and optional adapter.py
Schedule Core | Defines ScheduleBlock schema and validation | Pydantic | Extensible via constraints
Conflict Resolution Engine | Detects (and predicts) schedule conflicts | Rule engine + ML | ML models are plug-in ready
Time Series Storage | Schedules stored in time-series format | MongoDB | Namespace-isolated per plugin
Optimization Module (v2) | Suggests optimal time slots | ML/Heuristic (optional) | Hook-based overrides
Notification & Hook Engine | Fires post-schedule actions (webhooks/emails) | Celery or FastAPI tasks | Hookable lifecycle events
Plugin SDK | Scaffolds domain plugins with examples | Cookiecutter + Jinja | Plugin-first ecosystem
Analytics Engine (optional) | Trends, peak times, system usage | pandas + NumPy | Plugins emit custom metrics