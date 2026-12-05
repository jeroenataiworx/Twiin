# BgZ: PvE Overige Generieke functie-eisen

De eisen in dit hoofdstuk zijn de generieke eisen, benodigd voor deze toepassing. Waar aanvullende afspraken zijn gemaakt, vind je deze bij ‘Implicatie bij toepassing’ of is er een afgeleide van de basiseis aangemaakt. Toelichting over de opgenomen attributen is te vinden onder [1.3 | Schrijfwijze van objecten](../../../1-leeswijzer/1-3-schrijfwijze-van-objecten.md).

<span id="Generieke-functie:-Identificatie-en-authenticatie"></span>
<span id="BgZ:PvEOverigeGeneriekefunctie-eisen-Generiekefunctie:Identificatieenauthenticatie"></span>

## Generieke functie: Identificatie en authenticatie

| **TW-F-IA-001** ; | <span id="Identificatie-op-basis-van-uniek-ID"></span><span id="BgZ:PvEOverigeGeneriekefunctie-eisen-IdentificatieopbasisvanuniekID"></span>Identificatie op basis van uniek ID |
| --- | --- |
| **Legacy code** ; | Id-01 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-IA-001 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Wanneer een eigen ID wordt gebruikt MOET dit een unieke combinatie van persoons-ID en organisatie-ID opleveren en dat dit herleidbaar blijft (ook na, bijvoorbeeld, vertrek van zorgverlener), uitgegeven op het op het juiste betrouwbaarheidsniveau. Deze eis is van toepassing op alle Twiin-transacties. ; |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Identificatie Authenticatie ; |
| **Rol** ; | Twiin Deelnemer ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-F-IA-002** ; | <span id="Authenticatie-op-eIDAS-niveau-hoog"></span><span id="BgZ:PvEOverigeGeneriekefunctie-eisen-AuthenticatieopeIDAS-niveauhoog"></span>Authenticatie op eIDAS-niveau hoog |
| --- | --- |
| **Legacy code** ; | Auth-01 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-IA-002 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Door de keten heen kan hier nog geen bewijs van worden meegeven zodat andere partijen de zorgverlener ook met zekerheid kunnen authenticeren. Deze eis is van toepassing op alle Twiin-transacties. ; |
| **Vereiste** ; | ZOU MOETEN ; |
| **Functie** ; | Identificatie Authenticatie ; |
| **Rol** ; | Twiin Deelnemer ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Zelfverklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-IA-003** ; | <span id="Opzoekbaar-maken-publieke-sleutel-gebruikt-voor-ondertekening"></span><span id="BgZ:PvEOverigeGeneriekefunctie-eisen-Opzoekbaarmakenpubliekesleutelgebruiktvoorondertekening"></span>Opzoekbaar maken publieke sleutel gebruikt voor ondertekening |
| --- | --- |
| **Legacy code** ; | BgZ-2a-AA-01 / BgZ-2a-AA-02 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-IA-003 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | De wijze waarop de uitwisseling van publieke sleutels tussen GTK Verzender en GTK Ontvanger plaatsvindt is (nog) niet gebonden aan normatieve eisen. Het is aan GTK Verzender en GTK Ontvanger AANBEVOLEN om onderling en in afstemming met de gebruikte infrastructuur afspraken te maken over de wijze van uitwisseling van publieke sleutels. ; |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Identificatie Authenticatie ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Ontvanger GTK Verzender ; |
| **Referenties** ; | [10.4.2 \| TTA FHIR - Authorization](../../../10-technische-kern-1-2-0/10-4-kern-volume-1b-technical-agreements-gf/10-2-5-tta-fhir-authentication-authorization.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-F-IA-004** ; | <span id="Aanmaken-client-assertion"></span><span id="BgZ:PvEOverigeGeneriekefunctie-eisen-Aanmakenclientassertion"></span>Aanmaken client assertion |
| --- | --- |
| **Legacy code** ; | BgZ-2a-AA-03 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-IA-004 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Identificatie Authenticatie ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Verzender ; |
| **Referenties** ; | [10.4.2 \| TTA FHIR - Authorization](../../../10-technische-kern-1-2-0/10-4-kern-volume-1b-technical-agreements-gf/10-2-5-tta-fhir-authentication-authorization.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-F-IA-005** ; | <span id="Identifiers-GTK"></span><span id="BgZ:PvEOverigeGeneriekefunctie-eisen-IdentifiersGTK"></span>Identifiers GTK |
| --- | --- |
| **Legacy code** ; | BgZ-2a-AA-05 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-IA-005 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Het toekennen en gebruiken van identifiers van systemen is (nog) niet gebonden aan landelijke normatieve eisen. GTK Verzender en GTK Ontvanger MOETEN daarom onderling en in afstemming met de gebruikte infrastructuur afspraken maken over de te gebruiken identifiers van systemen.Voor nu is afgestemd dat de systeem identifiers zelf gekozen moeten zijn, maar de vorm van een FQDN of OID mogen hebben. Zie `aud`-velden in Twiin-07 \| Token Request ; |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Authenticatie ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Ontvanger GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [Twiin-07 \| Token Request](../../../10-technische-kern-1-2-0/10-4-kern-volume-2c-transactions-ihe/10-6-2-authorization/10-3-7-twiin-07-token-request.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

<span id="Generieke-Functie:-Autorisatie"></span>
<span id="BgZ:PvEOverigeGeneriekefunctie-eisen-GeneriekeFunctie:Autorisatie"></span>

## Generieke Functie: Autorisatie

| **TW-F-AU-001** ; | <span id="Systeem-identifiers-autorisatie-clients"></span><span id="BgZ:PvEOverigeGeneriekefunctie-eisen-Systeemidentifiersautorisatie-clients"></span>Systeem identifiers autorisatie-clients |
| --- | --- |
| **Legacy code** ; | BgZ-2a-AA-04 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-AU-001 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Het toekennen en gebruiken van identifiers van systemen is (nog) niet gebonden aan normatieve eisen. GTK Verzender en GTK Ontvanger moeten daarom onderling en in afstemming met de gebruikte infrastructuur afspraken maken over de te gebruiken identifiers van systemen. ; |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Autorisatie ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Ontvanger GTK Verzender ; |
| **Referenties** ; | [Twiin-07 \| Token Request](../../../10-technische-kern-1-2-0/10-4-kern-volume-2c-transactions-ihe/10-6-2-authorization/10-3-7-twiin-07-token-request.md) Zie `iss`-velden bij Twiin 07 \| Token request ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-F-AU-002** ; | <span id="Systeem-identifiers-autorisatie-servers"></span><span id="BgZ:PvEOverigeGeneriekefunctie-eisen-Systeemidentifiersautorisatie-servers"></span>Systeem identifiers autorisatie-servers |
| --- | --- |
| **Legacy code** ; | BgZ-2a-AA-04 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-AU-002 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Het toekennen en gebruiken van identifiers van systemen is (nog) niet gebonden aan landelijke normatieve eisen. GTK Verzender en GTK Ontvanger moeten daarom onderling en in afstemming met de gebruikte infrastructuur afspraken maken over de te gebruiken identifiers van systemen. ;     Voor nu is afgestemd dat de systeem identifiers zelf gekozen moeten zijn, maar de vorm van een FQDN of OID mogen hebben. ; |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Autorisatie ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Ontvanger GTK Verzender ; |
| **Referenties** ; | [Twiin-07 \| Token Request](../../../10-technische-kern-1-2-0/10-4-kern-volume-2c-transactions-ihe/10-6-2-authorization/10-3-7-twiin-07-token-request.md) Zie `aud`-velden bij Twiin 07 \| Token request ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-F-AU-003** ; | <span id="Aanmaken-access-token-request-voor-resource-endpoint"></span><span id="BgZ:PvEOverigeGeneriekefunctie-eisen-Aanmakenaccesstokenrequestvoorresourceendpoint"></span>Aanmaken access token request voor resource endpoint |
| --- | --- |
| **Legacy code** ; | BgZ-2a-AA-13 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-AU-003 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Eventueel inclusief een eerder van GTK Verzender ontvangen `authorization_grant`, welke de digitale representatie van de veronderstelde toestemming (`authorization_base`) bevat. ; |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Autorisatie ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Ontvanger ; |
| **Referenties** ; | [Twiin-07 \| Token Request \| Access token request](../../../10-technische-kern-1-2-0/10-4-kern-volume-2c-transactions-ihe/10-6-2-authorization/10-3-7-twiin-07-token-request.md#Access-token-request) ; [Twiin-07 \| Token Request \| Authorization grant](../../../10-technische-kern-1-2-0/10-4-kern-volume-2c-transactions-ihe/10-6-2-authorization/10-3-7-twiin-07-token-request.md#Authorization-grant) ; [Twiin-07 \| Token Request \| Authorization base](../../../10-technische-kern-1-2-0/10-4-kern-volume-2c-transactions-ihe/10-6-2-authorization/10-3-7-twiin-07-token-request.md#Authorization-base) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-F-AU-004** ; | <span id="Aanmaken-access-token-request-voor-resource-endpoint.1"></span><span id="BgZ:PvEOverigeGeneriekefunctie-eisen-Aanmakenaccesstokenrequestvoorresourceendpoint"></span>Aanmaken access token request voor resource endpoint |
| --- | --- |
| **Legacy code** ; | BgZ-2a-AA-14 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-AU-004 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Autorisatie ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Verzender ; |
| **Referenties** ; | [Twiin-07 \| Token Request](../../../10-technische-kern-1-2-0/10-4-kern-volume-2c-transactions-ihe/10-6-2-authorization/10-3-7-twiin-07-token-request.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

<span id="Generieke-functie:-Toestemming"></span>
<span id="BgZ:PvEOverigeGeneriekefunctie-eisen-Generiekefunctie:Toestemming"></span>

## Generieke functie: Toestemming

| **TW-F-T-001** ; | <span id="Aansluiting-op-Mitz"></span><span id="BgZ:PvEOverigeGeneriekefunctie-eisen-AansluitingopMitz"></span>Aansluiting op Mitz |
| --- | --- |
| **Legacy code** ; | Toestemming-01 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-T-001 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Een GTK die uitwisselingen ondersteunt waar uitdrukkelijke toestemming voor nodig is, ZOU een Mitz Connector Aansluiting MOETEN ondersteunen. Op het moment dat de onderliggende bronsystemen zelf de controle op de toestemming voor gegevensuitwisseling uitvoeren, is er geen noodzaak voor het GTK om dit ook te doen. ; |
| **Vereiste** ; | ZOU MOETEN ; |
| **Functie** ; | Toestemming ; |
| **Rol** ; | GTK ; |
| **Referenties** ; | [Introductie](https://vzvz.atlassian.net/wiki/spaces/MA11/pages/828278059/Introductie) ; |
| **Toetsingscategorie** ; | Geen ; |
| **Niveau** ; | Generiek ; |

<span id="Generieke-functie:-Adressering"></span>
<span id="BgZ:PvEOverigeGeneriekefunctie-eisen-Generiekefunctie:Adressering"></span>

## Generieke functie: Adressering

| **TW-F-AD-001** ; | <span id="Publiceren-endpoints-voor-adresinformatie"></span><span id="BgZ:PvEOverigeGeneriekefunctie-eisen-Publicerenendpointsvooradresinformatie"></span>Publiceren endpoints voor adresinformatie |
| --- | --- |
| **Legacy code** ; | BgZ-2a-TANP-04 / BgZ-2a-TANP-05 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-AD-001 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | De wijze waarop technische adressen tussen GTK Verzender en GTK Ontvanger worden gecommuniceerd is (nog) niet gebonden aan normatieve eisen. ;   De Twiin Beheerorganisatie publiceert de endpoints en technische adressen in ZORG-AB. Om de technische adressen van een andere partij te achterhalen kan er worden gekozen om ZORG-AB te raadplegen (Zie ZORG-AB Transacties) maar dit is niet verplicht. ;   GTK Verzender en GTK Ontvanger kunnen bijvoorbeeld ook onderling afspraken maken over de wijze waarop technische adressen worden gecommuniceerd. ; |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Adressering ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Ontvanger GTK Verzender ; |
| **Referenties** ; | [10.6.5 \| Addressing - ZORG-AB Transacties](../../../10-technische-kern-1-2-0/10-4-kern-volume-2c-transactions-ihe/10-3-14-1-zorg-ab-transacties.md) ; |
| **Toetsingscategorie** ; | Geen ; |
| **Niveau** ; | Generiek ; |

<span id="Generieke-functie:-Logging"></span>
<span id="BgZ:PvEOverigeGeneriekefunctie-eisen-Generiekefunctie:Logging"></span>

## Generieke functie: Logging

| **TW-F-LO-001** ; | <span id="Loggen-berichtuitwisseling"></span><span id="BgZ:PvEOverigeGeneriekefunctie-eisen-Loggenberichtuitwisseling"></span>Loggen berichtuitwisseling |
| --- | --- |
| **Legacy code** ; | Log-01 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-LO-001 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Wat er functioneel gelogd moet worden is gespecificeerd in de norm NEN 7513:2024. Deze eis is van toepassing op alle Twiin-transacties. ; |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Logging ; |
| **Rol** ; | GTK ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | NEN 7513:2024, tabel 3 - Format van logregel voor uiwisselingsgebeurtenissen ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Zelfverklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-LO-002** ; | <span id="Loggegevens-uitwisselen"></span><span id="BgZ:PvEOverigeGeneriekefunctie-eisen-Loggegevensuitwisselen"></span>Loggegevens uitwisselen |
| --- | --- |
| **Legacy code** ; | Log-02 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-LO-002 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Eis uit NEN7512:2022 6.2.9: ;   “De communicatiepartijen moeten afspraken maken over de wederzijdse inzage in de logbestanden en de termijn waarbinnen deze mogelijk wordt gemaakt.” ;   Zolang er nog geen landelijke procedures en afspraken zijn opgesteld over de uitwisseling van de logging tussen GTK’s zal dit in de (uitzonderlijke) gevallen wanneer dit toch nodig is op ad hoc basis gedaan moeten worden. ; |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Logging ; |
| **Rol** ; | GTK ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | NEN7512:2022 6.2.9 ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Zelfverklaring ; |
| **Niveau** ; | Generiek ; |
