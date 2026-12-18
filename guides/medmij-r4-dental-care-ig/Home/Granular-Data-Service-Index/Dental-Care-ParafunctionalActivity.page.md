---
topic: ParafunctionalActivity
---

# Retrieve Dental Care - Parafunctional activity

## Overview
| | |
| --- | --- |
| **Id** | 91 |
| **Data service name without version (English)** | Retrieve Dental Care - Parafunctional activity |
| **Data service name without version (Dutch)** | Verzamelen Mondzorg - Parafunctionele activiteit |
| **Data service version** | 1.0.0 |
| **System role(s)** | MZ-PAR-1.0.0 (PHR) <br/> MZ-PAB-1.0.0 (XIS) |
| **Used in Implementation Guide(s)** | [Dental Care](https://simplifier.net/medmij-r4-dental-care/) |

## Functional model
| | |
| --- | --- |
| **CIM** | ParafunctionalActivity |
| **Functional version** | 1.0.0 |

The Logical Model is included below.

{{page:resource-lm-view-tree, canonical:http://medmij.nl/fhir/StructureDefinition/mz-lm-ParafunctionalActivity}}

### <a name="SpecificDisplayGuidance"></a> Specific display guidance
#### <a name="PatientFriendlyTerms"></a> Patient-friendly terms
The following table lists patient-friendly terms (in Dutch) that can be used as labels for the concepts in the functional model.

| Concept id | Logical element | Patient-friendly term |
| --- | --- | --- |
| mz-dataelement-16 | ParafunctionalActivity | Schadelijke gewoonte met tanden |
| medmij-core-dataelement-117 | HealthcareProvider | Zorgorganisatie |
| medmij-core-dataelement-119 | EffectiveDateTime | Datum <br/> Datum en tijd |
| mz-dataelement-18 | ParafunctionalActivityValue | Schadelijke gewoonte met tanden |
| mz-dataelement-19 | Performer | Zorgverlener |
| mz-dataelement-20 | Comment | Toelichting <br/> Uitleg |

#### <a name="PatientFriendlyExplanations"></a> Patient-friendly explanations
The following table lists patient-friendly explanations (in Dutch) that can be used to give more guidance on the meaning of the concepts in the functional model.

| Concept id | Logical element | Patient-friendly explanation |
| --- | --- | --- |
| mz-dataelement-16 | ParafunctionalActivity | Parafuncties zijn mondbewegingen die niets met kauwen, slikken of spreken te maken hebben (zoals tandenknarsen). |

## Technical specification
| | |
| --- | --- |
| **FHIR profile(s)** | {{pagelink: FHIRProfilesIndex, text:http://medmij.nl/fhir/StructureDefinition/mz-ParafunctionalActivity, anchor: MzParafunctionalActivity}} |
| **FHIR package** | [medmij.fhir.nl.r4.dentalcare](https://simplifier.net/packages/medmij.fhir.nl.r4.dentalcare) version 1.0.0 or compatible |
| **FHIR version** | R4 |
| **Search request** | `GET [base]/Observation?code=http://snomed.info/sct|110353005` |
| **Must Support** | <ul> <li> `.identifier` <li> `.subject` <li> `.effectiveDateTime` <li> `.performer` <li> `.valueString` <li> `.meta.tag` (only the [care type](https://simplifier.net/guide/medmij-r4-core-ig/Home/Granular-exchange?version=1.3.0#CareType)) |
| **CapabilityStatement(s)** | {{pagelink: CapabilityStatementsIndex, text: Parafunctional Activity (Retrieve), anchor: ParafunctionalActivityRetrieve}} <br/> {{pagelink: CapabilityStatementsIndex, text: Parafunctional Activity (Serve), anchor: ParafunctionalActivityServe}} |

The FHIR profile is included below.

{{page:resource-view-tree, canonical:http://medmij.nl/fhir/StructureDefinition/mz-ParafunctionalActivity}}