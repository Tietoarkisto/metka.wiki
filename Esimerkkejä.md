## Sisällysluettelo

1. [Uuden kentän lisääminen GUI-konfiguraatiosta](#uuden-kentän-lisääminen-GUI-konfiguraatiosta)
2. [Uuden listakentän lisääminen](#uuden-listakentän-lisääminen)
3. [Uuden viittauslistakentän lisääminen](#uuden-viittauslistakentän-lisääminen)
4. [Uuden modaalillisen listan luominen](#uuden-modaalillisen-listan-luominen)
5. [Sarjoitusten käyttö](#sarjoitusten-käyttö)

## Uuden kentän lisääminen GUI-konfiguraatiosta



Seuraavanlaisella JSON:illa lisätään yksinkertaisin mahdollinen kenttä uuteen tabiin GUI-konfiguraatiolle.
JSON lisätään muiden TAB-tyyppisten Container-objektien rinnalle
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

Käytännön esimerkki modaalin luonnista/käytöstä löytyy [esimerkiksi täältä](https://github.com/Tietoarkisto/metka/blob/master/metka/src/main/webapp/resources/js/modules/custom/buttons/exportDDI.js)