# 10.1 | Kern Volume 0a - Communicatiepatroon Overview

Voor het delen en uitwisselen (beschikbaar stellen) van data heeft Twiin vier communicatiepatronen uitgewerkt (zie ook [4.4 | Logische architectuur](../4-architectuur/4-4-logische-architectuur.md)). De communicatiepatronen vallen uiteen in twee typen gegevensuitwisselingen. Functioneel ziet dit onderscheid op de initiator van de communicatie. Het gaat hierbij om verzenden en raadplegen. Is de initiator de houder van de gegevens dan wordt gesproken over ‘verzenden’. Is de initiator niet de houder van de gegevens dan wordt functioneel gesproken over ‘raadplegen’. Dit onderscheid in typen gegevensuitwisselingen is ook een juridisch onderscheid. De wet stelt bijzondere eisen aan een elektronisch uitwisselingssysteem zoals bedoeld in de Wabvpz. Bij het raadpleegbaar maken van gegevens is sprake van een elektronisch uitwisselingssysteem. Dit is verder uitgelegd in het [juridische kader](../7-juridische-context/7-1-juridisch-kader.md) onder het kopje Wabvpz.

In dit volume 0 wordt op logisch niveau een overzicht gegeven van de communicatiepatronen tussen de GtK's (Gevalideerde Twiin Knooppunten) en generieke functies. Dit volume is voor een breed publiek (informatiemanagers, architecten) geschreven in het Nederlands.

In de zorgtoepassingen wordt bepaald hoe een functionele use case het beste ingevuld kan worden met één of meerdere communicatiepatronen.

**Overzicht communicatiepatronen:**

- [10.1.1 | Communicatiepatroon: Pull](10-1-kern-volume-1-uitwisselpatroon-overview/10-1-5-uitwisselpatroon-pull-gerichte-bevraging.md)

- [10.1.2 | Communicatiepatroon: Indexed Pull](10-1-kern-volume-1-uitwisselpatroon-overview/10-1-2-uitwisselpatroon-indexed-pull-geindexeerde-.md)

- [10.1.3 | Communicatiepatroon: Push](10-1-kern-volume-1-uitwisselpatroon-overview/10-1-3-uitwisselpatroon-push-versturen.md)

- [10.1.4 | Communicatiepatroon: Notified Pull](10-1-kern-volume-1-uitwisselpatroon-overview/10-1-4-uitwisselpatroon-notified-pull-versturen-no.md)

Een communicatiepatroon kan daarnaast verschillende technische uitwerkingen hebben namelijk SOAP (IHE XDS) gebaseerd of RESTful (HL7 FHIR) gebaseerd. In volume 1 worden wordt de technische uitwerking van de communicatiepatronen gedaan en eventuele technische varianten daarin.

![PushPull.png](../../assets/b7ea73b3949e4e30906639c3264a8cb597f52e88378cdc5b7924f8b26ef46a1a.png)
