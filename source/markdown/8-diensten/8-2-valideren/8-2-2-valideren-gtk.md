# 8.2.2 | Validatie GTK

<span id="Omschrijving-van-de-dienst"></span>
<span id="8.2.2|ValidatieGTK-Omschrijvingvandedienst"></span>

## Omschrijving van de dienst

Wanneer een [GTK Leverancier](../../1-leeswijzer/1-2-begrippen/begrip-gtk-leverancier.md) kenbaar maakt gereed te zijn voor uitwisseling van een zorgtoepassing start de Validatie. De dienst Validatie heeft als doel de GTK Leverancier te begeleiden bij het validatieproces.

Een leverancier van een GTK dient deze per zorgtoepassing te laten valideren door Twiin.

<span id="Doelstelling"></span>
<span id="8.2.2|ValidatieGTK-Doelstelling"></span>

## Doelstelling

De doelstelling van de dienst Validatie GTK is om op een zorgvuldige en beheerste wijze te gebruiken applicaties binnen Twiin te valideren. GTK Leveranciers moeten zorgen dat hun GTK voldoet aan de [Voorwaarden](../../9-voorwaarden/9-3-voorwaarden-gtk.md) genoemd in het Twiin Afsprakenstelsel om dit vertrouwen te kunnen waarborgen.

<span id="Toegevoegde-waarde"></span>
<span id="8.2.2|ValidatieGTK-Toegevoegdewaarde"></span>

## Toegevoegde waarde

Met een validatie toont een GTK Leverancier aan zijn klanten aan dat zijn applicatie voldoet aan de eisen die het Twiin Afsprakenstelsel stelt aan het GTK voor de betreffende zorgtoepassing. Twiin begeleidt het Proces Validatie van het GTK en controleert of deze aan alle eisen voldoet. Doordat Twiin alle validatieprocessen begeleidt, profiteren GTK Leveranciers direct van deze kennis en ervaring. Doordat alle GTK’s op dezelfde wijze worden getoetst, kunnen klanten van de GTK Leverancier erop vertrouwen dat het GTK aan alle eisen voldoet. Twiin kan eventuele generieke problemen in het Proces Validatie snel herkennen en daarvoor oplossingen zoeken.

De dienst Validatie GTK beschrijft de stappen om applicaties te valideren zodat deze binnen Twiin als GTK gebruikt kunnen worden.

<span id="Verantwoordelijkheden"></span>
<span id="8.2.2|ValidatieGTK-Verantwoordelijkheden"></span>

## Verantwoordelijkheden

Diverse partijen hebben verantwoordelijkheden en taken in het Proces Validatie GTK:

- De GTK Leverancier is verantwoordelijk voor het implementeren van de voorwaarden die het Twiin Afsprakenstelsel stelt. Hij stelt de benodigde documentatie en bewijsstukken beschikbaar voor de toetsing.

- Een [Twiin Casemanager](../../1-leeswijzer/1-2-begrippen/begrip-twiin-casemanager.md) voert de volgende taken uit bij het Proces Validatie GTK:   Houdt het intakegesprek en geeft informatie over de procedure en vereisten.   Administreert het validatiedossier en controleert op de volledigheid ervan.   Controleert of voldaan wordt aan de voorwaarden.   Stelt het advies op.

- Het Twiin Bestuur beoordeelt de validatie o.b.v. het advies van de Twiin Casemanager en geeft een Bewijs van Validatie GTK uit.

<span id="Hervalideren"></span>
<span id="8.2.2|ValidatieGTK-Hervalideren"></span>

## Hervalideren

Het Bewijs van Validatie GTK is enkel van toepassing op de gevalideerde versie van het GTK.

Het opnieuw doorlopen van de dienst Validatie vindt plaats:

- Tijdig voor het verlopen van de geldigheid van de validatie. De geldigheidsduur wordt meegegeven in het Bewijs van Validatie GTK.

- Bij grote wijzigingen in de voorwaarden die worden gesteld.

