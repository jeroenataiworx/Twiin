# Z2.4.1.1 | BB: Metadata

Om beeld en verslag uit te kunnen wisselen wordt gebruik gemaakt van de [10.7.1 | Document/beeld gebaseerde Metadata](../../../../10-technische-kern-1-2-0/10-5-kern-volume-3-content/10-5-1-document-beeld-gebaseerde-metadata.md) zoals beschreven in de kern.

Voor Zorgtoepassing Beeldbeschikbaarheid worden voor beeld en verslag een aantal van deze velden verplichtingen ingevuld.

<span id="1.1.1.-Invulling-metadata-voor-Beeldbeschikbaarheid"></span>
<span id="Z2.4.1.1|BB:Metadata -1.1.1.InvullingmetadatavoorBeeldbeschikbaarheid"></span>

#### 1.1.1. Invulling metadata voor Beeldbeschikbaarheid

- In het onderdeel Algemene metadata is het metadataveld 'referenceIdList' optioneel (O, Optional). Bij Beeldbeschikbaarheid is dit veld verplicht (R, Required) gesteld.

- Bij Zorgtoepassing Beeldbeschikbaarheid wordt momenteel enkel een Radiologisch verslag gedeeld als document. Voor de document gebaseerde metadata zijn hierom verplichte waarden vastgesteld. Zie hiervoor [BB: Metadata Radiologisch verslag](z2-4-1-2-bb-metadata-radiologisch-verslag.md)

- Bij Zorgtoepssing Beeldbeschikbaarheid worden momenteel enkel Radiologische beelden in het DICOM formaat uitgewisseld. Voor de beeld gebaseerde metadata zijn hierom verplichte waarden vastgesteld. Zie hiervoor [BB: Metadata Beeldvormend onderzoek Radiologie (DICOM)](z2-4-1-3-bb-metadata-beeldvormend-onderzoek-radiol.md)

<span id="Metadata-geïndexeerde-bevraging"></span>
<span id="Z2.4.1.1|BB:Metadata -Metadatageïndexeerdebevraging"></span>

## Metadata geïndexeerde bevraging

<span id="Disclaimer"></span>
<span id="Z2.4.1.1|BB:Metadata -Disclaimer"></span>

#### Disclaimer

