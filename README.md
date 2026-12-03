# USCDI+ Sickle Cell Disease (SCD) Implementation Guide

This repository contains the source for a FHIR R4 Implementation Guide (IG) supporting the United States Core Data for Interoperability Plus (USCDI+) Sickle Cell Disease (SCD) data use cases. The IG is modeled on other USCDI+ projects, including USCDI+ Behavioral Health (USCDI+ BH), and builds on existing US Core FHIR resources and profiles.

The IG supports two use cases:

1. **SCD Diagnosis** — ensuring that all individuals living with SCD are consistently and accurately identified across various care settings using structured data.
2. **SCD Emergency Care** — ensuring the treatment or interventions received by individuals living with SCD during an acute episode are consistent with care previously received and are adequately captured.

This draft IG (version 0.1.0) is intended for Connectathon testing and piloting. It defines FHIR R4 profiles, extensions, value sets, code systems and example instances that extend [US Core 8.0.1](http://hl7.org/fhir/us/core/STU8.0.1/) for data about people with sickle cell disease. A preview of the current build is at [uscdi-scd-preview.surge.sh](https://uscdi-scd-preview.surge.sh).

## FHIR Foundation Project Statement

* **Maintainers:** Kahuina Consulting, LLC on contract with the Office of the National Coordinator for Health IT (ONC).
* **Issues / Discussion:** Known issues and open questions are listed on the guide's Known Issues and Open Questions page. Issues and suggestions may be submitted via [GitHub Issues](https://github.com/FHIR/us-cdi-scd/issues).
* **License:** [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).
* **Contribution Policy:** This initial draft was developed with input from patients, clinicians, researchers, and the FHIR community. Contributions are welcome from any community that may benefit or be affected by this work. The testing team will collect issues and suggestions via GitHub Issues, and from the testing partners during the Connectathon. All contributions will be reviewed by the maintainers for alignment with project goals and ONC requirements and triaged appropriately.
* **Security Information:** This repository contains code to build an IG for proof-of-concept testing and piloting. Piloting will not include production systems or live patient data. Any identified security concerns will be reported to the testing team. In production implementations, the IG will be used by hospital and provider EHRs and similar systems and inherit the security features of those systems.
* **Compliance Information:** This specification and its reference implementation are tested using standard FHIR validation tools, including the HL7 FHIR Validator and IG Publisher. Conformance is aligned with the US Core Implementation Guide and relevant ONC interoperability testing requirements for the Connectathon.

## Repository Structure

```
├── sushi-config.yaml               # SUSHI configuration (canonical, deps, pages, menu)
├── ig.ini                          # IG Publisher configuration
├── package.json                    # NPM package manifest
│
├── input/
│   ├── fsh/                        # FHIR Shorthand source files
│   │   ├── SCD_Aliases.fsh         # Code system and URI aliases
│   │   ├── profiles/
│   │   │   ├── SCD_Administrative.fsh      # Patient, Practitioner, Org, Location
│   │   │   ├── SCD_EncounterCondition.fsh  # Encounter, Conditions
│   │   │   ├── SCD_CareManagement.fsh      # AllergyIntolerance, CarePlan, ServiceRequest, Medication
│   │   │   └── SCD_ClinicalData.fsh        # Procedure, Lab, Vital Signs, BiologicallyDerivedProduct
│   │   ├── extensions/
│   │   │   └── SCD_Extensions.fsh          # SCD-specific FHIR extensions
│   │   ├── valuesets/
│   │   │   └── SCD_ValueSets.fsh           # Value set definitions (all reference lists)
│   │   ├── codesystems/
│   │   │   └── SCD_CodeSystems.fsh         # Local code system definitions
│   │   └── instances/
│   │       ├── SCD_Examples.fsh            # Clinical example instances
│   │       ├── SCD_TestBundles.fsh         # Test data and expected search results
│   │       └── SCD_CapabilityStatements.fsh # Server/Client CapabilityStatements
│   │
│   ├── includes/
│   │   └── fragment-pagebegin.html # TEMPORARY template fix; remove when HL7/ig-template-base2#56 is fixed
│   ├── images/                     # Diagrams (SVG), the data element mapping CSV and the
│   │                               #   reference value set spreadsheet (both generated)
│   ├── images-source/              # Original diagram drafts (superseded by the SVGs)
│   ├── intro-notes/                # Styles for generated CapabilityStatement pages
│   │
│   └── pagecontent/                # Markdown narrative pages
│       ├── index.md                    # Home page
│       ├── introduction.md             # Introduction
│       ├── background.md               # Clinical & policy background
│       ├── scope_and_usage.md          # Scope, use cases and scenarios
│       ├── overview.md                 # Information model, profile summary, conventions
│       ├── audience.md                 # Intended audiences, FAQ, feedback
│       ├── glossary.md                 # Glossary
│       ├── references.md               # Cited guidelines, labeling and regulations
│       ├── conformance.md              # Must Support, CapabilityStatements, additions to US Core
│       ├── workflow.md                 # Exchange workflow
│       ├── security.md                 # Security and privacy guidance
│       ├── issues.md                   # Known issues and open questions
│       ├── profiles.md                 # Profile narrative descriptions
│       ├── extensions.md               # Extension descriptions
│       ├── terminology.md              # Value sets and code systems
│       ├── examples.md                 # Example instances
│       ├── data-element-mapping.md     # Generated: profile element chart
│       ├── uscdi-plus.md               # Generated: USCDI+ SCD data element mapping
│       ├── testing.md                  # Test data and conformance testing
│       ├── downloads.md                # Downloadable artifacts
│       └── changes.md                  # Change log
│
├── scripts/
│   ├── generate-mapping.js         # Writes data-element-mapping.md and its CSV (run after a build)
│   ├── generate-uscdi-plus.js      # Writes uscdi-plus.md from ONC's data element lists
│   ├── generate-value-set-workbook.py # Writes the value set spreadsheet from fsh-generated (run after SUSHI)
│   └── data/                       # ONC USCDI+ SCD data element lists (final, December 2026)
│
├── terminology-review/            # Terminology review of the SCD value set workbook (not published)
│
└── _build.sh                       # Build script (SUSHI + IG Publisher, see also _build.bat)
```

## Included Profiles

| Profile | Base Resource | Parent Profile |
|---|---|---|
| USCDI-SCD Patient | Patient | US Core Patient 8.0.1 |
| USCDI-SCD Practitioner | Practitioner | US Core Practitioner 8.0.1 |
| USCDI-SCD PractitionerRole | PractitionerRole | US Core PractitionerRole 8.0.1 |
| USCDI-SCD Organization | Organization | US Core Organization 8.0.1 |
| USCDI-SCD Location | Location | US Core Location 8.0.1 |
| USCDI-SCD Encounter | Encounter | US Core Encounter 8.0.1 |
| USCDI-SCD Condition Encounter Diagnosis | Condition | US Core Condition Encounter Diagnosis 8.0.1 |
| USCDI-SCD Condition Problems and Health Concerns | Condition | US Core Condition Problems and Health Concerns 8.0.1 |
| USCDI-SCD AllergyIntolerance | AllergyIntolerance | US Core Allergy Intolerance 8.0.1 |
| USCDI-SCD CarePlan | CarePlan | US Core CarePlan 8.0.1 |
| USCDI-SCD ServiceRequest | ServiceRequest | US Core ServiceRequest 8.0.1 |
| USCDI-SCD Medication | Medication | US Core Medication 8.0.1 |
| USCDI-SCD MedicationRequest | MedicationRequest | US Core MedicationRequest 8.0.1 |
| USCDI-SCD Procedure | Procedure | US Core Procedure 8.0.1 |
| USCDI-SCD Laboratory Result | Observation | US Core Laboratory Result Observation 8.0.1 |
| USCDI-SCD Vital Signs | Observation | US Core Vital Signs 8.0.1 |
| USCDI-SCD BiologicallyDerivedProduct | BiologicallyDerivedProduct | FHIR 4.0.1 Base (no US Core parent) |

## Extensions

| Extension | Context | Purpose |
|---|---|---|
| `scd-transfusion-antigen-match` | BiologicallyDerivedProduct, Procedure | Red cell antigen matching criteria |
| `scd-hydroxyurea-adherence` | MedicationStatement, Observation | Hydroxyurea adherence level and method |
| `scd-voc-frequency` | Condition | VOC episode frequency over a defined period |
| `scd-blood-product-age` | BiologicallyDerivedProduct | Blood product age in days at transfusion |
| `scd-iron-chelation-indication` | MedicationRequest | Iron chelation trigger and threshold |
| `scd-newborn-screen-reference` | Condition, Patient | Link to original newborn screening result |

## Prerequisites

- **[Node.js](https://nodejs.org/) ≥ 18** (required for SUSHI)
- **Python 3 with openpyxl** (`pip install openpyxl`), for `scripts/generate-value-set-workbook.py`
- **[SUSHI](https://fshschool.org/) 3.21.1 or later** (FSH compiler): `npm install -g fsh-sushi`. Earlier versions generate a menu that the current IG Publisher rejects.
- **Java 17+** (required for IG Publisher)
- **[HL7 IG Publisher](https://github.com/HL7/fhir-ig-publisher/releases)**: `_build.sh update` downloads `publisher.jar` into `input-cache/` (it also checks the parent directory as a fallback)

## Building the IG

This IG is built with the standard HL7 tooling ([FHIR Shorthand / SUSHI](https://github.com/FHIR/sushi) and the [HL7 IG Publisher](https://github.com/HL7/fhir-ig-publisher)).

1. Clone this repository.
2. Run the publisher update script to download the latest IG Publisher:
   - macOS/Linux: `./_updatePublisher.sh`
   - Windows: `_updatePublisher.bat`
3. Build the IG:
   - macOS/Linux: `./_genonce.sh`
   - Windows: `_genonce.bat`

The generated output is written to the `output/` directory; open `output/index.html` to view the build.

Alternatively, `_build.sh` wraps the same steps:

| Command | What it does |
|---|---|
| `_build.sh update` | Download or update `publisher.jar` (into `input-cache/`) and the build scripts |
| `_build.sh build` | Full build (SUSHI + IG Publisher) |
| `_build.sh nosushi` | Build without running SUSHI |
| `_build.sh notx` | Build without the terminology server |
| `_build.sh jekyll` | Run only the Jekyll step for the narrative pages |
| `_build.sh clean` | Remove temporary directories and output |

`sushi .` on its own validates the FSH and compiles it to FHIR JSON in `fsh-generated/`.

**Generated files.** Three files are generated and committed. After changing the FSH, regenerate them and build again so the published pages match:

1. Build once (SUSHI and IG Publisher).
2. `node scripts/generate-uscdi-plus.js` writes `input/pagecontent/uscdi-plus.md`.
3. `node scripts/generate-mapping.js` writes `input/pagecontent/data-element-mapping.md` and its CSV, from `output/`. Check that it reports about 280 rows; far fewer means the build did not complete.
4. `python scripts/generate-value-set-workbook.py` writes `input/images/uscdi-scd-reference-value-sets.xlsx` from `fsh-generated/`.
5. Build again.

 The guide depends on `hl7.fhir.us.core` 8.0.1, `hl7.fhir.uv.extensions.r4` 5.1.0 and `us.nlm.vsac` 0.19.0 (see `sushi-config.yaml`).

## Additional Open Items

This guide is developed under the FHIR Community Process, tested at a connectathon, and reviewed by subject matter experts and the HL7 Public Health Work Group. Open items are listed on the guide's Known Issues and Open Questions page and tracked as `TODO` comments in the source.

- [x] Replace the red cell antigen codes that were not in SNOMED CT
- [ ] Select codes for stem cell products from bone marrow and cord blood (ISBT 128)
- [ ] Resolve the project-team and terminology decisions listed on the Known Issues and Open Questions page
- [ ] Resolve the open items on the Exchange Workflow page and complete the CapabilityStatements (search parameters, SMART scopes)
- [x] Map ONC's final USCDI+ SCD data elements to the profiles (USCDI+ SCD Data Elements page)
- [ ] Resolve the USCDI+ SCD coverage gaps listed on the Known Issues and Open Questions page
- [ ] Add test data for additional patients, including a pediatric patient
- [ ] Decide whether to retire the SCD Hydroxyurea Adherence extension in favor of the US Core Medication Adherence extension (OQ-28)
- [x] Review the SCD value set workbook and add the accepted codes to the value sets (see `terminology-review/`)
- [ ] Confirm the publication pathway with the FHIR Management Group and the Public Health Work Group (KI-15)
- [ ] Request OIDs and register the Jira specification with HL7 (KI-2, KI-13)
- [ ] Add the ONC feedback address to the Audience page
- [ ] Remove `input/includes/fragment-pagebegin.html` once HL7/ig-template-base2#56 is fixed

## Contributing

<!-- TODO: Add contributing guidelines, GitHub issue template link,
     HL7 Jira project link, and work group meeting schedule. -->

Issues and pull requests welcome. Please follow [HL7 FHIR IG development conventions](https://build.fhir.org/ig/FHIR/ig-guidance/).
