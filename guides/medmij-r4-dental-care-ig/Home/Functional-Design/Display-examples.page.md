---
topic: Weergavevoorbeelden
---

# Weergavevoorbeelden

## Inleiding
Dit zijn weergavevoorbeelden voor de granulaire gegevensdiensten binnen Mondzorg. De voorbeelden betreffen mock-ups die bedoeld zijn ter inspiratie. PGO’s kunnen deze voorbeelden naar eigen inzicht visueel vormgeven, zolang de gebruiksvriendelijkheid behouden blijft.

## Doel
De weergavevoorbeelden hebben als doel om duidelijke handvatten te bieden voor een patiëntvriendelijke en begrijpelijke weergave van mondzorggegevens in PGO's. Deze voorbeelden ondersteunen ontwikkelaars en zorgverleners bij het:
- gebruiken van begrijpelijke en patiëntvriendelijke termen en toelichtingen;
- structureren en presenteren van een overzicht van beeldgegevens op een manier die aansluit bij de informatiebehoefte van PGO-gebruikers.

Naast de weergavevoorbeelden is ook een {{pagelink: Weergaverichtlijn, text: weergaverichtlijn}} opgesteld. De weergaverichtlijn beschrijft adviezen waaraan bij voorkeur wordt voldaan om deze gegevensdienst correct te ondersteunen en de weergavevoorbeelden bestaan daaropvolgend uit visuele en UX-uitwerkingen die aangeven hoe de functionaliteit patiëntvriendelijk kan worden gepresenteerd.

Merk op dat in de specificaties van de granulaire gegevensdiensten patiëntvriendelijke termen en toelichtingen zijn opgenomen die gebruikt kunnen worden bij de visuele weergave van de mondzorggegevens in PGO's.

## Weergave in PGO
Nadat de gebruiker beschikbare mondzorggegevens heeft opgehaald bij één of meerdere zorgaanbieders, kan de gebruiker vanuit het hoofdmenu navigeren naar de overzichtsschermen waar deze gegevens kunnen worden bekeken.

### Overzichtsscherm mondzorg
Er zijn twee weergaven gedefinieerd voor het overzicht van de mondzorggegevens:
- Scenario 1: Overzicht Mondzorg (met alle mondzorggegevens van alle zorgaanbieders in één overzicht)
- Scenario 2: Overzicht Zorgaanbieder ‑ Mondzorg (met alle mondzorggegevens van één zorgaanbieder in één overzicht.)

De twee scenario’s, hieronder uitgewerkt, geven weer hoe een UX-design getoond kan worden. Een PGO is vrij om één of beide van deze scenario’s te ondersteunen, of zelf een weergave te maken.

### Mock-ups overzichtsschermen mondzorg
<u>Overzicht Mondzorg</u>

In het Overzicht Mondzorg heeft het overzichtsscherm van elke CIM een aparte pagina waar de datavelden getoond worden, voor alle zorgaanbieders (binnen de mondzorg).

{{render: guides/medmij-r4-dental-care-ig/images/Overzicht Mondzorg.png}}

**Figuur 1: Voorbeeld Overzicht Mondzorg**

<u>Overzicht Zorgaanbieder - Mondzorg</u>

In het Overzicht Zorgaanbieder - Mondzorg heeft het overzichtsscherm van elke CIM een aparte pagina waar de datavelden getoond worden, per zorgaanbieder. De in de mock-up gebruikte tabs dienen enkel als voorbeeld van een mogelijke vormgeving.

{{render: guides/medmij-r4-dental-care-ig/images/Overzicht Zorgaanbieder - Mondzorg.png}}

**Figuur 2: Voorbeeld Overzicht Zorgaanbieder - Mondzorg**

### Detailscherm mondzorg
Dit detailscherm krijgt een PGO-gebruiker te zien na het selecteren van een specifieke regel in het overzichtsscherm. De in de mock-up weergegeven gegevens dienen uitsluitend ter demonstratie.

