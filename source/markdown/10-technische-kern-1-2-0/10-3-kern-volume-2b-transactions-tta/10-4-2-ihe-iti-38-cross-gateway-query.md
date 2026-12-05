# 10.5.7 | IHE ITI-38 | Cross Gateway Query

<span id="Scope"></span>
<span id="10.5.7|IHEITI-38|CrossGatewayQuery-Scope"></span>

## Scope

This transaction is used by the Requesting GTK to retrieve metadata. The Requesting GTK sends this request to all Responding GTK’s where information is available. Prior to this transaction the Requesting GTK first needs to retrieve information about where metadata can be retrieved. This is needed to prevent excessive usage of the transaction to GTK’s where no information is available.

The Mitz open question specifications can be found on their website: [Bijlage | Architectuurdocumenten](https://vzvz.atlassian.net/wiki/spaces/MA11/pages/828314367/Bijlage+Architectuurdocumenten)

<span id="Use-Case-Roles"></span>
<span id="10.5.7|IHEITI-38|CrossGatewayQuery-UseCaseRoles"></span>

#### Use Case Roles

![ITI-38.png](../../../assets/eb815b8a960a9cebccfad62da65986e5346f4cae1dad9484a8987df864644665.png)

This transaction uses SOAP v1.2 and Synchronous Web Services.

<span id="Referenced-standards"></span>
<span id="10.5.7|IHEITI-38|CrossGatewayQuery-Referencedstandards"></span>

## Referenced standards

Implementers of this transaction shall comply with all requirements described in[Web Services for IHE Transactions.](https://profiles.ihe.net/ITI/TF/Volume2/ch-V.html#Appendix%20V)

| ebRIM ; | OASIS/ebXML Registry Information Model v3.0 ; |
| --- | --- |
| ebRS ; | OASIS/ebXML Registry Services Specifications v3.0 ; |
| ITI TF-3:4 ; | Metadata used in Document Sharing profiles ; |

<span id="Messages"></span>
<span id="10.5.7|IHEITI-38|CrossGatewayQuery-Messages"></span>

## Messages

<span id="Cross-Gateway-Query"></span>
<span id="10.5.7|IHEITI-38|CrossGatewayQuery-CrossGatewayQuery"></span>

#### Cross Gateway Query

For more technical specification, see the original document: [https://profiles.ihe.net/ITI/TF/Volume2/ITI-38.html](https://profiles.ihe.net/ITI/TF/Volume2/ITI-38.html)

The ITI-38 transaction supports the optional $**targetCommunityIdList** parameter allowing an Initiating Gateway actor to request a response from one or more "home communities" that are served by the Responding Gateway actor. The follow behavior is expected

| **$targetCommunityIdList** ; | **Expected behavior** ; |
| --- | --- |
| **Not included** ; | Backward compatibility use-case. The responding gateway is expected to return the same response as if no $targetCommunityIdlist was included in the request. ; |
| **Empty** ; | The Responding gateway respond with an error. ; |
| **Includes homeCommunityIds that are not known to the Responding Gateway** ; | Responding returns a partial success response indicating which homeCommunityIds were not recognized. The Initiating gateway should not treat this as an error. ; |
| **Includes homeCommunityIds that are known to the Responding Gateway** ; | Responding returns a success response. ; |

NB: This transaction is always performed in combination with the [transaction ITI-40](../10-4-kern-volume-2c-transactions-ihe/10-6-1-identification-and-authentication/10-4-5-ihe-iti-40-provide-x-user-assertion.md) where user data is added in a SAML token.   
 NB: All transactions are logged with an ITI-20 audit transaction, see IHE:ITI volume 2 for the correct implementation.”
