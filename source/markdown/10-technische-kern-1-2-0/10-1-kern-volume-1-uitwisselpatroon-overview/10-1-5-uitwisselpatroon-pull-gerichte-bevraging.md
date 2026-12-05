# 10.1.1 | Communicatiepatroon: Pull

<span id="1.-Use-case"></span>
<span id="10.1.1|Communicatiepatroon:Pull-1.Usecase"></span>

## 1. Use case

Vanuit Twiin zijn verschillende communicatiepatronen beschreven voor gegevensuitwisseling, hieronder staat een use case beschreven die van het communicatiepatroon Pull gebruik zou kunnen maken.

Een cliënt onder behandeling bij een specialist geeft aan dat er reeds een specifieke type dataset van hem/haar beschikbaar is bij een andere zorgaanbieder. De zorgverlener wil direct die gegevens ophalen bij die specifieke zorgaanbieder.

De ‘gerichte bevraging’ biedt een oplossing voor de ‘juridische pull’", waarbij gegevens door de raadplegende organisatie bij de beschikbaarstellende organisatie kan worden opgevraagd. Van de raadplegende organisatie wordt verwacht dat alleen gegevens opgevraagd worden die noodzakelijk zijn in de context. Van de beschikbaarstellende organisatie wordt verwacht dat alleen gegevens worden opgeleverd waar expliciete toestemming van de cliënt voor is gegeven.

<span id="2.-Applicatiediagram"></span>
<span id="10.1.1|Communicatiepatroon:Pull-2.Applicatiediagram"></span>

## 2. Applicatiediagram

Het applicatiediagram geeft een overzicht van de applicatierollen en de gegevensstroom hiertussen.

![Gerichte bevraging.jpg](../../../assets/6f5183f3906f4f56a4df36dbcf9a258b7b179235a198b019ebbbc2d7847171c9.jpg)

In bovenstaand applicatiediagram is globaal beschreven *wat* in de basis de bedoeling is. Verder in de uitwerking van de technische kern worden verschillende technieken beschreven in sequence transactiediagrammen om aan te geven *hoe* er tot een daadwerkelijke uitwisseling van data gekomen kan worden. De beschrijving hieronder is een, maar niet per se dé manier om dit communicatiepatroon in te vullen. Vaak is er een keuze om bepaalde functionaliteit in het GTK te beleggen waar het ook in het XIS kan. Generieke functies zijn in bovenstaand diagram apart gezet -om te benadrukken dat het gebruik hiervan nodig is- maar de implementatie hiervan zou onderdeel van het XIS, het GTK of een centrale gemeenschappelijke voorziening kunnen zijn.

- Vanuit een raadplegend XIS wordt aan het raadplegende GTK waarop hij aangesloten is een vraag gesteld. Hoe dit precies gebeurt valt buiten de scope van Twiin om te beschrijven.

- Het raadplegende GTK gebruikt de gemeenschappelijke voorzieningen om het vervolg te bepalen.

- Het raadplegende GTK stuurt de vraag door naar het bron-GTK.

- Het bron GTK controleert de medische autorisatie en de cliënttoestemming bij de gemeenschappelijke voorzieningen.

- Het bron GTK stuurt de vraag door aan het bron-XIS. Hoe dit precies gebeurt valt buiten de scope van Twiin om te beschrijven.

- Het bron XIS geeft de gevraagde data terug aan het bron-GTK. Hoe dit precies gebeurt valt buiten de scope van Twiin om te beschrijven.

- Het bron GTK stuurt het antwoord door aan het raadplegende GTK.

- Het raadplegende GTK geeft het antwoord terug aan het raadplegende XIS. Hoe dit precies gebeurt valt buiten de scope van Twiin om te beschrijven.

<span id="3.-Benodigde-generieke-functies"></span>
<span id="10.1.1|Communicatiepatroon:Pull-3.Benodigdegeneriekefuncties"></span>

## 3. Benodigde generieke functies

Voor de geïndexeerde uitwisseling zijn de volgende generieke functies nodig.

- [10.2.1 | Generieke functie - Identificatie en Authenticatie](../10-2-kern-volume-0b-generieke-functies/10-1-7-generieke-functie-identificatie-en-authenti.md)

- [10.2.2 | Generieke functie - Autorisatie](../10-2-kern-volume-0b-generieke-functies/10-1-6-generieke-functie-autorisatie.md)

- [10.2.3 | Generieke functie - Toestemming](../10-2-kern-volume-0b-generieke-functies/10-1-10-generieke-functie-toestemming.md)

- [10.2.4 | Generieke functie - Logging](../10-2-kern-volume-0b-generieke-functies/10-1-9-generieke-functie-logging.md)

- [10.2.5 | Generieke functie - Adressering](../10-2-kern-volume-0b-generieke-functies/10-7-8-generieke-functie-adressering.md)

- [10.2.6 | Generieke functie - Lokalisatie](../10-2-kern-volume-0b-generieke-functies/10-1-11-generieke-functie-lokalisatie.md)

- [10.2.7 | Generieke functie - Netwerkbeveiliging](../10-2-kern-volume-0b-generieke-functies/10-1-12-generieke-functie-netwerkbeveiliging.md)
