# Z1.2 | BgZ Volume 1 - Twiin Technical Agreement

This volume describes the technical side of the agreements to exchange information described in the Dutch standard Basisgegevensset Zorg. This technical agreement provides the exchange patterns in which this standard will be transmitted between two Twiin participants. In both patterns the consulting party should only query the data that is necessary.

<span id="Pushing-the-information"></span>
<span id="Z1.2|BgZVolume1-TwiinTechnicalAgreement-Pushingtheinformation"></span>

## Pushing the information

Because of the potential size of and potential security issues with the dataset BgZ, a traditional push was not preferred. The Notified Pull exchange pattern provides more possibilities surrounding these potential problems, like data minimisation by only querying the data that is needed and using user authentication on privacy data.

<span id="Pulling-the-information"></span>
<span id="Z1.2|BgZVolume1-TwiinTechnicalAgreement-Pullingtheinformation"></span>

## Pulling the information

Due to the nature of the dataset, the natural pull is the exchange pattern direct pull. There is only one dataset in each datasource, which means there is no need for further indexing. Localising the datasources is enough to find the dataset.

- [Z1.2.1 | TTA Exchanging BgZ - FHIR Notified Pull](z1-2-bgz-volume-2a-twiin-technical-agreement/z1-2-1-tta-exchanging-bgz-fhir-notified-pull.md)

- [Z1.2.2 | TTA Retrieving BgZ - FHIR Direct Pull](z1-2-bgz-volume-2a-twiin-technical-agreement/z1-2-2-tta-retrieving-bgz-fhir-direct-pull.md)

- [Z1.2.3 | TTA Retrieving BgZ - SOAP Indexed Pull](z1-2-bgz-volume-2a-twiin-technical-agreement/z1-2-3-tta-retrieving-bgz-soap-indexed-pull.md)

- [Z1.2.4 | TTA Exchanging BgZ - SOAP PUSH](z1-2-bgz-volume-2a-twiin-technical-agreement/z1-2-4-tta-exchanging-bgz-soap-push.md)
