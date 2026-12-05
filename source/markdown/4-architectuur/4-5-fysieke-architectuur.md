# 4.5 | Fysieke architectuur

De fysieke architectuur beschrijft de uitvoerbare elementen waarmee de oplossing bereikt kan worden. Twiin maakt zelf geen fysieke oplossingen als het gaat om applicaties of technische infrastructuur - dat is aan de leveranciers van oplossingen. Twiin legt de specificaties vast waaraan de oplossingen moeten voldoen.

Dit onderdeel wordt gebruikt om in te gaan op de producten van Twiin of de ingerichte structuren die bestaan in de samenwerking van de Twiin Organisatie.

<span id="Structuur-afsprakenstelsel"></span>
<span id="4.5|Fysiekearchitectuur-Structuurafsprakenstelsel"></span>

## Structuur afsprakenstelsel

Twiin sluit aan bij het interoperabiliteitsmodel. In onderstaande weergave is inzichtelijk gemaakt hoe de lagen van het Nictiz-model en de indeling van het afsprakenstelsel samenhangen.

![Twiin-Lagenmodel.png](../../assets/fc78e290f3962678284ba543dfe7d8572a8b8baa771c4083e768003e92ea478f.png)

<span id="Solution-architectuur"></span>
<span id="4.5|Fysiekearchitectuur-Solutionarchitectuur"></span>

## Solution architectuur

<span id="Technische-kern:-generiek"></span>
<span id="4.5|Fysiekearchitectuur-Technischekern:generiek"></span>

### Technische kern: generiek

De technische uitwerking van de communicatiepatronen, de transactieschema’s en de transacties zijn ondergebracht in het onderdeel [10 | Technische kern](../10-technische-kern-1-2-0.md) van het afsprakenstelsel.

In de technische kern staan de generieke aspecten van de uitgewerkte afspraken en eisen. De solution architectuur is zoveel mogelijk onderverdeeld in herbruikbare bouwblokken. Dit om flexibiliteit te behouden bij het steeds verder groeien van het Twiin Afsprakenstelsel en om de complexiteit zoveel mogelijk te reduceren.

Het hergebruik wordt ook op een andere wijze ingevuld: er wordt verwezen naar standaarden en normen wanneer dat mogelijk is.

<span id="Implementatiewijzer:-specifiek"></span>
<span id="4.5|Fysiekearchitectuur-Implementatiewijzer:specifiek"></span>

### Implementatiewijzer: specifiek

In de implementatiewijzer van de zorgtoepassingen staan de specifieke afspraken en eisen die horen bij een bepaalde zorgtoepassing. Vanuit de zorgtoepassingen worden generieke elementen in de technische kern hergebruikt (hier wordt naar verwezen). Het geheel voor de zorgtoepassingen van Twiin bestaat dan uit actoren en communicatiepatronen die uitgewerkt zijn in transactieschema's en PvE’s.

<span id="Samenwerking"></span>
<span id="4.5|Fysiekearchitectuur-Samenwerking"></span>

## Samenwerking

De technische kern bevat de generieke solution architectuur waarin technische afspraken zijn opgenomen. Deze technische afspraken worden geschreven in werkgroepen waarin diverse betrokken partijen samenwerken.

De verschillende rollen hebben in de governance van het Twiin Afsprakenstelsel een plek gekregen: voor alle verantwoordelijkheden en afspraken zie: [6 | Governance](../6-governance.md) en [8 | Diensten](../8-diensten.md) en [9 | Voorwaarden](../9-voorwaarden.md) .

<span id="Release-Twiin-Afsprakenstelsel"></span>
<span id="4.5|Fysiekearchitectuur-ReleaseTwiinAfsprakenstelsel"></span>

## Release Twiin Afsprakenstelsel

Een release van het Twiin Afsprakenstelsel bestaat uit de afspraken waaraan partijen zich committeren en die ook daadwerkelijk geïmplementeerd kunnen worden. Bij het uitbrengen van releases stemt Twiin af met de aangesloten partijen.

<span id="Ondersteuning"></span>
<span id="4.5|Fysiekearchitectuur-Ondersteuning"></span>

### Ondersteuning

Het is niet altijd mogelijk om (direct of op korte termijn) te voldoen aan de gemeenschappelijke afspraken om uit te wisselen. Verschillen moeten dan overbrugd worden. Het Twiin Afsprakenstelsel biedt een aantal ‘brug functies’:

- Twiin heeft een groeimodelgemaakt dat de Twiin Deelnemers helpt om te gaan voldoen aan het Twiin Afsprakenstelsel en te komen tot validatie.

- De deelnemersovereenkomst met samenwerkingsvoorwaarden. Zolang de Twiin Deelnemer nog niet is gevalideerd, kan de Twiin Deelnemer enkel in beperkt verband op basis van de Samenwerkingsvoorwaarden de zorgtoepassingen van twiin uitwisselen ([Samenwerkingsvoorwaarden](../1-leeswijzer/1-2-begrippen/begrip-samenwerkingsvoorwaarden.md) zoals omschreven in artikel 3 van de [Deelnemersovereenkomst](../6-governance/6-1-deelnemersovereenkomst.md)).

- Twiin Dienstverlener: om zorgaanbieders te ondersteunen bij het voldoen aan het Twiin Afsprakenstelsel en samenwerkingsvoorwaarden te beheren.

<span id="Ontwikkelsupplement"></span>
<span id="4.5|Fysiekearchitectuur-Ontwikkelsupplement"></span>

### Ontwikkelsupplement

Het Twiin Afsprakenstelsel bevat afspraken die daadwerkelijk geïmplementeerd kunnen worden. Om ook ruimte te geven aan toekomstige ontwikkelingen en alvast afspraken uit te werken die in de toekomst liggen - en deze ook te publiceren - heeft Twiin het [ontwikkelsupplement](https://ontwikkelsupplement.twiin.nl/) gerealiseerd. Dit ontwikkelsupplement volgt zoveel mogelijk de indeling van het Twiin Afsprakenstelsel maar kan - in verschillende niveaus van volwassenheid - incompleet uitgewerkte onderdelen bevatten. Het Ontwikkelsupplement kent geen vaststaand releasebeleid.
