# Z2.1.2 | BB: Raadplegen Verslag

Informatiestandaard alpha 2

[https://informatiestandaarden.nictiz.nl/wiki/Bbs:V1_alpha.2_Ontwerp_Beeldbeschikbaarheid](https://informatiestandaarden.nictiz.nl/wiki/Bbs:V1_alpha.2_Ontwerp_Beeldbeschikbaarheid)

Hoofstuk 2.5 Usecase 4 Raadplegen Verslag

<span id="Doel-en-Relevantie"></span>
<span id="Z2.1.2|BB:RaadplegenVerslag-DoelenRelevantie"></span>

### Doel en Relevantie

De radioloog / behandelend arts raadpleegt relevante verslagen om tot een beter en vollediger oordeel, verslag en advies te komen, dan zonder het geval zou zijn. Dit is essentieel voor het goed, veilig en verantwoord laten verlopen van het radiologisch zorgproces. Beschikbaarheid van eerdere onderzoeken (beelden en verslagen) naast de meest actuele is relevant in elk zorgproces, waar beelden een rol spelen. De radioloog / behandelend arts raadpleegt het verslag via de tijdlijn radiologische onderzoeken. Voor het raadplegen van verslagen via de tijdlijn is patiënttoestemming (vooraf of ad-hoc, in- of expliciet) verondersteld.

<span id="Patient-journey"></span>
<span id="Z2.1.2|BB:RaadplegenVerslag-Patientjourney"></span>

#### Patient journey

Reguliere verwijzing vervolg op patient journey 3 uit usecase 3, (binnen Twiin ZT BB [Z2.1.1 | BB: Raadplegen Tijdlijn Data](z2-1-2-bb-raadplegen-tijdlijn-data.md) journey 1)

Radioloog B in ziekenhuis B beoordeelt de CT thorax die van patiënt X is gemaakt, raadpleegt de tijdlijn radiologische onderzoeken, ziet dat in ziekenhuis A recent een thoraxfoto is gemaakt en dat haar analyse en conclusie in het verlengde liggen van wat radioloog A heeft opgenomen in het verslag. Ze maakt het verslag van de CT thorax met haar bevindingen voor longarts B. Op basis van al het aanvullend onderzoek stelt longarts B een diagnose en wordt besloten tot een behandeling met radiotherapeutische bestraling.

<span id="Proces-en-Context-(pre--en-postproces)"></span>
<span id="Z2.1.2|BB:RaadplegenVerslag-ProcesenContext(pre-enpostproces)"></span>

### Proces en Context (pre- en postproces)

Een verzoek om een verslag mag niet zonder meer naar andere zorgaanbieders gestuurd worden. Enige zekerheid moet er zijn dat de betreffende zorgaanbieder daadwerkelijk een verslag van de patiënt heeft / kan opleveren. Hiertoe dient er eerst ‘gelokaliseerd’ te worden.

Let op dat gegevens alleen mogen worden opgeleverd als daar uitdrukkelijke toestemming van de patiënt voor is.

<span id="Preproces"></span>
<span id="Z2.1.2|BB:RaadplegenVerslag-Preproces"></span>

#### Preproces

Via tijdlijn:

- Usecase 3 Raadplegen tijdlijn data.

- De radioloog / behandelend arts ziet op de tijdlijn een eerder onderzoek waarvan hij een verslag wil raadplegen.

Buiten tijdlijn:

- De radioloog / behandelend arts is op de hoogte van een eerder onderzoek waarvan hij een verslag wil raadplegen.

<span id="Proces"></span>
<span id="Z2.1.2|BB:RaadplegenVerslag-Proces"></span>

#### Proces

- De radioloog / behandelend arts raadpleegt het verslag via de tijdlijn radiologische onderzoeken.

<span id="Postproces"></span>
<span id="Z2.1.2|BB:RaadplegenVerslag-Postproces"></span>

#### Postproces

- De radioloog / behandelend arts ziet het geraadpleegde verslag in de eigen werkomgeving in eigen formaat.

<span id="Bedrijfsrollen-en-UML-activity-diagram"></span>
<span id="Z2.1.2|BB:RaadplegenVerslag-BedrijfsrollenenUMLactivitydiagram"></span>

### Bedrijfsrollen en UML activity diagram

| Bedrijfsrol (actor) ; | Beschrijving bedrijfsrol ; |
| --- | --- |
| Radioloog ; | Stelt verslag beschikbaar ; |
| Radioloog / Behandelend arts ; | Raadpleegt verslag ; |

![https://informatiestandaarden.nictiz.nl/images/2/2e/UML_Activity_diagram_Raadplegen_Verslag.png](../../../../assets/279f8ac93a81b640cc5cf0bd7039dbb51ccee8c1052bb7fb5765ea322526cea4.png)

<span id="Informatieoverdracht"></span>
<span id="Z2.1.2|BB:RaadplegenVerslag-Informatieoverdracht"></span>

### Informatieoverdracht

<span id="Systemen-&amp;-Systeemrollen"></span>
<span id="Z2.1.2|BB:RaadplegenVerslag-Systemen&amp;amp;Systeemrollen"></span>

#### Systemen & Systeemrollen

Systemen:

- PACS/EPD van de raadplegende organisatie

- PACS van de beschikbaarstellende, producerende organisatie

Systeemrollen:

- Raadplegend Systeem EPD / PACS   VerslagRaadplegendSysteem (BBS-VR)

- Beschikbaarstellend systeem PACS (producerende organisatie)   VerslagBeschikbaarstellendSysteem (BBS-VB)

![https://informatiestandaarden.nictiz.nl/images/2/25/SystemenSysteemrollen_Raadplegen_Verslagen.png](../../../../assets/7c4d316d61bca8b07c2ea807397ffa4d2af4230ade7bbf692e486138148850d6.png)

<span id="Transacties-&amp;-Transactiegroepen"></span>
<span id="Z2.1.2|BB:RaadplegenVerslag-Transacties&amp;amp;Transactiegroepen"></span>

#### Transacties & Transactiegroepen

Het uitwisselen van gegevens tussen de verschillende systeemrollen gebeurt op basis van transacties, een verzameling van transacties (bijvoorbeeld een vraag- en antwoordbericht) vormt een zogeheten transactiegroep.

<span id="Samenhang-bedrijfsrollen,-activiteiten,-transacties,-systeemrollen-en-transactiegroepen"></span>
<span id="Z2.1.2|BB:RaadplegenVerslag-Samenhangbedrijfsrollen,activiteiten,transacties,systeemrollenentransactiegroepen"></span>

#### Samenhang bedrijfsrollen, activiteiten, transacties, systeemrollen en transactiegroepen

![https://informatiestandaarden.nictiz.nl/images/6/6d/Beeldbeschikbaarheid_Raadplegen_verslagen.png](../../../../assets/aaaabff8b41861089a92de37ec739368923e2e520ccaa2362618172ab2ad681a.png)

| Transactiegroep ; | Transacties ; | Systeemrol ; | Systeem ; | Bedrijfsrol ; | Publicatie ; |
| --- | --- | --- | --- | --- | --- |
| Raadplegen Verslagen ; | Raadplegen verslagen ; | BBS-VR ; | PACS/EPD ; | Radioloog/Behandelend arts ; | [V1.0.0-alpha.2](https://decor.nictiz.nl/pub/bbs/bbs-html-20240208T092809/tr-2.16.840.1.113883.2.4.3.11.60.133.4.26-2022-06-14T000000.html) ; |
| Beschikbaarstellen verslagen ; | BBS-VB ; | PACS ; | Radioloog ; | [V1.0.0-alpha.2](https://decor.nictiz.nl/pub/bbs/bbs-html-20240208T092809/tr-2.16.840.1.113883.2.4.3.11.60.133.4.27-2022-06-14T000000.html) ; |  |