### Mock-up detailscherm mondzorg

{{render: guides/medmij-r4-dental-care-ig/images/Detailscherm Mondzorg.png}}

**Figuur 3: Voorbeeld Detailscherm Mondzorg**

### Mondzorggegevens per CIM
Hieronder wordt voor alle CIM's relevant voor mondzorg een voorbeeld in tabelvorm weergegeven. De zorgaanbieder in het overzichtsscherm en detailscherm is alleen nodig voor scenario 1. Deze is niet nodig voor scenario 2.

In onderstaande voorbeelden wordt (zoveel mogelijk) gebruikgemaakt van de patiëntvriendelijke termen en toelichtingen die zijn opgenomen als weergaveadviezen in de betreffende granulaire gegevensdiensten.

<br/>

#### ASA-score

<u>Overzichtsscherm</u>

| ASA-score | Datum en tijd | Zorgverlener | Toelichting | Zorgaanbieder |
| --- | --- | --- | --- | --- |
| ASA-score 1: Gezond | 01-01-2024 | A.B. Janssen <br/> Tandarts | | Tendens |
| ASA-score 2: Lichte ziekte, zonder beperkingen in het dagelijks leven | 01-12-2023 | A.B. Janssen <br/> Tandarts | Allergisch voor hooikoorts, rookt 12 sigaretten per dag, gebruikt medicatie Cetirizine | Tendens |

<u>Detailscherm</u>

| Geselecteerde regel: ASA-score 1: Gezond | |
| --- | --- |
| ASA-score | ASA-score 1: Gezond |
| Datum en tijd | 01-01-2024 |
| Toelichting | |
| Zorgverlener | A.B. Janssen <br/> Tandarts |
| Zorgaanbieder | Tendens |

<br/>

#### Contact

<u>Overzichtsscherm</u>

| Type contact | Begindatum en -tijd | Zorgverlener | Zorgaanbieder |
| --- | --- | --- | --- |
| Second opinion | 01-01-2024 09:00 | A.B. Janssen <br/> Tandarts | Tendens |
| Tandarts Periodiek Preventief Onderzoek | 01-12-2023 11:00 | A.B. Janssen <br/> Tandarts | Tendens |

<u>Detailscherm</u>

| Geselecteerde regel: Second opinion | |
| --- | --- |
| Type contact | Second opinion |
| Begindatum en -tijd | 01-01-2024 09:00 |
| Einddatum en -tijd | 01-01-2024 10:00 |
| Reden contact | Bloedend tandvlees |
| Toelichting | Extra controle vanwege bloedend tandvlees |
| Zorgverlener | A.B. Janssen <br/> Tandarts |
| Zorgaanbieder | Tendens |
| Locatie | Praktijk Amsterdam |

<br/>

#### Betaler

<u>Overzichtsscherm</u>

| Naam betaler/verzekeraar | Begindatum en -tijd | Einddatum en -tijd |
| --- | --- | --- |
| Zorgkantoor Groningen | 01-01-2025 | 31-12-2025 |
| J.L. Teunissen | | |

<u>Detailscherm</u>

| Geselecteerde regel: J.L. Teunissen | |
| --- | --- |
| Naam betaler | J.L. Teunissen |
| Naam bank | ING Bank |
| Code bank | INGBNL2A |
| Rekeningnummer | NL91INGB0417164300 |

<u>Detailscherm</u>

| Geselecteerde regel: Zorgkantoor Groningen | |
| --- | --- |
| Naam verzekeraar | Zorgkantoor Groningen |
| Begindatum en -tijd | 01-01-2025 |
| Einddatum en -tijd | 31-12-2025 |
| Soort verzekering | Basis verzekering |
| Identificatienummer | 3332 |
| Nummer verzekerde | 2312312312 |

<br/>

#### Behandeldoel

<u>Overzichtsscherm</u>

