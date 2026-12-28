<img width="1919" height="1028" alt="image" src="https://github.com/user-attachments/assets/a92c26f7-7e8a-4ca3-8c0a-1826534c802e" />

# Enterprise Process Ontology Studio — EPOS (BPMN Import Fork) with DEXPI Process-to-SKOS unidirectional mapping

![Version](https://img.shields.io/badge/version-v8.0-0ea5e9)
![Standard](https://img.shields.io/badge/standard-BPMN%202.0%20%7C%20DEXPI%202.0-10b981)
![Export](https://img.shields.io/badge/export-SKOS%20%7C%20OWL%202%20(Turtle%20%2F%20RDF%2FXML)-6366f1)

Standalone build: [`enterprise_process_ontology_studio_v8_SKOS_OWL_Layouts.html`](../enterprise_process_ontology_studio_v8_SKOS_OWL_Layouts.html)

Aligned with the paper:
> **Khella et al. (2026)** — *Representing DEXPI Process in BPMN 2.0 for graphical modeling and exchange of block flow and process flow diagrams*, Digital Chemical Engineering 20, 100326.

---

## About This Fork

This repository is a modified version of **Enterprise Process Ontology Studio (EPOS)**, originally created by EA-PlayGround. It extends the workbench with direct BPMN 2.0 import, DEXPI Process-to-SKOS unidirectional mapping, strict SKOS/OWL mode separation, adaptive graph layouts, and dual RDF serialization.

---

## Changelog & Update History

### v8.0 — DEXPI Process, SKOS/OWL Separation & Graph Layouts (December 2026)
- Added strict separation between **`SKOS (DEXPI)`** and **`OWL (EPOS)`** modes in the `Ontology` view, synchronized across the generated code, graph canvas, and `File → Export` menu.
- Implemented unidirectional DEXPI Process-to-BPMN 2.0 SKOS mapping based on **Khella et al. (2026)**, Table 3.
- Added adaptive graph layouts per mode (`T→B Hierarchy` for SKOS, `Force-Directed` for OWL) plus a manual layout selector (`T→B Hierarchy`, `Force-Directed`, `Circle`).
- Added dual serialization supporting both **Turtle (`.ttl`)** and **RDF/XML (`.rdf`)** exports in each mode.
- Added standalone build: `enterprise_process_ontology_studio_v8_SKOS_OWL_Layouts.html`.

### v5 — BPMN Import & Sample Files (December 2026)
- Added support for importing `.bpmn` files directly into the workbench.
- Added a sample `.bpmn` test file (`dexpi-pid-fmea.bpmn`) and its resulting `.ttl` (Turtle) ontology export (`dexpi-pid-fmea.ttl`) to test the import and serialization workflow.
- Added workbench build: `enterprise_process_ontology_studio_v5_BPMN_import.html`.

---

## Processing Workflow (v8.0)

```mermaid
flowchart TD
    A["Import BPMN 2.0 (.bpmn / .xml)"] --> B["Load into bpmn-js"]
    B --> C{"Select mode"}

    C -->|"SKOS (DEXPI)"| D["Parse extensionElements (dexpi:*)"]
    D --> E["Unidirectional mapping<br/>skos:broadMatch / skos:relatedMatch"]
    E --> F["Generate SKOS<br/>Turtle (.ttl) & RDF/XML (.rdf)"]
    E --> G["Graph: T→B Hierarchy layout<br/>ConceptScheme → dexpi:* → Elements"]
    F --> H["Export File<br/>epos-v7.0-dexpi-skos.{ttl,rdf}"]

    C -->|"OWL (EPOS)"| I["OWL 2 / EPOS v5.1 Ontology"]
    I --> J["Generate OWL<br/>Turtle (.ttl) & RDF/XML (.rdf)"]
    I --> K["Graph: Force-Directed layout<br/>Repulsion + springs"]
    J --> L["Export File<br/>epos-v7.0-owl.{ttl,rdf}"]

    G --> M["Manual layout selector<br/>T→B Hierarchy - Force-Directed - Circle"]
    K --> M
```

---

## Unidirectional SKOS Mapping (Table 3)

| DEXPI Process Element | BPMN 2.0 Element | SKOS Property | `extensionElements` Host |
| :--- | :--- | :--- | :--- |
| `ProcessStep` | `Task` | `skos:broadMatch` | — |
| `InstrumentationActivity` | `Task` | `skos:broadMatch` | — |
| `Source` | `StartEvent` | `skos:relatedMatch` | — |
| `Sink` | `EndEvent` | `skos:relatedMatch` | — |
| `Stream` | `SequenceFlow` | `skos:relatedMatch` | — |
| `EnergyFlow` | `SequenceFlow` | `skos:relatedMatch` | — |
| `InformationFlow` | `SequenceFlow` | `skos:relatedMatch` | — |
| `MaterialTemplate` | `extensionElements` | — | `DataObject` |
| `MaterialState` | `extensionElements` | — | `DataObject` |
| `Port` | `extensionElements` | — | `Task` |
| Qualified attributes (`Core/QualifiedValue`) | `extensionElements` | — | `Task` / `SequenceFlow` / `DataObject` |

> Only `skos:broadMatch` and `skos:relatedMatch` are used (`skos:exactMatch` and `skos:closeMatch` are not used).

---

## Key Features (v8.0)

- **Strict SKOS / OWL separation**: Switching between `SKOS (DEXPI)` and `OWL (EPOS)` in the `Ontology` view simultaneously updates the serialized code, graph visualization, and `File → Export` menu.
- **Mode-specific graph layouts**:
  - **`SKOS (DEXPI)`**: Defaults to `T→B Hierarchy` (`ConceptScheme` → `dexpi:*` → ordered grid of BPMN elements).
  - **`OWL (EPOS)`**: Defaults to `Force-Directed` (repulsion + springs, bounded iterations).
  - Manual layout selector available: `T→B Hierarchy`, `Force-Directed`, and `Circle`.
- **Dual serialization**: Exports both **Turtle (`.ttl`)** and **RDF/XML (`.rdf`)** for each mode.

---

## Quick Start

1. Open [`enterprise_process_ontology_studio_v8_SKOS_OWL_Layouts.html`](../enterprise_process_ontology_studio_v8_SKOS_OWL_Layouts.html) in a web browser.
2. Import a `.bpmn` file (for example, the *Tennessee Eastman Process* from [`skhella/bpmn2dexpi`](https://github.com/skhella/bpmn2dexpi), or the bundled `dexpi-pid-fmea.bpmn` sample).
3. Click **`Ontology`** in the top-right corner to switch between **`SKOS (DEXPI)`** and **`OWL (EPOS)`**.
4. Export the active format via **`Download`** or the **`File`** menu.

---

## Modified & Added Files

- **Latest Workbench Build (v8.0):** `enterprise_process_ontology_studio_v8_SKOS_OWL_Layouts.html`
- **Previous Workbench Build (v5):** `enterprise_process_ontology_studio_v5_BPMN_import.html`
- **Sample Files:** `dexpi-pid-fmea.bpmn` - `dexpi-pid-fmea.ttl` - `Tennessee_Eastman_Process.bpmn`

---

## License & Attribution

In compliance with the original project's license, this modified version is distributed under the GNU General Public License v3.0 or later (GPL-3.0-or-later).

- **Original Project:** `EA-PlayGround/enterprise-process-ontology-studio`
- **License Text:** See the included `LICENSE` file for full terms and conditions.
- **Third-Party Notices:** See `THIRD-PARTY-LICENSES.md` for upstream dependencies (including `bpmn-js`).

*Last updated: 2026-12-28 (prior v5 update: 2026-12-25)*
