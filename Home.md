# Wijzigingenbeheer

Welkom bij de DIZRA Wiki. In deze wiki geven we een korte uitleg over de werkwijze rondom het beheer en onderhoud van DIZRA. De werkwijze voor het uitvoeren van een wijziging volgt de standaard GitHub flow zoals beschreven in https://guides.github.com/introduction/flow/. Vooraf aan een wijziging moet de motivatie beschreven zijn. Deze beschrijving is opgenomen in een issue. Alle wijzigingen die opgenomen zijn in de 'master'-branche en in de versiebranches, worden automatisch gepubliceerd in de DIZRA GitBook.

In onderstaand figuur is de flow weergegeven. 

![](https://github.com/dizra/docs/blob/master/.gitbook/assets/dizra-werkwijze.png)


## Versiebeheer

DIZRA hanteert de Semantic Versioning specificatie voor het versiebeheer, zie (https://semver.org). Dit betekent dat het versienummer wordt weergegeven door 3 nummers die met een punt zijn gescheiden (x.y.z waarbij x de major release is, y de minor en z de patch).

Aangezien DIZRA geen software is, maar documentatie, wordt het versiebeheer als volgt ingevuld:

### Patch
Een patch release geeft aan dat de referentiearchitectuur niet significant is veranderd. Er zijn geen principes of onderliggende richtlijnen geïntroduceerd of veranderd. Het wordt gebruikt om een tekst beter leesbaar te maken, om het onderwerp beter uit te leggen of om de tekst actueel te houden. Ook spelfouten worden hersteld in een patch. Het verhaal en de uitleg van DIZRA blijft identiek met een patch. Een patch wordt niet ter goedkeuring voorgelegd aan het Informatieberaad.

### Minor
Een minor release wordt gebruikt om aan te geven dat richtlijnen aan de referentiearchitectuur zijn toegevoegd of veranderd. De principes in het manifest zijn echter niet veranderd. Met de nieuwe of gewijzigde richtlijnen wordt een andere invulling gegeven aan de principes. Als met de introductie een impact wordt verwacht op het architectuurlandschap, dan zal de release worden voorgelegd aan het Informatieberaad.

### Major
Een major release geeft aan dat de principes in de referentiearchitectuur zijn veranderd. Een nieuw principe is toegevoegd of een bestaande is gewijzigd. De introductie van deze verandering heeft eveneens wijzigingen in de richtlijnen tot gevolg. Een major release wordt altijd voorgelegd ter goedkeuring aan het Informatieberaad.

## Branching
We hanteren een release branch als branching strategie. Dit betekent dat er meerdere issues in een branch zijn opgenomen en samen een nieuwe release vormen.

## Release
Een release wordt als zodanig getagged en historisch bewaard.

## Beheerorganisatie

In NEN 7522 zijn de rollen gespecificeerd voor het beheer van standaarden. We hebben in onderstaande tabel deze rollen weergegeven en de wijze waarop ze zijn ingevuld. DIZRA is echter momenteel nog geen formele standaard, maar een product van alle individuele bijdragen uit de Architectuurcommunity Zorg, binnenkort de zorgbrede community.


| Rol | Ingevuld door |
|:-----|:---------------|
| Houder | Architectuurcommunity Zorg (geen rechtspersoon) |
| Financier | Ministerie van VWS, zij sponsort de bijeenkomsten en facilitering |
| Autorisator | Informatieberaad Zorg, vaststelling van de DIZRA wordt uitgevoerd in een vergadering van het beraad, na advies door de Architectuurboard Zorg. |
| Expert | Alle individuen in de Architectuurcommunity Zorg |
| Functioneel beheerder | Zorginstituut Nederland - DIZRA Beheerteam |
| Technisch beheerder | Zorginstituut Nederland - DIZRA Beheerteam |
| Distributeur | Zorginstituut Nederland - DIZRA Beheerteam |
| Eindgebruiker | Alle programma's en projecten voor gegevensuitwisseling in de zorg. |

# Licentie

DIZRA is ontwikkeld als open source en mag gebruikt worden onder de volgende licentie:

<img style="float: left;" src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-sa.png">

This repository is released under the [Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) license](https://creativecommons.org/licenses/by-sa/4.0/).