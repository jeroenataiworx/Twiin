# BgZ: PvE Netwerkbeveiligingseisen

De tekst in dit onderdeel bevat afspraken in opmaat naar het [Landelijk afsprakenstelsel voor gezondheidsgegevens](https://www.twiin.nl/landelijk-afsprakenstelsel).

De eisen van de generieke functie netwerkbeveiliging die benodigd voor deze toepassing staan hier genoemd. Waar aanvullende afspraken zijn gemaakt, vind je deze bij ‘Implicatie bij toepassing’ of is er een afgeleide van de basiseis aangemaakt. Toelichting over de opgenomen attributen is te vinden onder [1.3 | Schrijfwijze van objecten](../../../1-leeswijzer/1-3-schrijfwijze-van-objecten.md).

<span id="Generieke-functie:-Netwerkbeveiliging"></span>
<span id="BgZ:PvENetwerkbeveiligingseisen-Generiekefunctie:Netwerkbeveiliging"></span>

## Generieke functie: Netwerkbeveiliging

| **TW-F-NB-001** ; | <span id="Threat-intelligence-program"></span><span id="BgZ:PvENetwerkbeveiligingseisen-Threatintelligenceprogram"></span>Threat intelligence program |
| --- | --- |
| **Legacy code** ; | M001 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-001 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | ZOU MOETEN ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | Twiin Organisatie ; |
| **Toetsingscategorie** ; | Geen ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-002** ; | <span id="ICT-gereedheid-voor-bedrijfscontinuïteit"></span><span id="BgZ:PvENetwerkbeveiligingseisen-ICT-gereedheidvoorbedrijfscontinuïteit"></span>ICT-gereedheid voor bedrijfscontinuïteit |
| --- | --- |
| **Legacy code** ; | M101 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-002 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | De Twiin Deelnemer ZOU een exitstrategie MOETEN opstellen om over te stappen naar een andere GTK Leverancier waarbij rekening gehouden is met: ;     Een opzegtermijn die voldoende is om te migreren ;     Logging, data en configuratiegegevens worden pas verwijderd na succesvolle migratie ;     Een onafhankelijke partij controleert of alle data succesvol gemigreerd is ;     Daarnaast ZOU een Twiin Deelnemer een Disaster recovery plan MOETEN opstellen waarin is vastgelegd: ;     Welke partijen zijn essentieel voor de bedrijfsvoering ;     Alternatieven voor leveranciers en distributiekanalen ;     Communicatiekanalen naar Twiin Deelnemers ;     Stappenplan voor herstel. ; |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | Twiin Deelnemer ; |
| **Referenties** ; | NEN7510-1:2024 A.5.30 ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Externe verklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-003** ; | <span id="Contractuele-afspraken"></span><span id="BgZ:PvENetwerkbeveiligingseisen-Contractueleafspraken"></span>Contractuele afspraken |
| --- | --- |
| **Legacy code** ; | M102 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-003 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | Twiin Deelnemer ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Zelfverklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-005** ; | <span id="Multi-factor-authentication"></span><span id="BgZ:PvENetwerkbeveiligingseisen-Multi-factorauthentication"></span>Multi-factor authentication |
| --- | --- |
| **Legacy code** ; | M104 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-005 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Deze eis gaat specifiek over persoonsgebonden accounts die nodig zijn voor veilig netwerk. Bijvoorbeeld beheeraccounts op switches, firewalls en andere componenten. ; |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | Twiin Deelnemer ; |
| **Referenties** ; | NEN7510-1:2024 A.8.5 ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Externe verklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-006** ; | <span id="Proactieve-maatregelen"></span><span id="BgZ:PvENetwerkbeveiligingseisen-Proactievemaatregelen"></span>Proactieve maatregelen |
| --- | --- |
| **Legacy code** ; | M105 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-006 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | De pentest MOET worden uitgevoerd volgens de MIAUW-methodiek of daarmee vergelijkbare industriestandaard, zoals de NIS2-richtlijnen, ISO27001, ENISA guidelines of OWASP-methodes ; |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | Twiin Deelnemer ; |
| **Referenties** ; | [https://github.com/brennodewinter/Informatiebeveiligingsonderzoek](https://github.com/brennodewinter/Informatiebeveiligingsonderzoek) ; [https://open.overheid.nl/documenten/cfc25920-0a72-4f57-83b6-5070e63dbc72/file](https://open.overheid.nl/documenten/cfc25920-0a72-4f57-83b6-5070e63dbc72/file) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Zelfverklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-007** ; | <span id="Data-Loss-Prevention"></span><span id="BgZ:PvENetwerkbeveiligingseisen-DataLossPrevention"></span>Data Loss Prevention |
| --- | --- |
| **Legacy code** ; | M106 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-007 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | ZOU MOETEN ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | Twiin Deelnemer ; |
| **Referenties** ; | NEN7510-1:2024 A.8.12 ; |
| **Toetsingscategorie** ; | Geen ; |
| **Toetsingsvorm** ; | Externe verklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-008** ; | <span id="Awareness"></span><span id="BgZ:PvENetwerkbeveiligingseisen-Awareness"></span>Awareness |
| --- | --- |
| **Legacy code** ; | M107 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-008 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | ZOU MOETEN ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | Twiin Deelnemer ; |
| **Toetsingscategorie** ; | Geen ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-009** ; | <span id="Beperk-web-based-content"></span><span id="BgZ:PvENetwerkbeveiligingseisen-Beperkweb-basedcontent"></span>Beperk web-based content |
| --- | --- |
| **Legacy code** ; | M108 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-009 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Systemen beschermen om te voorkomen dat zedoor malware worden gecompromitteerd en om toegang tot ongeoorloofde internetbronnen tevoorkomen. ; |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | Twiin Deelnemer ; |
| **Referenties** ; | NEN7510-1:2024 A.8.23 ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Externe verklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-010** ; | <span id="Scannen-van-kwetsbaarheden"></span><span id="BgZ:PvENetwerkbeveiligingseisen-Scannenvankwetsbaarheden"></span>Scannen van kwetsbaarheden |
| --- | --- |
| **Legacy code** ; | M109 / M231 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-010 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK Twiin Deelnemer ; |
| **Referenties** ; | NEN7510-1:2024 A.8.24, A.8.8 [9.4 \| Voorwaarden GTK](../../../9-voorwaarden/9-3-voorwaarden-gtk.md) 9.4 (1.4) Netwerk ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Externe verklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-011** ; | <span id="High-availability"></span><span id="BgZ:PvENetwerkbeveiligingseisen-High-availability"></span>High-availability |
| --- | --- |
| **Legacy code** ; | M201 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-011 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Referenties** ; | NEN7510-1:2024 A.8.14 ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Externe verklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-012** ; | <span id="Veilig-software-ontwikkelen"></span><span id="BgZ:PvENetwerkbeveiligingseisen-Veiligsoftwareontwikkelen"></span>Veilig software ontwikkelen |
| --- | --- |
| **Legacy code** ; | M202 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-012 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Referenties** ; | NEN7510-1:2024 A.8.25, A.8.28, A.8.29 ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Externe verklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-013** ; | <span id="Account-management"></span><span id="BgZ:PvENetwerkbeveiligingseisen-Accountmanagement"></span>Account management |
| --- | --- |
| **Legacy code** ; | M203 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-013 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-014** ; | <span id="TLS-inspectie"></span><span id="BgZ:PvENetwerkbeveiligingseisen-TLSinspectie"></span>TLS inspectie |
| --- | --- |
| **Legacy code** ; | M204 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-014 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Referenties** ; | [PvE \| Netwerkbeveiliging](../../../10-technische-kern-1-2-0/10-4-kern-volume-1b-technical-agreements-gf/10-2-10-netwerk-level-security-mtls-1-3/pve-netwerkbeveiliging.md) 10.4.7 (TW-F-NB-042) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-015** ; | <span id="Beperk-rechten-bestanden-en-mappen"></span><span id="BgZ:PvENetwerkbeveiligingseisen-Beperkrechtenbestandenenmappen"></span>Beperk rechten bestanden en mappen |
| --- | --- |
| **Legacy code** ; | M205 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-015 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Zelfverklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-016** ; | <span id="Beperk-rechten-Windows-register"></span><span id="BgZ:PvENetwerkbeveiligingseisen-BeperkrechtenWindowsregister"></span>Beperk rechten Windows register |
| --- | --- |
| **Legacy code** ; | M206 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-016 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Zelfverklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-017** ; | <span id="Accounts-met-verhoogde-rechten"></span><span id="BgZ:PvENetwerkbeveiligingseisen-Accountsmetverhoogderechten"></span>Accounts met verhoogde rechten |
| --- | --- |
| **Legacy code** ; | M207 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-017 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Referenties** ; | NEN7510-1:2024 A.8.2, A.8.5 ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Externe verklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-018** ; | <span id="Wachtwoordbeleid"></span><span id="BgZ:PvENetwerkbeveiligingseisen-Wachtwoordbeleid"></span>Wachtwoordbeleid |
| --- | --- |
| **Legacy code** ; | M208 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-018 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Het wachtwoordbeleid ZOU de volgende eisen MOETEN bevatten: ;     Minimale passwordlengte voor accounts: 12+ characters ;     Passwordcomplexiteit vereist ;     Password mag niet eerder gebruikt zijn ;     Account wordt vergrendeld na 5 verkeerde inlogpogingen ;     Account kan alleen handmatig weer worden vrijgegeven ;     Maximale geldigheidsduur van een password is 1 jaar ;     Check op gelekte wachtwoorden. ; |
| **Vereiste** ; | ZOU MOETEN ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Zelfverklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-019** ; | <span id="Operating-System-configuratie"></span><span id="BgZ:PvENetwerkbeveiligingseisen-OperatingSystemconfiguratie"></span>Operating System configuratie |
| --- | --- |
| **Legacy code** ; | M209 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-019 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Referenties** ; | NEN7510-1:2024 A.8.8, A.8.19 ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Externe verklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-020** ; | <span id="Remote-data-opslag"></span><span id="BgZ:PvENetwerkbeveiligingseisen-Remotedataopslag"></span>Remote data opslag |
| --- | --- |
| **Legacy code** ; | M210 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-020 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Zelfverklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-021** ; | <span id="Netwerk-segmentatie"></span><span id="BgZ:PvENetwerkbeveiligingseisen-Netwerksegmentatie"></span>Netwerk segmentatie |
| --- | --- |
| **Legacy code** ; | M211 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-021 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Referenties** ; | NEN7510-1:2024 A.8.22[PvE \| Netwerkbeveiliging](../../../10-technische-kern-1-2-0/10-4-kern-volume-1b-technical-agreements-gf/10-2-10-netwerk-level-security-mtls-1-3/pve-netwerkbeveiliging.md) 10.4.7 ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Externe verklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-022** ; | <span id="Netwerk-intrusie-detectie"></span><span id="BgZ:PvENetwerkbeveiligingseisen-Netwerkintrusiedetectie"></span>Netwerk intrusie detectie |
| --- | --- |
| **Legacy code** ; | M212 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-022 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Referenties** ; | NEN7510-1:2024 A.8.20, A.8.21 ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Externe verklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-023** ; | <span id="Beperk-toegang-tot-netwerk-resources"></span><span id="BgZ:PvENetwerkbeveiligingseisen-Beperktoegangtotnetwerkresources"></span>Beperk toegang tot netwerk resources |
| --- | --- |
| **Legacy code** ; | M213 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-023 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Referenties** ; | NEN7510-1:2024 A.8.20, A.8.21[PvE \| Netwerkbeveiliging](../../../10-technische-kern-1-2-0/10-4-kern-volume-1b-technical-agreements-gf/10-2-10-netwerk-level-security-mtls-1-3/pve-netwerkbeveiliging.md) 10.4.7 ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Externe verklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-024** ; | <span id="Accountbeleid"></span><span id="BgZ:PvENetwerkbeveiligingseisen-Accountbeleid"></span>Accountbeleid |
| --- | --- |
| **Legacy code** ; | M214 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-024 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Een correcte configuratie van deze regels vermindert het risico op brute-force aanvallen, diefstal van inloggegevens en ongeautoriseerde toegang, doordat de mogelijkheden voor kwaadwillenden om accounts te misbruiken worden beperkt. Deze mitigatie ZOU MOETEN worden geïmplementeerd via o.a. de volgende maatregelen: ;   Accountvergrendelingsbeleid waarmee na een bepaald aantal mislukte inlogpogingen (bijv. 3–5 pogingen) het account voor een bepaalde periode wordt vergrendeld (bijv. 15 minuten) of pas na ontgrendeling door een beheerder weer toegankelijk is. ;   Time-out bij inactiviteit en sessiebeëindiging: Sessies verlopen na een bepaalde tijd (b.v. 15 minuten) ;   Beleid voor wachtwoordverloop: Dwing regels af waarbij gebruikers hun wachtwoord na een bepaalde periode moeten wijzigen (bijv. elke 90 dagen) en voorkom hergebruik van oude wachtwoorden via wachtwoordgeschiedenis. ;   Accountverval en deactivering: Configureer gebruikersaccounts, vooral voor tijdelijke medewerkers of contractanten, zodat ze automatisch verlopen na een bepaalde datum of gebeurtenis (uitdiensttreding). Accounts die gedurende een bepaalde periode niet worden gebruikt, moeten automatisch worden gedeactiveerd. ;     Sessies verlopen na een bepaalde tijd (b.v. 15 minuten) ;     Accounts worden meteen disabled na uitdiensttreding ;     Accounts worden na 30 dagen inactiviteit geblokkeerd. ; |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Zelfverklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-025** ; | <span id="Filter-netwerk-verkeer"></span><span id="BgZ:PvENetwerkbeveiligingseisen-Filternetwerkverkeer"></span>Filter netwerk verkeer |
| --- | --- |
| **Legacy code** ; | M215 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-025 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Referenties** ; | [PvE \| Netwerkbeveiliging](../../../10-technische-kern-1-2-0/10-4-kern-volume-1b-technical-agreements-gf/10-2-10-netwerk-level-security-mtls-1-3/pve-netwerkbeveiliging.md) 10.4.7 (TW-F-NB-050 en TW-F-NB-051) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-026** ; | <span id="Beperk-uitvoerbare-bestanden"></span><span id="BgZ:PvENetwerkbeveiligingseisen-Beperkuitvoerbarebestanden"></span>Beperk uitvoerbare bestanden |
| --- | --- |
| **Legacy code** ; | M216 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-026 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Zelfverklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-027** ; | <span id="Beperk-verdacht-gedrag-van-software"></span><span id="BgZ:PvENetwerkbeveiligingseisen-Beperkverdachtgedragvansoftware"></span>Beperk verdacht gedrag van software |
| --- | --- |
| **Legacy code** ; | M217 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-027 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Zelfverklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-028** ; | <span id="Versleutel-vertrouwelijke-informatie"></span><span id="BgZ:PvENetwerkbeveiligingseisen-Versleutelvertrouwelijkeinformatie"></span>Versleutel vertrouwelijke informatie |
| --- | --- |
| **Legacy code** ; | M218 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-028 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | De volgende best practices ZOUDEN geïmplementeerd MOETEN worden: ;     Genereer private Keys uitsluitend in HSMs ;     Wissel sleutels uit op een veilige manier ;     Pas Bring Your Own Key toe bij leveranciers ;     Gebruik quantum-safe encryptie ;     Ondersteun crypto-agility. ; |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Referenties** ; | NEN7510-1:2024 A.8.24[10.2.7 \| Generieke functie - Netwerkbeveiliging](../../../10-technische-kern-1-2-0/10-2-kern-volume-0b-generieke-functies/10-1-12-generieke-functie-netwerkbeveiliging.md) 10.2.7 [10.4.7 \| Network level security](../../../10-technische-kern-1-2-0/10-4-kern-volume-1b-technical-agreements-gf/10-2-10-netwerk-level-security-mtls-1.md) 10.4.7[Maak je organisatie quantumveilig](https://www.ncsc.nl/quantumveilige-cryptografie/maak-je-organisatie-quantumveilig) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Externe verklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-029** ; | <span id="Onnodige-software"></span><span id="BgZ:PvENetwerkbeveiligingseisen-Onnodigesoftware"></span>Onnodige software |
| --- | --- |
| **Legacy code** ; | M219 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-029 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Door mogelijk kwetsbare software, functies of diensten uit te schakelen of te verwijderen wordt het aanvalsoppervlak te verkleind en misbruik door aanvallers te voorkomen. ;   Deze mitigerende maatregel MAG worden geïmplementeerd via de volgende stappen: ;     Verwijder verouderde (legacy) software. Schakel oudere versies van software uit of verwijder ze wanneer ze geen updates of beveiligingspatches meer ontvangen. ;     Schakel ongebruikte functies uit. Zet onnodige besturingssysteemfuncties uit, zoals SMBv1, Telnet of RDP, als deze niet vereist zijn. ;     Beheer applicaties die door gebruikers worden geïnstalleerd. Voorkom dat gebruikers niet-geautoriseerde software installeren via groepsbeleid of andere beheertools. ; |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Zelfverklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-030** ; | <span id="Credential-bescherming"></span><span id="BgZ:PvENetwerkbeveiligingseisen-Credentialbescherming"></span>Credential bescherming |
| --- | --- |
| **Legacy code** ; | M220 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-030 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Zelfverklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-031** ; | <span id="Digitale-ondertekening-software"></span><span id="BgZ:PvENetwerkbeveiligingseisen-Digitaleondertekeningsoftware"></span>Digitale ondertekening software |
| --- | --- |
| **Legacy code** ; | M221 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-031 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Zelfverklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-032** ; | <span id="Veilig-opstarten-systemen"></span><span id="BgZ:PvENetwerkbeveiligingseisen-Veiligopstartensystemen"></span>Veilig opstarten systemen |
| --- | --- |
| **Legacy code** ; | M222 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-032 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Het doel is het voorkomen van manipulatie tijdens het opstartproces door aanvallers die persistentie proberen te verkrijgen via firmware-, bootloader- of OS-aanpassingen. Deze mitigatie kan worden geïmplementeerd via o.a. de volgende maatregelen: ;     Secure Boot afdwingen; ;     Gebruik van Trusted Platform Modules (TPM); ;     Toepassen van Bootloader Paswoorden; ;     Runtime integriteitscontrole van kritieke bestanden en processen. ; |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK GTK Beheerder ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Zelfverklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-033** ; | <span id="Auditlogging"></span><span id="BgZ:PvENetwerkbeveiligingseisen-Auditlogging"></span>Auditlogging |
| --- | --- |
| **Legacy code** ; | M223 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-033 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Referenties** ; | NEN7510-1:2024 A.8.15[9.1 \| Voorwaarden Twiin Deelnemer](../../../9-voorwaarden/9-1-voorwaarden-twiin-deelnemer.md) 9.1 (2.4) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Externe verklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-034** ; | <span id="Applicatie-isolatie-en-sandboxing"></span><span id="BgZ:PvENetwerkbeveiligingseisen-Applicatieisolatieensandboxing"></span>Applicatie isolatie en sandboxing |
| --- | --- |
| **Legacy code** ; | M224 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-034 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Zelfverklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-035** ; | <span id="Antivirus-en-antimalware"></span><span id="BgZ:PvENetwerkbeveiligingseisen-Antivirusenantimalware"></span>Antivirus en antimalware |
| --- | --- |
| **Legacy code** ; | M225 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-035 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Referenties** ; | NEN7510-1:2024 A.8.7 ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Externe verklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-036** ; | <span id="Exploit-bescherming"></span><span id="BgZ:PvENetwerkbeveiligingseisen-Exploitbescherming"></span>Exploit bescherming |
| --- | --- |
| **Legacy code** ; | M226 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-036 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Zelfverklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-037** ; | <span id="Update-software"></span><span id="BgZ:PvENetwerkbeveiligingseisen-Updatesoftware"></span>Update software |
| --- | --- |
| **Legacy code** ; | M227 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-037 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Regelmatige updates verminderen het aanvalsoppervlak en voorkomen dat aanvallers misbruik maken van bekende beveiligingslekken. Dit geldt voor besturingssystemen, applicaties, stuurprogramma’s (drivers) en firmware. ;   Het patchbeleid ZOU ten minste de volgende eisen MOETEN bevatten: ;     Security Updates worden maandelijks geïnstalleerd ;     Kritieke security updates (CVSS 1≥ 8) worden binnen 72 uur geïnstalleerd. ; |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Referenties** ; | NEN7510-1:2024 A.8.19 ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Externe verklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-038** ; | <span id="User-Account-Control"></span><span id="BgZ:PvENetwerkbeveiligingseisen-UserAccountControl"></span>User Account Control |
| --- | --- |
| **Legacy code** ; | M228 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-038 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Referenties** ; | NEN7510-1:2024 A.8.3 ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Externe verklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-039** ; | <span id="Data-backup"></span><span id="BgZ:PvENetwerkbeveiligingseisen-Data-backup"></span>Data-backup |
| --- | --- |
| **Legacy code** ; | M229 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-039 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | ZOU MOETEN ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Referenties** ; | NEN7510-1:2024 A.8.13[10.4.4 \| TTA - Logging](../../../10-technische-kern-1-2-0/10-4-kern-volume-1b-technical-agreements-gf/10-2-9-tta-logging.md) 10.4.4 ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Externe verklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-040** ; | <span id="Software-configuratie"></span><span id="BgZ:PvENetwerkbeveiligingseisen-Softwareconfiguratie"></span>Software configuratie |
| --- | --- |
| **Legacy code** ; | M230 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-040 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Referenties** ; | NEN7510-1:2024 A.8.9 ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Externe verklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-042** ; | <span id="Authenticeren-met-PKI"></span><span id="BgZ:PvENetwerkbeveiligingseisen-AuthenticerenmetPKI"></span>Authenticeren met PKI |
| --- | --- |
| **Legacy code** ; | 5.010 / BgZ-2a-NS-02 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-042 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Het betreft de systemen in de rol van token-server en -client, notification-server en -client en resource-server en -client. ; |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Referenties** ; | [PvE \| Netwerkbeveiliging](../../../10-technische-kern-1-2-0/10-4-kern-volume-1b-technical-agreements-gf/10-2-10-netwerk-level-security-mtls-1-3/pve-netwerkbeveiliging.md) Zie 10.4.7 \| Network level security ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-043** ; | <span id="mTLS"></span><span id="BgZ:PvENetwerkbeveiligingseisen-mTLS"></span>mTLS |
| --- | --- |
| **Legacy code** ; | 5.020 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-043 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Referenties** ; | [https://datatracker.ietf.org/doc/html/rfc8705](https://datatracker.ietf.org/doc/html/rfc8705) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-044** ; | <span id="Volgen-TLS-richtlijnen-NCSC"></span><span id="BgZ:PvENetwerkbeveiligingseisen-VolgenTLS-richtlijnenNCSC"></span>Volgen TLS-richtlijnen NCSC |
| --- | --- |
| **Legacy code** ; | 5.030 / BgZ-2a-NS-03 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-044 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Het is verplicht om alle algoritmen aan te bieden die in de genoemde richtlijnen als "goed" zijn geclassificeerd. Hiermee wordt er voor gezorgd dat wanneer onverhoopt een algoritme in veiligheidsniveau daalt er andere alternatieven overblijven van niveau goed. ;   *Deze algoritmen zijn afgewaardeerd naar beveiligingsniveau ‘voldoende’. Maar zijn geen (beschikbare) varianten die geclassificeerd zijn met beveiligingsniveau ‘goed’. Hierdoor is het noodzakelijk om ook deze algoritmen op het niveau ‘voldoende’ te gebruiken. ; |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Ontvanger GTK Verzender ; |
| **Referenties** ; | [https://www.ncsc.nl/transport-layer-security-tls/richtlijnen2025-05](https://www.ncsc.nl/transport-layer-security-tls/richtlijnen2025-05) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-045** ; | <span id="Versleuteling-volgens-TLS"></span><span id="BgZ:PvENetwerkbeveiligingseisen-VersleutelingvolgensTLS"></span>Versleuteling volgens TLS |
| --- | --- |
| **Legacy code** ; | 5.040 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-045 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-046** ; | <span id="Controleren-geldigheid-TLS-certificaat"></span><span id="BgZ:PvENetwerkbeveiligingseisen-ControlerengeldigheidTLS-certificaat"></span>Controleren geldigheid TLS-certificaat |
| --- | --- |
| **Legacy code** ; | 5.050 / BgZ-2a-NS-04 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-046 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Verzender ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Zelfverklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-047** ; | <span id="CPS-van-het-UZI-register"></span><span id="BgZ:PvENetwerkbeveiligingseisen-CPSvanhetUZI-register"></span>CPS van het UZI-register |
| --- | --- |
| **Legacy code** ; | 5.060 / BgZ-2a-NS-05 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-047 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | ZOU MOETEN ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Referenties** ; | [https://www.zorgcsp.nl/certification-practice-statement-cps](https://www.zorgcsp.nl/certification-practice-statement-cps) Certification Practice Statement (CPS): Artikel 4.5.2 [https://www.zorgcsp.nl/certificate-revocation-lists-crl-s](https://www.zorgcsp.nl/certificate-revocation-lists-crl-s) ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Zelfverklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-048** ; | <span id="CPS-van-PKIo"></span><span id="BgZ:PvENetwerkbeveiligingseisen-CPSvanPKIo"></span>CPS van PKIo |
| --- | --- |
| **Legacy code** ; | BgZ-2a-NS-06 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-048 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Actor** ; | GTK Verzender ; |
| **Referenties** ; | [https://cps.pkioverheid.nl/pkioverheid-cps-unified-v5.4.html](https://cps.pkioverheid.nl/pkioverheid-cps-unified-v5.4.html) Certification Practice Statement Policy Authority PKIoverheid Unified v5.4: Hoofdstuk 2 ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Zelfverklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-049** ; | <span id="Gebruik-CRL-of-OSCP"></span><span id="BgZ:PvENetwerkbeveiligingseisen-GebruikCRLofOSCP"></span>Gebruik CRL of OSCP |
| --- | --- |
| **Legacy code** ; | 5.070 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-049 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Referenties** ; | [https://cps.pkioverheid.nl/pkioverheid-cps-unified-v5.4.html](https://cps.pkioverheid.nl/pkioverheid-cps-unified-v5.4.html) Certification Practice Statement Policy Authority PKIoverheid Unified v5.4: Paragraaf 2.2 ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Zelfverklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-050** ; | <span id="Ondertekening-volgens-DNSSEC"></span><span id="BgZ:PvENetwerkbeveiligingseisen-OndertekeningvolgensDNSSEC"></span>Ondertekening volgens DNSSEC |
| --- | --- |
| **Legacy code** ; | 5.080 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-050 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Referenties** ; | [https://afsprakenstelsel.medmij.nl/asverplicht/mmverplicht/verantwoordelijkheden-core](https://afsprakenstelsel.medmij.nl/asverplicht/mmverplicht/verantwoordelijkheden-core) MedMij Core: core.dns.300 ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Technisch ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-051** ; | <span id="Controleren-ondertekenning-DNSSEC"></span><span id="BgZ:PvENetwerkbeveiligingseisen-ControlerenondertekenningDNSSEC"></span>Controleren ondertekenning DNSSEC |
| --- | --- |
| **Legacy code** ; | 5.090 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-051 http://purl.org/dc/terms/description --> |
| **Toelichting** ; | Het gebruik van DNSSEC vermindert de kwetsbaarheid van het Domain Name System voor bijvoorbeeld DNS spoofing. ; |
| **Vereiste** ; | MOET ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Referenties** ; | [https://afsprakenstelsel.medmij.nl/asverplicht/mmverplicht/verantwoordelijkheden-core](https://afsprakenstelsel.medmij.nl/asverplicht/mmverplicht/verantwoordelijkheden-core) MedMij Core: core.dns.301 [https://datatracker.ietf.org/doc/html/rfc5452#section-3](https://datatracker.ietf.org/doc/html/rfc5452#section-3) RFC5452: Sectie 3 ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Zelfverklaring ; |
| **Niveau** ; | Generiek ; |

| **TW-F-NB-053** ; | <span id="Beveiliging-van-beheeraccounts"></span><span id="BgZ:PvENetwerkbeveiligingseisen-Beveiligingvanbeheeraccounts"></span>Beveiliging van beheeraccounts |
| --- | --- |
| **Legacy code** ; | M207 ; |
| **Status** ; | Normatief ; |
| **Omschrijving** ; | <!-- rm:value urn:researchmaster:twiin:as:req:TW-F-NB-053 http://purl.org/dc/terms/description --> |
| **Vereiste** ; | ZOU MOETEN ; |
| **Functie** ; | Netwerkbeveiliging ; |
| **Rol** ; | GTK ; |
| **Referenties** ; | [10.4.4 \| TTA - Logging](../../../10-technische-kern-1-2-0/10-4-kern-volume-1b-technical-agreements-gf/10-2-9-tta-logging.md) 10.4.4 ; |
| **Toetsingscategorie** ; | Via Twiin ; |
| **Toetsingsvorm** ; | Zelfverklaring ; |
| **Niveau** ; | Generiek ; |
