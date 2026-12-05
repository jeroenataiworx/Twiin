# Z2.1 | BB: Volume 0a - Functioneel overzicht

**Inhoud**

<span id="Inleiding"></span>
<span id="Z2.1|BB:Volume0a-Functioneeloverzicht-Inleiding"></span>

## Inleiding

In dit volume volgt:

- een beschrijving van het tijdlijn concept en de functionele usecase van de zorgtoepassing

- een overzicht van de communicatiepatronen die worden gebruikt voor deze zorgtoepassing

- een beschrijving of verwijzing naar de eisen die gesteld zijn door organisaties, programma's en/of informatiestandaarden.

In volume 2 volgen de de uitwerking van de transacties van de communicatiepatronen voor de zorgtoepassing beeldbeschikbaarheid (in het Engels).

<span id="Versie-informatie"></span>
<span id="Z2.1|BB:Volume0a-Functioneeloverzicht-Versieinformatie"></span>

#### Versie informatie

| Versie Zorgtoepassing ; | Compatibel met Twiin Afsprakenstelsel release ; | Wijzingen ; |
| --- | --- | --- |
| 1.3.0 ; | 1.3.0 en alle opvolgende binnen de major release 1.x.x ; |  |

<span id="Functionele-usecase"></span>
<span id="Z2.1|BB:Volume0a-Functioneeloverzicht-Functioneleusecase"></span>

## Functionele usecase

<span id="Tijdlijn"></span>
<span id="Z2.1|BB:Volume0a-Functioneeloverzicht-Tijdlijn"></span>

### Tijdlijn

De medisch (beeldvormend) specialist wil een overzicht (tijdlijn) van alle beelden en verslagen die beschikbaar zijn op studieniveau. Via de tijdlijn verkrijgt hij/zij toegang tot een integraal, plaats- en tijdonafhankelijk chronologisch overzicht van een patiënt in de eigen werkomgeving van alle in Nederland uitgevoerde (radiologische) beeldvormende onderzoeken inclusief verslagen en beelden. Dit is nodig voor een aantal zorgprocessen zoals het doorverwijzen van een patiënt of het intercollegiaal bespreken van patiënten tijdens bijvoorbeeld een MDO.

<span id="Usecases"></span>
<span id="Z2.1|BB:Volume0a-Functioneeloverzicht-Usecases"></span>

### Usecases

In de NEN7541 (Beeldbeschikbaarheid) en de i[nformatiestandaard Beeldbeschikbaarheid](https://informatiestandaarden.nictiz.nl/wiki/Bbs:V1_Ontwerp_Beeldbeschikbaarheid)zijn meerdere usecases voor het radiologie domein uitgewerkt.

De informatiestandaard Beeldbeschikbaarheid voorziet in het raadplegen van de tijdlijn, het opvragen van beelden en verslagen, en daarnaast ook hoe deze aangemeld dienen te worden (sinds release alpha2):

- Radioloog stelt verslaggegevens beschikbaar t.b.v. tijdlijn (buiten scope van Twiin)

- Radioloog stelt beeldgegevens beschikbaar t.b.v. tijdlijn (buiten scope van Twiin)

- Radioloog/Behandelend arts raadpleegt tijdlijn data

- Radioloog/Behandelend arts raadpleegt beelden

- Radioloog/Behandelend arts raadpleegt verslagen

Twiin beschrijft enkel het uitwisselen van gegevens tussen GTK’s, hiermee vallen de usecases om gegevens aan te melden buiten scope van Zorgtoepassing Beeldbeschikbaarheid.

Er wordt wel verwacht dat een GTK de juiste metadata teruggeeft bij een verzoek om gegevens, hierom adviseert Twiin wel deze twee usecases in acht te nemen voor het beschikbaar stellen van gegevens tbv de tijdlijn.

Het versturen van beeld en verslag is voor nu geen onderdeel meer van de Informatiestandaard Beeldbeschikbaarheid. Hier wordt gewacht op de uitkomsten van de NEN7541 waar een opdracht is uitgezet om de push usecase uit te werken. Deze uitkomsten zullen opgenomen worden in de Informatiestandaard Beeldbeschikbaarheid.

Zodra de Push usecases zijn toegevoegd aan de Informatiestandaard zal Twiin deze verwerken tot een TTA Push voor Zorgtoepassing Beeldbeschikbaarheid

Twiin verwijst niet meer naar de Kwaliteitsstandaard en functionele eisen van de NVvR vanwege de eenvoudige reden dat Nictiz deze Kwaliteitsstandaard verwerkt in de Informatiestandaard.

<span id="Communicatiepatronen"></span>
<span id="Z2.1|BB:Volume0a-Functioneeloverzicht-Communicatiepatronen"></span>

## Communicatiepatronen

Beeldbeschikbaarheid kan gerealiseerd worden met de volgende communicatiepatronen

[10.1.2 | Communicatiepatroon: Indexed Pull](../../10-technische-kern-1-2-0/10-1-kern-volume-1-uitwisselpatroon-overview/10-1-2-uitwisselpatroon-indexed-pull-geindexeerde-.md)

[10.1.3 | Communicatiepatroon: Push](../../10-technische-kern-1-2-0/10-1-kern-volume-1-uitwisselpatroon-overview/10-1-3-uitwisselpatroon-push-versturen.md)

[Pakket van Eisen - BB Vol. 1](https://vzvz.atlassian.net/wiki/display/Twiin/Pakket+van+Eisen+-+BB+Vol.+1)
