# 10.1.3 | Communicatiepatroon:  Push

<span id="_Toc51249024"></span>

<span id="1.-Use-case"></span>
<span id="10.1.3|Communicatiepatroon:Push-1.Usecase"></span>

## 1. Use case

Vanuit Twiin zijn verschillende communicatiepatronen beschreven voor gegevensuitwisseling. Hieronder staat een use case beschreven, waarin van het communicatiepatroon Push gebruik kan worden gemaakt. Dit is een invulling van ‘verzenden’.

Een zorgverlener besluit de cliënt die op dat moment bij hem/haar op bezoek is door te verwijzen. De zorgverlener stuurt bij de verwijzing direct de gegevens mee die hij/zij acht van belang te zijn bij de voortzetting van de behandeling.

<span id="2.-Applicatiediagram"></span>
<span id="10.1.3|Communicatiepatroon:Push-2.Applicatiediagram"></span>
<span id="_Toc51249025"></span>

## 2. Applicatiediagram

Het applicatiediagram geeft een overzicht van de applicatierollen en de gegevensstroom hiertussen.

![Push - Applicatiediagram.jpg](../../../assets/ff13ea979cc69e3a53b45442d43ecdc815ef915c023fc7a9380c40b8e0f0a210.jpg)

Het communicatiepatroon Push A beschrijft een push mechanisme waarin direct de gegevens gestuurd worden van zorgverlener A naar zorgverlener B.   
 Er zijn verschillende generieke functies nodig om een transactie te bewerkstelligen. Deze beschrijving is een, maar niet per se dé manier om dit communicatiepatroon in te vullen. Vaak is er een keuze om bepaalde functionaliteit in het GTK te beleggen waar het ook in het XIS kan. Generieke functies zijn in bovenstaand diagram apart gezet -om te benadrukken dat het gebruik hiervan nodig is- maar de implementatie hiervan zou onderdeel van het XIS, het GTK of een centrale gemeenschappelijke voorziening kunnen zijn.

<span id="3.-Benodigde-generieke-functies"></span>
<span id="10.1.3|Communicatiepatroon:Push-3.Benodigdegeneriekefuncties"></span>

## 3. Benodigde generieke functies

Voor de geïndexeerde uitwisseling zijn de volgende generieke functies nodig.

- [10.2.1 | Generieke functie - Identificatie en Authenticatie](../10-2-kern-volume-0b-generieke-functies/10-1-7-generieke-functie-identificatie-en-authenti.md)

- [10.2.2 | Generieke functie - Autorisatie](../10-2-kern-volume-0b-generieke-functies/10-1-6-generieke-functie-autorisatie.md)

- [10.2.4 | Generieke functie - Logging](../10-2-kern-volume-0b-generieke-functies/10-1-9-generieke-functie-logging.md)

- [10.2.5 | Generieke functie - Adressering](../10-2-kern-volume-0b-generieke-functies/10-7-8-generieke-functie-adressering.md)

- [10.2.7 | Generieke functie - Netwerkbeveiliging](../10-2-kern-volume-0b-generieke-functies/10-1-12-generieke-functie-netwerkbeveiliging.md)
