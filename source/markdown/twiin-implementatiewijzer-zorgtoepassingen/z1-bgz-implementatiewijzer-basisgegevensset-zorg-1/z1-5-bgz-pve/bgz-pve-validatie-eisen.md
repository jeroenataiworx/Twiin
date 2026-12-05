# BgZ: PvE Validatie-eisen

De eisen hieronder zijn specifieke validatie-eisen voor de BgZ en de generieke eisen uit de technische kern. Door het wisselen van de plek in het afsprakenstelsel waar eisen zijn gepubliceerd hebben veel eisen een nieuw id gekregen. Het id uit de vorige publicatie is opgenomen in het veld *legacy code.* Toelichting over de opgenomen attributen is te vinden onder [1.3 | Schrijfwijze van objecten](../../../1-leeswijzer/1-3-schrijfwijze-van-objecten.md).

<span id="BgZ:-Validatie-eisen"></span>
<span id="BgZ:PvEValidatie-eisen-BgZ:Validatie-eisen"></span>

## BgZ: Validatie-eisen

| **TW-T-BgZ-001** ; | <span id="Toepassing-autorisatierichtlijn-BgZ"></span><span id="BgZ:PvEValidatie-eisen-ToepassingautorisatierichtlijnBgZ"></span>Toepassing autorisatierichtlijn BgZ |
| --- | --- |
| **Legacy code** ; | BgZ-2a-AA-11 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-001 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Concreet betekent dit dat alleen de in de richtlijn geautoriseerde rollen een andere partij mogen notificeren voor het ophalen van de BgZ. ;   De autorisatie op het versturen/ophalen van de BgZ sluit aan op de autorisatie voor een verwijzing, dit betekent dat, dat dit in onder mandaat kan worden uitgevoerd, zoals in de autorisatierichtlijn BgZ is beschreven. De mandaterende rol moet dan wél zelf geautoriseerd zijn om de BgZ te mogen versturen of opvragen. ;   De GTK Verzender mag vervolgens vertrouwen op de interne autorisatieregels bij de GTK Ontvanger (indien deze een valide authorization base heeft, zie ook TW-P-NP-009) ; |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [Z1.4.4 \| BgZ: Autorisatie](../z1-4-bgz-volume-3-content/z1-4-4-bgz-autorisatie.md) ; [PvE \| Notified Pull](../../../10-technische-kern-1-2-0/10-2-kern-volume-2a-twiin-technical-agreements/10-2-3-tta-fhir-notified-pull/pve-notified-pull.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Zelfverklaring ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-002** ; | <span id="Access-policy-en-autorisatiematrix"></span><span id="BgZ:PvEValidatie-eisen-Accesspolicyenautorisatiematrix"></span>Access policy en autorisatiematrix |
| --- | --- |
| **Legacy code** ; | BgZ-2a-AA-15 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-002 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MAG ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [Z1.4.4 \| BgZ: Autorisatie](../z1-4-bgz-volume-3-content/z1-4-4-bgz-autorisatie.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Zelfverklaring ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-003** ; | <span id="Workflow-task-aanmaken"></span><span id="BgZ:PvEValidatie-eisen-Workflow-taskaanmaken"></span>Workflow-task aanmaken |
| --- | --- |
| **Legacy code** ; | BgZ-3-1 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-003 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Authenticatie Autorisatie ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [Z1.4.2 \| BgZ: FHIR Workflow Task implementation](../z1-4-bgz-volume-3-content/z1-4-2-bgz-fhir-workflow-task-implementation.md) Z1.4.2 ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-005** ; | <span id="Notificatie-task-aanmaken"></span><span id="BgZ:PvEValidatie-eisen-Notificatie-taskaanmaken"></span>Notificatie-task aanmaken |
| --- | --- |
| **Legacy code** ; | BgZ-3-3 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-005 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [10.5.1 \| Twiin-01 \| Send Notification Task](../../../10-technische-kern-1-2-0/10-3-kern-volume-2b-transactions-tta/10-3-1-twiin-01-send-notification-task.md) 10.5.1 [Z1.4.1 \| BgZ: FHIR Task reference codes (deprecated)](../z1-4-bgz-volume-3-content/z1-4-1-bgz-fhir-task-reference-codes.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-006** ; | <span id="Notificatie-task-interpreteren"></span><span id="BgZ:PvEValidatie-eisen-Notificatie-taskinterpreteren"></span>Notificatie-task interpreteren |
| --- | --- |
| **Legacy code** ; | BgZ-3-4 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-006 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Ontvanger ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [10.5.1 \| Twiin-01 \| Send Notification Task](../../../10-technische-kern-1-2-0/10-3-kern-volume-2b-transactions-tta/10-3-1-twiin-01-send-notification-task.md) 10.5.1 [Z1.4.1 \| BgZ: FHIR Task reference codes (deprecated)](../z1-4-bgz-volume-3-content/z1-4-1-bgz-fhir-task-reference-codes.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-007** ; | <span id="FHIR-resources-volgens-BgZ-beschikbaarstellen"></span><span id="BgZ:PvEValidatie-eisen-FHIR-resourcesvolgensBgZbeschikbaarstellen"></span>FHIR-resources volgens BgZ beschikbaarstellen |
| --- | --- |
| **Legacy code** ; | BgZ-3-5 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-007 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1_BgZ_2017_Technical_IG](https://informatiestandaarden.nictiz.nl/wiki/BgZ:V1.1_BgZ_2017_Technical_IG) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-009** ; | <span id="Correspondentie-beschikbaarstellen"></span><span id="BgZ:PvEValidatie-eisen-Correspondentiebeschikbaarstellen"></span>Correspondentie beschikbaarstellen |
| --- | --- |
| **Legacy code** ; | BgZ-3-7 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-009 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [Z3 \| COR: Implementatiewijzer Correspondentie](../../z3-cor-implementatiewijzer-correspondentie-1-2-0-t.md) Z3 ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-012** ; | <span id="Send-Notification-parameters"></span><span id="BgZ:PvEValidatie-eisen-SendNotificationparameters"></span>Send Notification parameters |
| --- | --- |
| **Legacy code** ; | BgZ-3-10 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-012 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Deze parameters bieden de GTK Ontvanger de mogelijkheid om een binnenkomende notificatie intern verder te routeren. Het is aan de Twiin Deelnemer om deze lijsten te verspreiden onder de Twiin Deelnemers. ; |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Routering ; |
| **Rol** ; | GTK Twiin Deelnemer ; |
| **Actor** ; | GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [10.4.5 \| TTA - Addressing](../../../10-technische-kern-1-2-0/10-4-kern-volume-1b-technical-agreements-gf/10-2-8-tta-addressing.md) 10.4.5 ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Specifiek ; |

| **TW-T-BgZ-013** ; | <span id="Beschikbaarheid-GTK-en-systemen-achter-GTK"></span><span id="BgZ:PvEValidatie-eisen-BeschikbaarheidGTKensystemenachterGTK"></span>Beschikbaarheid GTK en systemen achter GTK |
| --- | --- |
| **Legacy code** ; | BgZ-3-11 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-T-BgZ-013 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Dit percentage is gebaseerd op de vuistregel dat dit: ;     Betrouwbaar genoeg is voor deze toepassing. ;     De kosten beperkt houdt in vergelijking met hogere beschikbaarheidsniveaus (>99,9%), waarin deze exponentieel stijgen. ; |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Ontvanger GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Zelfverklaring ; |
| **Niveau** ; | Specifiek ; |
