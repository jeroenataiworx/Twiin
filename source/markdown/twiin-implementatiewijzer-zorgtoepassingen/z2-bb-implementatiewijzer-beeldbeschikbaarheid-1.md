# Z2 | BB: Implementatiewijzer Beeldbeschikbaarheid - Trial

**Leeswijzer**

In deze implementatiewijzer wordt beschreven hoe een Zorgtoepassing Beeldbeschikbaarheid er uit zou zien als deze vandaag de dag conform het Twiin Afsprakenstelsel zou worden ingevuld. Omdat de praktijk op een aantal belangrijke punten afwijkt van de eisen zoals beschreven in het Twiin Afsprakenstelsel, wordt samen met leveranciers en veldpartijen gewerkt aan een hernieuwde [TTA voor Geïndexeerde Bevraging](https://vzvz.atlassian.net/wiki/spaces/Twiin/pages/124027061/10.3.2+TTA+SOAP+-+Indexed+Pull+IHE) (gebaseerd op het IHE-XCA profiel) en een [implementatiewijzer Beeldbeschikbaarheid](https://vzvz.atlassian.net/wiki/spaces/Twiin/pages/2080833560/Zx+Beeldbeschikbaarheid+Candidate). Deze zijn opgenomen in het [Twiin Ontwikkelsupplement](https://vzvz.atlassian.net/wiki/spaces/Twiin/pages/1569850087/Twiin+Ontwikkelsupplement). Zodra alle afspraken valideerbaar zijn door leveranciers en zorgaanbieders zal deze implementatiewijzer worden vervangen door de hernieuwde versie.

<span id="Inleiding"></span>
<span id="Z2|BB:ImplementatiewijzerBeeldbeschikbaarheid-Trial-Inleiding"></span>

## Inleiding

Deze implementatiewijzer is bedoeld voor leveranciers en zorgaanbieders. Leveranciers hebben een vooraanstaande rol om het landelijke dekkend netwerk te realiseren; zonder leveranciers geen uitwisseling. Twiin werkt daarom samen met leveranciers van zorginformatiesystemen. Bij de oplossingen die we samen bedenken, gaan we uit van de functionele behoeften van de eindgebruikers. Deelnemende zorgaanbieders geven hun leveranciers opdracht te voldoen aan de eisen van het Twiin Afsprakenstelsel, zodat zorgaanbieders gezondheidsgegevens kunnen uitwisselen.

In het afsprakenstelsel staan deze eisen helder beschreven. Leveranciers kunnen ook de rol van GTK Beheerder op zich nemen in opdracht van een deelnemer. Daarnaast kunnen ze hun applicaties laten valideren als GTK.

- Belangrijke gerelateerde onderdelen van het afsprakenstelsel: [Technische kern](../10-technische-kern-1-2-0.md), [Twiin Implementatiewijzer Zorgtoepassingen](../twiin-implementatiewijzer-zorgtoepassingen.md), [Vertrouwensmodel](../5-vertrouwensmodel.md), [Voorwaarden](../9-voorwaarden.md),

<span id="De-implementatiewijzer"></span>
<span id="Z2|BB:ImplementatiewijzerBeeldbeschikbaarheid-Trial-Deimplementatiewijzer"></span>

### De implementatiewijzer

Dit onderdeel beschrijft de technische implementatie voor de beschikbaarheid van data van de Twiin zorgtoepassing Beeldbeschikbaarheid.

De zorgtoepassing Beeldbeschikbaarheid beoogt het mogelijk te maken dat artsen kunnen beschikken over een tijdlijn - het overzicht van al het beschikbare beeldvormend onderzoek (beeld en verslag) van hun patiënten. Met één tijdlijn van onderzoeken van een patiënt krijgt de arts het benodigde inzicht en overzicht voor de processen van beeldacquisitie, -beoordeling, -bewerking en -opslag tot en met herbeoordelingen. Op basis van de tijdlijn kan een arts de achterliggende onderzoeksgegevens raadplegen en inzien.

<span id="Scope-Beeldbeschikbaarheid"></span>
<span id="Z2|BB:ImplementatiewijzerBeeldbeschikbaarheid-Trial-ScopeBeeldbeschikbaarheid"></span>

### Scope Beeldbeschikbaarheid

Door GTK’s (Gevalideerde Twiin Knooppunten) te verbinden met elkaar helpt Twiin mee aan het realiseren van de Tijdlijn. Twiin schrijft voor welke transacties **tussen** de knooppunten verplicht zijn, inclusief de benodigde metadata, authenticatie, autorisatie en logging.

**Achter**een GTK is een Twiin Deelnemer vrij om een eigen architectuur te handhaven, zo lang het GTK waar hij/zij mee verbonden is de gevraagde data maar teruggeeft aan het opvragende GTK volgens de door Twiin omschreven standaard.

Dit zorgt voor standaardisatie tussen de GTK’s, en maakt het uitwisselen van gegevens op landelijk niveau mogelijk.

<span id="Wat-betekent-dit-voor-de-zorgverlener-achter-een-GTK"></span>
<span id="Z2|BB:ImplementatiewijzerBeeldbeschikbaarheid-Trial-WatbetekentditvoordezorgverlenerachtereenGTK"></span>

#### Wat betekent dit voor de zorgverlener achter een GTK

Bij opvraag van gegevens zal het GTK van de raadplegende zorgverlener alle gekoppelde GTK’s bevragen. Alle GTK’s spreken dezelfde ‘taal’ omdat deze allemaal gevalideerd zijn tegen de door Twiin gestelde eisen. Hierdoor zullen alle GTK’s een antwoord terugsturen dat door het opvragende GTK gebundeld kan worden teruggegeven aan de applicatie achter een GTK.

<span id="Inhoud"></span>
<span id="Z2|BB:ImplementatiewijzerBeeldbeschikbaarheid-Trial-Inhoud"></span>

### Inhoud

- Volume 1 geeft een functioneel overzicht voor de databeschikbaarheid van de zorgtoepassing Beeldbeschikbaarheid en de daarbij behorende eisen

- Volume 2 bevat de technische afspraken voor de uitwisseling van beelden en verslagen. Dit noemen we ook wel de Twiin Technische Afspraak (TTA)

- Volume 3: een verwijzing naar de informatiestandaard en de meta informatie

- [Z2.5 | BB: PvE](z2-bb-implementatiewijzer-beeldbeschikbaarheid-1-2/z2-5-bb-pve.md)
