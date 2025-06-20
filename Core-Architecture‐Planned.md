# ⚙️ Core Architecture

Layer | Technology | Why It Matters
-- | -- | --
API Framework | FastAPI | Async-ready, OpenAPI generation, developer-friendly
Persistence Layer | MongoDB Time Series Collections | Optimized for temporal data, flexible schema
ML Integration | scikit-learn / XGBoost | Plug-and-play ML models for conflict prediction
Containerization | Podman | Rootless and OSS-friendly
Task Queue | Celery + Redis | For async events, ML inference, post-schedule hooks
Model Mapping | JSONata (pyjsonata) | Declarative schema mapping
Plugin SDK | Cookiecutter CLI | Fast plugin scaffolding; simplifies onboarding