# Z1.2.2 | TTA Retrieving BgZ - FHIR Direct Pull

Informative only. Please contact [info@twiin.nl](mailto:info@twiin.nl) if you are implementing this exchange pattern.

For this use case the exchange pattern Direct Pull with FHIR is used. Below you will find the description of this exchange pattern.

Original page can be found at: [10.3.4 | TTA FHIR - Pull](https://vzvz.atlassian.net/wiki/spaces/Twiin/pages/123240787/10.3.4+TTA+FHIR+-+Pull)

This exchange pattern (Direct Pull) is Draft, intended for further coordination with suppliers and healthcare providers.

This Twiin Technical Agreement (TTA) describes and specifies technical responsibilities to which parties agree when connecting to exchange transactions to facilitate the Direct Pull.

The retrieval of a patient’s medical record might for instance be initiated to retrieve history when the patient is scheduled for a patient requested second opinion. This transaction will only be supported with explicit consent of the patient.

<span id="Sequence-diagram"></span>
<span id="Z1.2.2|TTARetrievingBgZ-FHIRDirectPull-Sequencediagram"></span>

## Sequence diagram

The sequence diagram below visualises the flow for the Direct Pull interaction sequence based on HL7 FHIR®.

![image-20240425-115024.png](../../../../assets/02ee1844c7395e2336eceb4c394337d474162c8b3edb863a1eae6213cea53e1c.png)

The section consists of two steps. The steps correspond to the numbers in the sequence diagram.

| **Retrieving Organization performs Pull interaction(s)** ; | 1-2 ; | The Retrieving System executes the necessary FHIR queries to retrieve the necessary information for the usecase. ;   See [10.5.4 \| Twiin-04 \| Search Resource(s)](../../../10-technische-kern-1-2-0/10-3-kern-volume-2b-transactions-tta/10-3-4-twiin-04-search-resource-s.md) for a detailed description for the retrieval of resources. ; |
| --- | --- | --- |
