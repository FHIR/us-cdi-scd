{%- comment -%}
CHANGE LOG PAGE — changes.md
List major changes and decisions only. Editorial and readability changes are
recorded in the source history, not here.
{%- endcomment -%}

### Version 0.1.0 (DRAFT)

**Initial draft.** This guide is developed under the FHIR Community Process. It has been tested at a connectathon and is reviewed by subject matter experts and the HL7 Public Health Work Group.

**Content**

- 17 profiles: 16 derived from US Core 8.0.1, and one for the FHIR R4 BiologicallyDerivedProduct resource
- 6 extensions, 9 value sets and 2 local code systems for SCD-specific data
- Server and client CapabilityStatements that import the US Core 8.0.1 CapabilityStatements
- A mapping of ONC's final USCDI+ SCD data elements (December 2026) to the profiles
- Examples and test data for a fictional patient, with expected search results
- The value sets as a downloadable spreadsheet, generated from the value set definitions

**Decisions**

- **Terminology approach.** The guide adds no terminology constraints beyond US Core. Its value sets are reference lists: six are linked to profile elements as non-constraining Additional Bindings (purpose `starter`), and three are example bindings. ONC maintains the SCD-relevant values in USCDI+. See [Terminology Approach](terminology.html#terminology-approach).
- **ONC's final USCDI+ SCD lists.** In December 2026, ONC released the final SCD Diagnosis and SCD Emergency Care data element lists as part of the new USCDI+ Blood domain. The [USCDI+ SCD Data Elements](uscdi-plus.html) mapping now follows the final lists: ONC removed Blood Genotype and Variant Interpretation from both lists and Blood Transfusion Product Antibody from the Emergency Care list, and renamed Blood Transfusion Date & Time to Blood Transfusion Date and Time. Of the 72 data elements, 55 are represented in this guide's profiles, 15 in US Core profiles used directly, 1 partly and 1 not yet ([KI-11](issues.html#ki-11)). No profile, extension or value set was changed. Red cell antibody history is recorded as [OQ-31](issues.html#oq-31). For all of ONC's changes, see the [ONC announcement](https://uscdiplus.healthit.gov/uscdiplus/en/announcing-the-new-uscdi-blood-domain-and-sickle-cell-disease-data-element?id=kb_article&sys_id=00cec5d63b389f103cb59d0864e45af1).
- **Feedback** on this guide goes to ONC.
- **Resolved questions:** sickle cell trait is not included by the SNOMED CT concept used for SCD (former OQ-12); the binding strength question is answered by the terminology approach (former OQ-13).
- **Recorded as open questions** for the project team, rather than changed in this version: the publication pathway ([KI-15](issues.html#ki-15)), Must Support of `Condition.evidence.detail` ([OQ-11](issues.html#oq-11)), a search parameter for blood products ([OQ-7](issues.html#oq-7)), retiring the SCD Hydroxyurea Adherence extension ([OQ-28](issues.html#oq-28)), the client display requirement ([OQ-29](issues.html#oq-29)) and the clinical realism of the examples ([OQ-30](issues.html#oq-30)). All open items are on the [Known Issues and Open Questions](issues.html) page.

---

<!-- Planned future versions: to be determined. -->
<!-- TODO: Document roadmap items for future STU or normative versions:
       - Addition of patient-reported outcome (PRO) profiles
       - Genomics profiles (the SCD subtype is currently carried in the diagnosis code)
       - Integration with Da Vinci prior authorization workflows
       - Alignment with FHIR R5 BiologicallyDerivedProduct improvements
       - International extensions (non-US SCD populations)
-->