| Doel behandeling | Datum en tijd | Zorgaanbieder |
| --- | --- | --- |
| Tandvleesontsteking behandelen | 04-04-2024 | Tendens |
| Vullen gaatje rechterkies | 05-05-2025 | Tendens |
| Kan kauwen: zonder pijn | 15-12-2024 | Tendens |

<u>Detailscherm</u>

| Geselecteerde regel: Tandvleesontsteking behandelen | |
| --- | --- |
| Doel behandeling | Tandvleesontsteking behandelen |
| Datum en tijd | 04-04-2024 |
| Prioriteit | Hoge prioriteit |
| Zorgaanbieder | Tendens |

<u>Detailscherm</u>

| Geselecteerde regel: Kan kauwen: zonder pijn | |
| --- | --- |
| Doel behandeling | Kan kauwen: zonder pijn |
| Einddatum | 31-12-2024 |
| Toelichting | Al enige tijd last van pijn bij het kauwen vanwege tanden die scheef op elkaar staan |
| Medisch hulpmiddel | Beugel voor de bovenboog |
| Probleem | slecht op elkaar passen van je tanden of kiezen |
| Datum en tijd | 15-12-2024 |
| Prioriteit | |
| Zorgaanbieder | Tendens |

<br/>

#### Cariësrisico

<u>Overzichtsscherm</u>

| Risico op gaatjes | Datum en tijd | Zorgverlener | Toelichting | Zorgaanbieder |
| --- | --- | --- | --- | --- |
| Verhoogd | 01-01-2024 | A.B. Janssen <br/> Tandarts | Advies: frequentie van suikerhoudende tussendoortjes beperken. | Tendens |
| Verlaagd | 01-12-2023 | A.B. Janssen <br/> Tandarts | | Tendens |

<u>Detailscherm</u>

| Geselecteerde regel: Verhoogd | |
| --- | --- |
| Risico op gaatjes | Verhoogd |
| Datum en tijd | 01-01-2024 |
| Toelichting | Advies: frequentie van suikerhoudende tussendoortjes beperken. |
| Zorgverlener | A.B. Janssen <br/> Tandarts |
| Zorgaanbieder | Tendens |

<br/>

#### Dental Fitness

<u>Overzichtsscherm</u>

| Dental Fitness-score | Datum en tijd | Zorgverlener | Toelichting | Zorgaanbieder |
| --- | --- | --- | --- | --- |
| Klasse 3: huidige tandheelkundige behandeling om een tandheelkundige aandoening te corrigeren die waarschijnlijk binnen 12 maanden een tandheelkundige noodsituatie kan veroorzaken | 01-01-2024 | A.B. Janssen <br/> Tandarts | Actieve cariës en slechte mondhygiëne met aanhoudende klachten; onbehandeld waarschijnlijk noodgeval binnen 12 maanden. | Tendens |

<u>Detailscherm</u>

| Geselecteerde regel: Klasse 3: huidige tandheelkundige behandeling om een tandheelkundige aandoening te corrigeren die waarschijnlijk binnen 12 maanden een tandheelkundige noodsituatie kan veroorzaken | |
| --- | --- |
| Dental Fitness-score | Klasse 3: huidige tandheelkundige behandeling om een tandheelkundige aandoening te corrigeren die waarschijnlijk binnen 12 maanden een tandheelkundige noodsituatie kan veroorzaken |
| Datum en tijd | 01-01-2024 |
| Toelichting | Actieve cariës en slechte mondhygiëne met aanhoudende klachten; onbehandeld waarschijnlijk noodgeval binnen 12 maanden. |
| Zorgverlener | A.B. Janssen <br/> Tandarts |
| Zorgaanbieder | Tendens |

<br/>

#### Mondhygiëne

<u>Overzichtsscherm</u>