- Bij nieuwe versies (major release) van het GTK zelf.

- Als dat vereist is door de Twiin Organisatie op basis van de dienst [Handhaving](../8-4-handhaving.md).

<span id="Toelichting-Proces-Valideren-GTK"></span>
<span id="8.2.2|ValidatieGTK-ToelichtingProcesValiderenGTK"></span>

## Toelichting Proces Valideren GTK

| Aanmelden ; |  |
| --- | --- |
| Input ; | Besluit van een leverancier dat zijn GTK gereed is voor validatie van een zorgtoepassing ; |
| Activiteit ; | Een huidige of nieuwe GTK Leverancier meldt zich bij Twiin met een verzoek tot (uitbreiding) validatie. ; |
| Output ; | Informatie over de nieuwe leverancier, GTK en zorgtoepassing ; |
| Wie? ; | GTK Leverancier ; |

| Intake ; |  |
| --- | --- |
| Input ; | Intake van een nieuwe GTK of nieuwe zorgtoepassing ; |
| Activiteit ; | Twiin houdt een intake en informeert de verzoekende partij over procedure en voorwaarden. ;   Hierbij zal ook kenbaar gemaakt worden waar een leverancier gedurende het proces met zijn vragen terecht kan. ; |
| Output ; | Samenvatting van intake en plan voor vervolg ; |
| Wie? ; | Twiin Casemanager ;     GTK Leverancier ; |

| Testen door leverancier ; |  |
| --- | --- |
| Input ; | GTK inclusief testscript en testomgeving van Twiin ; |
| Activiteit ; | Leverancier ontvangt een account voor de Twiin validatieomgeving van de zorgtoepassing. ;     Leverancier koppelt zijn GTK aan de Twiin validatieomgeving van de zorgtoepassing. ;     Leverancier doorloopt de testscenario's van de desbetreffende zorgtoepassing. ;     Leverancier voegt de documentatie toe behorend bij de generieke voorwaarden indien het een nieuw GTK betreft ;     De volgende testfases worden doorlopen: ;     Testen van de inhoud van berichten ;     Testen van de gehele keten op de validatieomgeving , zoals beschreven in de implementatiehandleiding van de desbetreffende zorgtoepassing, ; |
| Output ; | Beide testfases zijn met succes doorlopen en het beoordelen van de output kan starten. ; |
| Wie? ; | Twiin Casemanager ;     GTK Leverancier ; |

| Validatie ; |  |
| --- | --- |
| Input ; | Testresultaten en aangeleverde documentatie ; |
| Activiteit ; | Gedurende de validatie zullen de resultaten uit de testfase gecontroleerd worden. Als alle testen die benodigd zijn voor validatie goed zijn afgerond kan het advies worden afgegeven om de applicatie het predicaat 'Twiin Gevalideerd' te geven. ; |
| Output ; | Beoordeling van de testresultaten en aangeleverde documentatie met een advies ; |
| Wie? ; | Twiin Casemanager ;     Twiin Organisatie ;     GTK Leverancier ; |

| Beoordeling advies ; |  |
| --- | --- |
| Input ; | Advies naar aanleiding van de beoordeling van de testresultaten en aangeleverde documentatie ; |
| Activiteit ; | Bestuur van Twiin beoordeelt de testresultaten en aangeleverde documentatie o.b.v. het advies van de Twiin Casemanager. ; |
| Output ; | Besluit, positief of negatief, over validatie GTK door Twiin, inclusief een periode dat de validatie van kracht blijft en een hervalidatie benodigd is. ; |
| Wie? ; | Twiin Bestuur ; |

| Definitief maken validatie ; |  |
| --- | --- |
| Input ; | Positief besluit validatie GTK door Twiin Bestuur ; |
| Activiteit ; | Leverancier GTK ontvangt een Bewijs van Validatie GTK ; |
| Output ; | Bewijs van Validatie GTK voor één of meer Zorgtoepassingen ; |
| Wie? ; | Twiin Bestuur ;     GTK Leverancier ; |
