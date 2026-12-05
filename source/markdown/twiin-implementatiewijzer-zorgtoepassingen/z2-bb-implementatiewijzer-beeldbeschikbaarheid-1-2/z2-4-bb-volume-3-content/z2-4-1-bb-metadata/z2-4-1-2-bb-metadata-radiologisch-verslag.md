# BB: Metadata Radiologisch verslag

<span id="1.1.1.-Disclaimer"></span>
<span id="BB:MetadataRadiologischverslag-1.1.1.Disclaimer"></span>

#### 1.1.1. Disclaimer

Voor de vulling van metadata binnen BeeldBeschikbaarheid is gebruik gemaakt van de Nictiz Metadataset: [XDS metadata - Nictiz](https://nictiz.nl/standaarden/overzicht-van-standaarden/xds-metadata/)

Mochten er toch verschillen zijn tussen wat binnen Twiin wordt voorgeschreven en wat Nictiz voorschrijft, dan prefereert Nictiz.

Onderstaande tabel geeft weer welke metadata gekoppeld is aan een Radiologisch verslag.

| **Parameter** ; | **opt** ; | **Verplichte** **waarde** ; | **Beschrijving** ; |
| --- | --- | --- | --- |
| formatCode (optie a) ; | R ; | ('urn:ihe:rad:PDF^^1.3.6.1.4.1.19376.1.2.3') ; | Format van document ; |
| formatCode (optie b) ; | R ; |  | Format van document ; |
| classCode ; | R ; | **('9491000146107**^^ 2.16.840.1.113883.6.96 ') ; | Imaging Documentation ; |
| typeCode ; | R ; | **('722124004**^^ 2.16.840.1.113883.6.96 ') ; | radiologisch verslag ; |
| mimeType (optie a) ; | R ; | application/pdf ; | pdf ; |
| mimeType (optie b) ; | R ; | text/xml ; | cda ; |

<span id="2.-Toelichting-metadata-radiologisch-verslag"></span>
<span id="BB:MetadataRadiologischverslag-2.Toelichtingmetadataradiologischverslag"></span>

## 2. Toelichting metadata radiologisch verslag

Alle gebruikte codes zijn gebaseerd op de Nictiz Metadataset.

<span id="2.1.1.1.-formatCode"></span>
<span id="BB:MetadataRadiologischverslag-2.1.1.1.formatCode"></span>

##### *2.1.1.1. formatCode*

De formatCode geeft het format van het document aan. Een Radiologisch verslag mag of in CDA (text/xml) of PDF/A terug gegegeven worden door het Antwoordend GTK. Het Vragend GTK dient beide formaten te kunnen ontvangen.

<span id="2.1.1.2.-classCode"></span>
<span id="BB:MetadataRadiologischverslag-2.1.1.2.classCode"></span>

##### *2.1.1.2. classCode*

De classCode classificeert het document. Voor een radiologie verslag dient de class code **9491000146107** te zijn.

***typeCode***

De typeCode geeft het type document aan, het type document valt binnen de classificatie die eerder gedaan is. Voor een Radiologie verslag dient de typeCode **722124004** te zijn. *mimeType*

De mimeType geeft het mediatype van het document aan.

<span id="_Toc58516632"></span>
