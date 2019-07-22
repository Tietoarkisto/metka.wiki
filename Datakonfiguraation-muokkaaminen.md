# Datakonfiguraation muokkaaminen

Tässä dokumentissa ohjeistetaan datakonfiguraatioiden muokkaus metkan sisäisen konfiguraatioeditorin avulla.

## Sisällysluettelo

1. [Muokkauksen aloittaminen](#muokkauksen-aloittaminen)
2. [Perustiedot](#perustiedot)
  1. [Type *(key.type)*](#type-keytype)
  2. [Version *(key.version)*](#version-keyversion)
  3. [ID-kenttä *(displayType)*](#id-kentt%C3%A4-displaytype)
3. [Valintalistat](#valintalistat)
  1. [Avain *(key)*](#avain-key)
  2. [Tyyppi *(type)*](#tyyppi-type-)
  3. [Vakioarvo *(default)*](#vakioarvo-default)
  4. [Lisää tyhjä valinta *(includeEmpty)*](#lis%C3%A4%C3%A4-tyhj%C3%A4-valinta-includeempty)
  5. [Vapaatekstivalinnat *(freeText)*](#vapaatekstivalinnat-freetext)
  6. [Vapaatekstikenttä *(freeTextKey)*](#vapaatekstikentt%C3%A4-freetextkey)
  7. [Alilistan avain *(subListKey)*](#alilistan-avain-sublistkey)
  8. [Viittaus *(reference)*](#viittaus-reference)
  9. [Valintalistat-Esimerkkejä](#valintalistat-esimerkkej%C3%A4)
    1. [VALUE-tyyppisen valintalistan luonti](#value-tyyppisen-valintalistan-luonti)
    1. [LITERAL-tyyppisen valintalistan luonti](#literal-tyyppisen-valintalistan-luonti)
    3. [SUBLIST-tyyppisen valintalistan luonti](#sublist-tyyppisen-valintalistan-luonti)
    4. [REFERENCE-tyyppisen valintalistan luonti](#reference-tyyppisen-valintalistan-luonti)
    5. [Vapaatekstiarvojen antaminen valintalistalle](#vapaatekstiarvojen-antaminen-valintalistalle)
4. [Viittaukset](#viittaukset)
  1. [Viittausavain *(key)*](#viittausavain-key)
  2. [Viittaustyyppi *(type)*](#viittaustyyppi-type)
  3. [Viittauksen kohde *(target)*](#viittauksen-kohde-target)
  4. [Polku tekstiin *(titlePath)*](#polku-tekstiin-titlepath)
  5. [Polku arvoon *(valuePath)*](#polku-arvoon-valuepath)
  6. [Vain hyväksytyt *(approvedOnly)*](#vain-hyv%C3%A4ksytyt-approvedonly)
  7. [Ohita poistetut *(ignoreRemoved)*](#ohita-poistetut-ignoreremoved)
5. [Kentät](#kent%C3%A4t)
  1. [Avain *(key)*](#avain-key)
  2. [Tyyppi *(type)*](#tyyppi-type)
  3. [Käännettävyys *(translatable)*](#k%C3%A4%C3%A4nnettavyys-translatable)
  4. [Muuttumaton *(immutable)*](#muuttumaton-immutable)
  5. [On alikenttä *(subfield)*](#on-alikentt%C3%A4-subfield)
  6. [Muokattavissa *(editable)*](#muokattavissa-editable)
  7. [Tallennettavissa *(writable)*](#tallennettavissa-writable)
  8. [Indeksoidaan *(indexed)*](#indeksoidaan-indexed)
  9. [Yleiseen hakuun *(generalSearch)*](#yleiseen-hakuun-generalsearch)
  10. [Indeksinimi *(indexName)*](#indeksinimi-indexname)
  11. [Valintalista *(selectionList)*](#valintalista-selectionlist)
  12. [Tarkka haku *(exact)*](#tarkka-haku-exact)
  13. [Viitteen avain *(reference)*](#viitteen-avain-reference)
  14. [Alikentät *(subfields)*](#alikentat-subfields)
  15. [Muuttumaton järjestys *(fixedOrder)*](#muuttumaton-j%C3%A4rjestys-fixedorder)
  16. [Poisto-oikeudet *(removePermissions)*](#poisto-oikeudet-removepermissions)
  17. [Kaksisuuntainen *(bidirectional)*](#kaksisuuntainen-bidirectional)
  18. [Kentät-esimerkkejä](#kent%C3%A4t-esimerkkej%C3%A4)
    1. [Kentän luominen](#kent%C3%A4n-luominen)
    2. [Kentän luominen valintalistan arvolle](#kent%C3%A4n-luominen-valintalistan-arvolle)
    3. [Vapaatekstikentän luominen valintalistan vapaatekstiarvolle](#vapaatekstikent%C3%A4n-luominen-valintalistan-vapaatekstiarvolle)
    4. [Kentän poisto-oikeuksien määrittäminen](#kent%C3%A4n-poisto-oikeuksien-m%C3%A4%C3%A4ritt%C3%A4minen)
6. [Rajoitteet](#rajoitteet)
  1. [Operaatiot](#operaatiot)
  2. [Operaation kohdelista](#operaation-kohdelista)
  3. [Kohteen tyyppi ja sisältö](#kohteen-tyyppi-ja-sis%C3%A4lt%C3%B6)
  4. [Kohdelista](#kohdelista)
  5. [Kohteen tarkistukset](#kohteen-tarkistukset)
  6. [Nimetyt rajoitteet](#nimetyt-rajoitteet)
  7. [Rajoitteet-Esimerkkejä](#rajoitteet-esimerkkej%C3%A4)
    1. [Kentän pakollisuus](#kent%C3%A4n-pakollisuus)
    2. [Esimerkki kentän arvon tarkastamisesta](#esimerkki-kentn%C3%A4arvon-tarkastamisesta)
    3. [Ehdollinen kentän tarkistaminen (1)](#ehdollinen-kent%C3%A4n-tarkistaminen-1)
    4. [Ehdollinen kentän tarkistaminen (2)](#ehdollinen-kent%C3%A4n-tarkistaminen-2)
    5. [Rajoitteiden kohteiden käyttö](#rajoitteiden-kohteiden-käyttö)
7. [Sarjoitukset](#sarjoitukset)
8. [Konfiguraation poistaminen](#konfiguraation-poistaminen)

## Muokkauksen aloittaminen

Muokatakseen datakonfiguraatioita käyttäjällä tulee olla vähintään Data-Admin-tasoinen rooli.
Datakonfiguraatiot löytyvät käyttöliittymästä kohdasta Asetukset, välilehdeltä Konfiguraatiotiedostot. Ladattua datakonfiguraatiota voidaan muokata editorilla tai suoraan tekstikentästä. Datakonfiguraatiot noudattavat JSON-formaattia.

![](./images/datakonfiguraation-muokkaaminen/muokkauksen-aloittaminen-1.png)

*Muokattava konfiguraatio valitaan listasta ja painetaan "Lataa"*

![](./images/datakonfiguraation-muokkaaminen/muokkauksen-aloittaminen-2.png)

*Ladattu konfiguraatio avataan Editoi-painikkeesta*

---

## Perustiedot

![](./images/datakonfiguraation-muokkaaminen/perustiedot-1.png)

*konfiguraatiot-ikkuna, “Perustiedot”-välilehti*

Editoi-painikkeesta avautuu modaali-ikkuna. Perustiedot-välilehdeltä voidaan vaihtaa konfiguraation tyyppi ja versionumero, ja valinnainen revision identifioiva kenttä.

### Type *(key.type)*

Type-kenttä viittaa konfiguraation tyyppiin, jotka ovat Aineisto, Julkaisu, Sarja, Aineistoliite, Muuttujajoukko, Muuttuja, Aineistovirhe ja Mapitus. Uusia konfiguraatiotyyppejä ei voi luoda datakonfiguraatioeditorin avulla.

### Version *(key.version)*

Version-kenttä viittaa editoitavan konfiguraation versionumeroon. Mikäli halutaan  luoda uusi versio konfiguraatiosta, voidaan versionumeroa kasvattaa tässä kentässä.
Konfiguraatioiden versioinnissa kannattaa huomioida, että uusi revisio luodaan käyttäen uusinta konfiguraatioversiota joka revisiotyypille on tehty.

### ID-kenttä *(displayType)*

ID-kenttä merkitsee kentän, jonka arvolla revisio yksilöidään graafisessa käyttöliittymässä.

![](./images/datakonfiguraation-muokkaaminen/perustiedot-2.png)

*Esimerkiksi aineistot yksilöidään käyttöliittymässä Aineistonumeron perusteella (studyId, kuvassa arvo on 'FSD10002')*

---

## Valintalistat

![](./images/datakonfiguraation-muokkaaminen/valintalistat-1.png)

Valintalistat-välilehdellä voi muokata olemassaolevia valintalistoja tai lisätä uusia.

![](./images/datakonfiguraation-muokkaaminen/valintalistat-2.png)

*VALUE-tyyppisen valintalistan muokkausikkuna*

![](./images/datakonfiguraation-muokkaaminen/valintalistat-3.png)

*SUBLIST-tyyppisen valintalistan muokkausikkuna*

Valintalistaa käytetään, kun konfiguraatiolle on tarpeen antaa mahdollisuus hakea valmiiksi määriteltyjä arvoja esimerkiksi pudotuslistaan. Valintalistat sijaitsevat konfiguraation json-muodossa avaimella “selectionLists”.

### Avain *(key)*

Avain-kenttään määritellään yksilöivä arvo, jolla valintalista tallennetaan datakonfiguraatioon. Tällä avaimella valintalistaan voidaan viitata muista kentistä tai konfiguraatioista. JSON-muotoiseen konfiguraatioon avain tallennetaan sekä valintalistan avaimeksi että valintalistan sisäiseen kenttään “key”. Valintalista “yes_no_na” näyttäisi silloin seuraavalta:
```
“selectionLists”: {
  “yes_no_na” : {
    “key” : “yes_no_na”
  }
}
```

### Tyyppi *(type)*
Valintalista hakee tyypistään riippuen arvonsa joko valmiiksi määritellystä listasta (VALUE tai LITERAL), viitatusta lähteestä (REFERENCE) tai alilistasta (SUBLIST).

#### VALUE

VALUE-tyyppinen lista sisältää arvoja, joista jokaisella on tietty lokalisoitu tekstimuotoinen vastine.

#### LITERAL

LITERAL-tyyppinen lista sisältää ainoastaan tekstimuotoisia, ei-lokalisoitavia arvoja.

#### REFERENCE

REFERENCE-tyyppinen lista osoittaa johonkin konfiguraatiossa määritellyistä viittauksista. Osoitettava kenttä voi olla esim. erillisestä JSON-konfiguraatiosta haettava avain.

#### SUBLIST

SUBLIST-tyyppinen lista osoittaa valitun alilistan arvoihin. Ylemmän kuvan SUBLIST-tyyppisen valintalistan alilistaksi on annettu valintalist yes_no_na, jolloin sublist-tyyppinen lista viittaa value-tyypin listan avaimeen. tällöin public_list-listan arvot periytyvät yes_no_na-listasta.

### Vakioarvo *(default)*

Vakioarvo-kenttään voidaan määritellä arvo, jonka kenttä saa oletusarvoisesti uutta revisiota luodessa.

### Lisää tyhjä valinta *(includeEmpty)*

Tyhjä valinta jättää yhden valinnoista tyhjäksi.

### Vapaatekstivalinnat *(freeText)*

Vapaatekstivalinnat-tauluun voidaan määrittää lista arvoja, joille lisätään vapaamuotoinen tarkennuskenttä. Tällaista voidaan käyttää, mikäli esimerkiksi yksi arvoista on “muu, mikä?” , jolloin arvo vaatii lisäselvennyksen.

Tällöin vapaatekstiarvoksi annetaan halutun kentän arvo (esimerkiksi 'Muu, mikä?'-valinnan arvo on 3, jolloin vapaatekstiarvo on 3). Vapaatekstivalintoja voi olla useampia, mutta valittu arvo tallennetaan aina samaan vapaatekstikenttään.

### Vapaatekstikenttä *(freeTextKey)*

Mikäli valintalistalle annetaan vapaatekstivalinta, vapaatekstikenttä-kenttään syötetään sen kentän avain, johon vapaavalintainen teksti tallennetaan. Tällöin viitattu kenttä tulee olla tyyppiä STRING

### Alilistan avain *(subListKey)*

Mikäli valintalista on tyyppiä SUBLIST, alilistan avain määrittää valintalistan josta valintojen arvot haetaan.

### Viittaus *(reference)*

Mikäli valintalista on tyyppiä REFERENCE, alilistan avain määrittää viittauksen josta valintojen arvot haetaan.

### Valintalistat-Esimerkkejä

#### VALUE-tyyppisen valintalistan luonti

![](./images/datakonfiguraation-muokkaaminen/valintalistat-esimerkkeja-1.png)

Valintalistan luonti aloitetaan lataamalla haluttu konfiguraatiotiedosto ja painamalla “Editoi”. Uusi valintalista voidaan luoda listan pohjalta “Lisää”-napista.
Haluttu kenttäavain syötetään kohtaan “Avain”. Esimerkissä käytämme avainta “testilista”. Valitse Tyyppi-kenttään arvo VALUE.

Mikäli halutaan mahdollistaa tyhjän valinnan, valitse “Lisää tyhjä valinta”.
Valintalistan arvot syötetään listaan “Arvot” painamalla “Lisää”. Tämä avaa modaali-ikkunan.

![](./images/datakonfiguraation-muokkaaminen/valintalistat-esimerkkeja-2.png)

Modaali-ikkunassa voidaan lisätä arvolle kielistetyt vastineet.

Kun arvot on syötetty, voidaan valintalistalle merkitä myös vakioarvo. Tällä viitataan suoraan numeeriseen arvoon.

Vapaatekstivalintojen lisääminen on selitetty tarkemmin esimerkissä "Vapaatekstiarvojen antaminen valintalistalle".

![](./images/datakonfiguraation-muokkaaminen/valintalistat-esimerkkeja-11.png)

*(lopullinen valintalista)*

#### Literal-tyyppisen valintalistan luonti

![](./images/datakonfiguraation-muokkaaminen/valintalistat-esimerkkeja-6.png)

LITERAL-tyyppisen kentän luominen vastaa VALUE-tyyppisen kentän luomista, mutta LITERAL-tyyppi ei tue kenttien lokalisointia tai vapaatekstiarvoja. Tällöin “Arvot”-modaalissa syötetään suoraan tekstimuotoinen arvo, ja lokalisaatiokentät jätetään tyhjäksi.

LITERAL-listalle voi antaa vakioarvon ja vapaatekstivalinnan samoin kuin VALUE-tyyppiselle listalle.



### SUBLIST-tyyppisen valintalistan luonti

SUBLIST-valintalistan luominen vastaa VALUE-kentän luomista, muutamilla poikkeuksilla.


![](./images/datakonfiguraation-muokkaaminen/valintalistat-esimerkkeja-8.png)

Tyyppi-kenttään valitaan arvo SUBLIST. SUBLIST-tyyppiselle kentälle ei syötetä omia arvoja, vaan valitaan kohtaan “Alilistan avain” toinen valintalista.  On huomioitava, että alilista on luotava ennen kuin sen voi valita listasta. Tässä käytämme aiemmassa esimerkissä "VALUE-tyyppisen valintalistan luonti" luotua “testilista”-valintalistaa.

SUBLIST-listalle voi antaa vakioarvon ja vapaatekstivalinnan samoin kuin VALUE-tyyppiselle listalle.


### REFERENCE-tyyppisen valintalistan luonti

Tässä esimerkissä käydään läpi REFERENCE-tyyppisen valintalistan lisääminen aineistolle siten, että referenssi viittaa julkaisuihin. Tällöin mahdollistetaan haluttuun julkaisuun viittaaminen aineistolle.

On huomioitava, että viittauskenttään valittava avain on luotava ennen kuin sen voi valita listasta. Tässä tapauksessa viittauskenttä on nimeltään “esimerkki_julkaisu_ref” joka on tyypiltään REVISIONABLE ja osoittaa PUBLICATION-revision publicationid-kenttään.

![](./images/datakonfiguraation-muokkaaminen/valintalistat-esimerkkeja-10.png)

Aloita samaan tapaan kuin VALUE-kentän luonnissa, ladaten konfiguraatiotiedosto ja avaamalla se editorissa.
 Syötä valintalistallesi haluamasi kenttäavain kohtaan “Avain”. Esimerkissä käytämme avainta “esimerkki_julkaisu_lista”. Valitse Tyyppi-kenttään arvo REFERENCE. Mikäli haluat mahdollistaa tyhjän valinnan, valitse “Lisää tyhjä valinta”.

Viittaus-kenttään valitaan halutun viittauksen avain.

Uuden kentän lisääminen on selitetty tarkemmin kohdassa “Kentät”.

![](./images/datakonfiguraation-muokkaaminen/valintalistat-esimerkkeja-9.png)

REFERENCE-listalle voi antaa vakioarvon ja vapaatekstivalinnan samoin kuin VALUE-tyyppiselle listalle.


### Vapaatekstiarvojen antaminen valintalistalle


Tämä esimerkki pohjaa esimerkissä "VALUE-tyyppisen valintalistan luonti" luotuun valintalistaan.

Vapaatekstiarvojen tallennukseen tarvitaan uniikki vapaatekstikenttä, jonka luominen on selitetty kohdassa
[Vapaatekstikentän luominen valintalistan vapaatekstiarvolle](#vapaatekstikent%C3%A4n-luominen-valintalistan-vapaatekstiarvolle)

Kun halutut arvot on lisätty, voi vapaatekstivalinnat-kenttään lisätä halutut arvot, jolle lisätään tekstimuotoinen tarkennuskenttä “Vapaatekstivalinnat”-kohdan “Lisää”-napista.

![](./images/datakonfiguraation-muokkaaminen/valintalistat-esimerkkeja-3.png)

Konfiguraatioon avautuu uusi modaali-ikkuna:

![](./images/datakonfiguraation-muokkaaminen/valintalistat-esimerkkeja-4.png)

“Vapaatekstiarvo”-kenttään syötetään haluttu arvo, joille vapaatekstiarvo halutaan mahdollistaa. Tässä tapauksessa haluamme antaa vapaamuotoisen tekstin arvolle 3, jonka jälkeen painetaan “Lisää”. Huomioi, että mikäli vapaatekstiarvoja halutaan määrittää useampia, tulee ne lisätä listaan erillisinä elementteinä (ei siis esim. pilkuilla erotettuna).

![](./images/datakonfiguraation-muokkaaminen/valintalistat-esimerkkeja-5.png)

Kun vapaatekstiarvo tai -arvot on lisätty, tulee vapaateksiarvon tallennukseen valita uniikki kenttä. On huomioitava, että kenttä on luotava konfiguraatioon ennen kuin sen voi valita listasta. Tässä vaiheessa kenttä “testilista_text” on jo tehty, ja se on valittu vapaatekstikentäksi.

## Viittaukset

![](./images/datakonfiguraation-muokkaaminen/viittaukset-1.png)

*Viittaukset-välilehti*

Viittauksia käytetään kun halutaan tallentaa tietoa viitaten revisioon itseensä, toiseen revisioon tai revisionableen, tai ulkoiseen JSON-tiedostoon.


![](./images/datakonfiguraation-muokkaaminen/viittaukset-2.png)

*Revisionable-tyyppisen viittauksen muokkausikkuna*

REVISIONABLE-ja REVISION-tyyppisten viittausten muokattavat kentät ovat samat: Viittausavain on kyseisen viittausobjektin identifioiva nimi, viittaustyyppi on yksi alla määritellyistä viittaustyypeistä, viittauksen kohteeseen määritellään, minkä tyyppiseen konfiguraatioon viitataan (STUDY,SERIES tai vastaava). Polku tekstiin on viitattasta entiteetistä haluttu kentän nimi. Mikäli 'vain hyväksytyt'-valinta on tehty, hakee järjestelmä viittaukset vain hyväksytyille entiteeteille, ja mikäli 'ohita poistetut' on valittu, järjestelmä jättää poistetuksi merkityt entiteetit huomiotta viittausten hakemisessa.
DEPENDENCY- ja JSON-tyyppisten viittausten muokattavat kentät ovat muutoin samat kuin REVISIONABLE-tai REVISION-viittausten, ilman valintoja hyväksytyille tai poistetuille.

![](./images/datakonfiguraation-muokkaaminen/broken-reference.png)

Mikäli Metka kohtaa (esimerkiksi datakonfiguraatioon tehtyjen muutosten seurauksena) rikki menneitä viitteitä, tämä ilmoittaa asiasta modaalidialogilla, josta käy ilmi esim. mahdollinen puuttuva viittausavain, mikäli kenttä on poistettu viitatun revisionablen datakonfiguraatiosta, tai sen kenttäavainta on muutettu.

### Viittausavain *(key)*

Viittausavain on uniikki avain, jolla viittausobjekti haetaan muihin objekteihin.


### Viittaustyyppi *(type)*

Viittaustyyppi merkitsee, minkälaiseen objektiin halutaan viitata.

#### REVISIONABLE

REVISIONABLE -viittaustyyppi osoittaa revisionable-entiteettiin eli versioitavaan objektiin riippumatta sen versioista. Kun järjestelmä hakee viittauksen REVISIONABLE-viittaukselle, se hakee viimeisimmän revision (ottaen huomioon viittaukselle annetut "vain hyväksytyt"- ja "ohita poistetut"-arvot), ja käsittelee sitä sen jälkeen REVISION -tyyppisenä viittauksena.

#### REVISION

REVISION-viittaustyyppi osoittaa revisionable-entiteetin tiettyyn revisioon.

#### JSON

JSON-viittaustyyppi osoittaa johonkin erikseen määritellyistä json-tiedostoista, joita voidaan lisätä kohdasta asetukset – konfiguraatio – json.

#### DEPENDENCY

DEPENDENCY-viittaustyyppi osoittaa johonkin konfiguraation kentistä.

### Viittauksen kohde *(target)*
Viittauksen kohde-kenttään valitaan kontekstista riippuen kohde, josta viittaus haetaan.

#### Viittauksen kohde REVISIONABLE- ja REVISION-viittaustyypeillä

Kun käytetään REVISIONABLE-tai REVISION-viittaustyyppiä, osoitetaan viittauksen kohde tiettyyn revisiotyyppiin.

#### Viittauksen kohde JSON- viittaustyypillä

Kun käytetään JSON-viittaustyyppiä, osoitetaan viittauksen kohde haluttuun JSON-tiedostoon.

#### Viittauksen kohde DEPENDENCY- viittaustyypillä

Kun käytetään DEPENDENCY-viittaustyyppiä, osoitetaan viittauksen kohde haluttuun saman konfiguraation kenttään.

### Polku tekstiin *(titlePath)*

TitlePath-kenttään syötetään polku, jonka arvon REVISIONABLE- tai REVISION-tyyppinen viittaus hakee. JSON-ja DEPENDENCY-tyyppisellä viittauksella tämä arvo on null.

### Polku arvoon *(valuePath)*

Mikäli viittaus on JSON-tai DEPENDENCY-tyyppinen, pitää viitatulta objektilta hakea aina arvo tietystä polusta. Haluttu polku syötetään valuePath-kenttään.

### Vain hyväksytyt *(approvedOnly)*

Vain hyväksytyt-kenttä on käytössä REVISIONABLE- ja REVISION-viittauksille. Mikäli "vain hyväksytyt" on valittu REVISIONABLE-viittaukselle, haetaan viimeisin hyväksytty revisio. Mikäli ei, viittaukseen haetaan viimeisin revisio.


### Ohita poistetut *(ignoreRemoved)*

Ohita poistetut-kenttä on käytössä REVISIONABLE- ja REVISION-viittauksille. Mikäli "ohita poistetut" on valittu REVISIONABLE-viittaukselle, järjestelmä ei hae viittauksia loogisesti poistetuista revisionableista.


## Kentät

### Avain *(key)*

Kenttäavain on kentän yksilöivä merkkijono konfiguraatiossa.

### Tyyppi *(type)*

Kentän tyyppi tarkoittaa kentän tietotyyppiä. Perustietotyypit ovat seuraavat:

| Tyyppi | Selite |
| :---   | :---   |
|STRING| merkkijono|
|INTEGER|kokonaisluku|
|REAL|liukuluku|
|BOOLEAN|totuusarvo|
|DATE|päivämäärä <sub>(ISO 8601. VVVV-KK-PPTHH)</sub>|
|DATETIME|päivämäärä ja aika <sub>(ISO 6801,VVVV-KK-PPTHH:MM:SS.SSS)</sub>|
|TIME|aika <sub>(HH:MM:SS.SSS)</sub>|
|RICHTEXT|muotoiltu teksti|

Erikoistyypit tietotyypeille ovat

| Tyyppi | Selite |
| :---   | :---   |
|REFERENCE| kenttä osoittaa viittaukseen.|
|CONTAINER|kenttä sisältää yhden tai useamman alikentän.|
|REFERENCECONTAINER|kenttä sisältää yhden tai useamman alikentän viittauksista|
|SELECTION|kentän arvo on valittavissa valintalistasta|

### Käännettävyys *(translatable)*

 Kenttä on kielistetty eli sille on mahdollista antaa eri arvo erikielisillä revisioilla. Oletusarvo tosi.

### Muuttumaton *(immutable)*

Kentän arvoa ei voida muuttaa tai tyhjentää ensimmäisen hyväksytyn revision jälkeen. Oletusarvo epätosi.

### On alikenttä *(subfield)*

Kenttä on CONTAINER- tai REFERENCECONTAINER-tyyppisen kentän sisältönä. Alikentäksi merkattu kenttä ei voi olla itsenäinen kenttä. Oletusarvo epätosi.

### Muokattavissa *(editable)*

Kenttä on käyttäjän muokattavissa. Oletusarvo tosi.

### Tallennettavissa *(writable)*

Kenttä tallennetaan kyseisen revision revisiodataan. Oletusarvo tosi.

### Indeksoidaan *(indexed)*

Kentän arvo indeksoidaan ja on haettavissa. Oletusarvo tosi.

### Yleiseen hakuun *(generalSearch)*

Kentän arvo voidaan hakea eksperttihaussa hakuavaimella "general". Oletusarvo epätosi.

### Indeksinimi *(indexName)*

Nimi jolla kentän arvo indeksoidaan. Mikäli tyhjä, arvo indeksoidaan kentän avaimella. Oletusarvo null.

### Valintalista *(selectionList)*

Käytössä vain SELECTION-tyyppisellä kentällä. Merkitsee, mistä revisiodataan määriteltyyn tai referenssinä haetusta valintalistasta kentän arvoja on mahdollista valita. Oletusarvoisesti tyhjä.

### Tarkka haku *(exact)*

Käytössä vain STRING- ja RICHTEXT-tyyppisillä kentillä. Kentän arvo löytyy hausta vain tarkalla arvolla, ts. sitä ei analysoida. Oletusarvo tosi.

### Viitteen avain *(reference)*

Käytössä vain REFERENCE ja REFERENCECONTAINER-tyyppisillä kentillä.
Revisiossa määritelty referenssi-kenttä, johon tämä kenttä linkittyy. Oletusarvoisesti tyhjä.

### Alikentät *(subfields)*

Käytössä vain CONTAINER - ja REFERENCECONTAINER-tyyppisillä kentillä.
sisältää kentän alikentät. Alikenttien konfiguraatiossa “On alikenttä” pitää olla valittuna näkyäkseen valittavien alikenttienpudotuslistassa. Oletusarvoisesti tyhjä.

### Muuttumaton järjestys *(fixedOrder)*

Käytössä vain CONTAINER - ja REFERENCECONTAINER-tyyppisillä kentillä.
Mikäli arvo on tosi, rivejä ei voida järjestellä. Oletusarvo tosi.

### Poisto-oikeudet *(removePermissions)*


Käytössä vain CONTAINER - ja REFERENCECONTAINER-tyyppisillä kentillä.

Listaa oikeudet, jotka käyttäjällä tulee olla poistaakseen rivejä kentästä. Oikeudet on lueteltu dokumentissa "käyttäjien oikeudet". On huomioitava, että removePermissions-listaan oikeudet määritellään camelCase-muodossa eli CAN_REMOVE_STUDY_VERSIONS kirjoitetaan muotoon canRemoveStudyVersions.

Mikäli poisto-oikeuksia muutetaan datakonfiguraatiosta, muutokset tulevat voimaan olemassaoleviin revisioihin.

### Kaksisuuntainen *(bidirectional)*

Käytössä vain REFERENCECONTAINER-tyyppisellä kentällä.
Merkkijono joka linkittää referenssisäiliön toiseen siten, että muutokset referenssisäiliön riveihin tehdään myös valittuun referenssisäiliöön.

## Kentät-Esimerkkejä

#### Kentän luominen

Tässä esimerkissä havainnollistetaan kentän luominen konfiguraatiolle.

Esimerkissä luodaan kielistetty CONTAINER-tyyppinen kenttä, jolle luodaan alikenttänä muotoiltu tekstikenttä (RICHTEXT) ja numeerinen alikenttä (INTEGER).

Jotta voidaan luoda CONTAINER-tyyppinen kenttä, tulee sille ensin luoda alikentät.

Ensin valitaan ladatun konfiguraation "Kentät"-välilehti ja painetaan alhaalta "lisää"-painiketta. Avautuu modaali-ikkuna, jossa seuraavanlainen näkymä:

![](./images/datakonfiguraation-muokkaaminen/kentat-esimerkkeja-1.png)

Lisätään "Kenttäavain"-kohtaan ensimmäisen alikentän haluttu nimi, esimerkissä "alikentta_richtext".
Kenttätyypiksi valitaan RICHTEXT, asetetaan kenttä käännettäväksi, merkitään että kenttä on alikenttä (koska se tulee emokentän alle), samoin kentän tulee olla muokattavissa, tallennettavissa ja haettavissa (indeksoidaan), ja painetaan ok.

![](./images/datakonfiguraation-muokkaaminen/kentat-esimerkkeja-2.png)

Tämän jälkeen luodaan numeerinen alikenttä, jolle valitaan samat arvot lukuunottamatta kenttäavainta, jonka arvoksi syötetään "alikentta_integer" ja kenttätyypiksi valitaan INTEGER.

![](./images/datakonfiguraation-muokkaaminen/kentat-esimerkkeja-3.png)

Tämän jälkeen voidaan luoda emokenttä.

Emokenttä lisätään asmaan tapaan painamalla "lisää"-painiketta.
Kenttäavaimeksi syötetään "emokentta" ja kenttätyypiksi CONTAINER.

Emokentälle tulee myös valita valinnat "käännettävyys", "muokattavissa" ja "tallennettavissa" ja mikäli sitä halutaan hakea, "indeksoidaan".

![](./images/datakonfiguraation-muokkaaminen/kentat-esimerkkeja-4.png)


#### Kentän luominen valintalistan arvolle

Valintalistan luonnin jälkeen voidaan luoda kenttä (tässä esimerkissä testilista-valintalistalle luodaan kenttä nimeltä testilista_kenttä), johon valintalistan valittu arvo tallentuu. Tällöin valitaan konfiguraation kentät-välilehti, ja lisätään uusi kenttä. Kentälle valitaan tyypiksi SELECTION, ja Valintalista-kohtaan valitaan pudotusvalikosta luotu lista “testilista”.

![](./images/datakonfiguraation-muokkaaminen/valintalistat-esimerkkeja-7.png)

Huomioita:

Käännettävyys- kenttä vaikuttaa arvojen valintaan siten, että käännettävä kenttä voi saada eri arvot eri kielistyksille. Ei-käännettävä kenttä saa vain yhden arvon, joka näkyy oletuskielellä (suomi).


#### Vapaatekstikentän luominen valintalistan vapaatekstiarvoille

Mikäli valintalistalle halutaan määritellä vapaatekstikenttä (kuten esimerkissä Valintalistan vapaatekstiarvon luonti), tulee vapaatekstikentälle luoda oma uniikki kenttä. Kentälle annetaan haluttu kenttäavain (esimerkissä "testilista_text"), jolle valitaan kenttätyypiksi STRING. Mikäli valintalista on käännettävissä, tulee vapaatekstikenttäkin valita käännettäväksi. Vapaatekstikentälle annetaan myös valinnat "muokattavissa" ja halutut indeksointiarvot:

![](./images/datakonfiguraation-muokkaaminen/kentat-esimerkkeja-5.png)

Tämän jälkeen kenttä voidaan lisätä alkuperäiseen "testilista" -valintalistaan vapaatekstikentäksi:

![](./images/datakonfiguraation-muokkaaminen/valintalistat-esimerkkeja-5.png)


#### Kentän poisto-oikeuksien määrittäminen

Tämä esimerkki pohjaa "emokentta"-kenttään joka luotiin esimerkissä "Kentän luominen".

Poisto-oikeuksilla tarkoitetaan käyttäjältä tarkistettavaa lupaa, joka vaaditaan että käyttäjä voi poistaa rivejä CONTAINER- tai REFERENCECONTAINER -tyyppiseltä kentältä.

Valitaan ensin haluttu kenttä, jolle poisto-oikeudet halutaan lisätä (esimerkissä "emokentta")

![](./images/datakonfiguraation-muokkaaminen/kentat-esimerkkeja-4.png)

Poisto-oikeudet -listaan lisätään elementti "lisää"-painikkeesta, jolloin avautuu modaali-ikkuna. Tähän ikkunaan lisätään haluttu poisto-oikeus (huom. kohdan [poisto-oikeudet](#poisto-oikeudet) huomiot). Tässä tapauksessa kentälle vaaditaan esimerkkinä poisto-oikeus "HAS_MINIMUM_PERMISSION".

![](./images/datakonfiguraation-muokkaaminen/kentat-esimerkkeja-6.png)

Tämän jälkeen uudet poisto-oikeudet näkyvät listassa:
![](./images/datakonfiguraation-muokkaaminen/kentat-esimerkkeja-7.png)

Huomioi että poisto-oikeuksia voi määrittää useampia.

## Rajoitteet

![](./images/datakonfiguraation-muokkaaminen/rajoitteet-1.png)


Rajoitteita voidaan määritellä revisiolle suoritettaville operaatioille. Rajoitteiden tarkistukset tapahtuvat ennen sarjoituksia ja operaation lopullista suorittamista.

### Operaatiot:

Rajoitteiden operaatioihin voidaan valita operaatiot, joiden rajoitteita halutaan määrittää.
Arvot operaatiotyypeille ovat seuraavat:

|Enumeraatio|selite|
|:--|:--|
|APPROVE| Hyväksyntä|
|CREATE| Uuden revisionablen luonti|
|EDIT| Uuden luonnoksen luonti revisiosta|
|SAVE| Revision tallennus|
|REMOVE| Mikä tahansa poisto-operaatio (REMOVE_LOGICAL, REMOVE_DRAFT, REMOVE_REVISIONABLE)|
|REMOVE_LOGICAL| Revisionablen looginen poisto; koskee hyväksyttyjen revisionablejen merkitsemistä poistetuksi.|
|REMOVE_DRAFT| Revision luonnoksen poisto|
|REMOVE_REVISIONABLE| Revisionablen täysi poisto tietokannasta: tapahtuu kun luonnostilassa oleva kertaakaan hyväksymätön revisio poistetaan.|
|RESTORE| Revision palautus|
|CLAIM| Revision haltuunotto; tapahtuu aina kun revision käsittelijää muutetaan|
|RELEASE| Revision vapatus; tapahtuu aina kun käsittelijä lopettaa muokkauksen|


#### Operaation kohdelista

Kun operaatio on valittu muokattavaksi, näkyviin tulee modaali-ikkuna. Haluttu operaatio kohdasta "Operaation tyyppi".
Käsiteltävälle operaatiolle voidaan valita kohteita kohdelistaan. Tällöin operaation tapahtuessa kaikkien kohdelistan kohteille määritellyt rajoitukset tarkistetaan.

![](./images/datakonfiguraation-muokkaaminen/rajoitteet-2.png)

*Operaation kohdelista*

Uusi kohde voidaan lisätä "Lisää"-painikkeesta, tai aikaisempia voidaan muokata klikkaamalla riviä. Tällöin avautuu uusi modaali-ikkuna.

![](./images/datakonfiguraation-muokkaaminen/rajoitteet-3.png)

*Operaation kohteen muokkausikkuna*

##### Kohteen tyyppi ja sisältö

Operaation kohteelle valitaan tyyppi, joka määrittelee minkälainen tarkistus suoritetaan. Kohteen sisältö-kenttä määrittelee tarkistuksesta riippuen sen, mitä tarkistetaan.
Valittavien kohteiden tyypit ja niille annettavat sisällöt ovat seuraavat:

|Enumeraatio|selite|sisältö|
|:--|:--|:--|
|FIELD|Tarkistus tehdään revision kenttää vasten| Tarkistettavan kentän nimi |
|VALUE|Tarkistus tehdään revision kentän arvoa vasten|Arvo jota vasten tarkistus tehdään. Tarkistuksen tyyppi tulee määritellä VALUE-tyyppisen kentän emokentässä. Esimerkki tästä kohdassa [Esimerkki kentän arvon tarkastamisesta](#esimerkki-kentan-arvon-rajoittamisesta) |
|NAMED|Tarkistus tehdään nimettyä rajoitetta vasten|Nimetyn rajoitteen nimi.|
|LANGUAGE|Tarkistus tehdään tiettyä revision kieltä vasten|Kielistysarvo, esimerkiksi "en"|
|QUERY|Eksperttihaun mukainen hakulauseke. Tarkistus tehdään kaikille kohteille jotka löytyvät kyseisellä haulla. Mikäli halutaan hakea revisioon liittyviä kohteita, voidaan kyseisen revisioitavan objektin id:hen viitata parametrilla {id}, ja revisioavaimeen (id-versionumero) viitata parametrilla {key}.  |Haluttu hakulauseke|
|PARENT| Mikäli kenttä on alikenttä (subfield = true), tehdään tarkistus revision kentälle, jonka sisällä valittu kenttä on. |Ei sisältöä, koska tarkistukset ohjataan emokentälle.|
|CHILDREN| Mikäli kentällä on alikenttiä, tehdään tarkistus valitun kentän alikentille.| Ei sisältöä, koska tarkistukset ohjataan kohdelistan alikentille. |


#### Kohdelista

Mikäli kentän alikentille tehdään tarkastuksia, listataan ne tähän listaan samoin kuin operaation kohdelistalle.

#### Kohteen tarkistukset

![](./images/datakonfiguraation-muokkaaminen/rajoitteet-4.png)

Kohteen tarkistukset-listaan lisätään kohteelle halutut tarkistukset. Tarkistustyypit ovat:

|Tyyppi|selite|
|:--|:--|
|NOT_EMPTY| kohde ei saa olla tyhjä|
|IS_EMPTY| kohteen tulee olla tyhjä|
|EQUALS| kohteen arvo tulee olla sama kuin “vaatimuksen kohteen sisältö”-kohtaan merkattu arvo.|
|NOT_EQUALS| kohteen arvo ei tule olla sama kuin “vaatimuksen kohteen sisältö”-kohtaan merkattu arvo.|
|UNIQUE| kohteen arvo tulee olla uniikki, kielistetyille arvoille tarkistukset tehdään erikseen.|
|FREE_TEXT| tarkistaa SELECTION-listan vapaatekstikentän olevan valittuna.|
|REGEX| kohteen arvon tulee vastata “vaatimuksen kohteen sisältö”-kohtaan annettua säännöllistä lauseketta.|
|INCREASING| kohteen (voi olla ainoastaan tyyppiä FIELD) arvon (jos numeerinen) tulee kasvaa revisioiden välillä - se ei koskaan voi laskea.|
|DECREASING| kohteen (voi olla ainoastaan tyyppiä FIELD) arvon (jos numeerinen) tulee laskea revisioiden välillä - se ei koskaan voi kasvaa.|

### Nimetyt rajoitteet

Nimetyt rajoitteet ovat rajoitteissa ja sarjoituksissa käytettäviä erikoiskenttiä, joihin voidaan viitata toisista rajoitteista ja sarjoituksista. Niiden toiminto ja sisältö on sama kuin rajoitteiden, ainoana erona se että operaatiotyypin sijaan rajoite nimetään yksilöivällä nimellä.

### Rajoitteet-Esimerkkejä

#### Kentän pakollisuus

Tämä esimerkki pätee tilanteeseen, jossa halutaan tarkistaa että kenttä (tekstikenttä, numeerinen kenttä tai valintalistan arvon saava kenttä) ei ole tyhjä.

Esimerkissä tilanne havainnollistetaan luomalla rajoite, jolla pakotetaan kenttä "myfield" pakolliseksi ennen hyväksyntää. Ennen rajoitteen luomista pitää "myfield"-kenttä lisätä konfiguraation "Kentät" -välilehdeltä ja antaa sille kenttätyyppi sekä halutut atribuutit.

Rajoite luodaan seuraavaan tapaan:

Luodaan ensin Rajoitteet-listaan uusi operaatio APPROVE "lisää"-painikkeesta tai klikkaamalla olemassaolevaa APPROVE-operaatiota.

![](./images/datakonfiguraation-muokkaaminen/rajoitteet-1.png)

Tämän jälkeen lisätään uusi elementti kohdelistaan. Tämä tehdään painamalla kohdelistan painiketta "lisää", ja määritellään "Kohteen tyyppi"-kenttään FIELD, ja "Kohteen sisältö"-kenttään tarkistettavan kentän avain eli "myfield".

![](./images/datakonfiguraation-muokkaaminen/rajoitteet-esimerkkeja-1.png)

Kohteen tarkistukset-kohtaan lisätään tämän jälkeen uusi elementti "lisää"-painikkeesta. "Vaatimuksen tyyppi"-kenttään valitaan NOT_EMPTY, "Vaatimuksen kohteen tyyppi"-kenttään valitaan FIELD.

![](./images/datakonfiguraation-muokkaaminen/rajoitteet-esimerkkeja-2.png)

Tämän jälkeen revisiota ei voida hyväksyä ennen kuin kenttään "myfield" on syötetty arvo.

#### Esimerkki kentän arvon tarkastamisesta

Tämä esimerkki pätee tilanteeseen, jossa halutaan tarkistaa mikäli kenttä sisältää tietyn arvon tai vastaa tiettyä muotoa (esimerkiksi tiettyä valintalistan arvoa, tai että tekstikentän syöte on pätevä versionumero).

Esimerkissä tilanne havainnollistetaan luomalla rajoite, jolla pakotetaan kentän "myfield" arvo sisältämään vain numeerisia arvoja revision hyväksyntävaiheessa. Ennen rajoitteen luomista pitää "myfield"-kenttä lisätä konfiguraation "Kentät" -välilehdeltä ja antaa sille kenttätyyppi sekä halutut atribuutit.

Luodaan ensin Rajoitteet-listaan uusi operaatio APPROVE "lisää"-painikkeesta tai klikkaamalla olemassaolevaa APPROVE-operaatiota.

![](./images/datakonfiguraation-muokkaaminen/rajoitteet-1.png)

Tämän jälkeen lisätään uusi elementti kohdelistaan. Tämä tehdään painamalla kohdelistan painiketta "lisää", ja määritellään "Kohteen tyyppi"-kenttään FIELD, ja "Kohteen sisältö"-kenttään tarkistettavan kentän avain eli "myfield".

![](./images/datakonfiguraation-muokkaaminen/rajoitteet-esimerkkeja-1.png)

Kohteen tarkistukset-kohtaan lisätään tämän jälkeen uusi elementti "lisää"-painikkeesta. "Vaatimuksen tyyppi"-kenttään valitaan REGEX, "Vaatimuksen kohteen tyyppi"-kenttään valitaan VALUE ja "Vaatimuksen kohteen sisältö"-kenttään säännöllinen lauseke "^(\d)+$" (vain yksi tai useampi numero).

![](./images/datakonfiguraation-muokkaaminen/rajoitteet-esimerkkeja-3.png)

Tämän jälkeen revisiota ei voida hyväksyä ennen kuin kentässä "myfield" on numeerinen arvo.

#### Ehdollinen kentän tarkistaminen (1)

Tämä esimerkki pätee tilanteeseen, jossa halutaan että tietty kentän arvo aiheuttaa tarkistuksia muille kentille. Tällöin kentän tarkistukselle määritetään omat rajoitteet.

Esimerkki havainnollistaa tilanteen siten, että vaaditaan revisiota hyväksyessä arvo kahdesta kentästä kumpaan tahansa ("kentta1" ja "kentta2"). Tämä tapahtuu käytännössä siten, että tarkistetaan onko "kentta2" -kenttä tyhjä, ja mikäli on, ei "kentta1" saa olla tyhjä. Samoin tehdään rajoite jossa tarkistetaan onko "kentta1" -kenttä tyhjä, ja mikäli on, ei "kenttä2" saa olla tyhjä.

Ennen rajoitteen luomista pitää kentät "kentta1" ja "kentta2" lisätä konfiguraation "Kentät" -välilehdeltä ja antaa niille kenttätyyppi sekä halutut atribuutit.

Ensin tehdään rajoite jonka mukaan "kentta1" ei saa olla tyhjä mikäli "kentta2" on tyhjä.

Luodaan ensin Rajoitteet-listaan uusi operaatio APPROVE "lisää"-painikkeesta tai klikkaamalla olemassaolevaa APPROVE-operaatiota.

![](./images/datakonfiguraation-muokkaaminen/rajoitteet-1.png)

Tämän jälkeen lisätään uusi elementti kohdelistaan. Tämä tehdään painamalla kohdelistan painiketta "lisää", ja määritellään "Kohteen tyyppi"-kenttään FIELD, ja "Kohteen sisältö"-kenttään tarkistettavan kentän avain eli "kentta1".

![](./images/datakonfiguraation-muokkaaminen/rajoitteet-esimerkkeja-4.png)

Lisätään "kentta1":lle "kohteen tarkistukset"-kohtaan uusi elementti. Valitaan "Vaatimuksen tyyppi"-kohtaan NOT_EMPTY ja "Vaatimuksen kohteen tyyppi"-kenttään FIELD, jolloin tarkistetaan ettei kenttä ole tyhjä.

![](./images/datakonfiguraation-muokkaaminen/rajoitteet-esimerkkeja-6.png)

Lisätään kohtaan "Vaatimusta rajoittavat kohteet" uusi elementti. Kohteen tyypiksi valitaan FIELD ja kohteen sisällöksi "kentta2", jolloin valitaan "kentta2":n tarkistukset rajoittamaan "kentta1":n tarkistuksen tapahtumista. Tälle rajoitteelle lisätään uusi tarkistus, jonka kohtaan "Vaatimuksen tyyppi" valitaan IS_EMPTY ja "Vaatimuksen kohteen tyyppi"-kohtaan FIELD. Tällöin alkuperäinen "kentta1":n tarkistus suoritetaan vain silloin kun "kentta2" on tyhjä.

![](./images/datakonfiguraation-muokkaaminen/rajoitteet-esimerkkeja-7.png)

Tämän jälkeen voidaan tehdä rajoite jonka mukaan "kentta2" ei saa olla tyhjä mikäli "kentta1" on tyhjä. Käytännössä tämä tarkoittaa sitä että sama toistetaan "kentta2":lle, ainoana muutoksena se, että operaation kohdelistaan valitaan "Kohteen sisältö"-kohtaan "kentta2" ja tämän vaatimusta rajoittavien kohteiden "Kohteen sisältö"-kohtaan valitaan "kentta1" (eli kenttäarvot vaihdetaan toisin päin).

Tämän jälkeen revision hyväksyminen sallitaan vain mikäli toinen kentistä ei ole tyhjä.

#### Ehdollinen kentän tarkistaminen (2)

Tämä on lisäesimerkki joka pätee tilanteeseen, jossa halutaan että kahdesta valitusta kentästä vain toisessa saa olla arvo.

Esimerkki havainnollistaa tilanteen siten, että vaaditaan revisiota hyväksyessä arvo jompaan kumpaan kenttään ("kentta1" ja "kentta2").
Tämä esimerkki on jatkoa esimerkille "Ehdollinen kentän tarkistaminen (1)", ja olettaa alkutilanteen alkavan esimerkin lopusta jolloin ollaan luotu ensimmäiset rajoitteet kentille "kentta1" ja "kentta2".

Tämän jälkeen luodaan uusi rajoite kentälle "kentta1", jossa tarkistetaan että kenttä "kentta1" on tyhjä mikäli kentässä "kentta2" on arvo.

Valitaan APPROVE-operaation kohdelistasta "kentta1", jossa valmiina tarkistus NOT_EMPTY.

![](./images/datakonfiguraation-muokkaaminen/rajoitteet-esimerkkeja-8.png)

Lisätään uusi elementti "kohteen tarkistukset"-kohtaan. Valitaan "Vaatimuksen tyyppi"-kohtaan IS_EMPTY ja "Vaatimuksen kohteen tyyppi"-kohtaan FIELD.

![](./images/datakonfiguraation-muokkaaminen/rajoitteet-esimerkkeja-9.png)

Tämän jälkeen luodaan uusi elementti kohtaan "Vaatimusta rajoittavat kohteet", jonka kohtaan "Kohteen tyyppi" valitaan FIELD, "Kohteen sisältö"-kohtaan "kentta2".

![](./images/datakonfiguraation-muokkaaminen/rajoitteet-esimerkkeja-10.png)

Lisätään uusi elementti "Kohteen tarkistukset"-kohtaan. Valitaan "Vaatimuksen tyyppi"-kohtaan NOT_EMPTY ja "Vaatimuksen kohteen tyyppi-kohtaan FIELD.

![](./images/datakonfiguraation-muokkaaminen/rajoitteet-esimerkkeja-11.png)

Tämän jälkeen kentällä "kentta1" tulisi olla kaksi tarkistusta, sekä alunperin luotu NOT_EMPTY että tässä esimerkissä luotu IS_EMPTY:

![](./images/datakonfiguraation-muokkaaminen/rajoitteet-esimerkkeja-12.png)

Tämän jälkeen voidaan tehdä rajoite jonka mukaan "kentta2" pitää olla tyhjä, mikäli "kentta1" ei ole tyhjä. Käytännössä tämä tarkoittaa sitä että sama toistetaan "kentta2":lle, ainoana muutoksena se, että operaation kohdelistaan valitaan "Kohteen sisältö"-kohtaan "kentta2" ja tämän vaatimusta rajoittavien kohteiden "Kohteen sisältö"-kohtaan valitaan "kentta1" (eli kenttäarvot vaihdetaan toisin päin).

### Rajoitteiden kohteiden käyttö

#### Parent- ja Children-kohteiden käyttö

Parent- ja children-kohteet ovat ainoastaan kontekstia siirtäviä kohteita. Niille ei tule tarkistuksia, vaan ne ainoastaan siirtävät tarkistamiskontekstia ylöspäin tai alaspäin kenttien hierarkiassa.

Esimerkiksi children-kohdetta käytetään, kun halutaan tarkistusten koskevan container- tai referencecontainer-kenttien rivejä. Voidaan siis osoittaa rajoitus ensin tätä parent-container/referencecontainer-kenttää, antaa sille kohteeksi children ja antaa seuraavaksi kohteeksi kentän, joka sijaitsee kyseisen containerin sisällä. Seuraavaksi, kun kohdistetulle kentälle asetetaan tarkistus, tämä tarkistus tehdään containerin jokaisen rivin kohdalla. Parent-kohde toimii samalla ajatuksella, mutta ylöspäin tässä hierarkiassa - containerin sisällä olevasta kentästä voidaan konteksti siirtää itse containeriin.


#### Language-kohteen käyttö

Language-tyyppisellä kohteella on tarkoitus siirtää tarkistuksen osoittamaan ainoastaan kohteen arvoksi annettuun kieleen (fi/en/se).

Esimerkiksi language-kohdetta voidaan käyttää, jos halutaan varmistaa, että englanninkielinen otsikko on asetettu. Tällöin valitaan ensin kohteeksi title-kenttä FIELD-kohteella ja lisätään sille LANGUAGE-kohteen tyyppinen tarkistus ja sille tarkistuksen tyypiksi NOT_EMPTY. Tarkistuksen kohteen sisällöksi annetaan "en".


#### Query-kohteen käyttö

Query-tyyppisellä kohteella on tarkoitus hakea eksperttihaun syntaksilla kohteita, joihin rajoitus osoitetaan. Voidaan esimerkiksi antaa rajoitteelle Query-tyyppinen kohde, jolle annetaan arvoksi "+key.configuration.type:STUDY +title:/Otsikko.*/" jolloin kohteeksi saadaan kaikki aineistot, joiden otsikko alkaa sanalla "Otsikko". Tämän jälkeen rajoitteelle voidaan antaa kohteita aivan, kuten aineistoille muutenkin.


#### Nimetyn rajoitteen käyttö

Nimetyllä rajoitteella voidaan käyttää uudelleen rajoiterakenteita, jotka on jo kerran luotu. Nimettyä rajoitetta käytetään samoin, kuin normaalejakin rajoitteita - voit esimerkiksi luoda uuden nimetyn rajoitteen, joka tarkistaa, että englanninkielinen otsikko on olemassa. Rajoitteen nimeksi tulee esim. "EngTitle". Rajoitteelle annetaan kohteeksi FIELD-tyyppinen kohde, jonka arvoksi tulee "title". Tälle annetaan LANGUAGE-tyyppinen tarkistus, jonka tyyppi on NOT_EMPTY ja jonka arvoksi annetaan "en". Tämän jälkeen nimettyä rajoitetta voi kutsua miltä tahansa tasolta rajoitepuussa. Esimerkiksi voit antaa suoraan APPROVE-operaatiolle rajoitteen, jonka tyyppi on NAMED ja arvo "EngTitle".

## Sarjoitukset

Sarjoitusten näkymät ovat samat kuin rajoituksissa, mutta sarjoitukset tekevät rajoituksen sijaan suoritetun operaation kaikille sen kohteille. Esimerkiksi aineistoa tallennettaessa voidaan tallennusoperaatio ohjata aineiston muuttujille. Tämän takia on huomioitavaa, että sarjoituksen lopullisen kohteen on osoitettava revisioitavaan objektiin.

## Konfiguraation poistaminen

Datakonfiguraation poistaminen ei ole suositeltavaa, sillä liian suuret muutokset datakonfiguraatiossa voivat rikkoa olemassa olevia revisioita katselukelvottomiksi - tällöin on hyvä, että aiempaan konfiguraatioon voidaan palata. Muutoksia tallennettaessa Metka ilmoittaa, mikäli konfiguraatiomuutosten tallentaminen aiheuttaa ongelmia joissakin revisioissa, ja kyseiset revisiot listataan huomautus-modaalidialogiin.

Jos konfiguraation poistosta ollaan varmoja, se voidaan poistaa suoraan kannasta seuraavalla psql-komennolla:

`psql -h <tietokanta-palvelimen-osoite> -d <tietokannan-nimi> -U <käyttäjätunnus> -c "DELETE FROM configuration WHERE type = 'STUDY' AND version = '2';"`

Oheisessa esimerkissä poistetaan STUDY -tyyppisen revisionablen datakonfiguraatio, jonka versionumero on 2.
