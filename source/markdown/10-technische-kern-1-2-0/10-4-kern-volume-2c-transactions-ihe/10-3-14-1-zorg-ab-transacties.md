# 10.6.5 | Addressing - ZORG-AB Transacties

Beschreven in de "VZVZ ZORG-AB Implementatiehandleiding". Voor meer informatie:

Dit is een externe transactie. Zie voor meer informatie: [https://www.vzvz.nl/diensten/gemeenschappelijke-diensten/zorg-ab/implementeren-leveranciers](https://www.vzvz.nl/diensten/gemeenschappelijke-diensten/zorg-ab/implementeren-leveranciers)

Binnen Twiin worden de volgende transacties gebruikt:

- GET Organization

- GET Endpoint

[ZORG-AB 2.9.1](https://www.vzvz.nl/diensten/gemeenschappelijke-diensten/zorg-ab/releases) kent twee type interfaces die gebruikt kunnen worden: Native REST (OData URL conventies) en een HL7 FHIR interface. De GTK kan kiezen of, en zo ja welke interface van ZORG-AB gebruikt wordt. ZORG-AB dient nog wel aangepast te worden om ook Twiin Electronic Services te kunnen registreren. Hiervoor komt dan ook een zoekparameter, maar een gebruiker zou ook alle elektronische diensten van een bepaalde zorgaanbieder kunnen opvragen en daaruit een passende dienst kiezen (bijv die binnen het eigen domein).

Twiin publiceert de GTK informatie in ZORG-AB. Het gebruik van de ZORG-AB transacties door een GTK is niet verplicht.
