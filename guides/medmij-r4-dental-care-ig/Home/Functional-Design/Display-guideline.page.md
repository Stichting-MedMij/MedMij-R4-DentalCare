---
topic: Weergaverichtlijn
---

# Weergaverichtlijn

## Inleiding
Deze weergaverichtlijn is opgesteld voor de PGO's in het kader van de granulaire gegevensdiensten binnen Mondzorg. Deze beschrijft adviezen waaraan bij voorkeur wordt voldaan om deze gegevensdiensten correct te ondersteunen. Het streven is om deze richtlijn in de toekomst als blauwdruk te gebruiken voor een set functionele eisen waaraan een PGO altijd moet voldoen om gekwalificeerd te worden voor de granulaire gegevensdiensten.

Naast de weergaverichtlijn zijn ter ondersteuning ook {{pagelink: Weergavevoorbeelden, text: weergavevoorbeelden}} opgesteld. De weergavevoorbeelden bestaan uit visuele richtlijnen en UX-uitwerkingen die aangeven hoe de gegevensdiensten patiëntvriendelijk kan worden gepresenteerd.

In deze weergaverichtlijn worden een aantal termen gebruikt die extra uitleg behoeven:
- Met de term _instantie (van een CIM)_ wordt één ingevulde set van gegevens bedoeld die is opgebouwd volgens het functionele model van de CIM, zoals een enkele bloeddrukmeting van een persoon op een bepaald moment. Bij granulaire gegevensuitwisseling worden dus één of meerdere instanties van een CIM uitgewisseld, en niet de CIM zelf.
- De _medisch relevante datum_ van een instantie verwijst naar de tijd waarop (of periode waarin) de gebeurtenis waar de gegevens van de instantie betrekking op hebben, plaatsvond. Als een CIM voortbouwt op het [Base Logical Model](https://simplifier.net/guide/medmij-r4-core-ig/Home/Artifact-Index/Logical-Models?version=1.3.0#MedMijCoreLmBase), dan bevat het concept Tijdsindicatie (medmij-core-dataelement-118) in principe altijd de medisch relevante tijd (medmij-core-dataelement-119) of periode (medmij-core-dataelement-120), tenzij anders aangegeven. Bij CIM's die zijn gebaseerd op een zib, niet gebruikmaken van het Base Logical Model, of wel gebruikmaken van het Base Logical Model maar niet van het concept Tijdsindicatie, wordt in de bijbehorende granulaire gegevensdienst aangegeven welk concept de medisch relevante datum representeert. Het kan echter voorkomen dat er geen medisch relevante datum is gespecificeerd, omdat deze eenvoudigweg niet bestaat (bijvoorbeeld voor de CIM Patient).
- Als gegevens _patiëntvriendelijk_ getoond moeten worden, betekent dit dat er gebruik wordt gemaakt van de patiëntvriendelijke termen en toelichtingen die zijn opgenomen als weergaveadviezen in de betreffende granulaire gegevensdiensten, of equivalente termen en toelichtingen. Daarnaast wordt het geadviseerd om zoveel mogelijk patiëntvriendelijke termen en toelichtingen op te halen uit de [Nationale Terminologieserver (NTS)](https://www.nictiz.nl/wat-we-doen/activiteiten/terminologie/de-nationale-terminologieserver-nts/).

## Richtlijnen voor PGO
| ID | Als (rol) | Wil ik (functie) | Zodat ik (doel) |
| --- | --- | --- | --- |
| 1 | PGO-gebruiker | Alle beschikbaar gestelde instanties van een CIM in het bijbehorende overzicht op chronologische volgorde zien | Niet hoef te sorteren om de juiste gegevens te vinden |

| Acceptatiecriteria | Beschrijving |
| --- | --- |
| 1. | Alle beschikbaar gestelde instanties van een CIM worden in het bijbehorende overzichtsscherm automatisch gesorteerd op de medisch relevante datum (indien beschikbaar), van meest recent naar minst recent. Instanties zonder medisch relevante datum kunnen naar eigen inzicht van de PGO gesorteerd worden binnen het overzicht. |
| 2. | De sortering kan handmatig worden gewijzigd. |
| 3. | De sortering blijft behouden bij filteracties door de gebruiker. |
| 4. | De medisch relevante datum wordt zichtbaar getoond bij iedere instantie. |
| 5. | Indien twee instanties dezelfde medisch relevante datum hebben, worden ze op tijdstip gesorteerd (indien beschikbaar). |
| 6. | De sortering blijft behouden na openen en sluiten van het detailscherm van een specifieke instantie. |

| ID | Als (rol) | Wil ik (functie) | Zodat ik (doel) |
| --- | --- | --- | --- |
| 2 | PGO-gebruiker | Beschikbaar gestelde gegevens in het overzicht kunnen filteren | Snel de juiste gegevens kan inzien |

| Acceptatiecriteria | Beschrijving |
| --- | --- |
| 1. | De gebruiker kan een datumfilter instellen in het overzichtsscherm van een CIM (bijvoorbeeld via datumselectie, periode of jaar). Dit datumfilter werkt op de medisch relevante datum. |
| 2. | De gebruiker kan filteren op zorgaanbieder (medmij-core-dataelement-117 of een semantisch vergelijkbaar concept) en op elk dataveld met een vaste lijst van mogelijke waarden. |
| 3. | Elk filter (met uitzondering van het datumfilter) toont alleen de waarden die in de instanties van de gebruiker voorkomen. |
| 4. | De gebruiker kan in een filter (met uitzondering van het datumfilter) één of meerdere waarden kiezen. Het overzicht toont dan de instanties met een van die waarden. |
| 5. | Als de gebruiker meerdere filters tegelijk gebruikt, dan toont het overzicht alleen de instanties die aan alle filters voldoen. |
| 6. | Er is standaard geen filter actief; alle instanties worden getoond tot de gebruiker zelf filtert. |
| 7. | Na toepassing van een filter wordt het overzicht direct bijgewerkt zonder paginaverversing. |
| 8. | De filtering blijft behouden na openen en sluiten van het detailscherm van een specifieke instantie. |

| ID | Als (rol) | Wil ik (functie) | Zodat ik (doel) |
| --- | --- | --- | --- |
| 3 | PGO-gebruiker | Beschikbaar gestelde gegevens in het overzicht kunnen doorzoeken | Snel de juiste gegevens kan inzien |

| Acceptatiecriteria | Beschrijving |
| --- | --- |
| 1. | Zoeken op (delen van) de gegevens in het overzichtsscherm via een zoekbalk is mogelijk. De medisch relevante datum vormt hierop een uitzondering, omdat hier al op kan worden gefilterd. |
| 2. | Invoer in de zoekbalk filtert de rijen in realtime of na bevestiging (bijvoorbeeld met de Enter-toets). |
| 3. | Invoer in de zoekbalk filtert de rijen op basis van deels overeenkomende waarden in de kolommen ('contains'). |
| 4. | De zoekterm wordt niet hoofdlettergevoelig behandeld (i.e. zoeken is case insensitive). |

| ID | Als (rol) | Wil ik (functie) | Zodat ik (doel) |
| --- | --- | --- | --- |
| 4 | PGO-gebruiker | Beschikbaar gestelde gegevens in het overzicht kunnen sorteren | Snel de juiste gegevens kan inzien |

| Acceptatiecriteria | Beschrijving |
| --- | --- |
| 1. | In het overzichtsscherm kan minimaal op de medisch relevante datum worden gesorteerd, maar bij voorkeur is sorteren op alle datavelden mogelijk. |
| 2. | Als er wordt gesorteerd op een datumveld, dan wordt het overzicht ververst en worden de gegevens getoond van meest recent naar minst recent, of andersom. |
| 3. | Als er wordt gesorteerd op een numeriek veld, dan wordt het overzicht ververst en worden de gegevens getoond van klein naar groot, of andersom. |
| 4. | Als er wordt gesorteerd op een tekstueel veld, dan wordt het overzicht ververst en worden de gegevens getoond op alfabetische volgorde, of andersom. |
| 5. | De sortering blijft behouden na openen en sluiten van het detailscherm van een specifieke instantie. |

| ID | Als (rol) | Wil ik (functie) | Zodat ik (doel) |
| --- | --- | --- | --- |
| 5 | PGO-gebruiker | Alle beschikbaar gestelde gegevens in de PGO kunnen inzien | Geen beschikbare informatie mis |

| Acceptatiecriteria | Beschrijving |
| --- | --- |
| 1. | In het detailscherm van een instantie worden alle beschikbaar gestelde gegevens getoond die corresponderen met concepten in de onderliggende CIM. |

| ID | Als (rol) | Wil ik (functie) | Zodat ik (doel) |
| --- | --- | --- | --- |
| 6 | PGO-gebruiker | Beschikbaar gestelde gegevens op een patiëntvriendelijke manier kunnen inzien | De gegevens op een juiste manier kan interpreteren |

| Acceptatiecriteria | Beschrijving |
| --- | --- |
| 1. | De labelnamen van de datavelden in het overzichtsscherm en detailscherm zijn begrijpelijk en gebruiksvriendelijk geformuleerd. In verband met beperkte schermruimte mogen de labelnamen van de datavelden in het overzichtsscherm op mobiele apparaten worden weggelaten. |
| 2. | Voor de CIM ASAScore is het verplicht om patiëntvriendelijke toelichting bij elke score te tonen, namelijk de toelichting die is opgenomen in de granulaire gegevensdienst als onderdeel van de [specifieke weergaverichtlijnen](https://simplifier.net/guide/medmij-r4-core-ig/Home/Granular-Data-Service-Index/MedMij-Core-ASAScore?version=1.4.0#PatientFriendlyExplanations), of equivalente toelichting. |
| 3. | Voor de CIM DentalFitness is het verplicht om patiëntvriendelijke toelichting bij elke klasse te tonen, namelijk de toelichting die is opgenomen in de granulaire gegevensdienst als onderdeel van de {{pagelink: DentalFitness, text: specifieke weergaverichtlijnen, anchor: PatientFriendlyExplanations}}, of equivalente toelichting. |

| ID | Als (rol) | Wil ik (functie) | Zodat ik (doel) |
| --- | --- | --- | --- |
| 7 | PGO-gebruiker | De context of het domein van mijn gegevens kunnen inzien | Weet waar mijn gegevens vandaan komen en deze beter kan interpreteren |

| Acceptatiecriteria | Beschrijving |
| --- | --- |
| 1. | Voor elke instantie is de context of het domein (Zorgtype, medmij-core-dataelement-123) duidelijk zichtbaar, bijvoorbeeld in het bijbehorende detailscherm of in het overzichtsscherm (wanneer gegevens gegroepeerd zijn per domein). |