| Mondhygiëne | Datum en tijd | Zorgverlener | Toelichting | Zorgaanbieder |
| --- | --- | --- | --- | --- |
| Slecht | 01-01-2024 | A.B. Janssen <br/> Tandarts | Tandsteen deels gereduceerd na instructie; plaque buccaal nog aanwezig. | Tendens |
| Zeer slecht | 01-12-2023 | A.B. Janssen <br/> Tandarts | Veel tandsteen aanwezig | Tendens |

<u>Detailscherm</u>

| Geselecteerde regel: Slecht | |
| --- | --- |
| Mondhygiëne | Slecht |
| Datum en tijd | 01-01-2024 |
| Toelichting | Tandsteen deels gereduceerd na instructie; plaque buccaal nog aanwezig. |
| Zorgverlener | A.B. Janssen <br/> Tandarts |
| Zorgaanbieder | Tendens |

<br/>

#### Parafunctionele activiteit

<u>Overzichtsscherm</u>

| Schadelijke gewoonte met tanden | Datum en tijd | Zorgverlener | Toelichting | Zorgaanbieder |
| --- | --- | --- | --- | --- |
| Overmatig knarsen bij stress | 01-01-2024 | A.B. Janssen <br/> Tandarts | | Tendens |
| Erosie door het drinken van vruchtensap | 01-12-2023 | A.B. Janssen <br/> Tandarts | Erosie in vergevorderd stadium | Tendens |

<u>Detailscherm</u>

| Geselecteerde regel: Overmatig knarsen bij stress | |
| --- | --- |
| Schadelijke gewoonte met tanden | Overmatig knarsen bij stress |
| Datum en tijd | 01-01-2024 |
| Toelichting | |
| Zorgverlener | A.B. Janssen <br/> Tandarts |
| Zorgaanbieder | Tendens |

<br/>

#### Periodieke Parodontale Screening-score

<u>Overzichtsscherm</u>

| PPS-score | Datum en tijd | Zorgverlener | Toelichting | Zorgaanbieder |
| --- | --- | --- | --- | --- |
| Pockets 0–3 millimeter = in orde | 01-01-2024 | A.B. Janssen <br/> Tandarts | Geen parodontale vervolgbehandeling; wel gingivitis bij slechte mondhygiëne | Tendens |
| Pockets 4–5 millimeter = mogelijk in orde | 01-12-2023 | A.B. Janssen <br/> Tandarts | Paro-preventietraject | Tendens |

<u>Detailscherm</u>

| Geselecteerde regel: Pockets 0–3 millimeter = in orde | |
| --- | --- |
| PPS-score | Pockets 0–3 millimeter = in orde |
| Datum en tijd | 01-01-2024 |
| Toelichting | Geen parodontale vervolgbehandeling; wel gingivitis bij slechte mondhygiëne |
| Zorgverlener | A.B. Janssen <br/> Tandarts |
| Zorgaanbieder | Tendens |

<br/>

#### Verrichting

<u>Overzichtsscherm</u>

| Naam verrichting | Startdatum en -tijd | Zorgverlener | Zorgaanbieder |
| --- | --- | --- | --- |
| Wortelpuntoperatie, per tandwortel, zonder afsluiting | 01-01-2024 | A.B. Janssen <br/> Tandarts | Tendens |
| Plaatsen opbouw ten behoeve van implantaatkroon | 01-12-2023 | A.B. Janssen <br/> Tandarts | Tendens |

<u>Detailscherm</u>

| Geselecteerde regel: Wortelpuntoperatie, per tandwortel, zonder afsluiting | |
| --- | --- |
| Naam verrichting | Wortelpuntoperatie, per tandwortel, zonder afsluiting |
| Startdatum en -tijd | 01-01-2024 |
| Einddatum en -tijd | 01-01-2024 |
| Manier verrichting | Vrijmaken |
| Lichaamsdeel | Tand en/of kies |
| Reden verrichting | Gaatje in je tand of kies |
| Zorgverlener | A.B. Janssen <br/> Tandarts |
| Zorgaanbieder | Tendens |
| Locatie | Praktijk Amsterdam |