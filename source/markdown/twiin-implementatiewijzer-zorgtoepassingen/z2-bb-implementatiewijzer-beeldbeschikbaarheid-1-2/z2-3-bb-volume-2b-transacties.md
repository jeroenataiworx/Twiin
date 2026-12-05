# Z2.3 | BB: Volume 2 - Transacties

In dit onderdeel worden de transacties voor uitwisseling binnen de zorgtoepassing Beeldbeschikbaarheid beschreven. Hierbij wordt zoveel mogelijk verwezen naar de transacties in de implementatie handleiding kern.

De uitwisseling vindt plaats op basis van SOAP transacties.

**Inhoud**

<span id="Transacties-tussen-GTK’s"></span>
<span id="Z2.3|BB:Volume2-Transacties-TransactiestussenGTK’s"></span>

## Transacties tussen GTK’s

| [Geïndexeerde bevraging](https://confluence.vzvz.nl/pages/viewpage.action?pageId=50371337) ; | [IHE ITI-38 \| Cross Gateway Query](../../10-technische-kern-1-2-0/10-3-kern-volume-2b-transactions-tta/10-4-2-ihe-iti-38-cross-gateway-query.md) ;   [IHE ITI-39 \| Cross Gateway Retrieve](../../10-technische-kern-1-2-0/10-3-kern-volume-2b-transactions-tta/10-4-3-ihe-iti-39-cross-gateway-retrieve.md) ;   [IHE RAD-75 \| Cross Gateway Retrieve Imaging Document Set](../../10-technische-kern-1-2-0/10-3-kern-volume-2b-transactions-tta/10-4-6-ihe-rad-75-cross-gateway-retrieve-imaging-d.md) ; |
| --- | --- |

Tussen de GTK's is het van belang dat er gebruik gemaakt wordt van een SAML token en een beveiligde verbinding door gebruik te maken van mTLS. Binnen het kern document zijn deze transacties verder uitgewerkt:

[IHE ITI-40 | Provide X-User Assertion](../../10-technische-kern-1-2-0/10-4-kern-volume-2c-transactions-ihe/10-6-1-identification-and-authentication/10-4-5-ihe-iti-40-provide-x-user-assertion.md)

[Network Level Security mTLS 1.3](../../10-technische-kern-1-2-0/10-4-kern-volume-1b-technical-agreements-gf/10-2-10-netwerk-level-security-mtls-1.md)

<span id="Transacties-naar-gemeenschappelijke-voorzieningen"></span>
<span id="Z2.3|BB:Volume2-Transacties-Transactiesnaargemeenschappelijkevoorzieningen"></span>

## Transacties naar gemeenschappelijke voorzieningen

Voor de transacties naar de gemeenschappelijke voorzieningen volgt hieronder een verwijzing naar het generiek implementatie en aansluitwijzer kern

[Transacties naar gemeenschappelijke voorzieningen](../../10-technische-kern-1-2-0/10-4-kern-volume-2c-transactions-ihe.md)

<span id="Voorbeeld-Transacties-tussen-GTK’s-en-bronsysteem"></span>
<span id="Z2.3|BB:Volume2-Transacties-VoorbeeldTransactiestussenGTK’senbronsysteem"></span>

## Voorbeeld Transacties tussen GTK’s en bronsysteem

Twiin schrijft in principe niet voor hoe de communicatie tussen de GTK’s en het bronsysteem plaatsvindt.

Wel geven we vanuit Twiin een voorbeeld hoe dit ingericht zou kunnen worden voor deze twee communicatiepatronen:

| [Geïndexeerde bevraging](https://confluence.vzvz.nl/pages/viewpage.action?pageId=50371337) ; | [[IHE:XDS ITI-18] Opvraag metadata bij een GTK-applicatie](https://confluence.vzvz.nl/display/Twiin/%5BIHE%3AXDS+ITI-18%5D+Opvraag+metadata+bij+een+GtK-applicatie?src=contextnavpagetreemode) ;   [[IHE:XDS ITI-43] Opvraag gegevens bij een andere GTK-applicatie](https://confluence.vzvz.nl/display/Twiin/%5BIHE%3AXDS+ITI-43%5D+Opvraag+gegevens+bij+een+andere+GtK-applicatie?src=contextnavpagetreemode) ;   [[IHE:XDS RAD-69] Opvraag beelden bij via een GTK-applicatie](https://confluence.vzvz.nl/display/Twiin/%5BIHE%3AXDS+RAD-69%5D+Opvraag+beelden+bij+via+een+GtK-applicatie?src=contextnavpagetreemode) ; |
| --- | --- |
| [Push - Versturen](https://confluence.vzvz.nl/display/Twiin/Uitwisselconcept%3A++Push+-+Versturen?src=contextnavpagetreemode) ; | [[IHE:XDS ITI-41] Aanmelden documenten](https://confluence.vzvz.nl/display/Twiin/%5BIHE%3AXDS+ITI-41%5D+Aanmelden+documenten?src=contextnavpagetreemode) ;   [[IHE:XDS ITI-42] Registreren metadata](https://confluence.vzvz.nl/display/Twiin/%5BIHE%3AXDS+ITI-42%5D+Registreren+metadata?src=contextnavpagetreemode) ;   [[IHE:XDS RAD-68] Aanmelden Beelden](https://confluence.vzvz.nl/display/Twiin/%5BIHE%3AXDS+ITI-41%5D+Aanmelden+documenten?src=contextnavpagetreemode) ; |

NB. ten opzichte van de transacties die in de kern zijn beschreven, zijn er voor beeldbeschikbaarheid geen aanvullingen
