---
topic: Weergaverichtlijn
---

# Weergaverichtlijn

## Inleiding
Deze weergaverichtlijn is opgesteld voor de PGO's in het kader van gegevensdienst Mondzorg. Deze beschrijft adviezen waaraan bij voorkeur wordt voldaan om deze gegevensdienst correct te ondersteunen. Het streven is om deze richtlijn in de toekomst als blauwdruk te gebruiken voor een set functionele eisen waaraan een PGO altijd moet voldoen om gekwalificeerd te worden voor de gegevensdienst.

Naast de weergaverichtlijn zijn ter ondersteuning ook {{pagelink: Weergavevoorbeelden, text: weergavevoorbeelden}} opgesteld. De weergavevoorbeelden bestaan uit visuele richtlijnen en UX-voorbeelden die aangeven hoe de functionaliteit patiëntvriendelijk kan worden gepresenteerd.

In deze weergaverichtlijn wordt de term _instantie_ of _instantie van een CIM_ gebruikt. Hiermee wordt één ingevulde set van gegevens bedoeld die is opgebouwd volgens het model van de CIM, zoals een enkele bloeddrukmeting van een persoon op een bepaald moment. Bij granulaire gegevensuitwisseling worden dus één of meerdere instanties van een CIM uitgewisseld, en niet de CIM zelf.

## Richtlijnen voor PGO
| ID | Als (rol) | Wil ik (functie) | Zodat ik (doel) |
| --- | --- | --- | --- |
| 1 | Zorggebruiker | Alle beschikbaar gestelde instanties van een CIM in het bijbehorende overzicht op chronologische volgorde zien | Niet hoef te sorteren om de juiste gegevens te vinden |

| Acceptatiecriteria | Beschrijving |
| --- | --- |
| 1. | Alle beschikbaar gestelde instanties van een CIM worden in het bijbehorende overzichtsscherm automatisch gesorteerd op de medisch relevante datum (Tijdsindicatie, medmij-core-dataelement-118, of een equivalent concept wanneer de CIM een zib is), van meest recent naar minst recent (indien beschikbaar). |
| 2. | De sortering kan handmatig worden gewijzigd. |
| 3. | De sortering blijft behouden bij filteracties door de gebruiker. |
| 4. | De medisch relevante datum wordt zichtbaar getoond bij iedere instantie. |
| 5. | Indien twee instanties dezelfde medisch relevante datum hebben, worden ze op tijdstip gesorteerd (indien beschikbaar). |
| 6. | De sortering blijft behouden na openen en sluiten van het detailscherm van een specifieke instantie. |

| ID | Als (rol) | Wil ik (functie) | Zodat ik (doel) |
| --- | --- | --- | --- |
| 2 | Zorggebruiker | Beschikbaar gestelde gegevens in het overzicht kunnen filteren | Snel de juiste gegevens kan inzien |

| Acceptatiecriteria | Beschrijving |
| --- | --- |
| 1. | De gebruiker kan een datumfilter instellen in het overzichtsscherm van een CIM (bijvoorbeeld via datumselectie, periode of jaar). Dit datumfilter werkt op de medisch relevante datum (Tijdsindicatie, medmij-core-dataelement-118, of een equivalent concept wanneer de CIM een zib is). |
| 2. | Voor de overige datavelden in het overzichtsscherm is het mogelijk om te filteren op één of meerdere waarden. Datavelden die leiden tot een te lange lijst van filterwaarden vormen een uitzondering. |
| 3. | Er is standaard geen filter actief; alle instanties worden getoond tot de gebruiker zelf filtert. |
| 4. | Na toepassing van een filter wordt het overzicht direct bijgewerkt zonder paginaverversing. |
| 5. | De filtering blijft behouden na openen en sluiten van het detailscherm van een specifieke instantie. |

| ID | Als (rol) | Wil ik (functie) | Zodat ik (doel) |
| --- | --- | --- | --- |
| 3 | Zorggebruiker | Beschikbaar gestelde gegevens in het overzicht kunnen doorzoeken | Snel de juiste gegevens kan inzien |

| Acceptatiecriteria | Beschrijving |
| --- | --- |
| 1. | Zoeken op (delen van) de gegevens in het overzichtsscherm via een zoekbalk is mogelijk. De medisch relevante datum vormt hierop een uitzondering, omdat hier al op kan worden gefilterd. |
| 2. | Invoer in de zoekbalk filtert de rijen in realtime of na bevestiging (bijvoorbeeld Enter-toets). |
| 3. | Invoer in de zoekbalk filtert de rijen op basis van deels overeenkomende waarden in de kolommen ('contains'). |
| 4. | De zoekterm wordt niet hoofdlettergevoelig behandeld (i.e. zoeken is case insensitive). |

| ID | Als (rol) | Wil ik (functie) | Zodat ik (doel) |
| --- | --- | --- | --- |
| 4 | Zorggebruiker | Beschikbaar gestelde gegevens in het overzicht kunnen sorteren | Snel de juiste gegevens kan inzien |

| Acceptatiecriteria | Beschrijving |
| --- | --- |
| 1. | In het overzichtsscherm kan minimaal op de medisch relevante datum (Tijdsindicatie, medmij-core-dataelement-118, of een equivalent concept wanneer de CIM een zib is) worden gesorteerd, maar bij voorkeur is sorteren op alle datavelden mogelijk. |
| 2. | Als er wordt gesorteerd op een datumveld, dan wordt het overzicht ververst en worden de gegevens getoond van meest recent naar minst recent, of andersom. |
| 3. | Als er wordt gesorteerd op een numeriek veld, dan wordt het overzicht ververst en worden de gegevens getoond van klein naar groot, of andersom. |
| 4. | Als er wordt gesorteerd op een tekstueel veld, dan wordt het overzicht ververst en worden de gegevens getoond op alfabetische volgorde, of andersom. |
| 5. | De sortering blijft behouden na openen en sluiten van het detailscherm van een specifieke instantie. |

| ID | Als (rol) | Wil ik (functie) | Zodat ik (doel) |
| --- | --- | --- | --- |
| 5 | Zorggebruiker | Beschikbaar gestelde gegevens op een patiëntvriendelijke manier kunnen inzien | De gegevens op een juiste manier kan interpreteren |

| Acceptatiecriteria | Beschrijving |
| --- | --- |
| 1. | De datavelden in het overzichtsscherm en detailscherm zijn begrijpelijk en gebruiksvriendelijk geformuleerd. |
| 2. | In verband met beperkte schermruimte op mobiele apparaten mogen de labelnamen van de datavelden in het overzichtsscherm worden weggelaten. |
| 3. | Voor de CIM ASAScore is het verplicht om patiëntvriendelijke toelichting bij elke score te tonen, namelijk de toelichting die is opgenomen in de granulaire gegevensdienst als onderdeel van de [specifieke weergaverichtlijnen](https://simplifier.net/guide/medmij-r4-core-ig/Home/Granular-Data-Service-Index/MedMij-Core-ASAScore?version=1.4.0#SpecificDisplayGuidance), of equivalente toelichting. |
| 4. | Voor de CIM DentalFitness is het verplicht om patiëntvriendelijke toelichting bij elke klasse te tonen, namelijk de toelichting die is opgenomen in de {{pagelink: TerminologyIndex, text: DentalFitness ValueSet, anchor: ValueSetDentalFitness}}, of equivalente toelichting. |