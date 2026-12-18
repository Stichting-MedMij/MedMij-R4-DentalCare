---
topic: DentalFitness
---

# Retrieve Dental Care - Dental Fitness

## Overview
| | |
| --- | --- |
| **Id** | 89 |
| **Data service name without version (English)** | Retrieve Dental Care - Dental Fitness |
| **Data service name without version (Dutch)** | Verzamelen Mondzorg - Dental Fitness |
| **Data service version** | 1.0.0 |
| **System role(s)** | MZ-DFR-1.0.0 (PHR) <br/> MZ-DFB-1.0.0 (XIS) |
| **Used in Implementation Guide(s)** | [Dental Care](https://simplifier.net/medmij-r4-dental-care/) |

## Functional model
| | |
| --- | --- |
| **CIM** | DentalFitness (based on the [AMedP-4.4 standard](https://www.coemed.org/files/stanags/03_AMEDP/AMedP-4.4_EDB_V1_E.pdf) authored by NATO) |
| **Functional version** | 1.0.0 |

The Logical Model is included below.

{{page:resource-lm-view-tree, canonical:http://medmij.nl/fhir/StructureDefinition/mz-lm-DentalFitness}}

### <a name="SpecificDisplayGuidance"></a> Specific display guidance
#### <a name="PatientFriendlyTerms"></a> Patient-friendly terms
The following table lists patient-friendly terms (in Dutch) that can be used as labels for the concepts in the functional model.

| Concept id | Logical element | Patient-friendly term |
| --- | --- | --- |
| mz-dataelement-6 | DentalFitness | Dental Fitness |
| medmij-core-dataelement-117 | HealthcareProvider | Zorgorganisatie |
| medmij-core-dataelement-119 | EffectiveDateTime | Datum <br/> Datum en tijd |
| mz-dataelement-8 | DentalFitnessValue | Dental Fitness-score |
| mz-dataelement-9 | Performer | Zorgverlener |
| mz-dataelement-10 | Comment | Toelichting <br/> Uitleg |

#### <a name="PatientFriendlyExplanations"></a> Patient-friendly explanations
The following table lists patient-friendly explanations (in Dutch) that can be used to give more guidance on the meaning of the concepts in the functional model.

| Concept id | Logical element | Patient-friendly explanation |
| --- | --- | --- |
| mz-dataelement-6 | DentalFitness | De Dental Fitness Classificatie (DFC) is een tandheelkundige risico-inventarisatie en geeft aan in welke mate een militair kans loopt op tandheelkundige problemen welke (directe) behandeling behoeven binnen de 12 maanden vanaf het moment van vaststellen. |

The (Dutch) synonyms in the {{pagelink: TerminologyIndex, text: DentalFitness ValueSet, anchor: ValueSetDentalFitness}} can be used as patient-friendly explanations next to the value of the DentalFitnessValue concept (mz-dataelement-8). These explanations are based on the [AMedP-4.4 standard](https://www.coemed.org/files/stanags/03_AMEDP/AMedP-4.4_EDB_V1_E.pdf) authored by NATO, and Richtlijn 473 (Richtlijn bepaling Dental Fitness (2023)) authored by the Dutch Ministry of Defence.

## Technical specification
---

> **Note:** During the review of the granular data services within Dental Care (version 1.0.0-rc.2) by the [HL7 FHIR-NL Validatieteam](https://jira.hl7.org/browse/HN-211), it was advised to remove SNOMED code _440351000146101_ from the DentalFitness ValueSet that is bound on `Observation.valueCodeableConcept`, and instead use code _not-performed_ on `Observation.dataAbsentReason` to convey the fact that no Dental Fitness has been determined by a dentist. This would ensure compatibility with the NATO guideline. It was, however, unfeasible to realize this for the current version of this data service. Note that even though the current implementation might not be the preferred modeling approach, it is still in line with the core FHIR specification, as the comment on `Observation.dataAbsentReason` states that null or exceptional values can be represented by including them in the value set.

---

| | |
| --- | --- |
| **FHIR profile(s)** | {{pagelink: FHIRProfilesIndex, text:http://medmij.nl/fhir/StructureDefinition/mz-DentalFitness, anchor: MzDentalFitness}} |
| **FHIR package** | [medmij.fhir.nl.r4.dentalcare](https://simplifier.net/packages/medmij.fhir.nl.r4.dentalcare) version 1.0.0 or compatible |
| **FHIR version** | R4 |
| **Search request** | `GET [base]/Observation?code=http://snomed.info/sct|440271000146100` |
| **Must Support** | <ul> <li> `.identifier` <li> `.subject` <li> `.effectiveDateTime` <li> `.performer` <li> `.valueCodeableConcept` <li> `.meta.tag` (only the [care type](https://simplifier.net/guide/medmij-r4-core-ig/Home/Granular-exchange?version=1.3.0#CareType)) |
| **CapabilityStatement(s)** | {{pagelink: CapabilityStatementsIndex, text: Dental Fitness (Retrieve), anchor: DentalFitnessRetrieve}} <br/> {{pagelink: CapabilityStatementsIndex, text: Dental Fitness (Serve), anchor: DentalFitnessServe}} |

The FHIR profile is included below.

{{page:resource-view-tree, canonical:http://medmij.nl/fhir/StructureDefinition/mz-DentalFitness}}