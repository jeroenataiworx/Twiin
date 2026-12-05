# OUT_OF_SCOPE_CONNECTION — 1. Validatie eisen

**Issue-ID:** `a4db59abedc0c3ea70a3`  
**Bronbestand:** `issues.json`  
**Bronrecord:** `52`  
**Type:** `OUT_OF_SCOPE_CONNECTION`  
**Status op exportmoment:** `REVIEW_REQUIRED`  

## Bronverwijzingen

[Bekijk bron in het statische model](../twiin-implementatiewijzer-zorgtoepassingen/z3-cor-implementatiewijzer-correspondentie-1-2-0-t/cor-samenvatting-pve.html)

[Bekijk oorspronkelijke Markdown in het pakket](../../source/markdown/twiin-implementatiewijzer-zorgtoepassingen/z3-cor-implementatiewijzer-correspondentie-1-2-0-t/cor-samenvatting-pve.md)

**Bronpad:** `markdown/twiin-implementatiewijzer-zorgtoepassingen/z3-cor-implementatiewijzer-correspondentie-1-2-0-t/cor-samenvatting-pve.md`

## Gecontroleerde bronuitsnede

```markdown
| COR-2a-NS-03 ; | network security ; | GTK verzender, GTK ontvanger ; | GTK verzender en GTK ontvanger maken gebruik van de juiste cryptografische algoritmes. ; | Verplicht gebruik van de volgende cryptografische algoritmes: ;     Certificate Verification: ECDSA of RSA ;     Key exchange: ECDHE ;     Bulk encryption: AES-256-GCM of ChaCha20-Poly1305 of AES-128-GCM ;     Hash functions: SHA-512 of SHA-384 of SHA-256 ;     Zie [https://www.ncsc.nl/documenten/publicaties/2021/januari/19/ict-beveiligingsrichtlijnen-voor-transport-layer-security-2.1](https://www.ncsc.nl/documenten/publicaties/2021/januari/19/ict-beveiligingsrichtlijnen-voor-transport-layer-security-2.1) ; |
| COR-2a-NS-04 ; | network security ; | GTK verzender, GTK ontvanger ; | GTK verzender en GTK ontvanger controleren minimaal ieder uur door middel van CRL of OCSP de geldigheid van de certificaten van systemen waarmee transacties plaatsvinden. ; | Zie [10.4.7 \| Network level security](../../10-technische-kern-1-2-0/10-4-kern-volume-1b-technical-agreements-gf/10-2-10-netwerk-level-security-mtls-1.md) ; |
| COR-2a-NS-05 ; | network security ; | GTK verzender, GTK ontvanger ; | Wanneer GTK verzender en GTK ontvanger de geldigheid van een UZI-servercertficaat controleren, doen zij dit op basis van de afspraken in het Certification Practice Statement (CPS) UZI-register. ; | Zie [Certification Practice Statement (CPS) \| Zorg CSP](https://www.zorgcsp.nl/certification-practice-statement-cps), artikel 4.5.2 ;   CRL’s: [https://www.zorgcsp.nl/certificate-revocation-lists-crl-s](https://www.zorgcsp.nl/certificate-revocation-lists-crl-s) ; |
| COR-2a-NS-06 ; | network security ; | GTK verzender, GTK ontvanger ; | Wanneer GTK verzender en GTK ontvanger de geldigheid van een PKIo-servercertficaat controleren, doen zij dit op basis van de afspraken in het Certification Practice Statement (CPS) PKIoverheid. ; | Zie [https://cps.pkioverheid.nl/cps_unified-v5_0-en.htm](https://cps.pkioverheid.nl/cps_unified-v5_0-en.htm), hoofdstuk 2 ; |
|  |  |  |  |  |
| COR-2b-trans-01 ; | Transactions - BgZ interactions ; | GTK verzender ; | GTK verzender is in staat een Workflow-Task aan te maken ; | Transactie 1 van [Z3.2.1.1 \| COR - Data interactions](z3-2-cor-volume-2a-twiin-technical-agreement/z3-2-1-cor-tta-exchanging-correspondence-fhir-noti/z3-2-1-1-cor-data-interactions.md) ; |
| COR-2b-trans-02 ; | Transactions - BgZ interactions ; | GTK verzender ; | GTK verzender is in staat een notificatie-create-request te versturen ; | Transactie 2 van [Z3.2.1.1 \| COR - Data interactions](z3-2-cor-volume-2a-twiin-technical-agreement/z3-2-1-cor-tta-exchanging-correspondence-fhir-noti/z3-2-1-1-cor-data-interactions.md) ;   Specificatie: [10.5.1 \| Twiin-01 \| Send Notification Task \| Request message](../../10-technische-kern-1-2-0/10-3-kern-volume-2b-transactions-tta/10-3-1-twiin-01-send-notification-task.md#request-message) ; |
```

## Volledige oorspronkelijke bevinding

```json
{
  "type": "OUT_OF_SCOPE_CONNECTION",
  "status": "REVIEW_REQUIRED",
  "source_url": "https://afsprakenstelsel.twiin.nl/normatief/ta150/cor-samenvatting-pve",
  "source_markdown": "markdown/twiin-implementatiewijzer-zorgtoepassingen/z3-cor-implementatiewijzer-correspondentie-1-2-0-t/cor-samenvatting-pve.md",
  "heading": "1. Validatie eisen",
  "block_index": 3,
  "link_text": "https://cps.pkioverheid.nl/cps_unified-v5_0-en.htm",
  "original_url": "https://cps.pkioverheid.nl/cps_unified-v5_0-en.htm",
  "target_url": "https://cps.pkioverheid.nl/cps_unified-v5_0-en.htm",
  "fragment": null,
  "http_status": 404,
  "detail": "Externe HTTP-controle: HTTP 404"
}
```
