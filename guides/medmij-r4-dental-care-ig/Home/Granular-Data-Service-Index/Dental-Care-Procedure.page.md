---
topic: Procedure
---

# Retrieve Dental Care - Procedure

## Overview
| | |
| --- | --- |
| **Id** | 93 |
| **Data service name without version (English)** | Retrieve Dental Care - Procedure |
| **Data service name without version (Dutch)** | Verzamelen Mondzorg - Verrichting |
| **Data service version** | 1.0.0 |
| **System role(s)** | MZ-PRR-1.0.0 (PHR) <br/> MZ-PRB-1.0.0 (XIS) |
| **Used in Implementation Guide(s)** | [Dental Care](https://simplifier.net/medmij-r4-dental-care/) |

## Functional model
| | |
| --- | --- |
| **CIM** | [zib Procedure in publication 2020](https://zibs.nl/wiki/Procedure-v5.2(2020EN)) adjusted with dental-care specific terminology on ProcedureType, and without the MedicalDevice and Requester concepts |
| **Functional version** | 1.0.0 |

The Logical Model is included below.

{{page:resource-lm-view-tree, canonical:http://medmij.nl/fhir/StructureDefinition/mz-lm-Procedure}}

### <a name="SpecificDisplayGuidance"></a> Specific display guidance
#### <a name="PatientFriendlyTerms"></a> Patient-friendly terms
The following table lists patient-friendly terms (in Dutch) that can be used as labels for the concepts in the functional model.

| Concept id | Logical element | Patient-friendly term |
| --- | --- | --- |
| mz-dataelement-26 | Procedure | Verrichting |
| medmij-core-dataelement-117 | HealthcareProvider | Zorgorganisatie |
| medmij-core-dataelement-121 | StartDateTime | Startdatum <br/> Startdatum verrichting <br/> Startdatum en -tijd |
| medmij-core-dataelement-122 | EndDateTime | Einddatum <br/> Einddatum verrichting <br/> Einddatum en -tijd |
| mz-dataelement-29 | ProcedureType | Naam verrichting <br/> Verrichting |
| mz-dataelement-30 | ProcedureMethod | Manier verrichting <br/> Manier |
| mz-dataelement-31 | ProcedureAnatomicalLocation | Lichaamsdeel |
| mz-dataelement-34 | Indication | Reden verrichting |
| mz-dataelement-46 | Location | Locatie |
| mz-dataelement-47 | Performer | Zorgverlener |

## Technical specification
| | |
| --- | --- |
| **FHIR profile(s)** | {{pagelink: FHIRProfilesIndex, text:http://medmij.nl/fhir/StructureDefinition/mz-Procedure, anchor: MzProcedure}} |
| **FHIR package** | [medmij.fhir.nl.r4.dentalcare](https://simplifier.net/packages/medmij.fhir.nl.r4.dentalcare) version 1.0.0 or compatible |
| **FHIR version** | R4 |
| **Search request** | `GET [base]/Procedure?category=http://snomed.info/sct|225362009` |
| **Must Support** | <ul> <li> `.identifier` <li> `.code` <li> `.subject` <li> `.performedPeriod` <li> `.performedDateTime` <li> `.performer.actor` <li> `.location`<li> `.reasonReference` <li> `.meta.tag` (only the [care type](https://simplifier.net/guide/medmij-r4-core-ig/Home/Granular-exchange?version=1.3.0#CareType)) |
| **CapabilityStatement(s)** | {{pagelink: CapabilityStatementsIndex, text: Procedure (Retrieve), anchor: ProcedureRetrieve}} <br/> {{pagelink: CapabilityStatementsIndex, text: Procedure (Serve), anchor: ProcedureServe}} |

The FHIR profile is included below.

{{page:resource-view-tree, canonical:http://medmij.nl/fhir/StructureDefinition/mz-Procedure}}