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
						}					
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


## Uuden selection-tyyppisen kentän lisääminen

Selection-kenttä täytyy ensin luoda datakonfiguraation puolelta. Metkan asetukset-sivulla, avaa konfiguraatiotiedostot-välilehti, lataa muokattava konfiguraatiotiedosto ja paina "**Editoi**".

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


