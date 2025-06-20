# 🌍 Domain Plugin System
Each domain (e.g. school, clinic) exists as a fully isolated plugin with:
* - mapping.jsonata: Declarative payload transformation
* - domain_adapter.py: Optional validation & custom logic
* - manifest.yaml: Metadata for discovery
* - constraints.rules.json: (Optional) rules in declarative format
* - Test payloads and pytest modules

Philosophy: Plugins are first-class citizens. Zero edits to core required.

`cookiecutter gh:open-scheduling-engine/cookiecutter-plugin`

***





