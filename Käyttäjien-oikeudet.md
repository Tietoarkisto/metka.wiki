Sekä Gui-konfiguraatioiden että data-konfiguraatioden kontekstissa viitataan Permissions-enumeraatioon joiden arvot määrittävät käyttäjälle sisältyvät oikeudet  tarkastella ohjelmiston näkymiä ja revisioita, tehdä hakuja tai suorittaa toimintoja revisioille.

Tässä dokumentissa käydään oikeudet yksitellen läpi.

<sub>Lähdekoodi: [fi.uta.fsd.metkaAuthentication.Permission](/Tietoarkisto/metka/blob/master/metka/src/main/java/fi/uta/fsd/metkaAuthentication/Permission.java)</sub>

| Enumeraatio          | Selite           |
| :------------- |:-------------   |
|HAS_MINIMUM_PERMISSION| Minimioikeus kirjautuneelle käyttäjälle. Käytännössä erottaa kirjautuneen ja kirjautumattoman käyttäjän. |
|CAN_PERFORM_SEARCH| Käyttäjällä on lupa tehdä hakuja. |
|CAN_SAVE_EXPERT_SEARCH| Käyttäjällä on lupa tehdä eksperttihakuja. |
|CAN_REMOVE_NOT_OWNED_EXPERT_SEARCH| Käyttäjä voi poistaa järjestelmästä eksperttihakuja, jotka eivät ole käyttäjän itsensä luomia. |
|CAN_VIEW_REVISION| Käyttäjä voi yleisesti tarkastella revisioita. |
|CAN_CREATE_REVISION| Käyttäjä voi yleisesti luoda uusia revisioita. |
|CAN_EDIT_REVISION| Käyttäjä voi yleisesti muokata revisioita. |
|CAN_APPROVE_REVISION| Käyttäjä voi yleisesti hyväksyä revisioita. |
|CAN_FORCE_CLAIM_REVISION| Käyttäjä voi yleisesti ottaa haltuun revisioita. |
|CAN_FORCE_RELEASE_REVISION| Käyttäjä voi yleisesti vapauttaa revisioita. |
|CAN_REMOVE_REVISION| Käyttäjä voi yleisesti poistaa revisioita. |
|CAN_RESTORE_REVISION| Käyttäjä voi yleisesti palauttaa revisioita. |
|CAN_VIEW_BINDER_PAGES| Käyttäjä voi tarkastella mapituksia. |
|CAN_EDIT_BINDER_PAGES| Käyttäjä voi muokata mapituksia. |
|CAN_IMPORT_REVISION| Käyttäjä voi tuoda revisioita järjestelmään. |
|CAN_EXPORT_REVISION| Käyttäjä voi viedä revisioita järjestelmästä. |
|CAN_REMOVE_STUDY_VERSIONS| Käyttäjä voi poistaa aineiston versioita. |
|CAN_VIEW_STUDY_ERRORS| Käyttäjä voi tarkastella aineistovirheitä. |
|CAN_EDIT_STUDY_ERRORS| Käyttäjä voi muokata aineistovirheitä |
|CAN_REMOVE_STUDY_ERRORS| Käyttäjä voi poistaa aineistovirheitä |
|CAN_ADD_ORGANIZATIONS| Käyttäjä voi lisätä järjestöjä. |
|CAN_VIEW_SETTINGS_PAGE| Käyttäjä voi tarkastella asetukset-välilehteä. |
|CAN_GENERATE_REPORTS| Käyttäjä voi luoda raportteja järjestelmästä. |
|CAN_UPLOAD_CONFIGURATIONS| Käyttäjä voi päivittää data-ja gui-konfiguraatioita |
|CAN_UPLOAD_JSON| Käyttäjä voi päivittää json-tiedostoja. |
|CAN_VIEW_INDEX_INFO| Käyttäjä voi tarkastella asetusten indeksointi-välilehteä. |
|CAN_MANUALLY_INDEX_CONTENT| Käyttäjä voi määritellä sisältöä indeksoitavaksi manuaalisesti |
|CAN_VIEW_API_USERS| Käyttäjä voi tarkastella api-käyttäjiä. |
|CAN_EDIT_API_USERS| Käyttäjä voi muokata api-käyttäjiä. |


## Käyttäjäroolit

Tietyille käyttäjärooleille on oletuksena annettu tietyt oikeudet. Käyttäjäroolit ovat listassa järjestyksessä roolista jolla on vähiten oikeuksia rooliin jolla on eniten oikeuksia. Roolit perivät kukin aikaisempien roolien oikeudet siten, että esimerkiksi USER-roolilla on myös READER-käyttäjän oikeudet. Poikkeuksena TRANSLATOR, jonka oikeudet ovat samat kuin User-roolilla mutta jonka oletuskieli on englanti.

<sub>Lähdekoodi: [fi.uta.fsd.metkaAuthentication.MetkaRole](/Tietoarkisto/metka/blob/master/metka/src/main/java/fi/uta/fsd/metkaAuthentication/MetkaRole.java)</sub>

| Rooli          | Oikeudet           |Selite           |
| :-- | :-- | :-- |
|UNKNOWN| -- |Tunnistautumaton tai tuntematon käyttäjätyyppi. Ei oikeuksia.|
|READER|HAS_MINIMUM_PERMISSION<br>CAN_PERFORM_SEARCH<br>CAN_SAVE_EXPERT_SEARCH<br>CAN_VIEW_REVISION<br>CAN_VIEW_SETTINGS_PAGE<br>CAN_GENERATE_REPORTS<br>CAN_VIEW_BINDER_PAGES<br>CAN_VIEW_STUDY_ERRORS<br> | Lukija. Oikeudet revisioiden tarkasteluun, mutta ei muokkaamiseen.|
|USER|CAN_REMOVE_NOT_OWNED_EXPERT_SEARCH<br>CAN_CREATE_REVISION<br>CAN_EDIT_REVISION<br>CAN_APPROVE_REVISION<br>CAN_FORCE_CLAIM_REVISION<br>CAN_IMPORT_REVISION<br>CAN_EXPORT_REVISION<br>CAN_REMOVE_STUDY_ERRORS<br>CAN_EDIT_BINDER_PAGES<br>CAN_EDIT_STUDY_ERRORS<br>CAN_ADD_ORGANIZATIONS| Peruskäyttäjä. Oikeudet mm. revisioiden luontiin. |
|TRANSLATOR|--| Samat oikeudet kuin User-roolilla, mutta oletuskieli englanti. |
|DATA_ADMIN|CAN_FORCE_RELEASE_REVISION<br>CAN_REMOVE_REVISION<br>CAN_RESTORE_REVISION<br>CAN_REMOVE_STUDY_VERSIONS<br>CAN_UPLOAD_CONFIGURATIONS<br>CAN_UPLOAD_JSON<br>CAN_VIEW_INDEX_INFO<br>CAN_MANUALLY_INDEX_CONTENT<br>|Data-administraattori. Oikeudet revisioiden poistamiseen, vapauttamiseen ja palauttamiseen sekä konfiguraatioiden ja json-tiedostojen lisäämiseen ja muokkaamiseen.|
|ADMIN|CAN_VIEW_API_USERS<br>CAN_EDIT_API_USERS| Admin, jolla kaikki mahdolliset oikeudet. Oikeudet hallita api-käyttäjiä. |
