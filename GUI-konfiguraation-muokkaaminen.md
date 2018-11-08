# GUI-konfiguraation muokkaaminen

GUI-konfiguraatiot tallennetaan data-konfiguraatioiden tapaan JSON-muotoisina tiedostoina.
Muokatakseen GUI-konfiguraatioita käyttäjällä tulee olla vähintään Data-Admin-tasoinen rooli.
GUI-konfiguraatiot löytyvät käyttöliittymästä kohdasta Asetukset, välilehdeltä Konfiguraatiotiedostot. Ladattua datakonfiguraatiota voidaan muokata tekstikentästä.

## JSON-Tyyppien selitteet

JSON-objektit ovat rakenteeltaan vapaamuotoisia, mutta metkan konfiguraatiot vastaavat tiettyä Java-luokkarakennetta, joten käytännöllisyyden vuoksi kuvataan tiettyjä tyyppejä luokkarakenteina. Tässä dokumentaatiossa käytetyt tyypit ovat seuraavat:

| Tyyppi          | Selite           | Esimerkkiarvo           |
| :------------- | :-------------   | :------------- |
| merkkijono | tavallinen merkkijono (string)  | `merkkijono:"merkkijono"` |
| numero | kokonaisluku (konfiguraatioissa ei ole tarpeen käyttää liukulukuja) | `1` |
| boolean | totuusarvo | `boolean:true` |
| objekti [(Tyyppi)](#) | JSON-objekti, joka noudattaa suluissa olevan tyypin rakennetta. Tyypin selitteeseen pääsee linkistä.  | `objekti:{"avain","arvo"}` |
| taulukko [(Tyyppi)](#) | JSON-taulukko, jonka sisällä olevat JSON-objektit noudattavata suluissa olevan tyypin rakennetta. Tyypin selitteeseen pääsee linkistä.  | `taulukko:[{"avain":"arvo"},{"avain":"arvo"}]` |
| avain-arvolista [(Tyyppi1)](#):[(Tyyppi2)](#) | Objekti, jonka avaimet ovat tyyppiä 1, ja arvot tyyppiä 2. Tyyppi 1 voi olla joko viittaus toiseen avaimeen, esimerkiksi kenttäavaimeen, tai enumeraatioarvo. Tyyppi 2 voi olla joko objekti,taulukko tai enumeraatio. | `avain_arvolista:{tyyppi1:{tyyppi2:{...}}}` |
| enumeraatio [(Tyyppi)](#) | Enumeroitu merkkijono jonka tulee vastata tiettyä enumeraatioarvoa. Mahdollisten arvojen listaan, lähdeviitteeseen ja selitteisiin pääsee linkistä. | `"KENTTA"` |

Poikkeavat muodot kuten DialogTitle käydään läpi niiden omissa selitteissä.

## Sisällysluettelo

---

### GUI-konfiguraation juurielementit
<sub>fi.uta.fsd.metka.model.guiconfiguration.GUIConfiguration</sub>

| Avain          | Tyyppi           | Selite     |
| :------------- | :-------------   |:-------------|
| key            | objekti [(ConfigurationKey)](#configurationkey) |  Konfiguraation yksilöivä kenttä joka sisältää konfiguraatioavaimen ja version. |
| fieldTitles    | avain-arvolista (merkkijono):[(FieldTitle)](#fieldtitle) | Objekti sisältää kenttien otsikot niille kentille, joita ei voida erikseen määritellä content-objektin sisältä. Objektin sisältämät avaimet viittaavat niiden kenttien avaimiin, joille kukin otsikko halutaan antaa. |
| content    | taulukko [(Container)](#container) | Näkymän varsinainen sisältö |
| buttons    | taulukko [(Button)](#button) | Näkymän sisältämät painikkeet, jotka ovat sijoitettuna sivun alalaitaan. |
| subfieldConfiguration            | avain-arvolista (merkkijono): [(Container)](#container)               | Sisältää CELL-tyyppisiä Container-objekteja joilla voidaan yliajaa alikenttien ominaisuuksia. Subfieldconfiguration-objektin sisältämien avainten tulee FieldTitle-tyypin tavoin olla sama kuin halutun kentän "key"-arvo. |   

### ConfigurationKey
<sub>fi.uta.fsd.metka.model.general.ConfigurationKey</sub>

| Avain          | Tyyppi           | Selite     |
| :------------- | :-------------   |:-------------|
| type            | enumeraatio [(ConfigurationType)](#configurationtype) | Konfiguraation tyyppi. Määrittää mihin revisioitavaan objektiin vaikutetaan.  |
| version    | numero | Konfiguraation versio. Uudet revisiot tämän konfiguraatiotyypin elementeille luodaan aina uusimmalla versiolla. Konfiguraatioiden versioinnissa kannattaa huomioida, että uusi revisio luodaan käyttäen uusinta konfiguraatioversiota joka revisiotyypille on tehty. |

## ConfigurationType
<sub>fi.uta.fsd.metka.enums.ConfigurationType</sub>

Enumeraation arvot määrittelevät mitä konfiguraatiotyyppiä versioidaan.

| Enumeraatio          | Selite           |
| :------------- | :-------------   |
| STUDY | Aineisto |
| SERIES | Sarja |
| PUBLICATION | Julkaisu |
| STUDY_ATTACHMENT | Aineistoliite |
| STUDY_VARIABLES | Aineistomuuttujat |
| STUDY_VARIABLE | Aineistomuuttuja |
| STUDY_ERROR | Aineistovirhe |
| BINDER_PAGE | Mappi |


## FieldTitle
<sub>fi.uta.fsd.metka.model.guiconfiguration.FieldTitle</sub>

Juurielementin FieldTitles-objektiin tallennetaan niiden kenttien otsikot, jotka eivät ole suoraan merkitty "content"-objektin sisälle vaan haetaan esimerkiksi modaali-ikkunoihin. Objektit noudattavat FieldTitle-luokan rakennetta.

| Avain          | Tyyppi           | Selite           |
| :------------- | :-------------   | :-------------   |
| key | merkkijono | kentän avain |
| title | merkkijono | Kentän otsikko, ei-lokalisoitu.  |
| &title | objekti [(TranslationObject)](#translationobject) | Kentän otsikko, lokalisoitavissa |

Vain jompaakumpaa title-kenttää käytetään, riippuen onko kenttä tarpeen lokalisoida.

FieldTitles-objektien avain on sama kuin objektin "key"-arvo. Esimerkiksi kentta1-avaimella lisättävän FieldTitlen "key"-arvon on oltava samoin "key1".

```
"kentta1": {
  "key": "kentta1",
  "title": "Kenttä yksi"
},
```

## TranslationObject
<sub>fi.uta.fsd.metka.model.general.TranslationObject</sub>

Mikäli esim. FieldTitle-objektin otsikko  halutaan lokalisoida, syötetään kentälle lokalisoidut arvot objektina.
Oletuskieli (metkan tapauksessa suomi) syötetään avaimella default, muut tuetut avaimet ovat
en ja sv.

```
"kentta1": {
  "key": "kentta1",
  "&title": {
    "default": "Kenttä yksi",
    "en": "Field one"
  }
},
```


## Container
<sub>fi.uta.fsd.metka.model.guiconfiguration.Container</sub>

Juuritason content-objekti on taulukko, joka sisältää konfiguraatiot yksittäisen revision näkymälle.
Content-objekti on Container-tyyppinen. Container-tyypin uml-kaavio löytyy uml_json_gui_container.graphml-tiedostosta.


| Avain          | Tyyppi          | Oletusarvo | Selite           |
| :------------- | :-------------  | :------------- | :-------------   |
| id | merkkijono |  | Käytössä vain CELL-tyyppisellä Containerilla. Id on valinnainen tekstikenttä joka annetaan id-attribuutiksi tämän containerin ympäröivälle html-elementille.  |
| type | enumeraatio [(ContainerType)](#containertype) |  | Enumeroitu objektin tyyppi. Tyypit ovat hierarkisessa järjestyksessä siten, että ylemmällä tasolla oleva voi sisältää vain sen alla olevia tyyppejä. Tyyppien suhteet on selitetty tarkemmin kohdassa ContainerType. |
| &title | objekti [(TranslationObject)](#translationobject) |  | Otsikko joka näytetään käyttöliittymässä tämän Containerin kohdalla. |
| hidden | boolean | false | Mikäli arvo on true, tätä Containeria ei näytetä käyttöliittymässä. |
| readOnly | boolean | null | Mikäli arvo on true, ei Containerin sisältöä voi muokata. Mikäli arvo on null, ei tällä kentällä ole vaikutusta. Vain arvoilla true tai null on merkitystä, joten arvolla false ei voi pakottaa kenttää muokattavaksi.  |
| important | boolean | false | Käytössä vain CELL- ja SECTION-tyyppisissä Containereissa. Mikäli arvo on true, kenttä näytetään korostettuna käyttöliittymässä. |
| defaultState | enumeraatio ("OPEN"&#124;"CLOSED") | "CLOSED" | Käytössä vain SECTION-tyyppisillä Containereilla. Mikäli arvo on "OPEN", näytetään ryhmä avonaisena, muutoin ryhmä näytetään suljettuna siten, että sen otsikkoa klikatessa ryhmä aukeaa paljastaen ryhmän sisältämät rivit. |
| columns | numero  | 1 | Käytössä vain COLUMN-tyyppisissä Containereissa. Kenttään merkitään Containerin sisältävän rivien (ROW) sarakkeiden määrä. Maksimimäärä on 4 ja minimi 1. |
| required | boolean | false | Käytössä vain CELL-tyyppisillä Containereilla. Mikäli required-kenttä on true, merkitään kenttään asteriski joka ilmaisee tiedon pakollisuutta. Huomioitavaa on, että tämä koskee vain käyttöliittymän näkymää, eikä tee kenttää pakolliseksi. Kenttien tarkistukset konfiguroidaan erikseen datakonfiguraation rajoitteissa. |
| colspan | numero | 1 | Käytössä vain CELL-tyyppisillä Containereilla. Colspan-kenttä määrittää CELL-kentän leveyden. |
| permissions | taulukko (enumeraatio[(Permission)](https://github.com/Tietoarkisto/metka/wiki/käyttäjien-oikeudet)) |  | Lista permission-enumeraatioita jotka käyttäjän roolilla tulee olla että kyseinen Container näytetään käyttöliittymässä. Mikäli lista on tyhjä, näytetään Container kaikille käyttäjille. |
| field | objekti [(FieldDescription)](#fielddescription) |  | Käytössä vain CELL-tyyppisillä Containereilla. Määrittelee kentän ominaisuudet. |
| button | objekti [(Button)](#button) |  | Sisältää objektin sisällä olevat painikkeet |
| content | taulukko [(Container)](#container) |  | Käytössä vain TAB- ja SECTION-tyyppisillä Containereilla. Tähän kenttään merkitään objektin sisällä olevat Containerit.  |
| contentType | enum |  | Käytössä vain CELL-tyyppisillä Containereilla. Informoi UI:ta kuinka CELL:iä käsitellään. FIELD-arvoa käytetään esittämään datakonfiguraatiossa kuvatut kentät ja niiden kuvaukset. BUTTON-arvo sallii painikkeiden sijoittamisen muiden UI-komponenttien joukkoon.  |
| rows | taulukko [(Container)](#container) |  | Käytössä vain COLUMN-tyyppisillä  Containereilla. Tähän taulukkoon merkataan Containerin sisältämät ROW-tyyppiset Containerit. |
| cells | taulukko [(Container)](#container) |  |  Mikäli Containerin tyyppi on ROW , tähän taulukkoon merkataan sen sisältämät CELL-tyyppiset Containerit. |
| subfieldConfiguration | avain-arvolista (merkkijono):[(Container)](#container) |  | Objekti jolla voidaan yliajaa kenttien konfiguraatioita. Kaikki sisällytetyt objektit tulee olla CELL-tyyppisiä. Objektin avain tulee FieldTitle-tyypin tavoin olla sama kuin halutun kentän "key"-arvo |
| hideButtons | boolean | false | Käytössä vain TAB-tyyppisillä Containereilla. Välilehden sisältämät painikkeet (alalaidassa) piilotetaan mikäli arvo on true. |
| horizontal | boolean | false | Mikäli arvo on true, näytetään kentän otsikko syötelaatikon vieressä. |

Esimerkki Container-objektista:
```
{
    "key": {
        "type": "STUDY",
        "version": 1
    },
    "content": [
        {
            "id": null,
            "type": "TAB",
            "permissions": [],
            "&title": {
                "default": "Perustiedot"
            },
            "hidden": false,
            "readOnly": null,
            "content": [
                {
                    "id": null,
                    "type": "COLUMN",
                    "permissions": [],
                    "&title": null,
                    "hidden": false,
                    "readOnly": null,
                    "columns": 1,
                    "rows": [
                        {
                            "id": null,
                            "type": "ROW",
                            "permissions": [],
                            "&title": null,
                            "hidden": false,
                            "readOnly": null,
                            "cells": [
                                {
                                    "id": null,
                                    "type": "CELL",
                                    "permissions": [],
                                    "&title": {
                                        "default": "Aineiston nimi"
                                    },
                                    "hidden": false,
                                    "readOnly": null,
                                    "required": true,
                                    "contentType": "FIELD",
                                    "important": false,
                                    "horizontal": false,
                                    "field": {
                                        "key": "title",
                                        "displayType": null,
                                        "multiline": false,
                                        "multichoice": false,
                                        "columnFields": [],
                                        "disableRemoval": false,
                                        "dialogTitle": null,
                                        "rowsPerPage": null,
                                        "showSaveInfo": false,
                                        "displayHeader": true,
                                        "showReferenceValue": false,
                                        "showReferenceType": false,
                                        "showReferenceSaveInfo": false,
                                        "showReferenceApproveInfo": [],
                                        "showReferenceState": false,
                                        "showRowAmount": false,
                                        "allowDownload": false
                                    },
                                    "subfieldConfiguration": {},
                                    "colspan": 1
                                }
                            ]
                        }
                    ]
                },
            ],
            "hidePageButtons": false
        },
    ],
    "buttons": [
        {
            "type": "SAVE",
            "customHandler": null,
            "&title": {
                "default": "Tallenna"
            },
            "isHandledByUser": null,
            "isHandler": true,
            "hasHandler": null,
            "permissions": [
                "canEditRevision"
            ],
            "states": [
                "DRAFT"
            ]
        },
        {
            "type": "APPROVE",
            "customHandler": null,
            "&title": {
                "default": "Hyväksy"
            },
            "isHandledByUser": null,
            "isHandler": true,
            "hasHandler": null,
            "permissions": [
                "canApproveRevision"
            ],
            "states": [
                "DRAFT"
            ]
        },
        {
            "type": "REMOVE",
            "customHandler": null,
            "&title": {
                "default": "Poista"
            },
            "isHandledByUser": null,
            "isHandler": true,
            "hasHandler": null,
            "permissions": [
                "canRemoveRevision"
            ],
            "states": [
                "APPROVED",
                "DRAFT"
            ]
        },
    ],
    "fieldTitles": {
        "affiliation": {
            "key": "affiliation",
            "&title": {
                "default": "Taustaorganisaatio"
            }
        },
        "agency": {
            "key": "agency",
            "&title": {
                "default": "Yksikkö"
            }
        },
        "agencyabbr": {
            "key": "agencyabbr",
            "&title": {
                "default": "Yksikön lyhenne"
            }
        },
    },
    "dialogTitles": {
        "notes": {
            "key": "notes",
            "&ADD": {
                "default": "Lisää huomautus"
            }
        }
    },
    "subfieldConfiguration": {}
}
```

Kuten selitteistä käy ilmi, riippuu Containerin tyypistä, mille avaimelle sen alikentät merkitään. Nämä on vielä selvennyksen vuoksi merkitty ContainerType-enumeraation selvityksessä.


## ContainerType
<sub>fi.uta.fsd.metka.enums.ContainerType</sub>

| Enumeraatio         | Selite           | Ali-Containerien kenttäavain |
| :-------------  | :-------------   | :-------------   |
| TAB | Välilehti. Sisältää COLUMN- tai SECTION-tyyppisiä Containereita. | content |
| SECTION | Ryhmä. Sisältää vain COLUMN-tyyppisiä Containererita | content |
| COLUMN | Sarake. Sisältää vain ROW-tyyppisiä Containereita. | rows |
| ROW | Rivi. Sisältää vain CELL-tyyppisiä Containereita. | cells |
| CELL | Solu. Sisältää yksittäisen kentän. |--|
| EMPTYCELL | Tyhjä solu.|--|

## FieldDescription
<sub>fi.uta.fsd.metka.model.guiconfiguration.FieldDescription</sub>

Selitteissä viitattavat tietotyypit tarkoittavat kentän tyyppiä datakonfiguraatiossa. Nämä on selitetty tarkemmin tiedoston Datakonfiguraation muokkaaminen kohdassa kentät.


| Avain          | Tyyppi          | Oletusarvo | Selite           |
| :------------- | :-------------  | :------------- | :-------------   |
| key|merkkijono| | Näkymään asetettavan datakonfiguraatio-kentän avain|
| columnFields | taulukko (merkkijono)| | Käytössä mikäli datakonfiguraatio-kentän tietotyyppi on CONTAINER tai REFERENCECONTAINER. ColumnFields sisältää listan niiden kenttien nimistä, jotka CONTAINER-kentästä halutaan näyttää. |
| displayType|  enumeraatio [(DisplayType)](#displaytype)|| Yliajaa kentän normaalin näkymän. Käytetään esimerkiksi erikoistarkoitukseen luoduissa kentissä, jolloin arvo on "CUSTOM_JS" |
| multiline|  boolean| false | Asettaa kentän moniriviseksi. Voidaan käyttää esimerkiksi STRING-tyyppisissä kentissä isomman tekstilaatikon näyttämiseksi. HUOM! DATE, DATETIME ja TIME -tyyppisillä kentillä oltava arvossa false. |
| disableRemoval|  boolean  |false| Mikäli arvoksi asetetaan true, piilotetaan CONTAINER- tai REFERENCECONTAINER-tyyppisen solun riveiltä poistopainike.|
| showSaveInfo| boolean| false | Mikäli arvo on true, näyttää CONTAINER-tyyppisen kentän viimeisemmän tallennusajan ja tallentajan. |
| showRowAmount| boolean| false | Mikäli arvo on true, näytetään sivulla olevan taulukon rivien lukumäärä. |
| multichoice | boolean| false | Sallii käyttäjän valita useamman arvon alasvetovalikosta tai valintalistasta. |
| allowDownload | boolean| false | Mikäli arvo on true, sivulla olevan hakutulososion yhteydessä näytetään Lataa-painike, josta voi ladata hakutulokset JSON-muodossa. |
| showReferenceValue | boolean| false | Käytettävissä vain REFERENCECONTAINER-tyyppisillä kentillä. Mikäli arvo on true, näyttää viitatun referenssin 'valuePath'-kentässä viitatun arvon näkymässä. Viittauksen ollessa tyyppiä REVISIONABLE, näyttää viitatun revisionablen avaimen id-osan. |
| showReferenceType| boolean| false | Mikäli arvo on true, näyttää viitatun revision tyypin. |
| displayHeader|  boolean |true| Käytettävissä vain kentillä joiden tietotyyppi on  CONTAINER. Mikäli arvo on true, kolumnien otsikot näytetään ylimmällä rivillä. |
| dialogTitle|  objekti [(DialogTitle)](#dialogtitle)|| Käytettävissä vain kentillä joiden tietotyyppi on CONTAINER tai REFERENCECONTAINER. Tästä objektista haetaan ensimmäisenä otsikko näytettävälle modaali-ikkunalle. Mikäli haettu avain ei löydy tältä tasolta, etsii järjestelmä vastaavaa avainta gui-konfiguraation juuresta avaimella dialogTitle.  |
| showReferenceSaveInfo | boolean  |false| Käytettävissä vain kentillä joiden tietotyyppi on REFERENCECONTAINER ja joiden viittaustyyppi on REVISIONABLE tai REVISION. Mikäli arvo on true, näyttää viitatun referenssin viimeisimmän tallennusajan ja tallentajan 'showSaveInfo'-kentän tapaan. |
|showReferenceApproveInfo |  taulukko [(Language)](#language)|| Käytössä vain kentille jotka ovat tyyppiä REFERENCECONTAINER. Näyttää viimeisimmän hyväksymisajan viitatulle revisioitavalle objektille. Arvot ovat lista kielistysarvoja, joilla voidaan määritellä mille kielille hyväksyntäajankohta näytetään ja missä järjestyksessä. |
| showReferenceState | boolean  |false| Käytettävissä vain kentillä joiden tietotyyppi on REFERENCECONTAINER ja joiden viittaustyyppi on REVISIONABLE tai REVISION. Näyttää viitatun tilan (joko DRAFT, APPROVED tai REMOVED). |
| rowsPerPage | numero | null | Käytössä vain kentillä, joiden tietotyyppi on CONTAINER. Hyväksyy null-arvon tai minkä tahansa positiivisen luvun. Mikäli arvo ei ole null, näytetään kentässä numeron määrittämä määrä rivejä, sekä sivutuspainikkeet.  |


## DialogTitle
fi.uta.fsd.metka.model.guiconfiguration.DialogTitle

DialogTitle-objekti sisältää vakiona avaimen "key", joka viittaa kenttään, jolle modaaliotsikko asetetaan. Tämän lisäksi objektiin voidaan sisällyttää haluttu määrä avain-arvopareja joiden avaimet ovat enumeraatioita eri modaalidialogeille (DialogType).

| Avain          | Tyyppi          | Selite           |
| :------------- | :-------------  |:-------------   |
|key|merkkijono| kentän avain |
|enumeraatio [(DialogType)](#dialogtype)|merkkijono| Kenttäavain on enumeraatio DialogTypestä, ja arvo on dialogityypille haluttu kielistys.  |
|&enumeraatio [(DialogType)](#dialogtype)|[(TranslationObject)](#translationobject) | Sama kuin ylempi, mutta kielistettynä.|

Esimerkki DialogTitle-objektista:

```
"dialogTitle": {
  "key": "publications",
  "&ADD": {
    "default": "Lisää julkaisu"
  }
}
```

Tämä objekti viittaa 'publications'-kentän modaalidialogiin, jolloin sen key on "publications". Koska 'publications'-kenttä on tietotyypiltään REFERENCECONTAINER, sille on ainoastaan mahdollista lisätä rivejä, ja rivien poisto tapahtuu ilman erillistä dialogia. Tällöin on tarpeen lisätä kielistysarvo vain "ADD"-modaalidialogille. Huomaa, että mikäli kielistystä ei tarvita, on objekti myös mahdollista kirjoittaa muotoon

```
"dialogTitle": {
  "key": "publications",
  "ADD": "Lisää julkaisu"
}
```

## DialogType
<sub>fi.uta.fsd.metka.enums.DialogType</sub>

DialogTitlelle annettava DialogType riippuu siitä, mitä operaatiota tiedoille ollaan suorittamassa:

| Enumeraatio          | Selite           |
| :------------- | :-------------   |
| ADD | Lisää tietoa |
| MODIFY | Muokkaa tietoa |
| VIEW | Tarkastele tietoja |

## DisplayType
<sub>fi.uta.fsd.metka.enums.DisplayType</sub>

DisplayType on FieldDescription-objektille annettava enumeraatio, jolla voidaan yliajaa kentän normaali näkymä.

| Enumeraatio         | Selite           |
| :-------------  | :-------------   |
| CUSTOM_JS | kenttä näytetään käyttäen räätälöityä javascript-tiedostoa. FieldDescription-tyyppisten objektien javascript-tiedostot haetaan javascript-hakemistosta polulla js/modules/custom/fields.|
| LINK | Kentän arvo näytetään linkkinä. Käytetään esimerkiksi Muuttujatiedostot-näkymässä näytettäessä aineisto johon muuttujajoukko kuuluu.  |

## Language
<sub>fi.uta.fsd.metka.enums.Language</sub>

| Enumeraatio          | Selite           |
| :------------- | :-------------   |
| default | suomi |
| sv | ruotsi |
| en | englanti |



## Button
<sub>fi.uta.fsd.metka.guiconfiguration.Button</sub>


| Avain          | Tyyppi          | Oletusarvo | Selite           |
| :------------- | :-------------  | :------------- | :-------------   |
|title|objekti [(TranslationObject)](#translationobject)||Käyttäjälle painikkeessa näkyvä teksti|
|permissions | taulukko (enumeraatio[(Permission)](./Kayttajien_oikeudet.md.html)) |  | Lista permission-enumeraatioita jotka käyttäjän roolilla tulee olla että painike näytetään käyttöliittymässä. Mikäli lista on tyhjä, näytetään painike kaikille käyttäjille.|
|isHandler|boolean||Mikäli arvo on true, painike näytetään vain käyttäjälle joka on revision käsittelijä. Mikäli arvo on false, painike näytetään vain käyttäjille jotka eivät ole revision käsittelijöitä. Mikäli arvo on null, painike näytetään käyttäjälle riippumatta siitä onko käyttäjä revision käsittelijä vai ei. |
|hasHandler|boolean||Mikäli arvo on true, revisiolla tulee olla käsittelijä jotta painike näytetään. Mikäli arvo on false, revisiolla ei tule olla käsittelijää jotta painike näytetään. Mikäli arvo on null, painike näytetään riippumatta siitä onko revisiolla käsittelijää vai ei.|
|isHandledByUser|merkkijono|| Arvolla määritellään kenttä data-konfiguraatiosta joka sisältää viittauksen REVISIONABLEen. Tämä näkyvyysrajoite varmistaa, että viimeisin revisio viitausta REVISIONABLEsta on DRAFT-tilassa ja käyttäjän käsittelyn alaisena. Mikäli annettu kenttä ei viittaa olemassa olevaan referenssiin, ei painiketta näytetä.  |
|customHandler||| Käytössä vain CUSTOM-tyyppisille painikkeille. Määrittelee nimen  javascript-tiedostolle, joka käsittelee painikkeen toiminnan. Räätälöityjen painikkeiden javascript-tiedostot sijoitetaan polkuun js/modules/custom/buttons. |
|states|taulukko(enumeraatio[(VisibilityState)](#visibilitystate))|| Lista revision tiloista joiden ollessa voimassa painike näytetään. Mikäli lista on tyhjä tai null, painike näytetään revision tilasta riippumatta. |
|type|enumeraatio[(ButtonType)](#buttontype)||Määrittelee painikkeen toiminnon. Painikkeita tulisi olla korkeintaan yksi kutakin tyyppiä per konfiguraatio (poislukien CUSTOM).|


## ButtonType

ButtonType eli painikkeen tyyppi määrittelee painikkeen toiminnon.

| Enumeraatio          | Selite           |
| :------------- | :-------------   |
| EDIT | Muokkaa revisiota. Palvelin avaa uuden revisioluonnoksen muokkausta varten, tai palauttaa aiemman mikäli sellainen on olemassa. |
| SAVE | Tallentaa revision. |
| APPROVE | Hyväksyy revision. Lähettää revision palvelimelle ensin tallennettavaksi ja sitten hyväksyttäväksi. |
| REMOVE | Poistaa revision. Lähettää palvelimelle pyynnön revision poistamiseksi. Kontekstista riippuen tämä voi tarkoittaa loogista poistoa tai luonnoksen poistoa, minkä takia painikkeen tulisi olla käytössä vain silloin kun sen tarkoitus on yksiselitteinen. |
| REMOVE_DRAFT | Poistaa luonnoksen. Järjestelmä pyrkii suorittamaan luonnoksen poiston revisiolle. Mikäli revisio ei ole DRAFT-tilassa, toimintoa ei suoriteta. |
| REMOVE_LOGIC | Poistaa revision loogisesti. Mikäli revisionablesta on avoin luonnos, ei toimintoa suoriteta. |
| HISTORY | Näyttää revisionablen revisiohistorian. |
| CLAIM | Ottaa revision haltuun. Järjestelmä pyrkii siirtämään revisioluonnoksen kyselyn lähettäneen käyttäjän käsiteltäväksi. Mikäli käyttäjä on sama tai luonnosta ei ole olemassa, järjestelmä ei tee mitään. |
| BEGIN_EDIT | Ottaa revision haltuun. Toimii vain mikäli revisiolla ei ole aikaisempaa käsittelijää. |
| RELEASE | Vapauttaa revision. Järjestelmä tarkistaa että pyynnön tehnyt käyttäjä on revision käsittelijä ja tämän varmistuessa palauttaa revision muiden käsiteltäväksi. |
| RESTORE | Palauttaa revision. Järjestelmä palauttaa loogisesti poistetun revision käyttöön. |
| SEARCH | Suorittaa hakutoiminnon. (ei nykyisellään käytössä gui-konfiguraatiossa mutta kuuluu ButtonType-enumeraatioon) |
| ADD | Lisää uuden revisionablen. (ei nykyisellään käytössä gui-konfiguraatiossa mutta kuuluu ButtonType-enumeraatioon) |
| RESET | Palauttaa lomakkeen samaan tilaan kuin käyttäjän ladatessa sivun. (ei nykyisellään käytössä gui-konfiguraatiossa mutta kuuluu ButtonType-enumeraatioon) |
| CLEAR | Tyhjentää kaikki lomakkeen kentät jotka ovat käyttäjän muokattavissa. (ei nykyisellään käytössä gui-konfiguraatiossa mutta kuuluu ButtonType-enumeraatioon)|
| EXPORT_DDI | Palauttaa DDI 2.5-muotoisen xml-tiedoston joka sisältää kyseisen revision datan. Käytössä vain STUDY-tyypin konfiguraatioilla. |
| IMPORT_DDI | Vie dataa DDI 2.5-muotoisesta xml-tiedostosta kyseiseen revisioon. Käytössä vain STUDY-tyypin konfiguraatioilla. |
| CUSTOM | Räätälöity painike, jonka toiminnallisuutta ei voi yleistää. CUSTOM-tyyppisellä painikkeella on oltava arvo 'customHandler'-avaimessa, jonka mukainen javascript-tiedosto haetaan polusta js/modules/custom/buttons. Perustarkistukset voidaan tehdä myös CUSTOM-tyyppiselle painikkeelle  |


## VisibilityState

VisibilityState määrittää painikkeen näkyvyyden riippuen revision tilasta.
VisibilityState-arvot annetaan Button-objekteille taulukkona.

| Enumeraatio          | Selite           |
| :------------- | :-------------   |
| DRAFT | Painike näytetään, kun revisio on luonnostilassa. |
| APPROVED | Painike näytettään, kun revisio on hyväksytty. |
| REMOVED | Painike näytetään, kun revisionable on loogisesti poistettu. |


## Permission

Mikäli objekti tarvitsee tietyn käyttäjäoikeuden, joka käyttäjällä tarvitsee olla suorittaakseen toiminto tai nähdäkseen kentän, sille annetaan taulukkona permission-enumeraatiot.
Nämä ovat listattuna sivulla [käyttäjien oikeudet](https://github.com/Tietoarkisto/metka/wiki/K%C3%A4ytt%C3%A4jien-oikeudet).
