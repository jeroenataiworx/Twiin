# 10.5.9 | IHE RAD-75 | Cross Gateway Retrieve Imaging Document Set

<span id="Scope"></span>
<span id="10.5.9|IHERAD-75|CrossGatewayRetrieveImagingDocumentSet-Scope"></span>

## Scope

This transaction is used by the Requesting GTK to retrieve images from sources behind Responding GTK’s. Prior to this transaction, the '[10.5.7 | IHE ITI-38 | Cross Gateway Query](10-4-2-ihe-iti-38-cross-gateway-query.md) is used for the necessary information (specifically the metadata of the KOS Objects and the KOS objects of the set of images to be requested)

<span id="Use-Case-Roles"></span>
<span id="10.5.9|IHERAD-75|CrossGatewayRetrieveImagingDocumentSet-UseCaseRoles"></span>

#### Use Case Roles

![rad75.png](../../../assets/1e24ac640d531d77f3f53a3ced88cacc78159ff224a9590fd9c292b4f31eb0e5.png)

This transaction uses SOAP v1.2 and Synchronous Web Services.

<span id="Referenced-standards"></span>
<span id="10.5.9|IHERAD-75|CrossGatewayRetrieveImagingDocumentSet-Referencedstandards"></span>

## Referenced standards

Implementers of this transaction shall comply with all requirements described in[Web Services for IHE Transactions.](https://profiles.ihe.net/ITI/TF/Volume2/ch-V.html#Appendix%20V)

| ebRIM ; | OASIS/ebXML Registry Information Model v3.0 ; |
| --- | --- |
| ebRS ; | OASIS/ebXML Registry Services Specifications v3.0 ; |
| ITI TF-3:4 ; | Metadata in Document Sharing profiles ; |
| MTOM ; | SOAP Message Transmission Optimization Mechanism [http://www.w3.org/TR/soap12-mtom/](http://www.w3.org/TR/soap12-mtom/) ; |
| XOP ; | XML-binary Optimized Packaging http://www.w3.org/TR/2005/REC-xop10-20050125/ ; |

<span id="Messages"></span>
<span id="10.5.9|IHERAD-75|CrossGatewayRetrieveImagingDocumentSet-Messages"></span>

## Messages

<span id="Cross-Gateway-Retrieve-Imaging-Document-Set"></span>
<span id="10.5.9|IHERAD-75|CrossGatewayRetrieveImagingDocumentSet-CrossGatewayRetrieveImagingDocumentSet"></span>

#### Cross Gateway Retrieve Imaging Document Set

For more technical specification, see the original document: [https://www.ihe.net/uploadedFiles/Documents/Radiology/IHE_RAD_TF_Vol3.pdf](https://www.ihe.net/uploadedFiles/Documents/Radiology/IHE_RAD_TF_Vol3.pdf)

NB: This transaction is always performed in combination with the transaction ITI-40 where user data is added in a SAML token.   
 NB: All transactions are logged with an ITI-20 audit transaction, see IHE:ITI volume 2 for the correct implementation.”
