# BgZ: PvE Notified Pull-eisen

De eisen van communicatiepatroon Notified Pull die benodigd voor deze toepassing staan hier genoemd. Waar aanvullende afspraken zijn gemaakt, vind je deze bij ‘Implicatie bij toepassing’ of is er een afgeleide van de basiseis aangemaakt. Toelichting over de opgenomen attributen is te vinden onder [1.3 | Schrijfwijze van objecten](../../../1-leeswijzer/1-3-schrijfwijze-van-objecten.md).

<span id="Communicatiepatroon:-Notified-Pull"></span>
<span id="BgZ:PvENotifiedPull-eisen-Communicatiepatroon:NotifiedPull"></span>

## Communicatiepatroon: Notified Pull

| **TW-P-NP-001** ; | <span id="Aanbieden-notificatie-endpoint"></span><span id="BgZ:PvENotifiedPull-eisen-Aanbiedennotificatie-endpoint"></span>Aanbieden notificatie-endpoint |
| --- | --- |
| **Legacy code** ; | BgZ-2a-TANP-01 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-P-NP-001 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Een endpoint kan worden gedeeld door meerdere Twiin Deelnemers (bijv. een endpoint per GTK/ SaaS-dienst) of er kan sprake zijn van een endpoint per Twiin Deelnemer. ; |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Patroon** ; | Notified Pull ; |
| **Actor** ; | GTK Ontvanger ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [10.3.1 \| TTA FHIR - Notified pull](../../../10-technische-kern-1-2-0/10-2-kern-volume-2a-twiin-technical-agreements/10-2-3-tta-fhir-notified-pull.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-P-NP-002** ; | <span id="Aanbieden-resource-endpoint"></span><span id="BgZ:PvENotifiedPull-eisen-Aanbiedenresource-endpoint"></span>Aanbieden resource-endpoint |
| --- | --- |
| **Legacy code** ; | BgZ-2a-TANP-02 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-P-NP-002 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Een endpoint kan worden gedeeld door meerdere Twiin Deelnemers (bijv. een endpoint per GTK/ SaaS-dienst) of er kan sprake zijn van een endpoint per Twiin Deelnemer. ; |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Patroon** ; | Notified Pull ; |
| **Actor** ; | GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [10.3.1 \| TTA FHIR - Notified pull](../../../10-technische-kern-1-2-0/10-2-kern-volume-2a-twiin-technical-agreements/10-2-3-tta-fhir-notified-pull.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-P-NP-003** ; | <span id="Aanbieden-token-endpoint"></span><span id="BgZ:PvENotifiedPull-eisen-Aanbiedentoken-endpoint"></span>Aanbieden token-endpoint |
| --- | --- |
| **Legacy code** ; | BgZ-2a-TANP-03 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-P-NP-003 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Een endpoint kan worden gedeeld door meerdere Twiin Deelnemers (bijv. een endpoint per GTK/ SaaS-dienst) of er kan sprake zijn van een endpoint per Twiin Deelnemer. ; |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Patroon** ; | Notified Pull ; |
| **Actor** ; | GTK Ontvanger GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [10.3.1 \| TTA FHIR - Notified pull](../../../10-technische-kern-1-2-0/10-2-kern-volume-2a-twiin-technical-agreements/10-2-3-tta-fhir-notified-pull.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-P-NP-004** ; | <span id="Aanmaken-authorization_base"></span><span id="BgZ:PvENotifiedPull-eisen-Aanmakenauthorization_base"></span>Aanmaken authorization_base |
| --- | --- |
| **Legacy code** ; | BgZ-2a-AA-06 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-P-NP-004 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Omdat de `authorization_base` alleen door GTK Verzender wordt verwerkt, worden de vorm en inhoud ervan bepaald door GTK Verzender. GTK Ontvanger mag niet afhankelijk zijn van het formaat of de inhoud van `authorization_base`. De vorm en inhoud van de `authorization_base` is (nog) niet gebonden aan normatieve eisen. Het bepalen van vorm en inhoud doet GTK Verzender bij voorkeur in afstemming met de gebruikte infrastructuur. ; |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Patroon** ; | Notified Pull ; |
| **Actor** ; | GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [Twiin-07 \| Token Request \| Authorization base](../../../10-technische-kern-1-2-0/10-4-kern-volume-2c-transactions-ihe/10-6-2-authorization/10-3-7-twiin-07-token-request.md#Authorization-base) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-P-NP-005** ; | <span id="Aanmaken-autorization_grant"></span><span id="BgZ:PvENotifiedPull-eisen-Aanmakenautorization_grant"></span>Aanmaken autorization_grant |
| --- | --- |
| **Legacy code** ; | BgZ-2a-AA-07 / BgZ-2a-AA-12 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-P-NP-005 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Patroon** ; | Notified Pull ; |
| **Actor** ; | GTK Ontvanger GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [10.4.2 \| TTA FHIR - Authorization](../../../10-technische-kern-1-2-0/10-4-kern-volume-1b-technical-agreements-gf/10-2-5-tta-fhir-authentication-authorization.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-P-NP-006** ; | <span id="Aanmaken-access-token-request-voor-notification-endpoint"></span><span id="BgZ:PvENotifiedPull-eisen-Aanmakenaccesstokenrequestvoornotification-endpoint"></span>Aanmaken access token request voor notification-endpoint |
| --- | --- |
| **Legacy code** ; | BgZ-2a-AA-08 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-P-NP-006 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Patroon** ; | Notified Pull ; |
| **Actor** ; | GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [Twiin-07 \| Token Request \| Access token request](../../../10-technische-kern-1-2-0/10-4-kern-volume-2c-transactions-ihe/10-6-2-authorization/10-3-7-twiin-07-token-request.md#Access-token-request) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-P-NP-007** ; | <span id="Gelijke-waardes-in-authentication_grant-en-access-token-request"></span><span id="BgZ:PvENotifiedPull-eisen-Gelijkewaardesinauthentication_grantenaccesstokenrequest"></span>Gelijke waardes in authentication_grant en access token request |
| --- | --- |
| **Legacy code** ; | BgZ-2a-AA-09 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-P-NP-007 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Patroon** ; | Notified Pull ; |
| **Actor** ; | GTK Ontvanger GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [Twiin-07 \| Token Request](../../../10-technische-kern-1-2-0/10-4-kern-volume-2c-transactions-ihe/10-6-2-authorization/10-3-7-twiin-07-token-request.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-P-NP-008** ; | <span id="Afhandelen-access-token-request-voor-notification-server-endpoint"></span><span id="BgZ:PvENotifiedPull-eisen-Afhandelenaccesstokenrequestvoornotificationserverendpoint"></span>Afhandelen access token request voor notification server endpoint |
| --- | --- |
| **Legacy code** ; | BgZ-2a-AA-10 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-P-NP-008 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Patroon** ; | Notified Pull ; |
| **Actor** ; | GTK Ontvanger ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [Twiin-07 \| Token Request](../../../10-technische-kern-1-2-0/10-4-kern-volume-2c-transactions-ihe/10-6-2-authorization/10-3-7-twiin-07-token-request.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-P-NP-009** ; | <span id="Controleren-autorization_base"></span><span id="BgZ:PvENotifiedPull-eisen-Controlerenautorization_base"></span>Controleren autorization_base |
| --- | --- |
| **Legacy code** ; | BgZ-1-authz-03 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-P-NP-009 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Wanneer de grondslag niet meekomt in de uitwisseling, is er geen sprake van het notified pull communicatiepatroon en dient de GTK Ontvanger op basis van de in de autorisatierichtlijn beschreven rollen het verzoek te autoriseren. ; |
| **Vereiste** ; | MOET ; |
| **Implicatie bij toepassing** ; | Voor de zorgtoepassing BgZ betreft dit de [Autorisatierichtlijn Basisgegevensset Zorg](https://www.aorta-lsp.nl/over-aorta-lsp/autorisatierichtlijnen/autorisatierichtlijn-basisgegevensset-zorg-bgz) ; |
| **Rol** ; | GTK ; |
| **Patroon** ; | Notified Pull ; |
| **Actor** ; | GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [10.4.2 \| TTA FHIR - Authorization](../../../10-technische-kern-1-2-0/10-4-kern-volume-1b-technical-agreements-gf/10-2-5-tta-fhir-authentication-authorization.md) ; [10.5.5 \| Twiin-05 \| Retrieve Resource](../../../10-technische-kern-1-2-0/10-3-kern-volume-2b-transactions-tta/10-3-5-twiin-05-retrieve-resource.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-P-NP-010** ; | <span id="Aanmaken-Workflow-Taks"></span><span id="BgZ:PvENotifiedPull-eisen-AanmakenWorkflow-Taks"></span>Aanmaken Workflow-Taks |
| --- | --- |
| **Legacy code** ; | BgZ-2b-trans-01 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-P-NP-010 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Patroon** ; | Notified Pull ; |
| **Actor** ; | GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [10.3.1.1 Notified Pull - Data interactions](../../../10-technische-kern-1-2-0/10-2-kern-volume-2a-twiin-technical-agreements/10-2-3-tta-fhir-notified-pull/10-2-3-1-notified-pull-data-interactions.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-P-NP-011** ; | <span id="Versturen-notificatie-create-request"></span><span id="BgZ:PvENotifiedPull-eisen-Versturennotificatie-create-request"></span>Versturen notificatie-create-request |
| --- | --- |
| **Legacy code** ; | BgZ-2b-trans-02 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-P-NP-011 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Patroon** ; | Notified Pull ; |
| **Actor** ; | GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [10.5.1 \| Twiin-01 \| Send Notification Task](../../../10-technische-kern-1-2-0/10-3-kern-volume-2b-transactions-tta/10-3-1-twiin-01-send-notification-task.md) ; [10.3.1.1 Notified Pull - Data interactions](../../../10-technische-kern-1-2-0/10-2-kern-volume-2a-twiin-technical-agreements/10-2-3-tta-fhir-notified-pull/10-2-3-1-notified-pull-data-interactions.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-P-NP-012** ; | <span id="Afhandelen-notificatie-create-request"></span><span id="BgZ:PvENotifiedPull-eisen-Afhandelennotificatie-create-request"></span>Afhandelen notificatie-create-request |
| --- | --- |
| **Legacy code** ; | BgZ-2b-trans-03 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-P-NP-012 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Patroon** ; | Notified Pull ; |
| **Actor** ; | GTK Ontvanger ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [10.5.1 \| Twiin-01 \| Send Notification Task](../../../10-technische-kern-1-2-0/10-3-kern-volume-2b-transactions-tta/10-3-1-twiin-01-send-notification-task.md) ; [10.3.1.1 Notified Pull - Data interactions](../../../10-technische-kern-1-2-0/10-2-kern-volume-2a-twiin-technical-agreements/10-2-3-tta-fhir-notified-pull/10-2-3-1-notified-pull-data-interactions.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-P-NP-013** ; | <span id="Versturen-notificatie-create-request-bij-updates"></span><span id="BgZ:PvENotifiedPull-eisen-Versturennotificatie-create-requestbijupdates"></span>Versturen notificatie-create-request bij updates |
| --- | --- |
| **Legacy code** ; | BgZ-2b-trans-04 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-P-NP-013 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Patroon** ; | Notified Pull ; |
| **Actor** ; | GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [10.5.1 \| Twiin-01 \| Send Notification Task](../../../10-technische-kern-1-2-0/10-3-kern-volume-2b-transactions-tta/10-3-1-twiin-01-send-notification-task.md) ; [10.3.1.1 Notified Pull - Data interactions](../../../10-technische-kern-1-2-0/10-2-kern-volume-2a-twiin-technical-agreements/10-2-3-tta-fhir-notified-pull/10-2-3-1-notified-pull-data-interactions.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-P-NP-014** ; | <span id="Afhandelen-notificatie-create-request-bij-updates"></span><span id="BgZ:PvENotifiedPull-eisen-Afhandelennotificatie-create-requestbijupdates"></span>Afhandelen notificatie-create-request bij updates |
| --- | --- |
| **Legacy code** ; | BgZ-2b-trans-05 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-P-NP-014 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Patroon** ; | Notified Pull ; |
| **Actor** ; | GTK Ontvanger ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [10.5.1 \| Twiin-01 \| Send Notification Task](../../../10-technische-kern-1-2-0/10-3-kern-volume-2b-transactions-tta/10-3-1-twiin-01-send-notification-task.md) ; [10.3.1.1 Notified Pull - Data interactions](../../../10-technische-kern-1-2-0/10-2-kern-volume-2a-twiin-technical-agreements/10-2-3-tta-fhir-notified-pull/10-2-3-1-notified-pull-data-interactions.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-P-NP-015** ; | <span id="Versturen-annulering"></span><span id="BgZ:PvENotifiedPull-eisen-Versturenannulering"></span>Versturen annulering |
| --- | --- |
| **Legacy code** ; | BgZ-2b-trans-06 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-P-NP-015 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MAG ; |
| **Rol** ; | GTK ; |
| **Patroon** ; | Notified Pull ; |
| **Actor** ; | GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [10.5.2 \| Twiin-02 \| Cancel Notification Task](../../../10-technische-kern-1-2-0/10-3-kern-volume-2b-transactions-tta/10-3-2-twiin-02-cancel-notification-task.md) ; [10.3.1.1 Notified Pull - Data interactions](../../../10-technische-kern-1-2-0/10-2-kern-volume-2a-twiin-technical-agreements/10-2-3-tta-fhir-notified-pull/10-2-3-1-notified-pull-data-interactions.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-P-NP-016** ; | <span id="Afhandeling-annulering"></span><span id="BgZ:PvENotifiedPull-eisen-Afhandelingannulering"></span>Afhandeling annulering |
| --- | --- |
| **Legacy code** ; | BgZ-2b-trans-07 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-P-NP-016 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Patroon** ; | Notified Pull ; |
| **Actor** ; | GTK Ontvanger ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [10.5.2 \| Twiin-02 \| Cancel Notification Task](../../../10-technische-kern-1-2-0/10-3-kern-volume-2b-transactions-tta/10-3-2-twiin-02-cancel-notification-task.md) ; [10.3.1.1 Notified Pull - Data interactions](../../../10-technische-kern-1-2-0/10-2-kern-volume-2a-twiin-technical-agreements/10-2-3-tta-fhir-notified-pull/10-2-3-1-notified-pull-data-interactions.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-P-NP-017** ; | <span id="Uitvoeren-read-operaties"></span><span id="BgZ:PvENotifiedPull-eisen-Uitvoerenread-operaties"></span>Uitvoeren read-operaties |
| --- | --- |
| **Legacy code** ; | BgZ-2b-trans-08.read ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-P-NP-017 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | De read-operaties zijn opgenomen in de notificatie-task onder Task.input:read-available-resources. ; |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Patroon** ; | Notified Pull ; |
| **Actor** ; | GTK Ontvanger ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [10.5.5 \| Twiin-05 \| Retrieve Resource](../../../10-technische-kern-1-2-0/10-3-kern-volume-2b-transactions-tta/10-3-5-twiin-05-retrieve-resource.md) ; [10.3.1.1 Notified Pull - Data interactions](../../../10-technische-kern-1-2-0/10-2-kern-volume-2a-twiin-technical-agreements/10-2-3-tta-fhir-notified-pull/10-2-3-1-notified-pull-data-interactions.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-P-NP-018** ; | <span id="Afhandelen-read-requests"></span><span id="BgZ:PvENotifiedPull-eisen-Afhandelenread-requests"></span>Afhandelen read-requests |
| --- | --- |
| **Legacy code** ; | BgZ-2b-trans-09.read ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-P-NP-018 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Patroon** ; | Notified Pull ; |
| **Actor** ; | GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [10.5.5 \| Twiin-05 \| Retrieve Resource](../../../10-technische-kern-1-2-0/10-3-kern-volume-2b-transactions-tta/10-3-5-twiin-05-retrieve-resource.md) ; [10.3.1.1 Notified Pull - Data interactions](../../../10-technische-kern-1-2-0/10-2-kern-volume-2a-twiin-technical-agreements/10-2-3-tta-fhir-notified-pull/10-2-3-1-notified-pull-data-interactions.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-P-NP-019** ; | <span id="Uitvoeren-search-operaties-resource-endpoint"></span><span id="BgZ:PvENotifiedPull-eisen-Uitvoerensearch-operatiesresource-endpoint"></span>Uitvoeren search-operaties resource-endpoint |
| --- | --- |
| **Legacy code** ; | BgZ-2b-trans-08.search ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-P-NP-019 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | De search-operaties zijn opgenomen in de notificatie-task onder Task.input:query-available-resources. ; |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Patroon** ; | Notified Pull ; |
| **Actor** ; | GTK Ontvanger ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [10.3.1.1 Notified Pull - Data interactions](../../../10-technische-kern-1-2-0/10-2-kern-volume-2a-twiin-technical-agreements/10-2-3-tta-fhir-notified-pull/10-2-3-1-notified-pull-data-interactions.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-P-NP-020** ; | <span id="Afhandelen-search-requests-resource-endpoint"></span><span id="BgZ:PvENotifiedPull-eisen-Afhandelensearch-requestsresource-endpoint"></span>Afhandelen search-requests resource-endpoint |
| --- | --- |
| **Legacy code** ; | BgZ-2b-trans-09.search ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-P-NP-020 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Patroon** ; | Notified Pull ; |
| **Actor** ; | GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [10.3.1.1 Notified Pull - Data interactions](../../../10-technische-kern-1-2-0/10-2-kern-volume-2a-twiin-technical-agreements/10-2-3-tta-fhir-notified-pull/10-2-3-1-notified-pull-data-interactions.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-P-NP-021** ; | <span id="Uitvoeren-read-operatie-ophalen-workflow-task"></span><span id="BgZ:PvENotifiedPull-eisen-Uitvoerenread-operatieophalenworkflow-task"></span>Uitvoeren read-operatie ophalen workflow-task |
| --- | --- |
| **Legacy code** ; | BgZ-2b-trans-10 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-P-NP-021 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | De indicator voor de aanwezigheid van een workflow-task is opgenomen in de notificatie-task onder Task.input:get-worflow-task.valueBoolean (waarde is `true`). ; |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Patroon** ; | Notified Pull ; |
| **Actor** ; | GTK Ontvanger ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [10.5.3 \| Twiin-03 \| Get Workflow Task](../../../10-technische-kern-1-2-0/10-3-kern-volume-2b-transactions-tta/10-3-3-twiin-03-get-workflow-task.md) ; [10.3.1.1 Notified Pull - Data interactions](../../../10-technische-kern-1-2-0/10-2-kern-volume-2a-twiin-technical-agreements/10-2-3-tta-fhir-notified-pull/10-2-3-1-notified-pull-data-interactions.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-P-NP-022** ; | <span id="Afhandelen-read-operatie-workflow-task"></span><span id="BgZ:PvENotifiedPull-eisen-Afhandelenread-operatieworkflow-task"></span>Afhandelen read-operatie workflow-task |
| --- | --- |
| **Legacy code** ; | BgZ-2b-trans-11 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-P-NP-022 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Patroon** ; | Notified Pull ; |
| **Actor** ; | GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [10.3.1.1 Notified Pull - Data interactions](../../../10-technische-kern-1-2-0/10-2-kern-volume-2a-twiin-technical-agreements/10-2-3-tta-fhir-notified-pull/10-2-3-1-notified-pull-data-interactions.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-P-NP-023** ; | <span id="Uitvoeren-read-operatie-uit-workflow-task"></span><span id="BgZ:PvENotifiedPull-eisen-Uitvoerenread-operatieuitworkflow-task"></span>Uitvoeren read-operatie uit workflow-task |
| --- | --- |
| **Legacy code** ; | BgZ-2b-trans-12.read ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-P-NP-023 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | De read-operaties zijn opgenomen in de workflow-task onder `Task.input:read-available-resources`. ; |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Patroon** ; | Notified Pull ; |
| **Actor** ; | GTK Ontvanger ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [10.5.5 \| Twiin-05 \| Retrieve Resource](../../../10-technische-kern-1-2-0/10-3-kern-volume-2b-transactions-tta/10-3-5-twiin-05-retrieve-resource.md) ; [10.3.1.1 Notified Pull - Data interactions](../../../10-technische-kern-1-2-0/10-2-kern-volume-2a-twiin-technical-agreements/10-2-3-tta-fhir-notified-pull/10-2-3-1-notified-pull-data-interactions.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-P-NP-024** ; | <span id="Afhandelen-read-request"></span><span id="BgZ:PvENotifiedPull-eisen-Afhandelenread-request"></span>Afhandelen read-request |
| --- | --- |
| **Legacy code** ; | BgZ-2b-trans-13.read ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-P-NP-024 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Patroon** ; | Notified Pull ; |
| **Actor** ; | GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [10.5.5 \| Twiin-05 \| Retrieve Resource](../../../10-technische-kern-1-2-0/10-3-kern-volume-2b-transactions-tta/10-3-5-twiin-05-retrieve-resource.md) ; [10.3.1.1 Notified Pull - Data interactions](../../../10-technische-kern-1-2-0/10-2-kern-volume-2a-twiin-technical-agreements/10-2-3-tta-fhir-notified-pull/10-2-3-1-notified-pull-data-interactions.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-P-NP-025** ; | <span id="Uitvoeren-search-operaties-op-resource-endpoint"></span><span id="BgZ:PvENotifiedPull-eisen-Uitvoerensearch-operatiesopresource-endpoint"></span>Uitvoeren search-operaties op resource-endpoint |
| --- | --- |
| **Legacy code** ; | BgZ-2b-trans-12.search ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-P-NP-025 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | De search-operaties zijn opgenomen in de workflow-task onder `Task.input:query-available-resources`. ; |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Patroon** ; | Notified Pull ; |
| **Actor** ; | GTK Ontvanger ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [10.3.1.1 Notified Pull - Data interactions](../../../10-technische-kern-1-2-0/10-2-kern-volume-2a-twiin-technical-agreements/10-2-3-tta-fhir-notified-pull/10-2-3-1-notified-pull-data-interactions.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-P-NP-026** ; | <span id="Afhandelen-search-operaties-op-resource-endpoint"></span><span id="BgZ:PvENotifiedPull-eisen-Afhandelensearch-operatiesopresource-endpoint"></span>Afhandelen search-operaties op resource-endpoint |
| --- | --- |
| **Legacy code** ; | BgZ-2b-trans-13.search ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-P-NP-026 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Rol** ; | GTK ; |
| **Patroon** ; | Notified Pull ; |
| **Actor** ; | GTK Verzender ; |
| **Toepassing** ; | BgZ Correspondentie ; |
| **Referenties** ; | [10.3.1.1 Notified Pull - Data interactions](../../../10-technische-kern-1-2-0/10-2-kern-volume-2a-twiin-technical-agreements/10-2-3-tta-fhir-notified-pull/10-2-3-1-notified-pull-data-interactions.md) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |
