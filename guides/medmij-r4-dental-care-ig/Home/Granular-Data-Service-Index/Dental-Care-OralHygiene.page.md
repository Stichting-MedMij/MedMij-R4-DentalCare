---
topic: OralHygiene
---

# Retrieve Dental Care - Oral hygiene

## Overview
| | |
| --- | --- |
| **Id** | 90 |
| **Data service name without version (English)** | Retrieve Dental Care - Oral hygiene |
| **Data service name without version (Dutch)** | Verzamelen Mondzorg - Mondhygiëne |
| **Data service version** | 1.0.0 |
| **System role(s)** | MZ-OHR-1.0.0 (PHR) <br/> MZ-OHB-1.0.0 (XIS) |
| **Used in Implementation Guide(s)** | [Dental Care](https://simplifier.net/medmij-r4-dental-care/) |

## Functional model
| | |
| --- | --- |
| **CIM** | OralHygiene |
| **Functional version** | 1.0.0 |

The Logical Model is included below.

{{page:resource-lm-view-tree, canonical:http://medmij.nl/fhir/StructureDefinition/mz-lm-OralHygiene}}

### <a name="SpecificDisplayGuidance"></a> Specific display guidance
#### <a name="PatientFriendlyTerms"></a> Patient-friendly terms
The following table lists patient-friendly terms (in Dutch) that can be used as labels for the concepts in the functional model.

| Concept id | Logical element | Patient-friendly term |
| --- | --- | --- |
| mz-dataelement-11 | OralHygiene | Mondhygiëne |
| medmij-core-dataelement-117 | HealthcareProvider | Zorgorganisatie |
| medmij-core-dataelement-119 | EffectiveDateTime | Datum <br/> Datum en tijd |
| mz-dataelement-13 | OralHygieneValue | Mondhygiëne |
| mz-dataelement-14 | Performer | Zorgverlener |
| mz-dataelement-15 | Comment | Toelichting <br/> Uitleg |

#### <a name="PatientFriendlyExplanations"></a> Patient-friendly explanations
The following table lists patient-friendly explanations (in Dutch) that can be used to give more guidance on the meaning of the concepts in the functional model.

| Concept id | Logical element | Patient-friendly explanation |
| --- | --- | --- |
| mz-dataelement-11 | OralHygiene | Mondhygiëne is de (dagelijkse) verzorging van de mond en het gebit om deze gezond te houden en daardoor gaatjes (cariës) en tandvleesontstekingen te voorkomen. |

## Technical specification
| | |
| --- | --- |
| **FHIR profile(s)** | {{pagelink: FHIRProfilesIndex, text:http://medmij.nl/fhir/StructureDefinition/mz-OralHygiene, anchor: MzOralHygiene}} |
| **FHIR package** | [medmij.fhir.nl.r4.dentalcare](https://simplifier.net/packages/medmij.fhir.nl.r4.dentalcare) version 1.0.0 or compatible |
| **FHIR version** | R4 |
| **Search request** | `GET [base]/Observation?code=http://snomed.info/sct|364126007` |
| **Must Support** | <ul> <li> `.identifier` <li> `.subject` <li> `.effectiveDateTime` <li> `.performer` <li> `.valueCodeableConcept` <li> `.meta.tag` (only the [care type](https://simplifier.net/guide/medmij-r4-core-ig/Home/Granular-exchange?version=1.3.0#CareType)) |
| **CapabilityStatement(s)** | {{pagelink: CapabilityStatementsIndex, text: Oral Hygiene (Retrieve), anchor: OralHygieneRetrieve}} <br/> {{pagelink: CapabilityStatementsIndex, text: Oral Hygiene (Serve), anchor: OralHygieneServe}} |

The FHIR profile is included below.

{{page:resource-view-tree, canonical:http://medmij.nl/fhir/StructureDefinition/mz-OralHygiene}}