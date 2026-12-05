# 10.5.8 | IHE ITI-39 | Cross Gateway Retrieve

<span id="Scope"></span>
<span id="10.5.8|IHEITI-39|CrossGatewayRetrieve-Scope"></span>

## Scope

This transaction is used by the Requesting GTK to retrieve one of more documents from the Responding GTK.

<span id="Use-Case-Roles"></span>
<span id="10.5.8|IHEITI-39|CrossGatewayRetrieve-UseCaseRoles"></span>

#### Use Case Roles

![ITI-39.png](../../../assets/ecdd9fab8d527323b74427f3e93eac780ebd08e5e4d8d272311b5fba95f42cb9.png)

This transaction uses SOAP v1.2 and Synchronous Web Services.

<span id="Referenced-standards"></span>
<span id="10.5.8|IHEITI-39|CrossGatewayRetrieve-Referencedstandards"></span>

## Referenced standards

Implementers of this transaction shall comply with all requirements described in[Web Services for IHE Transactions.](https://profiles.ihe.net/ITI/TF/Volume2/ch-V.html#Appendix%20V)

| ebRIM ; | OASIS/ebXML Registry Information Model v3.0 ; |
| --- | --- |
| ebRS ; | OASIS/ebXML Registry Services Specifications v3.0 ; |
| ITI TF-3:4 ; | Metadata used in Document Sharing profiles ; |
| MTOM ; | SOAP Message Transmission Optimization Mechanism [http://www.w3.org/TR/soap12-mtom/](http://www.w3.org/TR/soap12-mtom/) ; |

<span id="Messages"></span>
<span id="10.5.8|IHEITI-39|CrossGatewayRetrieve-Messages"></span>

## Messages

<span id="Cross-Gateway-Retrieve"></span>
<span id="10.5.8|IHEITI-39|CrossGatewayRetrieve-CrossGatewayRetrieve"></span>

#### Cross Gateway Retrieve

For more technical specification, see the original document: [https://profiles.ihe.net/ITI/TF/Volume2/ITI-39.html](https://profiles.ihe.net/ITI/TF/Volume2/ITI-39.html)

NB: This transaction is always performed in combination with the [transaction ITI-40](../10-4-kern-volume-2c-transactions-ihe/10-6-1-identification-and-authentication/10-4-5-ihe-iti-40-provide-x-user-assertion.md) where user data is added in a SAML token.   
 NB: All transactions are logged with an ITI-20 audit transaction, see IHE:ITI volume 2 for the correct implementation.”
