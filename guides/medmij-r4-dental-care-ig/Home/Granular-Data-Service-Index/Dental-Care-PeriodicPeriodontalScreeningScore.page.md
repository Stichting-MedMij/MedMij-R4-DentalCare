---
topic: PeriodicPeriodontalScreeningScore
---

# Retrieve Dental Care - Periodic Periodontal Screening score

## Overview
| | |
| --- | --- |
| **Id** | 92 |
| **Data service name without version (English)** | Retrieve Dental Care - Periodic Periodontal Screening score |
| **Data service name without version (Dutch)** | Verzamelen Mondzorg - Periodieke Parodontale Screening-score |
| **Data service version** | 1.0.0 |
| **System role(s)** | MZ-PSR-1.0.0 (PHR) <br/> MZ-PSB-1.0.0 (XIS) |
| **Used in Implementation Guide(s)** | [Dental Care](https://simplifier.net/medmij-r4-dental-care/) |

## Functional model
| | |
| --- | --- |
| **CIM** | PeriodicPeriodontalScreeningScore (based on the [Richtlijn Parodontale Screening, Diagnostiek en Behandeling in de Algemene praktijk](https://www.nvvp.org/voor-professionals/richtlijnen) authored by the NVvP) |
| **Functional version** | 1.0.0 |

The Logical Model is included below.

{{page:resource-lm-view-tree, canonical:http://medmij.nl/fhir/StructureDefinition/mz-lm-PeriodicPeriodontalScreeningScore}}

### <a name="SpecificDisplayGuidance"></a> Specific display guidance
#### <a name="PatientFriendlyTerms"></a> Patient-friendly terms
The following table lists patient-friendly terms (in Dutch) that can be used as labels for the concepts in the functional model.

| Concept id | Logical element | Patient-friendly term |
| --- | --- | --- |
| mz-dataelement-21 | PeriodicPeriodontalScreeningScore | Controle tandvlees |
| medmij-core-dataelement-117 | HealthcareProvider | Zorgorganisatie |
| medmij-core-dataelement-119 | EffectiveDateTime | Datum <br/> Datum en tijd |
| mz-dataelement-23 | PeriodicPeriodontalScreeningScoreValue | Controle tandvlees |
| mz-dataelement-24 | Performer | Zorgverlener |
| mz-dataelement-25 | Comment | Toelichting <br/> Uitleg |

#### <a name="PatientFriendlyExplanations"></a> Patient-friendly explanations
The following table lists patient-friendly explanations (in Dutch) that can be used to give more guidance on the meaning of the concepts in the functional model.

| Concept id | Logical element | Patient-friendly explanation |
| --- | --- | --- |
| mz-dataelement-21 | PeriodicPeriodontalScreeningScore | De tandarts of mondhygiënist controleert de diepte van de tandvleespockets minimaal jaarlijks en noteert de PPS-score. Deze score geeft globaal de noodzaak tot vervolgstappen aan. Het gebit wordt hierbij vaak verdeeld in 6 of 4 gebieden, elk gebied kan een cijfer krijgen variërend van 1 tot 3. PPS is een afkorting voor Periodiek Parodontaal Screenen. |

## Technical specification
| | |
| --- | --- |
| **FHIR profile(s)** | {{pagelink: FHIRProfilesIndex, text:http://medmij.nl/fhir/StructureDefinition/mz-PeriodicPeriodontalScreeningScore, anchor: MzPeriodicPeriodontalScreeningScore}} |
| **FHIR package** | [medmij.fhir.nl.r4.dentalcare](https://simplifier.net/packages/medmij.fhir.nl.r4.dentalcare) version 1.0.0 or compatible |
| **FHIR version** | R4 |
| **Search request** | `GET [base]/Observation?code=http://snomed.info/sct|540501000146103` |
| **Must Support** | <ul> <li> `.identifier` <li> `.subject` <li> `.effectiveDateTime` <li> `.performer` <li> `.valueCodeableConcept` <li> `.meta.tag` (only the [care type](https://simplifier.net/guide/medmij-r4-core-ig/Home/Granular-exchange?version=1.3.0#CareType)) |
| **CapabilityStatement(s)** | {{pagelink: CapabilityStatementsIndex, text: Periodic Periodontal Screening Score (Retrieve), anchor: PeriodicPeriodontalScreeningScoreRetrieve}} <br/> {{pagelink: CapabilityStatementsIndex, text: Periodic Periodontal Screening Score (Serve), anchor: PeriodicPeriodontalScreeningScoreServe}} |

The FHIR profile is included below.

{{page:resource-view-tree, canonical:http://medmij.nl/fhir/StructureDefinition/mz-PeriodicPeriodontalScreeningScore}}