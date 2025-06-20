**📁 Appendix B – Cookiecutter Plugin SDK Template**

The Cookiecutter SDK enables developers to scaffold fully functional domain plugins for OSE in seconds. It lowers onboarding friction by providing a standardized project layout, pre-wired mapping, and adapter logic.

**🧱 Template Structure**

ose-plugin-{{cookiecutter.domain_name}}/

├── {{cookiecutter.domain_slug}}/

│ ├── \__init_\_.py

│ ├── adapter.py # Optional Python adapter logic

│ ├── mapping.jsonata # JSONata mapping definition

│ ├── constraints.rules.json # (Optional) Declarative constraint rules

│ └── manifest.yaml # Plugin metadata (name, version, author)

├── tests/

│ ├── test_mapping.py # Mapping validation tests

│ ├── test_adapter.py # Adapter constraint tests

│ └── test_payload.json # Sample incoming payload

├── README.md

└── setup.cfg # Plugin declaration (if packaged)

Each plugin must include manifest.yaml declaring its identity and files. See example in later section.

**🛠️ Metadata Prompts (cookiecutter.json)**

`{
 "domain_name": "My Scheduling Domain",
 "domain_slug": "mydomain",
 "description": "Describe the scheduling context this plugin supports",
 "author": "Your Name",
 "version": "0.1.0"
}`

These values auto-populate README.md, manifest.yaml, and starter docstrings.

**📐 Plugin manifest.yaml Example**

name: "school"

version: "0.1.0"

description: "Handles classroom and exam scheduling"

mapping: "mapping.jsonata"

adapter: "adapter.py"

constraints: "constraints.rules.json"

author: "OSE Contributor"

**Included Logic Stubs**

- **adapter.py**: Exports SchoolAdapter(BaseAdapter) with placeholders for:
  - parse_request()
  - validate_constraints()
- **mapping.jsonata**: Transforms incoming JSON payloads to OSE ScheduleBlock schema.
- **Constraint Rules**: Plugins may optionally define simple rule checks in constraints.rules.json, later evaluated by the host engine.

**Plugin Scaffolding Command**

Once published:

cookiecutter gh:open-scheduling-engine/cookiecutter-plugin

This launches an interactive CLI to generate the plugin structure, copy in sample mappings, and create test scaffolds instantly.

**Plugin Discovery & Auto-Mounting (OSE Engine Core)**

**⚙️ Discovery Mechanism**

During startup, the core engine performs the following steps:

1. **Scan Plugin Directory**  
    Recursively iterate over all subdirectories in ose/plugins/.

name: "school"

version: "0.1.0"

description: "Handles classroom and exam scheduling"

mapping: "mapping.jsonata"

adapter: "adapter.py"

constraints: "constraints.rules.json"

author: "OSE Contributor"

1. **Validate Plugin Structure**  
    For each plugin folder:
    - Check for required files: manifest.yaml, mapping.jsonata
    - Load optional files: adapter.py, constraints.rules.json
2. **Register Plugin Metadata**
    - Parse manifest.yaml to extract:  
        name, version, mapping, adapter, description, etc.
    - Store in internal registry:

PLUGIN_REGISTRY\["school"\] = {

"adapter": SchoolAdapter,

"mapping": "ose/plugins/school/mapping.jsonata",

"routes": "/schedule/school"

}

1. **API Routes Dynamically**  
    The core FastAPI app loads:
    - A generic /schedule/{domain}/create, /list, /conflicts route set
    - Internally dispatches to the plugin’s adapter and mapping evaluator

**Example: School Plugin Routing**

@app.post("/schedule/school/create")

def create_schedule(payload: dict):

plugin = PLUGIN_REGISTRY\["school"\]

parsed = plugin\["adapter"\].parse_request(payload)

schedule = ScheduleBlock(\*\*parsed)

...

No hardcoded routes per domain—**plugins are mountable by just dropping files in the** plugins/ **folder**.

**Hot-Reloading (Optional v2 Feature)**

- If running in dev mode, engine may reload plugin files on change.
- Useful for iterating mappings without restarting the server.

**Promise**

Is to keep the core engine untouched as new domains are added. Contributors can build, test, and publish plugins **completely independently**, and the engine simply picks them up.