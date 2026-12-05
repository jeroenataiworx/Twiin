# Z2.1.3 | BB: Raadplegen Beeld

Informatiestandaard alpha 2

[https://informatiestandaarden.nictiz.nl/wiki/Bbs:V1_alpha.2_Ontwerp_Beeldbeschikbaarheid](https://informatiestandaarden.nictiz.nl/wiki/Bbs:V1_alpha.2_Ontwerp_Beeldbeschikbaarheid)

Hoofdstuk 2.6 Usecase 5 Raadplegen Beeld

<span id="Doel-en-Relevantie"></span>
<span id="Z2.1.3|BB:RaadplegenBeeld-DoelenRelevantie"></span>

### Doel en Relevantie

De radioloog / behandelend arts raadpleegt relevante beelden om tot een beter en vollediger oordeel, verslag en advies te komen, dan zonder het geval zou zijn. Dit is essentieel voor het goed, veilig en verantwoord te laten verlopen van het radiologisch zorgproces. Beschikbaarheid van eerdere onderzoeken (beelden en verslagen) naast de meest actuele is relevant in elk zorgproces, waar beelden een rol spelen. De radioloog / behandelend arts raadpleegt beelden via de tijdlijn radiologische onderzoeken. Voor het raadplegen van beelden via de tijdlijn is patiënttoestemming (vooraf of ad-hoc, in- of expliciet) verondersteld.

<span id="Patient-journey"></span>
<span id="Z2.1.3|BB:RaadplegenBeeld-Patientjourney"></span>

#### Patient journey

Reguliere verwijzing (vervolg op patient journey 1 uit usecase 3) (binnen Twiin ZT BB [Z2.1.1 | BB: Raadplegen Tijdlijn Data](z2-1-2-bb-raadplegen-tijdlijn-data.md) journey 1)

Longarts B raadpleegt de tijdlijn radiologische onderzoeken en haalt het onderzoek uit ziekenhuis A op. Samen met de patiënt bekijkt ze de thoraxfoto uit ziekenhuis A en wat radioloog A daarop heeft gezien. Ze besluit tot het aanvragen van een CT thorax om beter te bepalen wat er in de longen zit, en wat kan worden uitgesloten.

<span id="Proces-en-Context-(pre--en-postproces)"></span>
<span id="Z2.1.3|BB:RaadplegenBeeld-ProcesenContext(pre-enpostproces)"></span>

### Proces en Context (pre- en postproces)

<span id="Preproces"></span>
<span id="Z2.1.3|BB:RaadplegenBeeld-Preproces"></span>

#### Preproces

Via tijdlijn:

- Usecase 3 Raadplegen tijdlijn data.

- De radioloog / behandelend arts ziet op de tijdlijn een eerder onderzoek waarvan hij de beelden wil raadplegen.

Buiten tijdlijn:

- De radioloog / behandelend arts is op de hoogte van een eerder onderzoek waarvan hij de beelden wil raadplegen.

<span id="Proces"></span>
<span id="Z2.1.3|BB:RaadplegenBeeld-Proces"></span>

#### Proces

- De radioloog / behandelend arts raadpleegt de beelden via de tijdlijn radiologische onderzoeken.

<span id="Postproces"></span>
<span id="Z2.1.3|BB:RaadplegenBeeld-Postproces"></span>

#### Postproces

- De radioloog / behandelend arts ziet de opgehaalde beelden in zijn eigen werkomgeving.

<span id="Bedrijfsrollen-en-UML-activity-diagram"></span>
<span id="Z2.1.3|BB:RaadplegenBeeld-BedrijfsrollenenUMLactivitydiagram"></span>

### Bedrijfsrollen en UML activity diagram

| Bedrijfsrol (actor) ; | Beschrijving bedrijfsrol ; |
| --- | --- |
| Radioloog ; | Stelt beelden beschikbaar ; |
| Radioloog / Behandelend arts ; | Raadpleegt beelden ; |

![https://informatiestandaarden.nictiz.nl/images/1/11/UML_Activity_diagram_Raadplegen_Beeld.png](../../../../assets/093ad39a7e0b160e742ce90573854d3583217fed163fe890cbf9a33553cd1eb1.png)

<span id="Informatieoverdracht"></span>
<span id="Z2.1.3|BB:RaadplegenBeeld-Informatieoverdracht"></span>

### Informatieoverdracht

<span id="Systemen-&amp;-Systeemrollen"></span>
<span id="Z2.1.3|BB:RaadplegenBeeld-Systemen&amp;amp;Systeemrollen"></span>

#### Systemen & Systeemrollen

Systemen:

- PACS/EPD van de raadplegende organisatie

- PACS van de beschikbaarstellende, producerende organisatie

Systeemrollen:

- Raadplegend Systeem EPD / PACS   BeeldRaadplegendSysteem (BBS-BR)

- Beschikbaarstellend systeem PACS (producerende organisatie)   BeeldBeschikbaarstellendSysteem (BBS-BB)

![https://informatiestandaarden.nictiz.nl/images/d/d1/SystemenSysteemrollen_Raadplegen_Beelden.png](../../../../assets/ccf7c821c50a46daa617a135063d035c18e012abb6c70e588f4d7e5c07e0559a.png)

<span id="Transacties-&amp;-Transactiegroepen"></span>
<span id="Z2.1.3|BB:RaadplegenBeeld-Transacties&amp;amp;Transactiegroepen"></span>

#### Transacties & Transactiegroepen

Het uitwisselen van gegevens tussen de verschillende systeemrollen gebeurt op basis van transacties, een verzameling van transacties (bijvoorbeeld een vraag- en antwoordbericht) vormt een zogeheten transactiegroep.

<span id="Samenhang-bedrijfsrollen,-activiteiten,-transacties,-systeemrollen-en-transactiegroepen"></span>
<span id="Z2.1.3|BB:RaadplegenBeeld-Samenhangbedrijfsrollen,activiteiten,transacties,systeemrollenentransactiegroepen"></span>

#### Samenhang bedrijfsrollen, activiteiten, transacties, systeemrollen en transactiegroepen

![https://informatiestandaarden.nictiz.nl/images/0/06/Beeldbeschikbaarheid_RaadplegenBeelden.png](../../../../assets/4f97d0ebfc1dab4dc5bbeb16456cbb3f0e444c26d48a65021d0c09b507adb4e1.png)

| Transactiegroep ; | Transacties ; | Systeemrol ; | Systeem ; | Bedrijfsrol ; | Publicatie ; |
| --- | --- | --- | --- | --- | --- |
| Raadplegen Beelden ; | Raadplegen beelden ; | BBS-BR ; | PACS/EPD ; | Radioloog/Behandelend arts ; | [V1.0.0-alpha.2](https://decor.nictiz.nl/pub/bbs/bbs-html-20240208T092809/tr-2.16.840.1.113883.2.4.3.11.60.133.4.14-2022-06-13T000000.html) ; |
| Beschikbaarstellen beelden ; | BBS-BB ; | PACS ; | Radioloog ; | [V1.0.0-alpha.2](https://decor.nictiz.nl/pub/bbs/bbs-html-20240208T092809/tr-2.16.840.1.113883.2.4.3.11.60.133.4.14-2022-06-13T000000.html) ; |  |
