# 🌍 Domain Plugin System
Each domain (e.g. school, clinic) exists as a fully isolated plugin with:
* - mapping.jsonata: Declarative payload transformation
* - domain_adapter.py: Optional validation & custom logic
* - manifest.yaml: Metadata for discovery
* - constraints.rules.json: (Optional) rules in declarative format
* - Test payloads and pytest modules

| Aspect | Description | Extensibility Strategy |
| --- | --- | --- |
| Plugin Type | Domain adapter plugin (e.g. school, clinic, dispatch) | Each plugin handles data mapping + optional domain logic |
| Mapping Layer | Plugin defines a mapping.jsonata file to transform consumer payload to internal ScheduleBlock | Declarative, no-code customization per domain |
| Adapter Logic | Optional domain_adapter.py implements constraint validation or enrichment | Extend BaseAdapter; override validate_constraints() and parse_request() |
| Directory Structure | Each plugin resides in ose/plugins/{domain}/ with clear layout | Cookiecutter CLI (Appendix A) generates ready-to-deploy structure |
| Auto-Registration | Plugin metadata includes manifest file for discovery during startup | Dynamically mounts routes (/schedule/{domain}), mappings, and validation hooks |
| Constraint Rules | Can be embedded in adapter logic or loaded from rules.json per plugin | Supports both code and declarative (JSON-based) rule expressions |
| Testing Support | Plugins may include test data (test_payload.json, etc.) and pytest modules | Ensures isolated plugin logic with unit/regression tests |
| Lifecycle Hooks | Plugins can hook into post-scheduling events (e.g., logging, notifications, slot rebalancing) | Optional signal-like interface (on_success, on_conflict, etc.) |

## Philosophy: 
- Plugins are treated as first-class citizens, not afterthoughts.
- Declarative mapping via JSONata lowers the technical barrier.
- Plugin authors don’t need to modify OSE internals—just export the right interfaces.
- Designed to be OS-friendly: contributors can ship plugins as independent repos or submit PRs to an open plugin registry.

`cookiecutter gh:open-scheduling-engine/cookiecutter-plugin`

***





