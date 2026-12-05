# PvE | Netwerkbeveiliging Twiin Deelnemer

De tekst in dit onderdeel bevat afspraken in opmaat naar het [Landelijk afsprakenstelsel voor gezondheidsgegevens](https://www.twiin.nl/landelijk-afsprakenstelsel).

De volgende netwerkbeveiligingseisen zijn van toepassing voor de Twiin Deelnemer. Toelichting over de opgenomen attributen is te vinden onder [1.3 | Schrijfwijze van objecten](../../1-leeswijzer/1-3-schrijfwijze-van-objecten.md).

<span id="Generieke-functie:-Netwerkbeveiliging-(Twiin-Deelnemer)"></span>
<span id="PvE|NetwerkbeveiligingTwiinDeelnemer-Generiekefunctie:Netwerkbeveiliging(TwiinDeelnemer)"></span>

## Generieke functie: Netwerkbeveiliging (Twiin Deelnemer)

| **TW-F-NB-002** ; | <span id="ICT-gereedheid-voor-bedrijfscontinuïteit"></span><span id="PvE\|NetwerkbeveiligingTwiinDeelnemer-ICT-gereedheidvoorbedrijfscontinuïteit"></span>ICT-gereedheid voor bedrijfscontinuïteit |
| --- | --- |
| **Legacy code** ; | M101 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-002 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | De Twiin Deelnemer ZOU een exitstrategie MOETEN opstellen om over te stappen naar een andere GTK Leverancier waarbij rekening gehouden is met: ;     Een opzegtermijn die voldoende is om te migreren ;     Logging, data en configuratiegegevens worden pas verwijderd na succesvolle migratie ;     Een onafhankelijke partij controleert of alle data succesvol gemigreerd is ;     Daarnaast ZOU een Twiin Deelnemer een Disaster recovery plan MOETEN opstellen waarin is vastgelegd: ;     Welke partijen zijn essentieel voor de bedrijfsvoering ;     Alternatieven voor leveranciers en distributiekanalen ;     Communicatiekanalen naar Twiin Deelnemers ;     Stappenplan voor herstel. ; |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | Twiin Deelnemer ; |
| **Referenties** ; | NEN7510-1:2024 A.5.30 ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Externe verklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-003** ; | <span id="Contractuele-afspraken"></span><span id="PvE\|NetwerkbeveiligingTwiinDeelnemer-Contractueleafspraken"></span>Contractuele afspraken |
| --- | --- |
| **Legacy code** ; | M102 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-003 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | Twiin Deelnemer ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Zelfverklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-005** ; | <span id="Multi-factor-authentication"></span><span id="PvE\|NetwerkbeveiligingTwiinDeelnemer-Multi-factorauthentication"></span>Multi-factor authentication |
| --- | --- |
| **Legacy code** ; | M104 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-005 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Deze eis gaat specifiek over persoonsgebonden accounts die nodig zijn voor veilig netwerk. Bijvoorbeeld beheeraccounts op switches, firewalls en andere componenten. ; |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | Twiin Deelnemer ; |
| **Referenties** ; | NEN7510-1:2024 A.8.5 ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Externe verklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-006** ; | <span id="Proactieve-maatregelen"></span><span id="PvE\|NetwerkbeveiligingTwiinDeelnemer-Proactievemaatregelen"></span>Proactieve maatregelen |
| --- | --- |
| **Legacy code** ; | M105 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-006 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | De pentest MOET worden uitgevoerd volgens de MIAUW-methodiek of daarmee vergelijkbare industriestandaard, zoals de NIS2-richtlijnen, ISO27001, ENISA guidelines of OWASP-methodes ; |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | Twiin Deelnemer ; |
| **Referenties** ; | [https://github.com/brennodewinter/Informatiebeveiligingsonderzoek](https://github.com/brennodewinter/Informatiebeveiligingsonderzoek) ; [https://open.overheid.nl/documenten/cfc25920-0a72-4f57-83b6-5070e63dbc72/file](https://open.overheid.nl/documenten/cfc25920-0a72-4f57-83b6-5070e63dbc72/file) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Zelfverklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-007** ; | <span id="Data-Loss-Prevention"></span><span id="PvE\|NetwerkbeveiligingTwiinDeelnemer-DataLossPrevention"></span>Data Loss Prevention |
| --- | --- |
| **Legacy code** ; | M106 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-007 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | ZOU MOETEN ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | Twiin Deelnemer ; |
| **Referenties** ; | NEN7510-1:2024 A.8.12 ; |
| **Toetsingscategorie** ; | Geen ; |
| **Toetsingsvorm** ; | Externe verklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-008** ; | <span id="Awareness"></span><span id="PvE\|NetwerkbeveiligingTwiinDeelnemer-Awareness"></span>Awareness |
| --- | --- |
| **Legacy code** ; | M107 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-008 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | ZOU MOETEN ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | Twiin Deelnemer ; |
| **Toetsingscategorie** ; | Geen ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-009** ; | <span id="Beperk-web-based-content"></span><span id="PvE\|NetwerkbeveiligingTwiinDeelnemer-Beperkweb-basedcontent"></span>Beperk web-based content |
| --- | --- |
| **Legacy code** ; | M108 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-009 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Systemen beschermen om te voorkomen dat zedoor malware worden gecompromitteerd en om toegang tot ongeoorloofde internetbronnen tevoorkomen. ; |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | Twiin Deelnemer ; |
| **Referenties** ; | NEN7510-1:2024 A.8.23 ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Externe verklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-010** ; | <span id="Scannen-van-kwetsbaarheden"></span><span id="PvE\|NetwerkbeveiligingTwiinDeelnemer-Scannenvankwetsbaarheden"></span>Scannen van kwetsbaarheden |
| --- | --- |
| **Legacy code** ; | M109 / M231 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-010 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK Twiin Deelnemer ; |
| **Referenties** ; | NEN7510-1:2024 A.8.24, A.8.8 [9.4 \| Voorwaarden GTK](../../9-voorwaarden/9-3-voorwaarden-gtk.md) 9.4 (1.4) Netwerk ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Externe verklaring ; |
| **Niveau** ; | Generiek ; |
