Sekä Gui-konfiguraatioiden että data-konfiguraatioden kontekstissa viitataan Permissions-enumeraatioon joiden arvot määrittävät käyttäjälle sisältyvät oikeudet  tarkastella ohjelmiston näkymiä ja revisioita, tehdä hakuja tai suorittaa toimintoja revisioille.

Tässä dokumentissa käydään oikeudet yksitellen läpi.

<sub>Lähdekoodi: [fi.uta.fsd.metkaAuthentication.Permission](/Tietoarkisto/metka/blob/master/metka/src/main/java/fi/uta/fsd/metkaAuthentication/Permission.java)</sub>

| Enumeraatio          | Selite           |
| :------------- |:-------------   |
|hasMinimumPermission| Minimioikeus kirjautuneelle käyttäjälle. Käytännössä erottaa kirjautuneen ja kirjautumattoman käyttäjän. |
|canPerformSearch| Käyttäjällä on lupa tehdä hakuja. |
|canSaveExpertSearch| Käyttäjällä on lupa tehdä eksperttihakuja. |
|canRemoveNotOwnedExpertSearch| Käyttäjä voi poistaa järjestelmästä eksperttihakuja, jotka eivät ole käyttäjän itsensä luomia. |
|canViewRevision| Käyttäjä voi yleisesti tarkastella revisioita. |
|canCreateRevision| Käyttäjä voi yleisesti luoda uusia revisioita. |
|canEditRevision| Käyttäjä voi yleisesti muokata revisioita. |
|canApproveRevision| Käyttäjä voi yleisesti hyväksyä revisioita. |
|canForceClaimRevision| Käyttäjä voi yleisesti ottaa haltuun revisioita. |
|canForceReleaseRevision| Käyttäjä voi yleisesti vapauttaa revisioita. |
|canRemoveRevision| Käyttäjä voi yleisesti poistaa revisioita. |
|canRestireRevision| Käyttäjä voi yleisesti palauttaa revisioita. |
|canViewBinderPages| Käyttäjä voi tarkastella mapituksia. |
|canEditBinderPages| Käyttäjä voi muokata mapituksia. |
|canImportRevision| Käyttäjä voi tuoda revisioita järjestelmään. |
|canExportRevision| Käyttäjä voi viedä revisioita järjestelmästä. |
|canRemoveStudyRevisions| Käyttäjä voi poistaa aineiston versioita. |
|canViewStudyErrors| Käyttäjä voi tarkastella aineistovirheitä. |
|canEditStudyErrors| Käyttäjä voi muokata aineistovirheitä |
|canRemoveStudyErrors| Käyttäjä voi poistaa aineistovirheitä |
|canAddOrganizations| Käyttäjä voi lisätä järjestöjä. |
|canViewSettingsPage| Käyttäjä voi tarkastella asetukset-välilehteä. |
|canGenerateReports| Käyttäjä voi luoda raportteja järjestelmästä. |
|canUploadConfigurations| Käyttäjä voi päivittää data-ja gui-konfiguraatioita |
|canUploadJson| Käyttäjä voi päivittää json-tiedostoja. |
|canViewIndexInfo| Käyttäjä voi tarkastella asetusten indeksointi-välilehteä. |
|canManuallyIndexContent| Käyttäjä voi määritellä sisältöä indeksoitavaksi manuaalisesti |
|canViewAPIUsers| Käyttäjä voi tarkastella api-käyttäjiä. |
|canEditAPIUsers| Käyttäjä voi muokata api-käyttäjiä. |


## Käyttäjäroolit

Tietyille käyttäjärooleille on oletuksena annettu tietyt oikeudet. Käyttäjäroolit ovat listassa järjestyksessä roolista jolla on vähiten oikeuksia rooliin jolla on eniten oikeuksia. Roolit perivät kukin aikaisempien roolien oikeudet siten, että esimerkiksi USER-roolilla on myös READER-käyttäjän oikeudet. Poikkeuksena TRANSLATOR, jonka oikeudet ovat samat kuin User-roolilla mutta jonka oletuskieli on englanti.

<sub>Lähdekoodi: [fi.uta.fsd.metkaAuthentication.MetkaRole](/Tietoarkisto/metka/blob/master/metka/src/main/java/fi/uta/fsd/metkaAuthentication/MetkaRole.java)</sub>

| Rooli          | Oikeudet           |Selite           |
| :-- | :-- | :-- |
|UNKNOWN| -- |Tunnistautumaton tai tuntematon käyttäjätyyppi. Ei oikeuksia.|
|READER|hasMinimumPermission<br>canPerformSearch<br>canSaveExpertSearch<br>canViewRevision<br>canViewSettingsPage<br>canGenerateReports<br>canViewBinderPages<br>canViewStudyErrors<br> | Lukija. Oikeudet revisioiden tarkasteluun, mutta ei muokkaamiseen.|
|USER|canRemoveNotOwnedExpertSearch<br>canCreateRevision<br>canEditRevision<br>canApproveRevision<br>canForceClaimRevision<br>canImportRevision<br>canExportRevision<br>canRemoveStudyErrors<br>canEditBinderPages<br>canEditStudyErrors<br>canAddOrganizations| Peruskäyttäjä. Oikeudet mm. revisioiden luontiin. |
|TRANSLATOR|--| Samat oikeudet kuin User-roolilla, mutta oletuskieli englanti. |
|DATA_ADMIN|canForceReleaseRevision<br>canRemoveRevision<br>canRestoreRevisionCAN_RESTORE_REVISION<br>CAN_REMOVE_STUDY_VERSIONS<br>CAN_UPLOAD_CONFIGURATIONS<br>CAN_UPLOAD_JSON<br>CAN_VIEW_INDEX_INFO<br>CAN_MANUALLY_INDEX_CONTENT<br>|Data-administraattori. Oikeudet revisioiden poistamiseen, vapauttamiseen ja palauttamiseen sekä konfiguraatioiden ja json-tiedostojen lisäämiseen ja muokkaamiseen.|
|ADMIN|CAN_VIEW_API_USERS<br>CAN_EDIT_API_USERS| Admin, jolla kaikki mahdolliset oikeudet. Oikeudet hallita api-käyttäjiä. |
