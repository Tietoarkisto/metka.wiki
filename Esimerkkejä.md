## Sisällysluettelo

1. [Uuden kentän lisääminen GUI-konfiguraatiosta](#uuden-kentän-lisääminen-GUI-konfiguraatiosta)
2. [Uuden listakentän lisääminen](#uuden-listakentän-lisääminen)
3. [Uuden viittauslistakentän lisääminen](#uuden-viittauslistakentän-lisääminen)
4. [Uuden modaalillisen listan luominen](#uuden-modaalillisen-listan-luominen)
5. [Uuden REFERENCECONTAINER-kentän luonti](#uuden-referencecontainer-kentän-luonti)
6. [Sarjoitusten käyttö](#sarjoitusten-käyttö)
7. [Uuden modaali-ikkunan luominen ja avaaminen](#uuden-modaali-ikkunan-luominen-ja-avaaminen)
8. [Rajoitusten käyttö](#rajoitusten-käyttö)

## Uuden kentän lisääminen GUI-konfiguraatiosta



Seuraavanlaisella JSON:illa lisätään yksinkertaisin mahdollinen kenttä uuteen tabiin GUI-konfiguraatiolle.
JSON lisätään muiden TAB-tyyppisten Container-objektien rinnalle.
Kenttä avaimella "uusi_kentta" tulee olla konfiguroituna data configurationin puolelta, ohjeet siihen [Datakonfiguraation muokkaaminen](https://github.com/Tietoarkisto/metka/wiki/Datakonfiguraation-muokkaaminen) -sivulla.

```
{
"type":"TAB",
"content": [
                {
                    "type": "COLUMN",
                    "rows": [{
                            "type": "ROW",
                            "cells": [{
					"type":"CELL",
					"&title":{
							"default":"Kentän title"
						},			
					"field":{
						"key":"uusi_kentta"
						}
				     }]
                            }]
                }
            ]
}
```

Esimerkissä on 4 erityyppistä Container-objektia sisäkkäin. Kyseisiä objekteja voi muokata [GUI-konfiguraation](https://github.com/Tietoarkisto/metka/wiki/GUI-konfiguraation-muokkaaminen) ohjeiden mukaisesti. Tässä JSONissa kenttiä on jätetty paljon tyhjiksi, jolloin niihin täydennetään automaattisesti default-arvot.


## Uuden listakentän lisääminen

Listakenttä täytyy ensin luoda datakonfiguraation puolelta. Metkan asetukset-sivulla, avaa konfiguraatiotiedostot-välilehti, lataa muokattava konfiguraatiotiedosto ja paina "**Editoi**".

[[https://github.com/Tietoarkisto/metka/wiki/images/esimerkkeja/DATACONF.png|alt=DATACONF.png]]

Editorissa mene **valintalistat**-välilehdelle ja luo uusi valintalista. Täytä listalle **avain** (yleensä xxx_list, jossa xxx on listaa käyttävän kentän avain) ja anna sille arvoja.
Lisäohjeita valintalistojen luontiin [datakonfiguraatiosta](https://github.com/Tietoarkisto/metka/wiki/Datakonfiguraation-muokkaaminen#valintalistat) **kentät**-osiosta!

[[https://github.com/Tietoarkisto/metka/wiki/images/esimerkkeja/value_list.png|alt=value_list.png]]

Lisättyäsi listan mene **kentät**-välilehdelle ja luo uusi kenttä. Täytä kentälle **avain**, muuta sen tyypiksi "**SELECTION**" ja anna sille äsken tekemäsi **valintalista** arvoksi.
Lisäohjeita kenttien luontiin [datakonfiguraatiosta](https://github.com/Tietoarkisto/metka/wiki/Datakonfiguraation-muokkaaminen#kent%C3%A4t) kentät-osiosta.

[[https://github.com/Tietoarkisto/metka/wiki/images/esimerkkeja/value.png|alt=value.png]]

**HUOM!**
Kun olet sulkenut editorin OK-napista, muista vielä tallentaa datakonfiguraatio Tallenna-napista. Editori muokkaa muokkaa tekstikenttää, ei tallenna arvoja.

Lopuksi lisää kenttä GUI-konfiguraation haluamaasi paikkaan CELL-containeriin "Uuden kentän lisääminen GUI-konfiguraatiosta" -ohjeen mukaisesti


## Uuden viittauslistakentän lisääminen

Listakenttä täytyy ensin luoda datakonfiguraation puolelta. Metkan asetukset-sivulla, avaa konfiguraatiotiedostot-välilehti, lataa muokattava konfiguraatiotiedosto ja paina "**Editoi**".

[[https://github.com/Tietoarkisto/metka/wiki/images/esimerkkeja/DATACONF.png|alt=DATACONF.png]]

Listalle tehdään ensin viittaus konfiguraation Viitaukset-välilehdeltä. Lisää uusi viittaus ja täytä sille arvot. Esimerkiksi: Jos halutaan tehdä viittauslista jolla löydetään kaikki sarjat, arvoihin asetetaan haluamasi avain, Viittaustyyppi - **REVISIONABLE**, Viittauksen kohde - **SERIES** ja polku tekstiin esim. **seriesname**

[[https://github.com/Tietoarkisto/metka/wiki/images/esimerkkeja/references.png|alt=references.png]]

Seuraavaksi luo lista, joka osoittaa luomallesi viittaukselle. Luo listasi **Valintalistat**-välilehdellä. Täytä  sille **avain** (yleensä xxx_list, jossa xxx on listaa käyttävän kentän avain), muuta sen **tyypiksi** REFERENCE ja aseta **viittaukseksi** juuri luomasi viittaus.

[[https://github.com/Tietoarkisto/metka/wiki/images/esimerkkeja/ref_list.png|alt=ref_list.png]]

Lisättyäsi listan mene **kentät**-välilehdelle ja luo uusi kenttä. Täytä kentälle **avain**, muuta sen tyypiksi "**SELECTION**" ja anna sille äsken tekemäsi **valintalista** arvoksi.

[[https://github.com/Tietoarkisto/metka/wiki/images/esimerkkeja/ref_value.png|alt=ref_value.png]]

**HUOM!**
Kun olet sulkenut editorin OK-napista, muista vielä tallentaa datakonfiguraatio Tallenna-napista. Editori muokkaa muokkaa tekstikenttää, ei tallenna arvoja.

Lopuksi lisää kenttä GUI-konfiguraation haluamaasi paikkaan CELL-containeriin "Uuden kentän lisääminen GUI-konfiguraatiosta" -ohjeen mukaisesti


## Uuden modaalillisen listan luominen

Tässä osiossa luodaan lista, jolla on yhdellä rivillä monta valintalisata arvoina. Arvot asetetaan sivulle aukeavassa modaalissa, kun käytäjä painaa "lisää" lisätäkseen rivin.

Listakentät täytyy ensin luoda datakonfiguraation puolelta. Metkan asetukset-sivulla, avaa konfiguraatiotiedostot-välilehti, lataa muokattava konfiguraatiotiedosto ja paina "**Editoi**".

[[https://github.com/Tietoarkisto/metka/wiki/images/esimerkkeja/DATACONF.png|alt=DATACONF.png]]

Luodaan ensin kaksi listaa **Valintalistat**-välilehdeltä.
Kummallekin listalle luodaan ensin "normaali" lista alle. Listat luodaan kuten ylemmissä esimerkeissä.

Tämän jälkeen molemmille listoille tulee tehdä **SELECTION**-tyyppinen kenttä **Kentät**-välilehdeltä. Tässä tapauksessa täytyy laittaa ruksi checkboxiin **On alikenttä** ja valita **Valintalistaksi** äsken tekemäsi lista.

[[https://github.com/Tietoarkisto/metka/wiki/images/esimerkkeja/alilista_kentta.png|alt=alilista_kentta.png]]

Lopuksi, kun molemmista kentistäsi on olemassa **SELECTION**-tyyppinen kenttä, yhdistä kentät **CONTAINER**-tyyppiseksi kentäksi. Tämä tapahtuu **Kentät**-välilehdeltä, tee uusi kenttä ja anna sille **kenttätyypiksi CONTAINER**. Lisää kentälle alikentiksi äsken tekemäsi 2 **SELECTION**-kenttää.

[[https://github.com/Tietoarkisto/metka/wiki/images/esimerkkeja/yhdistetty_alilistat.png|alt=yhdistetty_alilistat.png]]

Lopuksi lisää tekemäsi kenttä GUI-konfiguraatioon. Alla esimerkki kentän lisäämisestä uuteen **TAB**-containeriin. **Field**-objektille tulee antaa esimerkin mukaisesti **columnFields**-objektille container-kentän sisällä olevien listojen avaimet (Otsikot tulee myös määritellä **fieldTitles**-osiossa GUI-konfiguraatiossa ja näihin tulee referoida avaimilla). Voidaan myös määrittää koko aukeavalle modaalille title **dialogTitle**-objektiin esimerkin mukaisesti. Lisäohjeita alilistojen konfigurointiin löytyy [GUI-konfiguraation dokumentaatiosta](https://github.com/Tietoarkisto/metka/wiki/GUI-konfiguraation-muokkaaminen).

```
{
	"type": "TAB",
	"content": [{
		"type": "COLUMN",
		"rows": [{
            		"type": "ROW",
		            "cells": [{
			        "type": "CELL",
					"&title":{
						"default":"Alilista testi"
					},
					"field": {
					    "key": "alilista_test",
		                            "columnFields":["alilista","alilista2"],
		                            "dialogTitle":{
		                                "key": "alilista_test",
		                                "MODIFY": {
		                                	"default": "Muokkaa-ikkunan otsikko"
		                            	},
		                        	"ADD":{
		                            		"default":"Lisää-ikkunan otsikko"
						},
						"VIEW":{
							"default":"Tarkastele-ikkunan otsikko"
						}
					}
				}
			}]
		}]
	}]
}
```

Seuraavanlainen JSON-objekti tulee lisätä GUI-konfiguraation fieldTitles-osaan

```
"alilista1": {
	"key": "alilista1",
        "&title": {
        	"default": "Alilista 1"
        }
},
"alilista2": {
	"key": "alilista2",
        "&title": {
        	"default": "Alilista 2"
        }
}
```

Kuvat valmiista kentästä ja modaalista

[[https://github.com/Tietoarkisto/metka/wiki/images/esimerkkeja/modaalilista.png|alt=modaalilista.png]]

[[https://github.com/Tietoarkisto/metka/wiki/images/esimerkkeja/modaali.png|alt=modaali.png]]


## Uuden REFERENCECONTAINER-kentän luonti

Esimerkkitapauksena luodaan **REFERENCECONTAINER**-tyyppinen kenttä, jolla haetaan kaikista aineistoista referenssejä, ja listataan niistä ID ja otsikko. 

Ensimmäisenä listalle tulee luoda viittaus. Referenssi luodaan datakonfiguraation editorista **viittaukset**-välilehdeltä. Luo uusi viittaus ja anna sille **viittausavain**, **viittaustyypiksi** REVISIONABLE,  **viittauksen kohteeksi** STUDY ja **polku tekstiin** -kenttään "title" (kentän juurielementti on tässä tapauksessa RevisionDatan fieldit) Lisädokumentaatiota konfiguroinnista löytyy [täältä](https://github.com/Tietoarkisto/metka/blob/master/documentation/changes/dataformat_changes_2014.03.31_Referenssimuutos.odt).

[[https://github.com/Tietoarkisto/metka/wiki/images/esimerkkeja/study_viittaus.png|alt=study_viittaus.png]]

Seuraavaksi viittaukselle luodaan **REFERENCECONTAINER**-tyyppinen kenttä. Kenttä luodaan **Kentät**-välilehdeltä.
Anna kentälle kenttäavain, **kenttätyypiksi** REFERENCECONTAINER ja ja hae **viitteen avaimeksi** juuri luomasi studies_ref-viittaus.

[[https://github.com/Tietoarkisto/metka/wiki/images/esimerkkeja/referencecontainer.png|alt=referencecontainer.png]]

Seuraavaksi tee listalla näytettäville kentille **DEPENDENCY**-tyyppiset viittaukset **viittaukset**-välilehdeltä. Anna viittauksille viittausavaimet (studyid_ref ja studytitle_ref), **viittaustyypiksi** DEPENDENCY, molemmille **viittauksen kohteeksi** äsken tekemäsi REFERENCECONTAINER (tässä tapauksessa studies) ja **polku arvoon** -kenttään id-dependencylle **studyid** ja title-dependencylle **title** (näissä myös juuri RevisionDatan fields-objektissa).

[[https://github.com/Tietoarkisto/metka/wiki/images/esimerkkeja/dependency.png|alt=dependency.png]]
[[https://github.com/Tietoarkisto/metka/wiki/images/esimerkkeja/dependency_title.png|alt=dependency_title.png]]

Tee molemmille DEPENDENCY:ille REFERENCE-tyyppinen kenttä **Kentät**-välilehdeltä. Anna kentille avaimet (studytitle, studyids - studyids siksi, että studyid on varattu samannimiselle STRING-tyyppiselle kentälle). Anna **kenttätyypiksi** REFERENCE, ruksaa **on alikenttä** ja anna **viitteen avaimeksi** vastaava viittaus, jonka äsken loit (studyids:ille studyid_ref ja studytitle:lle studytitle_ref).

[[https://github.com/Tietoarkisto/metka/wiki/images/esimerkkeja/dependency.png|alt=reference_field.png]]
[[https://github.com/Tietoarkisto/metka/wiki/images/esimerkkeja/dependency_title.png|alt=reference_field_title.png]]

Lopuksi muokkaa luomaasi REFERENCECONTAINER:ia ja lisää sille alikentiksi nämä kaksi kenttää.

Kun datakentät ovat valmiit, vie GUI-konfiguraation mukainen field-objekti haluamaasi CELL-containeriin
```
"field": {
    "key": "studies",
    "columnFields": [
        "studyids",
        "studytitle"
    ],
    "dialogTitle": {
        "key": "studies",
        "&ADD": {
            "default": "Lisää aineisto"
        }
    }
}
```

Varmista vielä, että GUI-konfiguraation fieldTitles-osasta löytyy kaikki määrittämäsi **title**-arvot

```
"studies": {
    "key": "studies",
    "&title": {
        "default": "Aineisto"
    }
},
"studyids": {
    "key": "studyids",
    "&title": {
        "default": "Aineiston numero"
    }
},
"studytitles": {
    "key": "studytitles",
    "&title": {
        "default": "Aineiston nimi"
    }
},
```


## Sarjoitusten käyttö

Esimerkkitapauksena sarjoitusten (cascade) tekoon käytetään yksinkertaista logiikkaa "Jos poistan sarjan, poista myös kaikki siihen liittyvät aineistot." Sarjoituksia luodaan metkan asetukset-sivulla: avaa konfiguraatiotiedostot-välilehti, lataa muokattava konfiguraatiotiedosto, tässä tapauksessa SERIES ja paina "**Editoi**". Mene sarjoitukset-välilehdelle ja lisää uusi sarjoitus. Valitse **operaation tyypiksi** REMOVE_LOGICAL, koska tämän sarjoituksen halutaan laukeavan silloin, kun SERIES:ille tehdään REMOVE_LOGICAL-operaatio.

Seuraavaksi luo operaatiolle uusi kohde lisää-napista. Tässä tapauksessa halutaan, että kohteeksi haetaan kaikki sarjat, joilla series-arvo on poistettavan sarjan ID. Valitaan **kohteen tyypiksi** QUERY ja **kohteen sisällöksi** kirjoitetaan eksperttihaun mukainen lause "+key.configuration.type:STUDY +series.value:{id}", jossa {id} on poistettavan sarjan ID-arvo. 

[[https://github.com/Tietoarkisto/metka/wiki/images/esimerkkeja/sarjoitus.png|alt=sarjoitus.png]]

Sarjoituksen rajoitteet käyttävät suurilta osin samoja komponentteja, kuin rajoitteet-välilehdellä ja ne kannattaa suurimmaksi osaksi konfiguroida sieltä puolelta selkeyden vuoksi.

Lisädokumentaatiota sarjoitusten tekoon [täältä](https://github.com/Tietoarkisto/metka/blob/master/documentation/restrictions_design_pseudo.txt).


## Uuden modaali-ikkunan luominen ja avaaminen

Uuden modaali-ikkunan luominen tulee hoitaa koodin puolelta, javascript-tiedostoista riippuen siitä, mihin/mistä modaali halutaan avata. Esimerkiksi: voit tehdä uuden customButton.js-tiedoston buttons-kansioon ja tehdä sille click-handlerin

```
define(function (require) {
    'use strict';

    return function(options) {
        this.click(function() {
            require('./../../modal')($.exted(true, require('./../../optionsBase')(options), {
                '&title': {
                    default: "Modaalin otsikko"
                },
                defaultLang: "DEFAULT",
                dataConf: {
                    fields: {
                        // Tähän Data Konfiguraation mukainen kenttä/kentät
                    }
                },
                content: [
                    // Tähän GUI-konfiguraation mukainen content
                ], 
                buttons: [{
                    type: 'DISMISS' // Olemassaolevat napit löytyvät täältä:
 https://github.com/Tietoarkisto/metka/blob/master/metka/src/main/webapp/resources/js/modules/buttons.js
                }]
            }
        })
    }
}
```

Itse modaalin luominen ja avaaminen onnistuu siis 'require'-funktiolla. Modaalin konfiguraation rakenne löytyy [modal.js:stä](https://github.com/Tietoarkisto/metka/blob/master/metka/src/main/webapp/resources/js/modules/modal.js)

Käytännön esimerkkejä modaalin luonnista/käytöstä löytyy mm. [täältä](https://github.com/Tietoarkisto/metka/blob/master/metka/src/main/webapp/resources/js/modules/custom/buttons/exportDDI.js)

## Rajoitusten käyttö

### Parent- ja Children-kohteiden käyttö

Parent- ja children-kohteet ovat ainoastaan kontekstia siirtäviä kohteita. Niille ei tule tarkistuksia, vaan ne ainoastaan siirtävät tarkistamiskontekstia ylöspäin tai alaspäin kenttien hierarkiassa.

Esimerkiksi children-kohdetta käytetään, kun halutaan tarkistusten koskevan container- tai referencecontainer-kenttien rivejä. Voidaan siis osoittaa rajoitus ensin tätä parent-container/referencecontainer-kenttää, antaa sille kohteeksi children ja antaa seuraavaksi kohteeksi kentän, joka sijaitsee kyseisen containerin sisällä. Seuraavaksi, kun kohdistetulle kentälle asetetaan tarkistus, tämä tarkistus tehdään containerin jokaisen rivin kohdalla. Parent-kohde toimii samalla ajatuksella, mutta ylöspäin tässä hierarkiassa - containerin sisällä olevasta kentästä voidaan konteksti siirtää itse containeriin.


### Language-kohteen käyttö

Language-tyyppisellä kohteella on tarkoitus siirtää tarkistuksen osoittamaan ainoastaan kohteen arvoksi annettuun kieleen (fi/en/se).

Esimerkiksi language-kohdetta voidaan käyttää, jos halutaan varmistaa, että englanninkielinen otsikko on asetettu. Tällöin valitaan ensin kohteeksi title-kenttä FIELD-kohteella ja lisätään sille LANGUAGE-kohteen tyyppinen tarkistus ja sille tarkistuksen tyypiksi NOT_EMPTY. Tarkistuksen kohteen sisällöksi annetaan "en".


### Query-kohteen käyttö

Query-tyyppisellä kohteella on tarkoitus hakea eksperttihaun syntaksilla kohteita, joihin rajoitus osoitetaan. Voidaan esimerkiksi antaa rajoitteelle Query-tyyppinen kohde, jolle annetaan arvoksi "+key.configuration.type:STUDY +title:/Otsikko.*/" jolloin kohteeksi saadaan kaikki aineistot, joiden otsikko alkaa sanalla "Otsikko". Tämän jälkeen rajoitteelle voidaan antaa kohteita aivan, kuten aineistoille muutenkin.


### Nimetyn rajoitteen käyttö

Nimetyllä rajoitteella voidaan käyttää uudelleen rajoiterakenteita, jotka on jo kerran luotu. Nimettyä rajoitetta käytetään samoin, kuin normaalejakin rajoitteita - voit esimerkiksi luoda uuden nimetyn rajoitteen, joka tarkistaa, että englanninkielinen otsikko on olemassa. Rajoitteen nimeksi tulee esim. "EngTitle". Rajoitteelle annetaan kohteeksi FIELD-tyyppinen kohde, jonka arvoksi tulee "title". Tälle annetaan LANGUAGE-tyyppinen tarkistus, jonka tyyppi on "NOT_EMPTY" ja jonka arvoksi annetaan "en". Tämän jälkeen nimettyä rajoitetta voi kutsua miltä tahansa tasolta rajoitepuussa. Esimerkiksi voit antaa suoraan "APPROVE"-operaatiolle rajoitteen, jonka tyyppi on NAMED ja arvo "EngTitle".