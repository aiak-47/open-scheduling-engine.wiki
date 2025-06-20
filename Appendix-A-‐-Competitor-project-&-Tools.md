**📁 Appendix A - Competitor Projects & Tools**

1. [**OptaPlanner**](https://www.optaplanner.org/)
    - A mature, open-source constraint solver (Java-based) for scheduling and planning problems.
    - Supports school timetabling, employee rostering, vehicle routing, etc.
    - Uses metaheuristics like Tabu Search and Simulated Annealing.
    - **Limitation:** Not Python-native, and not designed as a pluggable scheduling engine with JSONata-style adapters.
2. [**Orchestr**](https://github.com/rkeshri04/Orchestr) (GitHub)
    - A newer open-source project labeled as “AI-powered conflict-free scheduling.”
    - Appears to be early-stage with minimal documentation and no plugin architecture.
    - **Limitation:** No clear modularity or extensibility for multiple domains.
3. [**AI-Powered Timetable Scheduler**](https://www.jetir.org/papers/JETIR2410528.pdf) (Academic project)
    - Built with Node.js and MongoDB, focused on educational scheduling.
    - Uses AI to optimize teacher availability, room assignments, etc.
    - **Limitation:** Domain-specific (education only), lacks plugin SDK or ML extensibility.

**Open scheduling engine (OSE) standing:**

| Feature / Project | OSE | OptaPlanner | Agenda (Node.js) | Easy!Appointments | Orchestr (GitHub) |
| --- | --- | --- | --- | --- | --- |
| Language | Python (FastAPI) | Java | JavaScript (Node.js) | PHP | Python |
| Domain-Agnostic | ✅ Yes (via plugin adapters) | ⚠️ Mostly (requires custom modeling) | ❌ No (job/task focus) | ❌ No (appointments only) | ⚠️ Limited |
| Plugin SDK | ✅ Cookiecutter-based | ❌ None | ❌ None | ❌ None | ❌ None |
| Model Mapping (JSONata) | ✅ Declarative mapping support | ❌   | ❌   | ❌   | ❌   |
| AI/ML Conflict Resolution | ✅ ML + rule hybrid | ⚠️ Heuristics only | ❌   | ❌   | ⚠️ Claimed, unclear |
| Time Series Storage | ✅ MongoDB Time Series | ❌ (custom DB) | ✅ MongoDB | ❌   | ✅ MongoDB |
| Scheduling Domain Examples | School, Clinic, Workforce, Logistics | School, Roster, Routing | Jobs/Tasks | Appointments | Education (early stage) |
| Open Source & Extensible | ✅ MIT-style planned | ✅ Apache 2.0 | ✅ MIT | ✅ GPL | ✅ MIT |
| Containerization & CI/CD Ready | ✅ Podman + GitHub Actions | ⚠️ Manual setup | ⚠️ Partial | ❌   | ⚠️ Partial |

## Key Takeaway:  
**OSE is uniquely positioned as a developer-first, AI-enhanced, domain-flexible platform—not just a scheduler, but a framework others can build on. Most existing tools are either domain-locked, lack plugin support, or don’t integrate ML for intelligent conflict handling