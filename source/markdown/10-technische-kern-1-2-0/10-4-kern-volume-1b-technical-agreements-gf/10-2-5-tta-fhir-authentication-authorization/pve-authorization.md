# PvE | Authorization

Toelichting over de opgenomen attributen is te vinden onder [1.3 | Schrijfwijze van objecten](../../../1-leeswijzer/1-3-schrijfwijze-van-objecten.md).

<span id="Generieke-Functie:-Autorisatie"></span>
<span id="PvE|Authorization-GeneriekeFunctie:Autorisatie"></span>

## Generieke Functie: Autorisatie

| **TW-F-AU-001** ; | <span id="Systeem-identifiers-autorisatie-clients"></span><span id="PvE\|Authorization-Systeemidentifiersautorisatie-clients"></span>Systeem identifiers autorisatie-clients |
| --- | --- |
| **Legacy code** ; | BgZ-2a-AA-04 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-AU-001 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Het toekennen en gebruiken van identifiers van systemen is (nog) niet gebonden aan normatieve eisen. GTK Verzender en GTK Ontvanger moeten daarom onderling en in afstemming met de gebruikte infrastructuur afspraken maken over de te gebruiken identifiers van systemen. ; |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Autorisatie ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Ontvanger GTK Verzender ; |
| **Referenties** ; | [Twiin-07 \| Token Request](../../10-4-kern-volume-2c-transactions-ihe/10-6-2-authorization/10-3-7-twiin-07-token-request.md) Zie `iss`-velden bij Twiin 07 \| Token request ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-F-AU-002** ; | <span id="Systeem-identifiers-autorisatie-servers"></span><span id="PvE\|Authorization-Systeemidentifiersautorisatie-servers"></span>Systeem identifiers autorisatie-servers |
| --- | --- |
| **Legacy code** ; | BgZ-2a-AA-04 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-AU-002 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Het toekennen en gebruiken van identifiers van systemen is (nog) niet gebonden aan landelijke normatieve eisen. GTK Verzender en GTK Ontvanger moeten daarom onderling en in afstemming met de gebruikte infrastructuur afspraken maken over de te gebruiken identifiers van systemen. ;     Voor nu is afgestemd dat de systeem identifiers zelf gekozen moeten zijn, maar de vorm van een FQDN of OID mogen hebben. ; |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Autorisatie ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Ontvanger GTK Verzender ; |
| **Referenties** ; | [Twiin-07 \| Token Request](../../10-4-kern-volume-2c-transactions-ihe/10-6-2-authorization/10-3-7-twiin-07-token-request.md) Zie `aud`-velden bij Twiin 07 \| Token request ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-F-AU-003** ; | <span id="Aanmaken-access-token-request-voor-resource-endpoint"></span><span id="PvE\|Authorization-Aanmakenaccesstokenrequestvoorresourceendpoint"></span>Aanmaken access token request voor resource endpoint |
| --- | --- |
| **Legacy code** ; | BgZ-2a-AA-13 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-AU-003 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Eventueel inclusief een eerder van GTK Verzender ontvangen `authorization_grant`, welke de digitale representatie van de veronderstelde toestemming (`authorization_base`) bevat. ; |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Autorisatie ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Ontvanger ; |
| **Referenties** ; | [Twiin-07 \| Token Request \| Access token request](../../10-4-kern-volume-2c-transactions-ihe/10-6-2-authorization/10-3-7-twiin-07-token-request.md#Access-token-request) ; [Twiin-07 \| Token Request \| Authorization grant](../../10-4-kern-volume-2c-transactions-ihe/10-6-2-authorization/10-3-7-twiin-07-token-request.md#Authorization-grant) ; [Twiin-07 \| Token Request \| Authorization base](../../10-4-kern-volume-2c-transactions-ihe/10-6-2-authorization/10-3-7-twiin-07-token-request.md#Authorization-base) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-F-AU-004** ; | <span id="Aanmaken-access-token-request-voor-resource-endpoint.1"></span><span id="PvE\|Authorization-Aanmakenaccesstokenrequestvoorresourceendpoint"></span>Aanmaken access token request voor resource endpoint |
| --- | --- |
| **Legacy code** ; | BgZ-2a-AA-14 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-AU-004 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Autorisatie ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Verzender ; |
| **Referenties** ; | [Twiin-07 \| Token Request](../../10-4-kern-volume-2c-transactions-ihe/10-6-2-authorization/10-3-7-twiin-07-token-request.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |
