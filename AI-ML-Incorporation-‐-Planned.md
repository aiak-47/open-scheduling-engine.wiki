# 🧠 AI Conflict Resolution Strategy

| Phase | Capability | Description |
| --- | --- | --- |
| Phase 1 | Rule-based conflict detection | Basic overlap checks: start_time &lt; other.end_time && end_time &gt; other.start_time. |
| Phase 2 | ML-enhanced detection | Classification models (e.g., XGBoost) trained to detect high-likelihood conflicts based on features like resource load, time-of-day patterns, and constraint violations. |
| Phase 3 | Reinforcement Learning / Ranking Models _(future optional)_ | Suggest optimal scheduling slots using learned behavior over time or user feedback. |

**🔍 Features**

- **Hybrid detection** ensures explainability (rules) while supporting adaptability (ML)
- **Pluggable ML models** allow domain-specific training—for example, clinic vs. school behavior patterns
- **Probabilistic conflict detection** enables soft suggestions (e.g., “this may cause conflict 80% likely”)
- Can integrate with the optimization module to recommend **ranked time slots**

**🚧 Considerations**

- Cold start for ML models: v1 will likely ship rule-only unless sample datasets are seeded.
- Requires feature engineering pipeline: duration, overlap history, participant density, etc.

***

## 🧠 Conflict Prediction Pipeline
| Stage | Component | Purpose | Extensibility |
| --- | --- | --- | --- |
| 1\. Ingestion | ScheduleBlock Events (MongoDB) | Retrieve domain-specific time series data (schedules) | Filter by domain; adapter-aware Mongo queries |
| 2\. Feature Extraction | Python Transformer (/ml/features/) | Derive structured features (e.g. overlap count, slot density, time-of-day bin, constraint violations) | Pluggable extractor modules per domain |
| 3\. Labeling | Manual or Semi-automated Conflict Logs | Assign conflict = 1 based on rule detection or user flag | Optional override or training dataset provided |
| 4\. Dataset Assembly | pandas/Numpy Dataset Builder | Assemble tabular ML data: X = features, y = label (conflict) | Batch jobs or CLI command in scripts/ |
| 5\. Model Training | XGBoost / scikit-learn Pipeline | Train conflict classifier model (.joblib, .onnx) | Per-domain training and model registry |
| 6\. Inference Serving | FastAPI /conflicts/check endpoint | Expose ML prediction for real-time checks during scheduling | Support for multiple models; confidence output |
| 7\. Feedback Loop | Conflict Override Log (future) | Re-label misclassified events for re-training | Optional user feedback ingestion or crowd labeling |

***