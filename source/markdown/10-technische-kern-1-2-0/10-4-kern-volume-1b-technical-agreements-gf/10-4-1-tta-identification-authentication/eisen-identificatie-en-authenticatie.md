# PvE | Identificatie en authenticatie

Toelichting over de opgenomen attributen is te vinden onder [1.3 | Schrijfwijze van objecten](../../../1-leeswijzer/1-3-schrijfwijze-van-objecten.md).

<span id="Generieke-functie:-Identificatie-en-authenticatie"></span>
<span id="PvE|Identificatieenauthenticatie-Generiekefunctie:Identificatieenauthenticatie"></span>

## Generieke functie: Identificatie en authenticatie

| **TW-F-IA-001** ; | <span id="Identificatie-op-basis-van-uniek-ID"></span><span id="PvE\|Identificatieenauthenticatie-IdentificatieopbasisvanuniekID"></span>Identificatie op basis van uniek ID |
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

| **TW-F-IA-002** ; | <span id="Authenticatie-op-eIDAS-niveau-hoog"></span><span id="PvE\|Identificatieenauthenticatie-AuthenticatieopeIDAS-niveauhoog"></span>Authenticatie op eIDAS-niveau hoog |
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

| **TW-F-IA-003** ; | <span id="Opzoekbaar-maken-publieke-sleutel-gebruikt-voor-ondertekening"></span><span id="PvE\|Identificatieenauthenticatie-Opzoekbaarmakenpubliekesleutelgebruiktvoorondertekening"></span>Opzoekbaar maken publieke sleutel gebruikt voor ondertekening |
| --- | --- |
| **Legacy code** ; | BgZ-2a-AA-01 / BgZ-2a-AA-02 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-IA-003 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | De wijze waarop de uitwisseling van publieke sleutels tussen GTK Verzender en GTK Ontvanger plaatsvindt is (nog) niet gebonden aan normatieve eisen. Het is aan GTK Verzender en GTK Ontvanger AANBEVOLEN om onderling en in afstemming met de gebruikte infrastructuur afspraken te maken over de wijze van uitwisseling van publieke sleutels. ; |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Identificatie Authenticatie ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Ontvanger GTK Verzender ; |
| **Referenties** ; | [10.4.2 \| TTA FHIR - Authorization](../10-2-5-tta-fhir-authentication-authorization.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-F-IA-004** ; | <span id="Aanmaken-client-assertion"></span><span id="PvE\|Identificatieenauthenticatie-Aanmakenclientassertion"></span>Aanmaken client assertion |
| --- | --- |
| **Legacy code** ; | BgZ-2a-AA-03 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-IA-004 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Identificatie Authenticatie ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Verzender ; |
| **Referenties** ; | [10.4.2 \| TTA FHIR - Authorization](../10-2-5-tta-fhir-authentication-authorization.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-F-IA-005** ; | <span id="Identifiers-GTK"></span><span id="PvE\|Identificatieenauthenticatie-IdentifiersGTK"></span>Identifiers GTK |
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
| **Referenties** ; | [Twiin-07 \| Token Request](../../10-4-kern-volume-2c-transactions-ihe/10-6-2-authorization/10-3-7-twiin-07-token-request.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |
