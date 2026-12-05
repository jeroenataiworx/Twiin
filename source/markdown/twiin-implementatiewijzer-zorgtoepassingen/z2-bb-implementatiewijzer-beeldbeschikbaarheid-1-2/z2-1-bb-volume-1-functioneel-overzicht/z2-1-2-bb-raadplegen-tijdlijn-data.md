# Z2.1.1 | BB: Raadplegen Tijdlijn Data

Informatiestandaard alpha 2

[https://informatiestandaarden.nictiz.nl/wiki/Bbs:V1_alpha.2_Ontwerp_Beeldbeschikbaarheid](https://informatiestandaarden.nictiz.nl/wiki/Bbs:V1_alpha.2_Ontwerp_Beeldbeschikbaarheid)

Hoofdstuk 2.4 Usecase 3 Raadplegen Tijdlijn Data

<span id="Doel-en-Relevantie"></span>
<span id="Z2.1.1|BB:RaadplegenTijdlijnData-DoelenRelevantie"></span>

### Doel en Relevantie

Door de "tijdlijn radiologische onderzoeken" te raadplegen in de eigen werkomgeving krijgt de radioloog / behandelend arts inzicht in eerder uitgevoerde radiologische onderzoeken van de patiënt. Dit is essentieel voor het goed, veilig en verantwoord te laten verlopen van het radiologisch zorgproces. Beschikbaarheid van eerdere onderzoeken (beelden en verslagen) naast de meest actuele is relevant in elk zorgproces, waar beelden een rol spelen.

Indien dit gewenst is kunnen ook alleen radiologische onderzoeken die bij één zorginstelling van de patiënt beschikbaar zijn op de tijdlijn getoond worden (zie patient journey 2).

Voor het raadplegen van de tijdlijn is patiënttoestemming (vooraf of ad-hoc, im- of expliciet) verondersteld. In het geval dat de patiënt in een levensbedreigende situatie verkeert, niet aanspreekbaar is en er vooraf geen toestemming is vastgelegd dient een break-the-glass procedure te worden gevolgd.

<span id="Patient-journey"></span>
<span id="Z2.1.1|BB:RaadplegenTijdlijnData-Patientjourney"></span>

#### Patient journey

- Reguliere verwijzing (aangepast uit Kwaliteitsstandaard Beeldbeschikbaarheid)

Patiënt X met een bekende voorgeschiedenis meldt zich bij de huisarts met aanhoudende vermoeidheidsklachten. Op basis van haar anamnese en lichamelijk onderzoek besluit de huisarts een aantal bloedonderzoeken aan te vragen en een röntgenfoto van de longen van patiënt X in ziekenhuis A. De huisarts bespreekt de uitslagen van de onderzoeken met patiënt X. De bloedwaarden zijn normaal, maar in het verslag van de radioloog in ziekenhuis A staat dat er wat op de thoraxfoto is gezien, en dat nader onderzoek moet worden overwogen. De huisarts stelt een verwijzing voor naar de longarts. Gezien de wachttijden kiest patiënt X niet voor ziekenhuis A maar voor ziekenhuis B. Longarts B in ziekenhuis B ontvangt patiënt X op haar spreekuur. Ze luistert naar de klachten van de patiënt en leest de uitslagen van eerder uitgevoerde onderzoeken. Ook raadpleegt zij de tijdlijn radiologische onderzoeken.

- Raadplegen onderzoeken van specifieke zorgaanbieder (aangepast uit Kwaliteitsstandaard Beeldbeschikbaarheid)

In 2018 valt patiënt Y van zijn fiets en gaat naar de SEH. Ademen doet veel pijn. SEH-arts A laat een foto van zijn borst maken in ziekenhuis A. Hij blijkt een aantal gekneusde ribben te hebben. In 2020 wordt patiënt Y door zijn huisarts verwezen naar ziekenhuis B, omdat hij aanhoudende hoestklachten heeft. Longarts B laat een foto van zijn longen maken. Radioloog B, die de beelden beoordeelt, ziet een wit vlekje op de long. Dit zou een tumor kunnen zijn maar ook een litteken. Eerder onderzoek kan meer uitsluitsel geven. Patiënt Y geeft aan dat hij eerder in ziekenhuis A is geweest. De radioloog raadpleegt de "tijdlijn radiologische onderzoeken” voor ziekenhuis A en ziet de borstfoto uit 2018. Radioloog B kan het witte vlekje op de long vergelijken met de foto in 2018 en rapporteert aan de longarts dat het hoogstwaarschijnlijk gaat om een litteken.

<span id="Proces-en-Context-(pre--en-postproces)"></span>
<span id="Z2.1.1|BB:RaadplegenTijdlijnData-ProcesenContext(pre-enpostproces)"></span>

### Proces en Context (pre- en postproces)

<span id="Preproces"></span>
<span id="Z2.1.1|BB:RaadplegenTijdlijnData-Preproces"></span>

#### Preproces

- De radioloog / behandelend arts heeft een behandelrelatie met de patiënt.

- De radioloog / behandelend arts wil eerder uitgevoerde radiologische onderzoeken betrekken om tot een beter en vollediger oordeel, verslag en advies te komen, dan zonder het geval zou zijn.

<span id="Proces"></span>
<span id="Z2.1.1|BB:RaadplegenTijdlijnData-Proces"></span>

#### Proces

- De radioloog / behandelend arts raadpleegt de "tijdlijn radiologische onderzoeken"

Een verzoek om een tijdlijn mag niet zonder meer naar andere zorgaanbieders gestuurd worden. Enige zekerheid moet er zijn dat de betreffende zorgaanbieder daadwerkelijk (tijdlijn)gegevens van de patiënt heeft / kan opleveren. Hiertoe dient er eerst ‘gelokaliseerd’ te worden. Dit kan op verschillende manieren:

- Uitvragen bij de patiënt welke andere zorgaanbieders (mogelijk) relevante gegevens over hem/haar hebben.

- Het raadplegen van een patiëntenindex, waarin zorgaanbieders hebben geregistreerd dat er gegevens over de patiënt beschikbaar zijn, bijvoorbeeld door het raadplegen van een regionale XDS registry. De ‘open autorisatievraag’ van Mitz biedt ook een vorm van lokalisatie, waarin het antwoord van Mitz een lijst met zorgaanbieders oplevert waar (tijdlijn)gegevens geraadpleegd mogen worden. Let op dat indices alleen gegevens mogen opleveren als daar uitdrukkelijke toestemming van de patiënt voor is.

<span id="Postproces"></span>
<span id="Z2.1.1|BB:RaadplegenTijdlijnData-Postproces"></span>

#### Postproces

- De radioloog / behandelend arts krijgt de tijdlijn beschikbaar in zijn eigen werkomgeving als onderdeel van zijn workflow en geïntegreerd in het lokale patiëntendossier (EPD) én in het beeldendossier van de patiënt (PACS).

- De radioloog / behandelend arts ziet alle intern en extern (van één of meerdere zorgaanbieders) uitgevoerde radiologisch onderzoeken eenmalig in de tijdlijn.

- De radioloog / behandelend arts kan als volgende stap de beelden en verslagen van de getoonde onderzoeken raadplegen.

<span id="Bedrijfsrollen-en-UML-activity-diagram"></span>
<span id="Z2.1.1|BB:RaadplegenTijdlijnData-BedrijfsrollenenUMLactivitydiagram"></span>

### Bedrijfsrollen en UML activity diagram

| Bedrijfsrol (actor) ; | Beschrijving bedrijfsrol ; |
| --- | --- |
| Radioloog ; | Stelt tijdlijn data beschikbaar ; |
| Radioloog / Behandelend arts ; | Raadpleegt tijdlijn data ; |

![afbeelding-20231004-112904.png](../../../../assets/9da4991a2dfa381db34ca355ac91f47b4a637abeca62d83d5dc4c1c97c449b8e.png)

<span id="Informatieoverdracht"></span>
<span id="Z2.1.1|BB:RaadplegenTijdlijnData-Informatieoverdracht"></span>

### Informatieoverdracht

<span id="Systemen-&amp;-Systeemrollen"></span>
<span id="Z2.1.1|BB:RaadplegenTijdlijnData-Systemen&amp;amp;Systeemrollen"></span>

#### Systemen & Systeemrollen

Systemen:

- PACS/EPD van de raadplegende organisatie

- PACS van de beschikbaarstellende, producerende organisatie

Systeemrollen:

- Raadplegend Systeem EPD / PACS   TijdlijnDataRaadplegendSysteem (BBS-TDR)

- Beschikbaarstellend systeem PACS (producerende organisatie)   TijdlijnDataBeschikbaarstellendSysteem (BBS-TDB)

![afbeelding-20231004-112958.png](../../../../assets/243d41bf386e3667a4410de0c09869f2697b2ce6f8452cf3e8cd32ec52976c88.png)

<span id="Transacties-&amp;-Transactiegroepen"></span>
<span id="Z2.1.1|BB:RaadplegenTijdlijnData-Transacties&amp;amp;Transactiegroepen"></span>

#### Transacties & Transactiegroepen

Het uitwisselen van gegevens tussen de verschillende systeemrollen gebeurt op basis van transacties, een verzameling van transacties (bijvoorbeeld een vraag- en antwoordbericht) vormt een zogeheten transactiegroep.

<span id="Samenhang-bedrijfsrollen,-activiteiten,-transacties,-systeemrollen-en-transactiegroepen"></span>
<span id="Z2.1.1|BB:RaadplegenTijdlijnData-Samenhangbedrijfsrollen,activiteiten,transacties,systeemrollenentransactiegroepen"></span>

#### Samenhang bedrijfsrollen, activiteiten, transacties, systeemrollen en transactiegroepen

![afbeelding-20231004-113037.png](../../../../assets/020cf73b1bdc4d06d30a431b76baf83913b90c622cbbb171dd2c6e3c0cd0b3df.png)

| Transactiegroep ; | Transacties ; | Systeemrol ; | Systeem ; | Bedrijfsrol ; | Publicatie ; |
| --- | --- | --- | --- | --- | --- |
| Raadplegen tijdlijn data ; | Raadplegen tijdlijn data ; | BBS-TDR ; | PACS/EPD ; | Radioloog/Behandelend arts ; | [V1.0.0-alpha.2](https://decor.nictiz.nl/pub/bbs/bbs-html-20240208T092809/tr-2.16.840.1.113883.2.4.3.11.60.133.4.2-2022-06-13T000000.html) ; |
| Beschikbaarstellen tijdlijn data ; | BBS-TDB ; | PACS ; | Radioloog ; | [V1.0.0-alpha.2](https://decor.nictiz.nl/pub/bbs/bbs-html-20240208T092809/tr-2.16.840.1.113883.2.4.3.11.60.133.4.2-2022-06-13T000000.html) ; |  |
