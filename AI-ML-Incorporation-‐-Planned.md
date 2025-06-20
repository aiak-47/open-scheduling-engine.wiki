# 🧠 AI Conflict Resolution Strategy

Phase | Description
-- | --
Phase 1 | Rule-based conflict checks: start/end overlap logic
Phase 2 | ML-based conflict prediction using classification models (e.g. XGBoost)
Phase 3 | (Future) Reinforcement learning or ranking models for optimal scheduling



## Highlights
* Hybrid rule + ML detection
* Confidence scores for conflict risk
* ML is optional and pluggable per domain

***

## 🧠 Conflict Prediction Pipeline
`graph TD`
  `A[Ingestion: MongoDB] --> B[Feature Extraction]`
  `B --> C[Conflict Labeling]`
  `C --> D[Dataset Assembly (pandas)]`
  `D --> E[ML Training (XGBoost)]`
  `E --> F[Inference API (/conflicts/check)]`
  `F --> G[Feedback Loop (Future)]`

***