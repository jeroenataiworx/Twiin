# BgZ: PvE Ketentest-eisen

De eisen in dit hoofdstuk zijn niet nodig voor de Twiin-validatie van de zorgtoepassing. Deze eisen zijn wel nodig om te voldoen aan de ketentest, de informatiestandaard, de VIPP-eisen en eventuele andere functionele eisen. Toelichting over de opgenomen attributen is te vinden onder [1.3 | Schrijfwijze van objecten](../../../1-leeswijzer/1-3-schrijfwijze-van-objecten.md).

<span id="BgZ:-Ketentest-eisen"></span>
<span id="BgZ:PvEKetentest-eisen-BgZ:Ketentest-eisen"></span>

## BgZ: Ketentest-eisen

| **TW-T-BgZ-014** ; | <span id="Informatie-beschikbaarstellen-conform-BgZ-specificatie"></span><span id="BgZ:PvEKetentest-eisen-InformatiebeschikbaarstellenconformBgZ-specificatie"></span>Informatie beschikbaarstellen conform BgZ-specificatie |
| --- | --- |
| **Legacy code** ; | BgZ-1-FO-03 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-014 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [https://www.registratieaandebron.nl/pdf/BgZ_specificatie_obv_zibs_2017_v1.1.pdf](https://www.registratieaandebron.nl/pdf/BgZ_specificatie_obv_zibs_2017_v1.1.pdf) ; [https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ](https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ) FO Nictiz ; |
| **Toetsingscategorie** ; | Via Nictiz ; |
| **Toetsingsvorm** ; | (Keten)test ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-015** ; | <span id="Informatie-opvragen-conform-BgZ-specificatie"></span><span id="BgZ:PvEKetentest-eisen-InformatieopvragenconformBgZ-specificatie"></span>Informatie opvragen conform BgZ-specificatie |
| --- | --- |
| **Legacy code** ; | BgZ-1-FO-04 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-015 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [https://www.registratieaandebron.nl/pdf/BgZ_specificatie_obv_zibs_2017_v1.1.pdf](https://www.registratieaandebron.nl/pdf/BgZ_specificatie_obv_zibs_2017_v1.1.pdf) ; [https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ](https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ) FO Nictiz ; |
| **Toetsingscategorie** ; | Via Nictiz ; |
| **Toetsingsvorm** ; | (Keten)test ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-016** ; | <span id="Gegevens-vastleggen-als-zibs"></span><span id="BgZ:PvEKetentest-eisen-Gegevensvastleggenalszibs"></span>Gegevens vastleggen als zibs |
| --- | --- |
| **Legacy code** ; | BgZ-1-FO-05 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-016 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Actor** ; | EPD Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [https://www.registratieaandebron.nl/pdf/BgZ_specificatie_obv_zibs_2017_v1.1.pdf](https://www.registratieaandebron.nl/pdf/BgZ_specificatie_obv_zibs_2017_v1.1.pdf) ; [https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1_BgZ_MSZ_Informatiestandaard#Systemen_en_systeemrollen](https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1_BgZ_MSZ_Informatiestandaard#Systemen_en_systeemrollen) FO Nictiz en systemen en systeemrollen ; |
| **Toetsingscategorie** ; | Via Nictiz ; |
| **Toetsingsvorm** ; | (Keten)test ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-017** ; | <span id="Vastgelegde-gegevens-voorzien-van-metagegevens"></span><span id="BgZ:PvEKetentest-eisen-Vastgelegdegegevensvoorzienvanmetagegevens"></span>Vastgelegde gegevens voorzien van metagegevens |
| --- | --- |
| **Legacy code** ; | BgZ-1-FO-06 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-017 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Daarbij moet alle velden die gevuld zijn in de Metagegevens tabel gevuld worden voor nieuwe zibs. Velden die leeg zijn in de metagegevens tabel mogen gevuld worden, maar dat hoeft niet.Vastleggen gebeurt zoveel mogelijk automatisch, bijvoorbeeld door huidige datumtijd te gebruiken. De datumtijd en zorgverlener kunnen onderdeel zijn van de zib (zo kent de zib Verrichting een Uitvoerder en een VerrichtingStartDatum). Waar dat niet het geval is, worden de BasisElementen gebruikt. In dat geval kan de ingelogde zorgverlener Auteur zijn en de huidige datumtijd gebruikt worden. ; |
| **Vereiste** ; | MOET ; |
| **Actor** ; | EPD Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [https://www.registratieaandebron.nl/pdf/BgZ_specificatie_obv_zibs_2017_v1.1.pdf](https://www.registratieaandebron.nl/pdf/BgZ_specificatie_obv_zibs_2017_v1.1.pdf) ; [https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel](https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel) FO Nictiz en metagegevens ; |
| **Toetsingscategorie** ; | Via Nictiz ; |
| **Toetsingsvorm** ; | (Keten)test ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-018** ; | <span id="BgZ-kunnen-versturen"></span><span id="BgZ:PvEKetentest-eisen-BgZkunnenversturen"></span>BgZ kunnen versturen |
| --- | --- |
| **Legacy code** ; | BgZ-1-FO-07 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-018 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel](https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel) FO Nictiz en systemen en systeemrollen ; |
| **Toetsingscategorie** ; | Via Nictiz ; |
| **Toetsingsvorm** ; | (Keten)test ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-019** ; | <span id="Verwijsbrief-kunnen-versturen"></span><span id="BgZ:PvEKetentest-eisen-Verwijsbriefkunnenversturen"></span>Verwijsbrief kunnen versturen |
| --- | --- |
| **Legacy code** ; | BgZ-1-FO-08 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-019 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel](https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel) FO Nictiz en systemen en systeemrollen ; |
| **Toetsingscategorie** ; | Via Nictiz ; |
| **Toetsingsvorm** ; | (Keten)test ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-020** ; | <span id="Zorginstelling-kunnen-kiezen-bij-verwijzing"></span><span id="BgZ:PvEKetentest-eisen-Zorginstellingkunnenkiezenbijverwijzing"></span>Zorginstelling kunnen kiezen bij verwijzing |
| --- | --- |
| **Legacy code** ; | BgZ-1-FO-09 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-020 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Bedrijfsrol** ; | Verwijzer ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Verzender EPD Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel](https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel) FO Nictiz en systemen en systeemrollen ; |
| **Toetsingscategorie** ; | Via Nictiz ; |
| **Toetsingsvorm** ; | (Keten)test ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-021** ; | <span id="BgZ-beschikbaarstellen-bij-opvraging"></span><span id="BgZ:PvEKetentest-eisen-BgZbeschikbaarstellenbijopvraging"></span>BgZ beschikbaarstellen bij opvraging |
| --- | --- |
| **Legacy code** ; | BgZ-1-FO-10 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-021 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Bedrijfsrol** ; | Verwijzer ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Verzender EPD Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel](https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel) FO Nictiz en systemen en systeemrollen ; |
| **Toetsingscategorie** ; | Via Nictiz ; |
| **Toetsingsvorm** ; | (Keten)test ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-022** ; | <span id="Toevoegen-metagegevens-bij-EPD"></span><span id="BgZ:PvEKetentest-eisen-ToevoegenmetagegevensbijEPD"></span>Toevoegen metagegevens bij EPD |
| --- | --- |
| **Legacy code** ; | BgZ-1-FO-11 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-022 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Voor zibs die aangemaakt zijn na implementatie van de informatiestandaard zijn dat minimaal alle velden die gevuld zijn in de Metagegevens tabel. Voor historische zibs worden de metagegevens zo goed mogelijk gevuld. ; |
| **Vereiste** ; | MOET ; |
| **Actor** ; | EPD Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [https://www.registratieaandebron.nl/pdf/BgZ_specificatie_obv_zibs_2017_v1.1.pdf](https://www.registratieaandebron.nl/pdf/BgZ_specificatie_obv_zibs_2017_v1.1.pdf) ; [https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel](https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel) FO Nictiz metagegevens ; |
| **Toetsingscategorie** ; | Via Nictiz ; |
| **Toetsingsvorm** ; | (Keten)test ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-023** ; | <span id="Beschrijven-van-ondersteuning-zib-secties"></span><span id="BgZ:PvEKetentest-eisen-Beschrijvenvanondersteuningzib-secties"></span>Beschrijven van ondersteuning zib-secties |
| --- | --- |
| **Legacy code** ; | BgZ-1-FO-12 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-023 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Deze documentatie moet beschikbaar zijn bij kwalificatie en voor ketenpartners. ; |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Ontvanger GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel](https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel) FO Nictiz en systemen en systeemrollen ; |
| **Toetsingscategorie** ; | Via Nictiz ; |
| **Toetsingsvorm** ; | (Keten)test ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-024** ; | <span id="Metagegevens-meezenden"></span><span id="BgZ:PvEKetentest-eisen-Metagegevensmeezenden"></span>Metagegevens meezenden |
| --- | --- |
| **Legacy code** ; | BgZ-1-FO-13 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-024 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Bijvoorbeeld: medicatie is opgehaald van het LSP en de identificaties van de LSP-bevraging zitten in het EPD, dan dienen deze meegezonden te worden. ; |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel](https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel) FO Nictiz metagegevens ; |
| **Toetsingscategorie** ; | Via Nictiz ; |
| **Toetsingsvorm** ; | (Keten)test ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-025** ; | <span id="Andere-gegevens-niet-meezenden"></span><span id="BgZ:PvEKetentest-eisen-Anderegegevensnietmeezenden"></span>Andere gegevens niet meezenden |
| --- | --- |
| **Legacy code** ; | BgZ-1-FO-14 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-025 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Bijvoorbeeld: medicatie is overgenomen van een papieren AMO (Actueel Medicatie Overzicht). Op een AMO staan geen metagegevens op rij-niveau. Deze kunnen dus niet opgeslagen en meegestuurd worden. Er moet geen eigen identificatie aangemaakt worden wanneer het medicatievoorschrift elders is opgesteld. ; |
| **Vereiste** ; | MAG NIET ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel](https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel) FO Nictiz en systemen en systeemrollen ; |
| **Toetsingscategorie** ; | Via Nictiz ; |
| **Toetsingsvorm** ; | (Keten)test ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-026** ; | <span id="Meezenden-van-persistente-gegevens-(bij-volgende-bevraging)"></span><span id="BgZ:PvEKetentest-eisen-Meezendenvanpersistentegegevens(bijvolgendebevraging)"></span>Meezenden van persistente gegevens (bij volgende bevraging) |
| --- | --- |
| **Legacy code** ; | BgZ-1-FO-15 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-026 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel](https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel) FO Nictiz en systemen en systeemrollen ; |
| **Toetsingscategorie** ; | Via Nictiz ; |
| **Toetsingsvorm** ; | (Keten)test ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-027** ; | <span id="Niet-meezenden-van-niet-persistente-gegevens"></span><span id="BgZ:PvEKetentest-eisen-Nietmeezendenvanniet-persistentegegevens"></span>Niet meezenden van niet-persistente gegevens |
| --- | --- |
| **Legacy code** ; | BgZ-1-FO-16 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-027 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Andere metagegevens mogen wel meegestuurd worden. Deze situatie is niet wenselijk en dient uitgefaseerd te worden, maar is zeker voor historische gegevens niet uit te sluiten. ; |
| **Vereiste** ; | ZOU NIET MOETEN ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel](https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel) FO Nictiz en systemen en systeemrollen ; |
| **Toetsingscategorie** ; | Via Nictiz ; |
| **Toetsingsvorm** ; | (Keten)test ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-028** ; | <span id="Geen-identificaties-meesturen-bij-geen-onderscheid"></span><span id="BgZ:PvEKetentest-eisen-Geenidentificatiesmeesturenbijgeenonderscheid"></span>Geen identificaties meesturen bij geen onderscheid |
| --- | --- |
| **Legacy code** ; | BgZ-1-FO-17 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-028 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Deze situatie is niet wenselijk en dient uitgefaseerd te worden. ; |
| **Vereiste** ; | ZOU NIET MOETEN ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel](https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel) FO Nictiz en systemen en systeemrollen ; |
| **Toetsingscategorie** ; | Via Nictiz ; |
| **Toetsingsvorm** ; | (Keten)test ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-029** ; | <span id="Mogelijkheid-tot-opvragen-BgZ"></span><span id="BgZ:PvEKetentest-eisen-MogelijkheidtotopvragenBgZ"></span>Mogelijkheid tot opvragen BgZ |
| --- | --- |
| **Legacy code** ; | BgZ-1-FO-18 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-029 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Ontvanger ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Toetsingscategorie** ; | Via Nictiz ; |
| **Toetsingsvorm** ; | (Keten)test ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-030** ; | <span id="Mogelijkheid-tot-kiezen-te-bevragen-zorginstelling"></span><span id="BgZ:PvEKetentest-eisen-Mogelijkheidtotkiezentebevragenzorginstelling"></span>Mogelijkheid tot kiezen te bevragen zorginstelling |
| --- | --- |
| **Legacy code** ; | BgZ-1-FO-19 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-030 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Bedrijfsrol** ; | Nieuwe behandelaar ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Ontvanger EPD Ontvanger ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel](https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel) FO Nictiz en systemen en systeemrollen ; |
| **Toetsingscategorie** ; | Via Nictiz ; |
| **Toetsingsvorm** ; | (Keten)test ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-031** ; | <span id="Mogelijkheid-tot-ontvangen-BgZ"></span><span id="BgZ:PvEKetentest-eisen-MogelijkheidtotontvangenBgZ"></span>Mogelijkheid tot ontvangen BgZ |
| --- | --- |
| **Legacy code** ; | BgZ-1-FO-20 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-031 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Ontvanger EPD Ontvanger ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel](https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel) FO Nictiz en systemen en systeemrollen ; |
| **Toetsingscategorie** ; | Via Nictiz ; |
| **Toetsingsvorm** ; | (Keten)test ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-032** ; | <span id="Informeren-over-ontvangen-van-BgZ"></span><span id="BgZ:PvEKetentest-eisen-InformerenoverontvangenvanBgZ"></span>Informeren over ontvangen van BgZ |
| --- | --- |
| **Legacy code** ; | BgZ-1-FO-21 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-032 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Actor** ; | EPD Ontvanger ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel](https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel) FO Nictiz en systemen en systeemrollen ; |
| **Toetsingscategorie** ; | Via Nictiz ; |
| **Toetsingsvorm** ; | (Keten)test ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-033** ; | <span id="Tonen-van-ontvangen-BgZ"></span><span id="BgZ:PvEKetentest-eisen-TonenvanontvangenBgZ"></span>Tonen van ontvangen BgZ |
| --- | --- |
| **Legacy code** ; | BgZ-1-FO-22 / BgZ-1-FO-24 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-033 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | De informatie die getoond wordt, moet uit de gestructureerde zibs in de BgZ getoond worden waar deze aanwezig zijn. Het gaat niet om het inzien van een PDF of tekstuele secties uit een document. ; |
| **Vereiste** ; | MOET ; |
| **Actor** ; | EPD Ontvanger ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel](https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel) FO Nictiz en systemen en systeemrollen ; |
| **Toetsingscategorie** ; | Via Nictiz ; |
| **Toetsingsvorm** ; | (Keten)test ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-034** ; | <span id="Beschrijven-mogelijkheden-tot-hergebruik"></span><span id="BgZ:PvEKetentest-eisen-Beschrijvenmogelijkhedentothergebruik"></span>Beschrijven mogelijkheden tot hergebruik |
| --- | --- |
| **Legacy code** ; | BgZ-1-FO-23 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-034 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Deze documentatie moet beschikbaar zijn bij kwalificatie en voor ketenpartners. ; |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Ontvanger EPD Ontvanger ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel](https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel) FO Nictiz en systemen en systeemrollen ; |
| **Toetsingscategorie** ; | Via Nictiz ; |
| **Toetsingsvorm** ; | (Keten)test ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-035** ; | <span id="Overnemen-BgZ-bij-medische-relevantie"></span><span id="BgZ:PvEKetentest-eisen-OvernemenBgZbijmedischerelevantie"></span>Overnemen BgZ bij medische relevantie |
| --- | --- |
| **Legacy code** ; | BgZ-1-FO-25 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-035 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Actor** ; | EPD Ontvanger ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel](https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel) FO Nictiz en systemen en systeemrollen ; |
| **Toetsingscategorie** ; | Via Nictiz ; |
| **Toetsingsvorm** ; | (Keten)test ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-036** ; | <span id="Overnemen-verwijsbrief-bij-medische-relevantie"></span><span id="BgZ:PvEKetentest-eisen-Overnemenverwijsbriefbijmedischerelevantie"></span>Overnemen verwijsbrief bij medische relevantie |
| --- | --- |
| **Legacy code** ; | BgZ-1-FO-26 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-036 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Actor** ; | EPD Ontvanger ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel](https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel) FO Nictiz en systemen en systeemrollen ; |
| **Toetsingscategorie** ; | Via Nictiz ; |
| **Toetsingsvorm** ; | (Keten)test ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-037** ; | <span id="Overnemen-van-gegevens-als-discrete-zibs"></span><span id="BgZ:PvEKetentest-eisen-Overnemenvangegevensalsdiscretezibs"></span>Overnemen van gegevens als discrete zibs |
| --- | --- |
| **Legacy code** ; | BgZ-1-FO-27 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-037 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Actor** ; | EPD Ontvanger ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel](https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel) FO Nictiz en systemen en systeemrollen ; |
| **Toetsingscategorie** ; | Via Nictiz ; |
| **Toetsingsvorm** ; | (Keten)test ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-038** ; | <span id="Overgenomen-zibs-kunnen-ontsluiten"></span><span id="BgZ:PvEKetentest-eisen-Overgenomenzibskunnenontsluiten"></span>Overgenomen zibs kunnen ontsluiten |
| --- | --- |
| **Legacy code** ; | BgZ-1-FO-28 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-038 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Actor** ; | EPD Ontvanger ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel](https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel) FO Nictiz en systemen en systeemrollen ; |
| **Toetsingscategorie** ; | Via Nictiz ; |
| **Toetsingsvorm** ; | (Keten)test ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-039** ; | <span id="Metagegevens-op-document-niveau"></span><span id="BgZ:PvEKetentest-eisen-Metagegevensopdocument-niveau"></span>Metagegevens op document-niveau |
| --- | --- |
| **Legacy code** ; | BgZ-1-FO-29 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-039 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Actor** ; | EPD Ontvanger ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel](https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel) FO Nictiz metagegevens ; |
| **Toetsingscategorie** ; | Via Nictiz ; |
| **Toetsingsvorm** ; | (Keten)test ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-040** ; | <span id="Metagegevens-op-zib-niveau-opslaan-bij-ontvangen"></span><span id="BgZ:PvEKetentest-eisen-Metagegevensopzib-niveauopslaanbijontvangen"></span>Metagegevens op zib-niveau opslaan bij ontvangen |
| --- | --- |
| **Legacy code** ; | BgZ-1-FO-30 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-040 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Wanneer deze aanwezig zijn, is opslaan van document-metagegevens optioneel. ; |
| **Vereiste** ; | MOET ; |
| **Actor** ; | EPD Ontvanger ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel](https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel) FO Nictiz metagegevens ; |
| **Toetsingscategorie** ; | Via Nictiz ; |
| **Toetsingsvorm** ; | (Keten)test ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-041** ; | <span id="Metagegevens-op-zib-niveau-bij-overnemen"></span><span id="BgZ:PvEKetentest-eisen-Metagegevensopzib-niveaubijovernemen"></span>Metagegevens op zib-niveau bij overnemen |
| --- | --- |
| **Legacy code** ; | BgZ-1-FO-31 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-041 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Dit is minimaal: de instelling vanwaar de gegevens betrokken zijn; de gegevens die gevuld zijn in de Metagegevens tabel. ; |
| **Vereiste** ; | MOET ; |
| **Actor** ; | EPD Ontvanger ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel](https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel) FO Nictiz metagegevens ; |
| **Toetsingscategorie** ; | Via Nictiz ; |
| **Toetsingsvorm** ; | (Keten)test ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-042** ; | <span id="Overnemen-van-verantwoordelijke-zorgverlener"></span><span id="BgZ:PvEKetentest-eisen-Overnemenvanverantwoordelijkezorgverlener"></span>Overnemen van verantwoordelijke zorgverlener |
| --- | --- |
| **Legacy code** ; | BgZ-1-FO-32 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-042 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Bij historische of van oorspronkelijk elders betrokken gegevens kan deze zorgverlener niet altijd gevuld zijn. Daarnaast gaat het alleen om gegevens van de zorgverlener waar dit medisch relevant is. Bijvoorbeeld een voorschrijver van medicatie, steller van een diagnose of uitvoerder van een verrichting is relevant. Administratief personeel dat gegevens zoals contactpersonen invoert is dat niet. ; |
| **Vereiste** ; | ZOU MOETEN ; |
| **Actor** ; | EPD Ontvanger ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel](https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1.0_Ontwerp_BgZ_MSZ#Metagegevens_tabel) FO Nictiz en systemen en systeemrollen ; |
| **Toetsingscategorie** ; | Via Nictiz ; |
| **Toetsingsvorm** ; | (Keten)test ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-043** ; | <span id="Kunnen-verzenden-van-BgZ-en-correspondentie"></span><span id="BgZ:PvEKetentest-eisen-KunnenverzendenvanBgZencorrespondentie"></span>Kunnen verzenden van BgZ en correspondentie |
| --- | --- |
| **Legacy code** ; | BgZ-1-VIPP5-1 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-043 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Zie Handreiking VIPP 5 assessments, bijlage II, paragraaf 1.5, alinea module 3 ; |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [https://www.norea.nl/uploads/bfile/367e3045-86fc-49cb-8f01-0ef470105695](https://www.norea.nl/uploads/bfile/367e3045-86fc-49cb-8f01-0ef470105695) ; [https://www.vipp-programma.nl/over-vipp/doelstellingen](https://www.vipp-programma.nl/over-vipp/doelstellingen) VIPP 5 ; |
| **Toetsingscategorie** ; | Via programma ; |
| **Toetsingsvorm** ; | (Keten)test ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-044** ; | <span id="Kunnen-ontvangen-van-BgZ-en-correspondentie"></span><span id="BgZ:PvEKetentest-eisen-KunnenontvangenvanBgZencorrespondentie"></span>Kunnen ontvangen van BgZ en correspondentie |
| --- | --- |
| **Legacy code** ; | BgZ-1-VIPP5-2 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-044 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Zie Handreiking VIPP 5 assessments, bijlage II, paragraaf 1.5, alinea module 3 ; |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [https://www.norea.nl/uploads/bfile/367e3045-86fc-49cb-8f01-0ef470105695](https://www.norea.nl/uploads/bfile/367e3045-86fc-49cb-8f01-0ef470105695) VIPP 5 ; |
| **Toetsingscategorie** ; | Via programma ; |
| **Toetsingsvorm** ; | (Keten)test ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-045** ; | <span id="Secties-van-BgZ-kunnen-ontvangen-en-hergebruiken"></span><span id="BgZ:PvEKetentest-eisen-SectiesvanBgZkunnenontvangenenhergebruiken"></span>Secties van BgZ kunnen ontvangen en hergebruiken |
| --- | --- |
| **Legacy code** ; | BgZ-1-VIPP5-3 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-045 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Zie Handreiking VIPP 5 assessments, bijlage II, paragraaf 1.5, alinea module 3 ; |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Ontvanger EPD Ontvanger ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [https://www.norea.nl/uploads/bfile/367e3045-86fc-49cb-8f01-0ef470105695](https://www.norea.nl/uploads/bfile/367e3045-86fc-49cb-8f01-0ef470105695) VIPP 5 ; |
| **Toetsingscategorie** ; | Via programma ; |
| **Toetsingsvorm** ; | (Keten)test ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-046** ; | <span id="Procedures-rondom-uitwisselen-van-BgZ-en-correspondentie"></span><span id="BgZ:PvEKetentest-eisen-ProceduresrondomuitwisselenvanBgZencorrespondentie"></span>Procedures rondom uitwisselen van BgZ en correspondentie |
| --- | --- |
| **Legacy code** ; | BgZ-1-VIPP5-4 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-046 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Zie Handreiking VIPP 5 assessments, bijlage II, paragraaf 1.5, alinea module 3 ; |
| **Vereiste** ; | MOET ; |
| **Rol** ; | Twiin Deelnemer ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [https://www.norea.nl/uploads/bfile/367e3045-86fc-49cb-8f01-0ef470105695](https://www.norea.nl/uploads/bfile/367e3045-86fc-49cb-8f01-0ef470105695) VIPP 5 ; |
| **Toetsingscategorie** ; | Via programma ; |
| **Toetsingsvorm** ; | (Keten)test ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-047** ; | <span id="Opvragen-relevante-gegevens-voor-uitvoering"></span><span id="BgZ:PvEKetentest-eisen-Opvragenrelevantegegevensvooruitvoering"></span>Opvragen relevante gegevens voor uitvoering |
| --- | --- |
| **Legacy code** ; | BgZ-1-AVG-01 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-047 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | De nieuwe behandelaar (en de zorgorganisatie waarvan zij/hij deel uitmaakt) is ervoor verantwoordelijk om dataverzoeken proportioneel te houden. ; |
| **Vereiste** ; | MAG ; |
| **Bedrijfsrol** ; | Nieuwe behandelaar ; |
| **Rol** ; | GTK ; |
| **Patroon** ; | Notified Pull ; |
| **Actor** ; | GTK Ontvanger EPD Ontvanger ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [10.3.1 \| TTA FHIR - Notified pull](../../../10-technische-kern-1-2-0/10-2-kern-volume-2a-twiin-technical-agreements/10-2-3-tta-fhir-notified-pull.md) TA NP ; |
| **Toetsingscategorie** ; | Via (kwaliteits)richtlijn ; |
| **Toetsingsvorm** ; | (Keten)test ; |
| **Niveau** ; | Specifiek ; |
