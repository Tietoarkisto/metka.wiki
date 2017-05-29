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