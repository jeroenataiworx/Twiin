# OUT_OF_SCOPE_CONNECTION — eventCodeList

**Issue-ID:** `83cb3a57e25c7d49fbdb`  
**Bronbestand:** `issues.json`  
**Bronrecord:** `41`  
**Type:** `OUT_OF_SCOPE_CONNECTION`  
**Status op exportmoment:** `REVIEW_REQUIRED`  

## Bronverwijzingen

[Bekijk bron in het statische model](../twiin-implementatiewijzer-zorgtoepassingen/z2-bb-implementatiewijzer-beeldbeschikbaarheid-1-2/z2-4-bb-volume-3-content/z2-4-1-bb-metadata/z2-4-1-3-bb-metadata-beeldvormend-onderzoek-radiol.html)

[Bekijk oorspronkelijke Markdown in het pakket](../../source/markdown/twiin-implementatiewijzer-zorgtoepassingen/z2-bb-implementatiewijzer-beeldbeschikbaarheid-1-2/z2-4-bb-volume-3-content/z2-4-1-bb-metadata/z2-4-1-3-bb-metadata-beeldvormend-onderzoek-radiol.md)

**Bronpad:** `markdown/twiin-implementatiewijzer-zorgtoepassingen/z2-bb-implementatiewijzer-beeldbeschikbaarheid-1-2/z2-4-bb-volume-3-content/z2-4-1-bb-metadata/z2-4-1-3-bb-metadata-beeldvormend-onderzoek-radiol.md`

## Gecontroleerde bronuitsnede

```markdown
| [737561001](http://snomed.info/id/737561001) ; | Structuur van wervelkolom en/of ruggenmerg ; |

- Bron: [https://www.ihe.net/uploadedFiles/Documents/Radiology/IHE_RAD_TF_Vol2.pdf 4.68.4.1.2.3-1](https://www.ihe.net/uploadedFiles/Documents/Radiology/IHE_RAD_TF_Vol2.pdf%204.68.4.1.2.3-1)   
 Bron; [http://dicom.nema.org/medical/dicom/current/output/html/part16.html#sect_CID_4](http://dicom.nema.org/medical/dicom/current/output/html/part16.html%22%20/l%20%22sect_CID_4)   
 In de eventCodeList moet een code uit de DICOM Content Mapping Resource Context Group CID 4 aanwezig zijn.   
 Bron: [https://dicom.innolitics.com/ciods/nm-image/general-series/00180015](https://dicom.innolitics.com/ciods/nm-image/general-series/00180015)   
 Bron: [https://dicom.innolitics.com/ciods/mr-image/mr-image/00082218](https://dicom.innolitics.com/ciods/mr-image/mr-image/00082218)            NB. Zodra de richtlijnen voor eventCodeList juist gevolgd wordt zal er een goede differentiatie gedaan kunnen worden tussen verschillende beeldvormende onderzoeken. Een query zou bijvoorbeeld kunnen zijn 'geef mij alle MR onderzoeken van patiënt X' of 'geef mij alle onderzoeken van patiënt X van de lumbaal regio'. Dit begint bij het juist vullen van DICOM tag (0008,2218) Anatomic Region Sequence. ;
```

## Volledige oorspronkelijke bevinding

```json
{
  "type": "OUT_OF_SCOPE_CONNECTION",
  "status": "REVIEW_REQUIRED",
  "source_url": "https://afsprakenstelsel.twiin.nl/normatief/ta150/z2-4-1-3-bb-metadata-beeldvormend-onderzoek-radiol",
  "source_markdown": "markdown/twiin-implementatiewijzer-zorgtoepassingen/z2-bb-implementatiewijzer-beeldbeschikbaarheid-1-2/z2-4-bb-volume-3-content/z2-4-1-bb-metadata/z2-4-1-3-bb-metadata-beeldvormend-onderzoek-radiol.md",
  "heading": "eventCodeList",
  "block_index": 33,
  "link_text": "http://dicom.nema.org/medical/dicom/current/output/html/part16.html#sect_CID_4",
  "original_url": "http://dicom.nema.org/medical/dicom/current/output/html/part16.html%22%20/l%20%22sect_CID_4",
  "target_url": "http://dicom.nema.org/medical/dicom/current/output/html/part16.html%22%20/l%20%22sect_CID_4",
  "fragment": null,
  "http_status": 404,
  "detail": "Externe HTTP-controle: HTTP 404"
}
```
