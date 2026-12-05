# BB: Metadata Beeldvormend onderzoek Radiologie (DICOM)

<span id="Disclaimer"></span>
<span id="BB:MetadataBeeldvormendonderzoekRadiologie(DICOM)-Disclaimer"></span>

#### Disclaimer

Voor de vulling van metadata binnen BeeldBeschikbaarheid is gebruik gemaakt van de Nictiz Metadataset: [XDS metadata - Nictiz](https://nictiz.nl/standaarden/overzicht-van-standaarden/xds-metadata/)

Mochten er toch verschillen zijn tussen wat binnen Twiin wordt voorgeschreven en wat Nictiz voorschrijft, dan prefereert Nictiz.

Onderstaande tabel geeft weer welke metadata gekoppeld is aan een beeldvormend onderzoek (DICOM).

| **Parameter** ; | **Opt.** ; | **Verplichte waarde** ; | **Beschrijving** ; |
| --- | --- | --- | --- |
| formatCode ; | R ; | 1.2.840.10008.5.1.4.1.1.88.59 ; | Dicom SOP voor KOS ; |
| classCode ; | R ; | **('9491000146107**^^ 2.16.840.1.113883.6.96 ') ; | Imaging Documentation ; |
| typeCode ; | R ; | Dicom tag (0008,1032) ; | Voor RAD-68 (0008,1032) ; |
| mimeType ; | R ; | application/dicom ; | Type document ; |
| StudyInstanceUID ; | R ; | Dicom tag (0020.000D) ; | Identificeert study ; |
| SeriesInstanceUID ; | R ; | Dicom tag (0020.000E) ; | Identificeert serie ; |
| eventCodeList ; | R ; | Dicom tag (0008,0060) (bijvoorbeeld MR) ; Anatomic Region ; | Geeft modaliteit aan ; Geeft lichaamsonderdeel aan ; |

<span id="Toelichting-metadata-Beeldvormend-onderzoek-Radiologie-(DICOM)"></span>
<span id="BB:MetadataBeeldvormendonderzoekRadiologie(DICOM)-ToelichtingmetadataBeeldvormendonderzoekRadiologie(DICOM)"></span>

## Toelichting metadata Beeldvormend onderzoek Radiologie (DICOM)

Alle gebruikte codes zijn gebaseerd op de Nictiz Metadataset.

<span id="[hardBreak]formatCode"></span>
<span id="BB:MetadataBeeldvormendonderzoekRadiologie(DICOM)-formatCode"></span>

##### *formatCode*

De format code geeft het format van het document aan. In het geval van beeldvormende onderzoeken schrijft Nictiz voor de SOP class UID van het KOS object toe te voegen. De SOP class UID van het KOS object is **1.2.840.10008.5.1.4.1.1.88.59**. De SOP class UID is terug te vinden in de DICOM metadata van het KOS object in DICOM tag **(0008,0016) SOP Class UID.**

<span id="[hardBreak]classCode"></span>
<span id="BB:MetadataBeeldvormendonderzoekRadiologie(DICOM)-classCode"></span>

##### *classCode*

De class code classificeert het document. Voor een beeldvormend onderzoek dient de class code **9491000146107** te zijn.

<span id="[hardBreak]typeCode"></span>
<span id="BB:MetadataBeeldvormendonderzoekRadiologie(DICOM)-typeCode"></span>

##### *typeCode*

De typecode geeft het type document aan, het type document valt binnen de classificatie die eerder gedaan is. In het geval van een beeldvormend onderzoek dient de typeCode ontleend te worden uit de metadata van het KOS object in DICOM tag (**0008,1032) Procedure Code Sequence.**

<span id="[hardBreak]mimeType"></span>
<span id="BB:MetadataBeeldvormendonderzoekRadiologie(DICOM)-mimeType"></span>

##### *mimeType*

De mimeType geeft het mediatype van het document aan. Voor een beeldvormend onderzoek zal dit **application/dicom** zijn.

<span id="StudyInstanceUID"></span>
<span id="BB:MetadataBeeldvormendonderzoekRadiologie(DICOM)-StudyInstanceUID"></span>

##### *StudyInstanceUID*

Het StudyInstanceUID is het unieke nummer dat bij de studie van een beeldvormend onderzoek hoort. Het Study Instance UID is tijdens een RAD-75 (Cross Gateway Retrieve Imaging Document Set) request nodig om beelden te kunnen ophalen. Het Study Instance UID is terug te vinden in de DICOM metadata van het KOS object in DICOM tag **(0020.000D)** **StudyInstanceUID.**

<span id="SeriesInstanceUID"></span>
<span id="BB:MetadataBeeldvormendonderzoekRadiologie(DICOM)-SeriesInstanceUID"></span>

##### *SeriesInstanceUID*

Het SeriesInstanceUID is het unieke nummer dat bij de serie (onderdeel van de studie) van een beeldvormend onderzoek hoort. Het Series Instance UID is tijdens een RAD-75 (Cross Gateway Retrieve Imaging Document Set) request nodig om beelden te kunnen ophalen. Het Series Instance UID is terug te vinden in de DICOM metadata van het KOS object in DICOM tag **(0020.000E) SeriesInstanceUID**.

<span id="[hardBreak]eventCodeList"></span>
<span id="BB:MetadataBeeldvormendonderzoekRadiologie(DICOM)-eventCodeList"></span>

##### *eventCodeList*

De eventcodelist beschrijft twee waarden,

- De modaliteit waarmee de beelden verkregen zijn. Nictiz schrijft hier vaste waarden voor. De modaliteit is terug te vinden in de DICOM metadata van het KOS object in DICOM tag **(0008,0060) Modality.**

| In het geval een studie bestaat uit DICOM SOPS die verkregen zijn met meerdere modaliteiten zal de eventCodeList al deze modaliteiten hier weergeven. ; |
| --- |

bron [https://www.ihe.net/uploadedFiles/Documents/Radiology/IHE_RAD_TF_Vol2.pdf](https://www.ihe.net/uploadedFiles/Documents/Radiology/IHE_RAD_TF_Vol2.pdf)

- Het deel van het lichaam (Anatomic Region) waarover het beeld gaat.            Anatomic Region: the eventCodeList shall contain code(s) from the DICOM Content Mapping Resource (DICOM PS3.16) Context Group CID 4. Each anatomic region code's displayName shall be populted with the corresponding Code Meaning text from Context Group CID 4. ;

NB: In het Technisch Ontwerp Beeldbeschikbaarheid is inmiddels een kleinere selectie uit bovenstaande lijst gehaald en gepubliceerd. Twiin verwijst nog niet naar het Technisch Ontwerp omdat Nictiz zelf aangeeft dat het geheel nog in ontwerp is en niet gereed is voor implementatie.   
   
 onderstaande tabel is mogelijk hierom nog onderhevig aan wijziging.

Het goed kunnen terugsturen van de juiste metadata, is vooral bij lichaamsdeel sterk onderhevig aan het juist opslaan van deze codes bij de bron tijdens de acquisitie van het DICOM object. Het mappen naar onderstaande codes kan een uitdaging worden.

Twiin beschrijft communicatie tussen GtK’s, echter het is zeer belangrijk dat zorginstellingen zich bewust zijn van een correcte vastlegging van gegevens en adviseert (naast alle andere metadata) onderstaande tabel ter harte te nemen om zo snel mogelijk DICOM metadata correct te vullen.

| SNOMED CT Code ; | Code Meaning NL ; |
| --- | --- |
| [63337009](http://snomed.info/id/63337009) ; | Structuur van onderste gedeelte van romp ; |
| [38266002](http://snomed.info/id/38266002) ; | Gehele lichaam in totaliteit ; |
| [53120007](http://snomed.info/id/53120007) ; | Structuur van bovenste extremiteit ; |
| [61685007](http://snomed.info/id/61685007) ; | Structuur van onderste extremiteit ; |
| [67734004](http://snomed.info/id/67734004) ; | Structuur van bovenste deel van romp ; |
| [774007](http://snomed.info/id/774007) ; | Structuur van hoofd-halsregio ; |
| [113257007](http://snomed.info/id/113257007) ; | Structuur van tractus circulatorius ; |
| [80891009](http://snomed.info/id/80891009) ; | Structuur van hart ; |
| [76752008](http://snomed.info/id/76752008) ; | Structuur van mamma ; |
| [737561001](http://snomed.info/id/737561001) ; | Structuur van wervelkolom en/of ruggenmerg ; |

- Bron: [https://www.ihe.net/uploadedFiles/Documents/Radiology/IHE_RAD_TF_Vol2.pdf 4.68.4.1.2.3-1](https://www.ihe.net/uploadedFiles/Documents/Radiology/IHE_RAD_TF_Vol2.pdf%204.68.4.1.2.3-1)   
 Bron; [http://dicom.nema.org/medical/dicom/current/output/html/part16.html#sect_CID_4](http://dicom.nema.org/medical/dicom/current/output/html/part16.html%22%20/l%20%22sect_CID_4)   
 In de eventCodeList moet een code uit de DICOM Content Mapping Resource Context Group CID 4 aanwezig zijn.   
 Bron: [https://dicom.innolitics.com/ciods/nm-image/general-series/00180015](https://dicom.innolitics.com/ciods/nm-image/general-series/00180015)   
 Bron: [https://dicom.innolitics.com/ciods/mr-image/mr-image/00082218](https://dicom.innolitics.com/ciods/mr-image/mr-image/00082218)            NB. Zodra de richtlijnen voor eventCodeList juist gevolgd wordt zal er een goede differentiatie gedaan kunnen worden tussen verschillende beeldvormende onderzoeken. Een query zou bijvoorbeeld kunnen zijn 'geef mij alle MR onderzoeken van patiënt X' of 'geef mij alle onderzoeken van patiënt X van de lumbaal regio'. Dit begint bij het juist vullen van DICOM tag (0008,2218) Anatomic Region Sequence. ;