Voor de vulling van metadata is gebruik gemaakt van de Nictiz Metadataset: [XDS metadata - Nictiz](https://nictiz.nl/standaarden/overzicht-van-standaarden/xds-metadata/)

De Nictiz metadata set is document gebaseerd en niet 1 op 1 van toepassing op b.v. resource gebaseerde uitwisseling.

Applicatie-laag

Het [communicatiepatroon geïndexeerde bevraging](../../../../10-technische-kern-1-2-0/10-1-kern-volume-1-uitwisselpatroon-overview/10-1-2-uitwisselpatroon-indexed-pull-geindexeerde-.md) maakt gebruik van metadata. De metadata wordt gebruikt binnen een use case om informatie te vinden bij verschillende zorgaanbieders.

Binnen Twiin passen we voor document gebaseerde bevragingen de volgende metadata-velden toe. De invulling van deze metadata-velden is vastgesteld binnen de use case.

| **Parameter** ; | **Opt** ; | **voorbeeld** ; | **beschrijving** ; |
| --- | --- | --- | --- |
| Author ; | R ; | ('Dr. Lewis Zimmerman') ; | Auteur van document ; |
| confidentialityCode ; | R ; | ('N^^2.16.840.1.113883.5.25') ; | vertrouwelijkheidsniveau ; |
| creationTime ; | R ; | 20100101230000 ; | Tijd van aanmelden ; |
| DocumentEntryStatus ; | R ; | ('urn:oasis:names:tc:ebxml-regrep:StatusType:Approved') ; | De status van het document ; |
| patientId ; | R ; | '123456789^^^&2.16.840.1.113883.2.4.6.3&ISO' ; | BSN van cliënt ; |
| referenceIdList ; | O ; | 642356235^^^&1.2.3.4.5.6&ISO^urn:ihe:iti:xds:2013:accession ; | Koppeling met ander document of beeld ; |
| repositoryUniqueId ; | R ; | 1.1.4567332.1.1 ; | Identificeert document Archief ; |
| serviceStartTime ; | R ; | 20100101230000 ; | Start van onderzoek ; |
| serviceStopTime ; | R ; | 20100101230000 ; | Stop van onderzoek ; |
| Document uniqueId ; | R ; | 1.3.6.1.4.1.12559.11.13.2.1.231 ; | Identificeert document ; |
| practiceSettingCode ; | R ; | ('309964003^^2.16.840.1.113883.6.96') ; | Specialisme (in voorbeeld Radiology Department) ; |
| DocumentEntryType ; | R ; | urn:uuid:7edca82f-054d-47f2-a032-9b2a5b5186c1 ; | Stable of On Demand ; |
| healthcareFacilityTypeCode ; | R ; | ('V4^^ 2.16.840.1.113883.2.4.15.1060') ; | Type ZA (Zie nictiz metadata) ; |
| formatCode ; | R ; | ('urn:ihe:rad:PDF^^1.3.6.1.4.1.19376.1.2.3') ; | Format van document ; |
| classCode ; | R ; | ('9491000146107^^2.16.840.1.113883.6.96') ; | Imaging Documentation ; |
| typeCode ; | R ; | ('722124004^^2.16.840.1.113883.6.96') ; | radiologisch verslag ; |
| mimeType ; | R ; | application/pdf ; | pdf ; |

In het geval er DICOM beelden gedeeld worden is de volgende aanvullende metadata nodig.

| **Parameter** ; | **Opt** ; | **voorbeeld** ; | **beschrijving** ; |
| --- | --- | --- | --- |
| StudyInstanceUID ; | R ; | Dicom tag (0020.000D) ; | Identificeert study ; |
| SeriesInstanceUID ; | R ; | Dicom tag (0020.000E) ; | Identificeert serie ; |
| eventCodeList ; | R ; | Dicom tag (0008,0060) (bijvoorbeeld MR) ; Anatomic Region ; | Geeft modaliteit aan ; Geeft lichaamsonderdeel aan ; |

<span id="Toelichting-algemene-metadata"></span>
<span id="Z2.4.1.1|BB:Metadata -Toelichtingalgemenemetadata"></span>

## Toelichting algemene metadata

<span id="confidentialityCode"></span>
<span id="Z2.4.1.1|BB:Metadata -confidentialityCode"></span>

##### *confidentialityCode*

Code om het vertrouwelijkheidsniveau van het document te classificeren. De Nictiz metadata schrijft voor welke codes er gebruikt kunnen worden. Het is aan de bronhouder van de data om te bepalen welke documenten er als 'normal' geclassificeerd worden en of er documenten of beelden zijn die een hoger vertrouwelijkheidsniveau nodig hebben.

<span id="DocumentEntryStatus"></span>
<span id="Z2.4.1.1|BB:Metadata -DocumentEntryStatus"></span>

##### *DocumentEntryStatus*

Status van het document, kan de waarde 'Approved' of 'Deprecated' bevatten. Een deprecated document is een document dat vervangen is.

<span id="referenceIdList"></span>
<span id="Z2.4.1.1|BB:Metadata -referenceIdList"></span>

##### *referenceIdList*

De waarde in de referenceIdList wordt gebruikt om meerdere documenten aan elkaar te relateren. Meest praktische voorbeeld is het 'koppelen' van het verslag aan de beelden. IHE schrijft het volgende voor;

| The referenceIdList may be populated with the Accession Number and assigning authority. ; |
| --- |

Bron: [*https://www.ihe.net/uploadedFiles/Documents/Radiology/IHE_RAD_TF_Vol2.pdf*](https://www.ihe.net/uploadedFiles/Documents/Radiology/IHE_RAD_TF_Vol2.pdf) table 4.68.4.1.2.3-1   
 Door bovenstaand te volgen zal er een unieke waarde zijn om toe te kennen aan de referenceIdList. Op deze waarde zal niet specifiek gezocht worden. Het is een manier voor de brondossierhouder om de data gestructureerd aan te bieden. De Nictiz metadataset schrijft hier de waarden voor die gebruikt moeten worden.

<span id="practiceSettingCode"></span>
<span id="Z2.4.1.1|BB:Metadata -practiceSettingCode"></span>

##### *practiceSettingCode*

Beschrijft het (zorg)specialisme. Een raadpleger kan een specifieke vraag (query) stellen om enkel data terug te krijgen over een specifiek specialisme, of alle binnengekomen data filteren op een specifiek specialisme.   
 De Nictiz metadataset schrijft hier de waarden voor die gebruikt moeten worden.

<span id="healthcareFacilityTypeCode"></span>
<span id="Z2.4.1.1|BB:Metadata -healthcareFacilityTypeCode"></span>

##### *healthcareFacilityTypeCode*

Beschrijft het zorgaanbiedertype. Een raadpleger kan een specifieke vraag (query) stellen om enkel data terug te krijgen over een specifiek zorgaanbiedertype, of alle binnengekomen data filteren op een specifiek zorgaanbiedertype.   
   
 De Nictiz metadataset schrijft hier de waarden voor die gebruikt moeten worden.
