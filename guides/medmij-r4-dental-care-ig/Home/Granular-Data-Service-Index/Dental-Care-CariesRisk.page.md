---
topic: CariesRisk
---

# Retrieve Dental Care - Caries risk

## Overview
| | |
| --- | --- |
| **Id** | 88 |
| **Data service name without version (English)** | Retrieve Dental Care - Caries risk |
| **Data service name without version (Dutch)** | Verzamelen Mondzorg - Cariësrisico |
| **Data service version** | 1.0.0 |
| **System role(s)** | MZ-CRR-1.0.0 (PHR) <br/> MZ-CRB-1.0.0 (XIS) |
| **Used in Implementation Guide(s)** | [Dental Care](https://simplifier.net/medmij-r4-dental-care/) |

## Functional model
| | |
| --- | --- |
| **CIM** | CariesRisk |
| **Functional version** | 1.0.0 |

The Logical Model is included below.

{{page:resource-lm-view-tree, canonical:http://medmij.nl/fhir/StructureDefinition/mz-lm-CariesRisk}}

### <a name="SpecificDisplayGuidance"></a> Specific display guidance
#### <a name="PatientFriendlyTerms"></a> Patient-friendly terms
The following table lists patient-friendly terms (in Dutch) that can be used as labels for the concepts in the functional model.

| Concept id | Logical element | Patient-friendly term |
| --- | --- | --- |
| mz-dataelement-1 | CariesRisk | Risico op gaatjes |
| medmij-core-dataelement-117 | HealthcareProvider | Zorgorganisatie |
| medmij-core-dataelement-119 | EffectiveDateTime | Datum <br/> Datum en tijd |
| mz-dataelement-3 | CariesRiskValue | Risico op gaatjes |
| mz-dataelement-4 | Performer | Zorgverlener |
| mz-dataelement-5 | Comment | Toelichting <br/> Uitleg |

#### <a name="PatientFriendlyExplanations"></a> Patient-friendly explanations
The following table lists patient-friendly explanations (in Dutch) that can be used to give more guidance on the meaning of the concepts in the functional model.

| Concept id | Logical element | Patient-friendly explanation |
| --- | --- | --- |
| mz-dataelement-1 | CariesRisk | Cariës (of tandbederf) is een proces waarbij in eerste instantie het tandglazuur wordt aangetast en bij voortzetting ook het tandbeen (dentine). Hierdoor ontstaan gaatjes. |

## Technical specification
| | |
| --- | --- |
| **FHIR profile(s)** | {{pagelink: FHIRProfilesIndex, text:http://medmij.nl/fhir/StructureDefinition/mz-CariesRisk, anchor: MzCariesRisk}} |
| **FHIR package** | [medmij.fhir.nl.r4.dentalcare](https://simplifier.net/packages/medmij.fhir.nl.r4.dentalcare) version 1.0.0 or compatible |
| **FHIR version** | R4 |
| **Search request** | `GET [base]/Observation?code=http://snomed.info/sct|74024006` |
| **Must Support** | <ul> <li> `.identifier` <li> `.subject` <li> `.effectiveDateTime` <li> `.performer` <li> `.valueCodeableConcept` <li> `.meta.tag` (only the [care type](https://simplifier.net/guide/medmij-r4-core-ig/Home/Granular-exchange?version=1.3.0#CareType)) |
| **CapabilityStatement(s)** | {{pagelink: CapabilityStatementsIndex, text: Caries Risk (Retrieve), anchor: CariesRiskRetrieve}} <br/> {{pagelink: CapabilityStatementsIndex, text: Caries Risk (Serve), anchor: CariesRiskServe}} |

The FHIR profile is included below.

{{page:resource-view-tree, canonical:http://medmij.nl/fhir/StructureDefinition/mz-CariesRisk}}