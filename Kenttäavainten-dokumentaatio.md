# Kenttäavainten dokumentaatio

## BINDER_PAGE (mapitus)

|nimi käyttöliittymässä|kenttäavain|alikentät|indeksinimi|tyyppi|syntaksi|muuta|
|:--|:--|:--|:--|:--|:--|:--|
| Mappinumero | binderid <a name='binderid'></a> |   | binderid | INTEGER | [Kentän arvo](#kentän_arvo) |   |
| Aineistonumero | studyid <a name='studyid'></a> |   | studyid | SELECTION |   | tyyppi on REFERENCE arvot referenssissä study_id_ref |
| Aineiston nimi | studytitle <a name='studytitle'></a> |   | studytitle (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Kuvaus | description <a name='description'></a> |   | description | STRING | [Kentän arvo](#kentän_arvo) |   |

## PUBLICATION (julkaisu)

|nimi käyttöliittymässä|kenttäavain|alikentät|indeksinimi|tyyppi|syntaksi|muuta|
|:--|:--|:--|:--|:--|:--|:--|
| Julkaisuvuosi | publicationyear <a name='publicationyear'></a> |   | publicationyear | INTEGER | [Kentän arvo](#kentän_arvo) |   |
| Voiko julkaista | publicationpublic <a name='publicationpublic'></a> |   | publicationpublic | SELECTION | [Valintakentän arvo](#valintakentän_arvo) | <table><thead><tr><th>Arvo</th><th>Otsikko</th></tr></thead><tbody><tr><td>1</td><td>undefined</td></tr><tr><td>2</td><td>undefined</td></tr><tr><td>3</td><td>undefined</td></tr></tbody></table> |
| Julkaisu id-nro | publicationid <a name='publicationid'></a> |   | publicationid | INTEGER | [Kentän arvo](#kentän_arvo) |   |
| 1. Tallennuspvm | publicationfirstsaved <a name='publicationfirstsaved'></a> |   | publicationfirstsaved | DATE | [Aika](#aika) |   |
| Julkaisun ilmoitustapa | publicationannouncement <a name='publicationannouncement'></a> |   | publicationannouncement | SELECTION | [Valintakentän arvo](#valintakentän_arvo) | <table><thead><tr><th>Arvo</th><th>Otsikko</th></tr></thead><tbody><tr><td>0</td><td>undefined</td></tr><tr><td>1</td><td>undefined</td></tr><tr><td>2</td><td>undefined</td></tr><tr><td>3</td><td>undefined</td></tr></tbody></table> |
| Julkaisun kieli | publicationlanguage <a name='publicationlanguage'></a> |   | publicationlanguage | SELECTION | [Valintakentän arvo](#valintakentän_arvo) | <table><thead><tr><th>Arvo</th><th>Otsikko</th></tr></thead><tbody><tr><td>fi</td><td>undefined</td></tr><tr><td>en</td><td>undefined</td></tr><tr><td>sv</td><td>undefined</td></tr><tr><td>other</td><td>undefined</td></tr></tbody></table> |
| Julkaisun otsikko | publicationtitle <a name='publicationtitle'></a> |   | publicationtitle | STRING | [Kentän arvo](#kentän_arvo) |   |
| relPubl-tiedot | publicationrelpubl <a name='publicationrelpubl'></a> |   | publicationrelpubl | STRING | [Kentän arvo](#kentän_arvo) |   |
| Julkaisun huomautukset | publicationnotes <a name='publicationnotes'></a> |   | publicationnotes | STRING | [Kentän arvo](#kentän_arvo) |   |
| Liittyvät henkilöt | publicationauthors <a name='publicationauthors'></a> | [firstname](#firstname), [lastname](#lastname) |  ei haettavissa.  | CONTAINER |   |   |
| Etunimi | firstname <a name='firstname'></a> |   | publicationauthors.firstname | STRING | [Kentän arvo](#kentän_arvo) |   |
| Sukunimi | lastname <a name='lastname'></a> |   | publicationauthors.lastname | STRING | [Kentän arvo](#kentän_arvo) |   |
| Pysyvät tunnisteet | publicationpids <a name='publicationpids'></a> | [pid](#pid), [pidtype](#pidtype) |  ei haettavissa.  | CONTAINER |   |   |
| Pysyvä tunniste | pid <a name='pid'></a> |   | publicationpids.pid | STRING | [Kentän arvo](#kentän_arvo) |   |
| Tunnistetyyppi | pidtype <a name='pidtype'></a> |   | publicationpids.pidtype | SELECTION | [Valintakentän arvo (literaali)](#valintakentän_arvo_literaali) | <table><thead><tr><th>Arvo</th></tr></thead><tbody><tr><td>DOI</td></tr><tr><td>URN</td></tr><tr><td>PURL</td></tr><tr><td>LSID</td></tr></tbody></table> |
| Liittyvät aineistot | studies <a name='studies'></a> | [studyid](#studyid), [studytitle](#studytitle) | studies | REFERENCECONTAINER | [Referenssiarvo](#rerefenssiarvo) | REVISIONABLE (STUDY)  |
| Aineiston numero | studyid <a name='studyid'></a> |   | studies.studyid (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Aineiston nimi | studytitle <a name='studytitle'></a> |   | studies.studytitle (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Sarja | series <a name='series'></a> | [seriesabbr](#seriesabbr), [seriesname](#seriesname) | series | REFERENCECONTAINER | [Referenssiarvo](#rerefenssiarvo) | REVISIONABLE (SERIES)  |
| Sarjan lyhenne | seriesabbr <a name='seriesabbr'></a> |   | series.seriesabbr (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Sarjan nimi | seriesname <a name='seriesname'></a> |   | series.seriesname (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |

## SERIES (sarja)

|nimi käyttöliittymässä|kenttäavain|alikentät|indeksinimi|tyyppi|syntaksi|muuta|
|:--|:--|:--|:--|:--|:--|:--|
| Lyhenne | seriesabbr <a name='seriesabbr'></a> |   | seriesabbr | STRING | [Kentän arvo](#kentän_arvo) |   |
| Nimi | seriesname <a name='seriesname'></a> |   | seriesname | STRING | [Kentän arvo](#kentän_arvo) |   |
| Kuvaus | seriesdesc <a name='seriesdesc'></a> |   | seriesdesc | RICHTEXT |   |   |
| Huomiot | seriesnotes <a name='seriesnotes'></a> |   | seriesnotes | STRING | [Kentän arvo](#kentän_arvo) |   |

## STUDY (aineisto)

|nimi käyttöliittymässä|kenttäavain|alikentät|indeksinimi|tyyppi|syntaksi|muuta|
|:--|:--|:--|:--|:--|:--|:--|
| Valmis pvm | aipcomplete <a name='aipcomplete'></a> |   | aipcomplete | DATE | [Aika](#aika) |   |
| Anonymisointi | anonymization <a name='anonymization'></a> |   | anonymization | SELECTION | [Valintakentän arvo](#valintakentän_arvo) | <table><thead><tr><th>Arvo</th><th>Otsikko</th></tr></thead><tbody><tr><td>1</td><td>Anonymisoidaan FSD:ssä</td></tr><tr><td>2</td><td>Anonymisoitu FSD:ssä</td></tr><tr><td>3</td><td>Luovuttajan anonymisoima</td></tr><tr><td>4</td><td>Ei vaadi anonymisointia</td></tr><tr><td>5</td><td>Ei tietoa</td></tr></tbody></table> |
| Datan saantipvm | dataarrivaldate <a name='dataarrivaldate'></a> |   | dataarrivaldate | DATE | [Aika](#aika) |   |
| Aineiston laatu | datakind <a name='datakind'></a> |   | datakind | SELECTION | [Valintakentän arvo](#valintakentän_arvo) | <table><thead><tr><th>Arvo</th><th>Otsikko</th></tr></thead><tbody><tr><td>1</td><td>Kvantitatiivinen</td></tr><tr><td>2</td><td>Kvalitatiivinen</td></tr></tbody></table> |
| Datan versiot | dataversions <a name='dataversions'></a> | [dataversion](#dataversion), [versiondate](#versiondate), [versionpro](#versionpro), [versionlabeldata](#versionlabeldata), [versiontext](#versiontext), [versionnotes](#versionnotes) |  ei haettavissa.  | CONTAINER |   |   |
| Versio | dataversion <a name='dataversion'></a> |   | dataversions.version | STRING | [Kentän arvo](#kentän_arvo) |   |
| Päivämäärä | versiondate <a name='versiondate'></a> |   | descversions.versiondate | DATE | [Aika](#aika) |   |
| Lyhyt selite | versionlabeldata <a name='versionlabeldata'></a> |   | dataversions.versionlabel | SELECTION | [Valintakentän arvo](#valintakentän_arvo) | <table><thead><tr><th>Arvo</th><th>Otsikko</th></tr></thead><tbody><tr><td>1</td><td>Ensimmäinen versio</td></tr><tr><td>2</td><td>Muuttujien poisto</td></tr><tr><td>3</td><td>Muuttujien lisäys</td></tr><tr><td>4</td><td>Muuttujien tulkintaan vaikuttavan metatiedon muutos</td></tr><tr><td>5</td><td>Muuttujien arvojen korjaus</td></tr><tr><td>6</td><td>Aineistoyksikön lisäys</td></tr><tr><td>7</td><td>Aineistoyksikön poisto</td></tr><tr><td>8</td><td>Aineiston täydentäminen esim. kuvilla</td></tr><tr><td>9</td><td>Lisäanonymisointi</td></tr><tr><td>10</td><td>Muu</td></tr></tbody></table> |
| Ei-julkinen selite | versionnotes <a name='versionnotes'></a> |   | descversions.versionnotes | STRING | [Kentän arvo](#kentän_arvo) |   |
| Käsittelijä | versionpro <a name='versionpro'></a> |   | descversions.versionpro | SELECTION |   | tyyppi on REFERENCE arvot referenssissä user_list_ref |
| Julkinen selite | versiontext <a name='versiontext'></a> |   | descversions.versiontext | STRING |   |   |
| Aineiston kuvailun julkaisu | descpublic <a name='descpublic'></a> |   | descpublic | SELECTION |   | <table><thead><tr><th>Arvo</th><th>Otsikko</th></tr></thead><tbody><tr><td>1</td><td>Kyllä</td></tr><tr><td>2</td><td>Ei</td></tr><tr><td>3</td><td>Ei tietoa</td></tr></tbody></table> |
| Kuvailun versiot | descversions <a name='descversions'></a> | [descversion](#descversion), [versiondate](#versiondate), [versionpro](#versionpro), [versionlabeldesc](#versionlabeldesc), [versiontext](#versiontext), [versionnotes](#versionnotes) |  ei haettavissa.  | CONTAINER |   |   |
| Versio | descversion <a name='descversion'></a> |   | descversions.version | STRING | [Kentän arvo](#kentän_arvo) |   |
| Lyhyt selite | versionlabeldesc <a name='versionlabeldesc'></a> |   | descversions.versionlabel | SELECTION | [Valintakentän arvo](#valintakentän_arvo) | <table><thead><tr><th>Arvo</th><th>Otsikko</th></tr></thead><tbody><tr><td>1</td><td>Ensimmäinen versio</td></tr><tr><td>2</td><td>Datan muutos</td></tr><tr><td>3</td><td>Kirjoitusvirheiden korjaus</td></tr><tr><td>4</td><td>Aineiston nimen muutos</td></tr><tr><td>5</td><td>Tekijätiedon muutos</td></tr><tr><td>6</td><td>Viittaustiedon muutos</td></tr><tr><td>7</td><td>Asiasanan muutos</td></tr><tr><td>8</td><td>Tieteenalan muutos</td></tr><tr><td>9</td><td>Abstraktin muutos</td></tr><tr><td>10</td><td>Ajallisen kattavuuden muutos</td></tr><tr><td>11</td><td>Keruuajan muutos</td></tr><tr><td>12</td><td>Kohdemaan muutos</td></tr><tr><td>13</td><td>Kohdealueen muutos</td></tr><tr><td>14</td><td>Havaintoyksikön muutos</td></tr><tr><td>15</td><td>Perusjoukon muutos</td></tr><tr><td>16</td><td>Aikaulottuvuuden muutos</td></tr><tr><td>17</td><td>Kerääjän muutos</td></tr><tr><td>18</td><td>Otantamenetelmän muutos</td></tr><tr><td>19</td><td>Keruumenetelmän muutos</td></tr><tr><td>20</td><td>Keruuvälineen muutos</td></tr><tr><td>21</td><td>Painokertoimen muutos</td></tr><tr><td>22</td><td>Sarjatietojen muutos</td></tr><tr><td>23</td><td>Julkaisutietojen muutos</td></tr><tr><td>24</td><td>Muu</td></tr></tbody></table> |
| Julkaisu | publications <a name='publications'></a> | [publicationid](#publicationid), [publicationtitle](#publicationtitle) | publications | REFERENCECONTAINER | [Referenssiarvo](#rerefenssiarvo) | REVISIONABLE (PUBLICATION)  |
| Julkaisun id | publicationid <a name='publicationid'></a> |   | publications.publicationid (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Julkaisun nimi | publicationtitle <a name='publicationtitle'></a> |   | publications.publicationtitle (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Aineisto | relatedstudies <a name='relatedstudies'></a> | [relatedstudyid](#relatedstudyid), [relatedstudytitle](#relatedstudytitle) | relatedstudies | REFERENCECONTAINER | [Referenssiarvo](#rerefenssiarvo) | REVISIONABLE (STUDY)  |
| Aineiston numero | relatedstudyid <a name='relatedstudyid'></a> |   | relatedstudies.relatedstudyid (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Aineiston nimi | relatedstudytitle <a name='relatedstudytitle'></a> |   | relatedstudies.relatedstudytitle (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Aineiston numero | studyid <a name='studyid'></a> |   | studyid | STRING | [Kentän arvo](#kentän_arvo) |   |
| Huomautukset | notes <a name='notes'></a> | [note](#note) |  ei haettavissa.  | CONTAINER |   |   |
| Huomautus | note <a name='note'></a> |   | notes.note | STRING | [Kentän arvo](#kentän_arvo) |   |
| Alkuperäinen sijainti | originallocation <a name='originallocation'></a> |   | originallocation | STRING | [Kentän arvo](#kentän_arvo) |   |
| Huomautuksia prosessiin | processingnotes <a name='processingnotes'></a> |   | processingnotes | STRING | [Kentän arvo](#kentän_arvo) |   |
| Julkaisu | public <a name='public'></a> |   | public | SELECTION |   | <table><thead><tr><th>Arvo</th><th>Otsikko</th></tr></thead><tbody><tr><td>1</td><td>Kyllä</td></tr><tr><td>2</td><td>Ei</td></tr><tr><td>3</td><td>Ei tietoa</td></tr></tbody></table> |
| Tietosuoja | securityissues <a name='securityissues'></a> |   | securityissues | SELECTION |   | <table><thead><tr><th>Arvo</th><th>Otsikko</th></tr></thead><tbody><tr><td>1</td><td>Kyllä</td></tr><tr><td>2</td><td>Ei</td></tr><tr><td>3</td><td>Ei tietoa</td></tr></tbody></table> |
| Sarja | series <a name='series'></a> |   | series | SELECTION |   | tyyppi on REFERENCE arvot referenssissä series_select_ref |
| Hankinta-aineistonumero | submissionid <a name='submissionid'></a> |   | submissionid | INTEGER | [Kentän arvo](#kentän_arvo) |   |
| Aineiston nimi | title <a name='title'></a> |   | title | STRING | [Kentän arvo](#kentän_arvo) |   |
| Muuttujakuvailun julkaisu | varpublic <a name='varpublic'></a> |   | varpublic | SELECTION |   | <table><thead><tr><th>Arvo</th><th>Otsikko</th></tr></thead><tbody><tr><td>1</td><td>Kyllä</td></tr><tr><td>2</td><td>Ei</td></tr><tr><td>3</td><td>Ei tietoa</td></tr></tbody></table> |
| Ehto 1: käyttöoikeus | termsofuse <a name='termsofuse'></a> |   | termsofuse | SELECTION | [Valintakentän arvo](#valintakentän_arvo) | <table><thead><tr><th>Arvo</th><th>Otsikko</th></tr></thead><tbody><tr><td>1</td><td>Kaikkien käytettävissä</td></tr><tr><td>2</td><td>Tutkimus, opetus, opiskelu</td></tr><tr><td>3</td><td>Vain tutkimus</td></tr><tr><td>4</td><td>Lupa</td></tr><tr><td>5</td><td>Embargo</td></tr></tbody></table> |
| Arkistointisopimuksen pvm | agreementdate <a name='agreementdate'></a> |   | agreementdate | DATE | [Aika](#aika) |   |
| Herätepäivämäärä | triggerdate <a name='triggerdate'></a> |   | triggerdate | DATE | [Aika](#aika) |   |
| Käyttöehdon muutospvm | termsofusechangedate <a name='termsofusechangedate'></a> |   | termsofusechangedate | DATE | [Aika](#aika) |   |
| Luovuttajan tyyppi | depositortype <a name='depositortype'></a> |   | depositortype | SELECTION | [Valintakentän arvo](#valintakentän_arvo) | <table><thead><tr><th>Arvo</th><th>Otsikko</th></tr></thead><tbody><tr><td>1</td><td>Ei tietoa</td></tr><tr><td>2</td><td>Yrit./yht.</td></tr><tr><td>3</td><td>Tutkija(t)</td></tr></tbody></table> |
| Herätteen saaja | triggerpro <a name='triggerpro'></a> |   | triggerpro | SELECTION |   | tyyppi on REFERENCE arvot referenssissä user_list_ref |
| Käyttöehto muutospvm jälkeen | newtermsofuse <a name='newtermsofuse'></a> |   | newtermsofuse | SELECTION | [Valintakentän arvo](#valintakentän_arvo) | <table><thead><tr><th>Arvo</th><th>Otsikko</th></tr></thead><tbody><tr><td>1</td><td>Kaikkien käytettävissä</td></tr><tr><td>2</td><td>Tutkimus, opetus, opiskelu</td></tr><tr><td>3</td><td>Vain tutkimus</td></tr><tr><td>4</td><td>Lupa</td></tr></tbody></table> |
| Arkistointisopimuksen tapa | agreementtype <a name='agreementtype'></a> |   | agreementtype | SELECTION | [Valintakentän arvo](#valintakentän_arvo) | <table><thead><tr><th>Arvo</th><th>Otsikko</th></tr></thead><tbody><tr><td>1</td><td>Ei tietoa</td></tr><tr><td>2</td><td>Ei tarvita sopimusta</td></tr><tr><td>3</td><td>Könttäsopimus</td></tr><tr><td>4</td><td>Norm+puite</td></tr><tr><td>5</td><td>On sopimus</td></tr></tbody></table> |
| Herätteen selite | triggerlabel <a name='triggerlabel'></a> |   | triggerlabel | STRING | [Kentän arvo](#kentän_arvo) |   |
| Arkistointisopimustiedosto | agreement <a name='agreement'></a> |   | agreement | STRING | [Kentän arvo](#kentän_arvo) |   |
| Lisätiedot koskien arkistointisopimusta | agreementnotes <a name='agreementnotes'></a> |   | agreementnotes | STRING | [Kentän arvo](#kentän_arvo) |   |
| Menettely, jos luvanantajaa ei tavoiteta tai hän ei itse voi antaa lupaa | permission <a name='permission'></a> |   | permission | STRING | [Kentän arvo](#kentän_arvo) |   |
| Erityisehdot | specialtermsofuse <a name='specialtermsofuse'></a> |   | specialtermsofuse | STRING | [Kentän arvo](#kentän_arvo) |   |
| Muuta kommentoitavaa | agreementfsdnotes <a name='agreementfsdnotes'></a> |   | agreementfsdnotes | STRING | [Kentän arvo](#kentän_arvo) |   |
| Rinnakkaiset nimet | alttitles <a name='alttitles'></a> | [alttitle](#alttitle) |  ei haettavissa.  | CONTAINER |   |   |
| Rinnakkainen nimi | alttitle <a name='alttitle'></a> |   | alttitles.alttitle | STRING | [Kentän arvo](#kentän_arvo) |   |
| Aineiston muunkieliset nimet | partitles <a name='partitles'></a> | [partitle](#partitle), [partitlelang](#partitlelang) |  ei haettavissa.  | CONTAINER |   |   |
| Nimi | partitle <a name='partitle'></a> |   | partitles.partitle | STRING | [Kentän arvo](#kentän_arvo) |   |
| Kieli | partitlelang <a name='partitlelang'></a> |   | partitles.partitlelang | SELECTION | [Valintakentän arvo](#valintakentän_arvo) | <table><thead><tr><th>Arvo</th><th>Otsikko</th></tr></thead><tbody><tr><td>fi</td><td>Suomi</td></tr><tr><td>en</td><td>Englanti</td></tr><tr><td>sv</td><td>Ruotsi</td></tr></tbody></table> |
| Viittaustiedot | biblcit <a name='biblcit'></a> |   | biblcit | STRING | [Kentän arvo](#kentän_arvo) |   |
| Aineiston sisältöä kuvaavat asiasanat | keywords <a name='keywords'></a> | [keywordvocab](#keywordvocab), [keywordnovocab](#keywordnovocab), [keywordvocaburi](#keywordvocaburi), [keyword](#keyword), [keyworduri](#keyworduri) |  ei haettavissa.  | CONTAINER |   |   |
| Sanasto | keywordvocab <a name='keywordvocab'></a> |   | keywords.keywordvocab | SELECTION |   | tyyppi on REFERENCE arvot referenssissä keywordvocab_ref |
| Sanasto Uri | keywordvocaburi <a name='keywordvocaburi'></a> |   | keywords.keywordvocaburi (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Asiasana | keyword <a name='keyword'></a> |   | keywords.keyword | STRING | [Kentän arvo](#kentän_arvo) |   |
| Muu sana | keywordnovocab <a name='keywordnovocab'></a> |   | keywords.keywordnovocab | STRING |   |   |
| Tunniste/osoite | keyworduri <a name='keyworduri'></a> |   | keywords.keyworduri | STRING | [Kentän arvo](#kentän_arvo) |   |
| Tieteenalat, jolle aineisto kuuluu | topics <a name='topics'></a> | [topicvocab](#topicvocab), [topictop](#topictop), [topic](#topic), [topicvocaburi](#topicvocaburi), [topicuri](#topicuri) |  ei haettavissa.  | CONTAINER |   |   |
| Sanasto | topicvocab <a name='topicvocab'></a> |   | topics.topicvocab | SELECTION |   | tyyppi on REFERENCE arvot referenssissä topicvocab_ref |
| Sanaston Uri | topicvocaburi <a name='topicvocaburi'></a> |   | topics.topicvocaburi (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Pääala | topictop <a name='topictop'></a> |   | topics.topictop | SELECTION |   | tyyppi on REFERENCE arvot referenssissä topictop_ref |
| Tieteenala | topic <a name='topic'></a> |   | topics.topic | SELECTION |   | tyyppi on REFERENCE arvot referenssissä topic_ref |
| Tieteenalan tunniste | topicuri <a name='topicuri'></a> |   | topics.topicuri (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Tiivistelmä | abstract <a name='abstract'></a> |   | abstract | RICHTEXT |   |   |
| Aineiston ajallinen kattavuus | timeperiods <a name='timeperiods'></a> | [timeperiod](#timeperiod), [timeperiodtext](#timeperiodtext), [timeperiodevent](#timeperiodevent) |  ei haettavissa.  | CONTAINER |   |   |
| Päivämäärä | timeperiod <a name='timeperiod'></a> |   | timeperiods.timeperiod | DATE | [Aika](#aika) |   |
| Ajallinen kattavuus | timeperiodtext <a name='timeperiodtext'></a> |   | timeperiods.timeperiodtext | STRING | [Kentän arvo](#kentän_arvo) |   |
| Aikajakso | timeperiodevent <a name='timeperiodevent'></a> |   | timeperiods.timeperiodevent | SELECTION |   | <table><thead><tr><th>Arvo</th><th>Otsikko</th></tr></thead><tbody><tr><td>start</td><td>Start</td></tr><tr><td>end</td><td>End</td></tr><tr><td>single</td><td>Single</td></tr></tbody></table> |
| Maat, jota koskevaa tietoa aineisto sisältää | countries <a name='countries'></a> | [country](#country), [countryabbr](#countryabbr) |  ei haettavissa.  | CONTAINER |   |   |
| Maa | country <a name='country'></a> |   | countries.country | STRING | [Kentän arvo](#kentän_arvo) |   |
| Lyhenne | countryabbr <a name='countryabbr'></a> |   | countries.countryabbr | STRING | [Kentän arvo](#kentän_arvo) |   |
| Aineiston perusjoukot/otos (kvanti) tai aineiston kohdejoukot (kvali) | universes <a name='universes'></a> | [universe](#universe), [universeclusion](#universeclusion) |  ei haettavissa.  | CONTAINER |   |   |
| Perusjoukko | universe <a name='universe'></a> |   | universes.universe | STRING | [Kentän arvo](#kentän_arvo) |   |
| Rajaus | universeclusion <a name='universeclusion'></a> |   | universes.universeclusion | SELECTION | [Valintakentän arvo (literaali)](#valintakentän_arvo_literaali) | <table><thead><tr><th>Arvo</th></tr></thead><tbody><tr><td>E</td></tr><tr><td>I</td></tr></tbody></table> |
| Maantieteelliset alueet, jotka aineisto kattaa | geogcovers <a name='geogcovers'></a> | [geogcover](#geogcover) |  ei haettavissa.  | CONTAINER |   |   |
| Kohdealue | geogcover <a name='geogcover'></a> |   | geogcovers.geogcover | STRING | [Kentän arvo](#kentän_arvo) |   |
| Keräyksen ajankohdat | colltime <a name='colltime'></a> | [colldate](#colldate), [colldatetext](#colldatetext), [colldateevent](#colldateevent) |  ei haettavissa.  | CONTAINER |   |   |
| Päivämäärä | colldate <a name='colldate'></a> |   | colltime.colldate | DATE | [Aika](#aika) |   |
| Ajankohta | colldatetext <a name='colldatetext'></a> |   | colltime.colldatetext | STRING | [Kentän arvo](#kentän_arvo) |   |
| Aikajakso | colldateevent <a name='colldateevent'></a> |   | colltime.colldateevent | SELECTION |   | <table><thead><tr><th>Arvo</th><th>Otsikko</th></tr></thead><tbody><tr><td>start</td><td>Start</td></tr><tr><td>end</td><td>End</td></tr><tr><td>single</td><td>Single</td></tr></tbody></table> |
| Havaintoyksiköt (kvanti) tai aineistoyksikkötyypit (kvali) | analysis <a name='analysis'></a> | [analysisunitvocab](#analysisunitvocab), [analysisunitvocaburi](#analysisunitvocaburi), [analysisunit](#analysisunit), [analysisunitother](#analysisunitother), [analysisunituri](#analysisunituri) |  ei haettavissa.  | CONTAINER |   |   |
| Havaintoyksikkösanan sanasto | analysisunitvocab <a name='analysisunitvocab'></a> |   | analysis.analysisunitvocab | SELECTION |   | tyyppi on REFERENCE arvot referenssissä analysisunitvocab_ref |
| Havaintoyksikkösanaston Uri | analysisunitvocaburi <a name='analysisunitvocaburi'></a> |   | analysis.analysisunitvocaburi (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Havaintoyksikkö/Aineistoyks. kategoria | analysisunit <a name='analysisunit'></a> |   | analysis.analysisunit | SELECTION |   | tyyppi on REFERENCE arvot referenssissä analysisunit_ref |
| Muu | analysisunitother <a name='analysisunitother'></a> |   | analysis.analysisunitother | STRING |   |   |
| Tunniste/osoite | analysisunituri <a name='analysisunituri'></a> |   | analysis.analysisunituri (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Keruuvälineet (kvanti) tai aineistonkeruun ohjeistukset (kvali) | instruments <a name='instruments'></a> | [instrumentvocab](#instrumentvocab), [instrumentvocaburi](#instrumentvocaburi), [instrument](#instrument), [instrumentother](#instrumentother), [instrumenturi](#instrumenturi) |  ei haettavissa.  | CONTAINER |   |   |
| Keruuväline - sanasto | instrumentvocab <a name='instrumentvocab'></a> |   | instruments.instrumentvocab | SELECTION |   | tyyppi on REFERENCE arvot referenssissä instrumentvocab_ref |
| Uri | instrumentvocaburi <a name='instrumentvocaburi'></a> |   | instruments.instrumentvocaburi (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Keruuväline/Ohjeistus | instrument <a name='instrument'></a> |   | instruments.instrument | SELECTION |   | tyyppi on REFERENCE arvot referenssissä instrument_ref |
| Muu keruuväline | instrumentother <a name='instrumentother'></a> |   | instruments.instrumentother | STRING | [Kentän arvo](#kentän_arvo) |   |
| Tunniste/osoite | instrumenturi <a name='instrumenturi'></a> |   | instruments.instrumenturi (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Otantamenetelmät tai aineiston valintatavat | sampprocs <a name='sampprocs'></a> | [sampprocvocab](#sampprocvocab), [sampprocvocaburi](#sampprocvocaburi), [sampproc](#sampproc), [sampprocother](#sampprocother), [sampproctext](#sampproctext), [sampprocuri](#sampprocuri) |  ei haettavissa.  | CONTAINER |   |   |
| Otantamenetelmän sanaston nimi | sampprocvocab <a name='sampprocvocab'></a> |   | sampprocs.sampprocvocab | SELECTION |   | tyyppi on REFERENCE arvot referenssissä sampprocvocab_ref |
| Otantamenetelmän sanaston Uri | sampprocvocaburi <a name='sampprocvocaburi'></a> |   | sampprocs.sampprocvocaburi (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Otantamenetelmä/Aineiston valintatapa | sampproc <a name='sampproc'></a> |   | sampprocs.sampproc | SELECTION |   | tyyppi on REFERENCE arvot referenssissä sampproc_ref |
| Muu otantamenetelmä/valintatapa | sampprocother <a name='sampprocother'></a> |   | sampprocs.sampprocother | STRING | [Kentän arvo](#kentän_arvo) |   |
| Otantamenetelmän kuvaus | sampproctext <a name='sampproctext'></a> |   | sampprocs.sampproctext | RICHTEXT |   |   |
| Tunniste/osoite | sampprocuri <a name='sampprocuri'></a> |   | sampprocs.sampprocuri (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Tutkimuksen aikaulottuvuudet | timemethods <a name='timemethods'></a> | [timemethodvocab](#timemethodvocab), [timemethodvocaburi](#timemethodvocaburi), [timemethod](#timemethod), [timemethodother](#timemethodother), [timemethoduri](#timemethoduri) |  ei haettavissa.  | CONTAINER |   |   |
| Aikaulottuvuussanasto | timemethodvocab <a name='timemethodvocab'></a> |   | timemethods.timemethodvocab | SELECTION |   | tyyppi on REFERENCE arvot referenssissä timemethodvocab_ref |
| Aikaulottuvuussanaston Uri | timemethodvocaburi <a name='timemethodvocaburi'></a> |   | timemethods.timemethodvocaburi (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Aikaulottuvuus | timemethod <a name='timemethod'></a> |   | timemethods.timemethod | SELECTION |   | tyyppi on REFERENCE arvot referenssissä timemethod_ref |
| Muu aikaulottuvuus | timemethodother <a name='timemethodother'></a> |   | timemethods.timemethodother | STRING | [Kentän arvo](#kentän_arvo) |   |
| Tunniste/osoite | timemethoduri <a name='timemethoduri'></a> |   | timemethods.timemethoduri (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Aineiston keruumenetelmät (kvanti) tai aineistonkeruun tekniikat (kvali) | collmodes <a name='collmodes'></a> | [collmodevocab](#collmodevocab), [collmodevocaburi](#collmodevocaburi), [collmode](#collmode), [collmodeother](#collmodeother), [collmodeuri](#collmodeuri) |  ei haettavissa.  | CONTAINER |   |   |
| Keruumenetelmän sanaston nimi | collmodevocab <a name='collmodevocab'></a> |   | collmodes.collmodevocab | SELECTION |   | tyyppi on REFERENCE arvot referenssissä collmodevocab_ref |
| Uri | collmodevocaburi <a name='collmodevocaburi'></a> |   | collmodes.collmodevocaburi (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Keruumenetelmä/-tekniikka | collmode <a name='collmode'></a> |   | collmodes.collmode | SELECTION |   | tyyppi on REFERENCE arvot referenssissä collmode_ref |
| Muu keruumenetelmä | collmodeother <a name='collmodeother'></a> |   | collmodes.collmodeother | STRING | [Kentän arvo](#kentän_arvo) |   |
| Tunniste/osoite | collmodeuri <a name='collmodeuri'></a> |   | collmodes.collmodeuri (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Vastausprosentti | resprate <a name='resprate'></a> |   | resprate | STRING | [Kentän arvo](#kentän_arvo) |   |
| Lähdeaineistot | datasources <a name='datasources'></a> | [datasource](#datasource) |  ei haettavissa.  | CONTAINER |   |   |
| Lähdeaineisto | datasource <a name='datasource'></a> |   | datasources.datasource | STRING | [Kentän arvo](#kentän_arvo) |   |
| Painokertoimet | weight <a name='weight'></a> |   | weight | STRING | [Kentän arvo](#kentän_arvo) |   |
| ei painokertoimia | weightyesno <a name='weightyesno'></a> |   | weightyesno | BOOLEAN |   |   |
| Sisällöllinen muokkaus | dataprosessing <a name='dataprosessing'></a> |   | dataprosessing | STRING | [Kentän arvo](#kentän_arvo) |   |
| Tiedostot | collsize <a name='collsize'></a> |   | collsize | STRING | [Kentän arvo](#kentän_arvo) |   |
| Täydellisyys | complete <a name='complete'></a> |   | complete | STRING | [Kentän arvo](#kentän_arvo) |   |
| Huomioitavaa | datasetnotes <a name='datasetnotes'></a> |   | datasetnotes | STRING | [Kentän arvo](#kentän_arvo) |   |
| Arvioinnit | appraisals <a name='appraisals'></a> | [appraisal](#appraisal) |  ei haettavissa.  | CONTAINER |   |   |
| Arviointi | appraisal <a name='appraisal'></a> |   | appraisals.appraisal | RICHTEXT |   |   |
| Käytön ja kuvailun oheismateriaalit | relatedmaterials <a name='relatedmaterials'></a> | [relatedmaterial](#relatedmaterial) |  ei haettavissa.  | CONTAINER |   |   |
| Oheismateriaalit | relatedmaterial <a name='relatedmaterial'></a> |   | relatedmaterials.relatedmaterial | STRING | [Kentän arvo](#kentän_arvo) |   |
| Linkit tietoarkiston ulkopuoliseen materiaaliin | othermaterials <a name='othermaterials'></a> | [othermaterialuri](#othermaterialuri), [othermateriallabel](#othermateriallabel), [othermaterialtext](#othermaterialtext) |  ei haettavissa.  | CONTAINER |   |   |
| Uri | othermaterialuri <a name='othermaterialuri'></a> |   | othermaterials.othermaterialuri | STRING | [Kentän arvo](#kentän_arvo) |   |
| Lyhyt kuvaus | othermateriallabel <a name='othermateriallabel'></a> |   | othermaterials.othermateriallabel | STRING | [Kentän arvo](#kentän_arvo) |   |
| Tarkka kuvaus | othermaterialtext <a name='othermaterialtext'></a> |   | othermaterials.othermaterialtext | STRING | [Kentän arvo](#kentän_arvo) |   |
| Julkaisuihin liittyviä huomioita | publicationcomments <a name='publicationcomments'></a> | [publicationcomment](#publicationcomment) |  ei haettavissa.  | CONTAINER |   |   |
| Julkaisuihin liittyvä huomio | publicationcomment <a name='publicationcomment'></a> |   | publicationcomments.publicationcomment | STRING | [Kentän arvo](#kentän_arvo) |   |
| Aineistomuuttujat | studyvariables <a name='studyvariables'></a> | [variableslanguage](#variableslanguage), [variables](#variables), [variablesfile](#variablesfile), [variablesfilepath](#variablesfilepath) |  ei haettavissa.  | CONTAINER |   |   |
| Muuttujat | variables <a name='variables'></a> |   | studyvariables.variables (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Kieli | variableslanguage <a name='variableslanguage'></a> |   | studyvariables.variableslanguage (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
|   | variablesfile <a name='variablesfile'></a> |   | studyvariables.variablesfile (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Muuttujatiedoston polku | variablesfilepath <a name='variablesfilepath'></a> |   | studyvariables.variablesfilepath (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
|   | files <a name='files'></a> | [filepath](#filepath), [filelanguage](#filelanguage), [filedescription](#filedescription), [filecomment](#filecomment) | files | REFERENCECONTAINER | [Referenssiarvo](#rerefenssiarvo) | REVISION (STUDY_ATTACHMENT)  |
| Tiedostopolku | filepath <a name='filepath'></a> |   | files.filepath (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Tiedoston kieli | filelanguage <a name='filelanguage'></a> |   | files.filelanguage (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Virallinen selite | filedescription <a name='filedescription'></a> |   | files.filedescription (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Kommentti | filecomment <a name='filecomment'></a> |   | files.filecomment (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Tiedostoihin liittyvät huomautukset | allfilesnotes <a name='allfilesnotes'></a> |   | allfilesnotes | STRING | [Kentän arvo](#kentän_arvo) |   |
| Koodikirjan liitteet | cbattachments <a name='cbattachments'></a> | [cbattachmentlocation](#cbattachmentlocation), [cbattachmenttitle](#cbattachmenttitle) |  ei haettavissa.  | CONTAINER |   |   |
| Tiedosto | cbattachmentlocation <a name='cbattachmentlocation'></a> |   | cbattachments.cbattachmentlocation | STRING | [Kentän arvo](#kentän_arvo) |   |
| Kuvaus | cbattachmenttitle <a name='cbattachmenttitle'></a> |   | cbattachments.cbattachmenttitle | STRING | [Kentän arvo](#kentän_arvo) |   |
| Tunnisteet | packages <a name='packages'></a> | [package](#package), [packageurn](#packageurn), [packageversion](#packageversion) |  ei haettavissa.  | CONTAINER |   |   |
| output | package <a name='package'></a> |   | packages.package | SELECTION | [Valintakentän arvo (literaali)](#valintakentän_arvo_literaali) | <table><thead><tr><th>Arvo</th></tr></thead><tbody><tr><td>DDI-xml-fi</td></tr><tr><td>DDI-xml-en</td></tr><tr><td>DDI-xml-sv</td></tr><tr><td>AIP</td></tr><tr><td>DIP</td></tr></tbody></table> |
| URN | packageurn <a name='packageurn'></a> |   | packages.packageurn | STRING | [Kentän arvo](#kentän_arvo) |   |
| Versio | packageversion <a name='packageversion'></a> |   | packages.packageversion | STRING | [Kentän arvo](#kentän_arvo) |   |
| Aineiston luovutus | dissemination <a name='dissemination'></a> |   | dissemination | SELECTION | [Valintakentän arvo](#valintakentän_arvo) | <table><thead><tr><th>Arvo</th><th>Otsikko</th></tr></thead><tbody><tr><td>1</td><td>Ailan kautta</td></tr><tr><td>2</td><td>Muu tapa</td></tr></tbody></table> |
| Aineiston tuottaneet tahot | producers <a name='producers'></a> | [organisation](#organisation), [organisationabbr](#organisationabbr), [agency](#agency), [agencyabbr](#agencyabbr), [section](#section), [sectionabbr](#sectionabbr), [producerrole](#producerrole), [projectnr](#projectnr) |  ei haettavissa.  | CONTAINER |   |   |
| Organisaatio | organisation <a name='organisation'></a> |   | collectors.organisation | SELECTION |   | tyyppi on REFERENCE arvot referenssissä organisation_ref |
| Organisaation lyhenne | organisationabbr <a name='organisationabbr'></a> |   | collectors.organisationabbr (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Yksikkö | agency <a name='agency'></a> |   | collectors.agency | SELECTION |   | tyyppi on REFERENCE arvot referenssissä agency_ref |
| Yksikön lyhenne | agencyabbr <a name='agencyabbr'></a> |   | collectors.agencyabbr (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Osasto tai ryhmä | section <a name='section'></a> |   | collectors.section | SELECTION |   | tyyppi on REFERENCE arvot referenssissä section_ref |
| Osaston tai ryhmän lyhenne | sectionabbr <a name='sectionabbr'></a> |   | collectors.sectionabbr (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Rooli | producerrole <a name='producerrole'></a> |   | producers.producerrole | SELECTION | [Valintakentän arvo](#valintakentän_arvo) | <table><thead><tr><th>Arvo</th><th>Otsikko</th></tr></thead><tbody><tr><td>1</td><td>Rahoittaja</td></tr><tr><td>2</td><td>Projekti</td></tr></tbody></table> |
| Projektinumero | projectnr <a name='projectnr'></a> |   | producers.projectnr | STRING | [Kentän arvo](#kentän_arvo) |   |
| Aineiston tekijät | authors <a name='authors'></a> | [authortype](#authortype), [author](#author), [organisation](#organisation), [organisationabbr](#organisationabbr), [agency](#agency), [agencyabbr](#agencyabbr), [section](#section), [sectionabbr](#sectionabbr) |  ei haettavissa.  | CONTAINER |   |   |
| Aineiston muut tekijät | otherauthors <a name='otherauthors'></a> | [otherauthortype](#otherauthortype), [author](#author), [otherauthorgroup](#otherauthorgroup), [organisation](#organisation), [organisationabbr](#organisationabbr), [agency](#agency), [agencyabbr](#agencyabbr), [section](#section), [sectionabbr](#sectionabbr) |  ei haettavissa.  | CONTAINER |   |   |
| Aineiston kerääjät | collectors <a name='collectors'></a> | [authortype](#authortype), [author](#author), [organisation](#organisation), [organisationabbr](#organisationabbr), [agency](#agency), [agencyabbr](#agencyabbr), [section](#section), [sectionabbr](#sectionabbr) |  ei haettavissa.  | CONTAINER |   |   |
| Tyyppi | authortype <a name='authortype'></a> |   | collectors.type | SELECTION | [Valintakentän arvo](#valintakentän_arvo) | <table><thead><tr><th>Arvo</th><th>Otsikko</th></tr></thead><tbody><tr><td>1</td><td>Henkilö</td></tr><tr><td>2</td><td>Organisaatio</td></tr></tbody></table> |
| Muu tekijän tyyppi | otherauthortype <a name='otherauthortype'></a> |   | otherauthors.type | SELECTION | [Valintakentän arvo](#valintakentän_arvo) | <table><thead><tr><th>Arvo</th><th>Otsikko</th></tr></thead><tbody><tr><td>1</td><td>Henkilö</td></tr><tr><td>2</td><td>Organisaatio</td></tr><tr><td>3</td><td>Ryhmä</td></tr></tbody></table> |
| Tekijä | author <a name='author'></a> |   | collectors.author | STRING | [Kentän arvo](#kentän_arvo) |   |
| Ryhmä | otherauthorgroup <a name='otherauthorgroup'></a> |   | otherauthors.otherauthorgroup | STRING | [Kentän arvo](#kentän_arvo) |   |
| Liittyvät mapit | studyRelatedBinders <a name='studyRelatedBinders'></a> |   | Ei haettavissa | REFERENCECONTAINER |   |   |
| Mappinro | binderid <a name='binderid'></a> |   | ei haettavissa | REFERENCE | ei haettavissa |   |
| Mapitetun aineiston kuvaus | binderdescription <a name='binderdescription'></a> |   | ei haettavissa | REFERENCE | ei haettavissa |   |
| Virheet | studyerrors <a name='studyerrors'></a> |   | Ei haettavissa | REFERENCECONTAINER |   |   |
| Pisteet | errorscore <a name='errorscore'></a> |   | ei haettavissa | REFERENCE | ei haettavissa |   |
| Aineoston osa | errordatasetpart <a name='errordatasetpart'></a> |   | ei haettavissa | REFERENCE | ei haettavissa |   |
| Osio | errorpartsection <a name='errorpartsection'></a> |   | ei haettavissa | REFERENCE | ei haettavissa |   |
| Kieli | errorlanguage <a name='errorlanguage'></a> |   | ei haettavissa | REFERENCE | ei haettavissa |   |
| Selite | errorlabel <a name='errorlabel'></a> |   | ei haettavissa | REFERENCE | ei haettavissa |   |
| Herätepäivämäärä | errortriggerdate <a name='errortriggerdate'></a> |   | ei haettavissa | REFERENCE | ei haettavissa |   |
| Herätteen saaja | errortriggerpro <a name='errortriggerpro'></a> |   | ei haettavissa | REFERENCE | ei haettavissa |   |

## STUDY_ATTACHMENT (aineistoliite)

|nimi käyttöliittymässä|kenttäavain|alikentät|indeksinimi|tyyppi|syntaksi|muuta|
|:--|:--|:--|:--|:--|:--|:--|
|   | study <a name='study'></a> |   | study (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
|   | variables <a name='variables'></a> |   | variables (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Uusi tiedosto | newpath <a name='newpath'></a> |   | Ei haettavissa | STRING |   |   |
| Tiedoston polku | file <a name='file'></a> |   | file | STRING | [Kentän arvo](#kentän_arvo) |   |
| PAS | fileaip <a name='fileaip'></a> |   | fileaip | SELECTION | [Valintakentän arvo](#valintakentän_arvo) | <table><thead><tr><th>Arvo</th><th>Otsikko</th></tr></thead><tbody><tr><td>1</td><td>ei tietoa</td></tr><tr><td>2</td><td>ei</td></tr><tr><td>3</td><td>kyllä</td></tr><tr><td>4</td><td>ei relevantti</td></tr></tbody></table> |
| Tyyppi | filecategory <a name='filecategory'></a> |   | filecategory | SELECTION | [Valintakentän arvo](#valintakentän_arvo) | <table><thead><tr><th>Arvo</th><th>Otsikko</th></tr></thead><tbody><tr><td>1</td><td>kyselylomake (quf/arguF tai orig)</td></tr><tr><td>2</td><td>data (daF/arF tai orig)</td></tr><tr><td>3</td><td>syntaksi (syF)</td></tr><tr><td>4</td><td>anonymisointiprosessi (anF/aranF)</td></tr><tr><td>5</td><td>haastattelukysymykset (iqF/ariqf tai orig)</td></tr><tr><td>6</td><td>litteraatioesimerkki(teF/arteF tai orig)</td></tr><tr><td>7</td><td>kirjoitusohjeet (wiF/arwiF tai orig)</td></tr><tr><td>8</td><td>erillinen avovastaustiedosto (avoF/aravoF tai orig)</td></tr><tr><td>9</td><td>haastatteluohjeet (iiF/ariiF tai orig)</td></tr><tr><td>10</td><td>kirjoitusohjeet (wiF/arwiF tai orig)</td></tr><tr><td>11</td><td>litterointiohjeet (tiF/artiF tai orig)</td></tr><tr><td>12</td><td>havainnoinnin ohjeistus (oiF/aroiF tai orig)</td></tr><tr><td>13</td><td>esite tutkittaville (isF/arisF tai orig)</td></tr><tr><td>14</td><td>virikemateriaali (stF/arstF tai orig)</td></tr><tr><td>15</td><td>tutkimuskutsu (riF/arriF tai orig)</td></tr><tr><td>16</td><td>taustatiedot (biF/arbiF tai orig)</td></tr><tr><td>17</td><td>keruupyyntö (crF/arcrF tai orig)</td></tr><tr><td>18</td><td>muut tiedostot</td></tr></tbody></table> |
| Kommentti | filecomment <a name='filecomment'></a> |   | filecomment | STRING | [Kentän arvo](#kentän_arvo) |   |
| Virallinen selite | filedescription <a name='filedescription'></a> |   | filedescription | STRING | [Kentän arvo](#kentän_arvo) |   |
| Ulosluovutus | filedip <a name='filedip'></a> |   | filedip | SELECTION |   | <table><thead><tr><th>Arvo</th><th>Otsikko</th></tr></thead><tbody><tr><td>1</td><td>kyllä</td></tr><tr><td>2</td><td>ei</td></tr><tr><td>3</td><td>ei tietoa</td></tr></tbody></table> |
| Kieli | filelanguage <a name='filelanguage'></a> |   | filelanguage | SELECTION |   | tyyppi on REFERENCE arvot referenssissä filelanguage_ref |
| Epävirallinen selite | filenotes <a name='filenotes'></a> |   | filenotes | STRING | [Kentän arvo](#kentän_arvo) |   |
| Alkuperäinen | fileoriginal <a name='fileoriginal'></a> |   | fileoriginal | SELECTION |   | <table><thead><tr><th>Arvo</th><th>Otsikko</th></tr></thead><tbody><tr><td>1</td><td>kyllä</td></tr><tr><td>2</td><td>ei</td></tr><tr><td>3</td><td>ei tietoa</td></tr></tbody></table> |
| WWW | filepublication <a name='filepublication'></a> |   | filepublication | SELECTION | [Valintakentän arvo](#valintakentän_arvo) | <table><thead><tr><th>Arvo</th><th>Otsikko</th></tr></thead><tbody><tr><td>1</td><td>ei julk.</td></tr><tr><td>2</td><td>eng</td></tr><tr><td>3</td><td>fin</td></tr><tr><td>4</td><td>fin/eng</td></tr><tr><td>5</td><td>fin/sve</td></tr><tr><td>6</td><td>fin/eng/sve</td></tr><tr><td>7</td><td>sve</td></tr></tbody></table> |
| Tiedostohistoria | custom_filehistory <a name='custom_filehistory'></a> |   | Ei haettavissa | REFERENCECONTAINER |   |   |
| Kommentti | history_filecomment <a name='history_filecomment'></a> |   | ei haettavissa | REFERENCE | ei haettavissa |   |

## STUDY_ERROR (aineistovirhe)

|nimi käyttöliittymässä|kenttäavain|alikentät|indeksinimi|tyyppi|syntaksi|muuta|
|:--|:--|:--|:--|:--|:--|:--|
| Aineistonumero | study <a name='study'></a> |   | study | SELECTION |   | tyyppi on REFERENCE arvot referenssissä study_ref |
| Aineiston nimi | studytitle <a name='studytitle'></a> |   | studytitle (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Aineiston osa | errordatasetpart <a name='errordatasetpart'></a> |   | errordatasetpart | SELECTION |   | tyyppi on REFERENCE arvot referenssissä errordatasetpart_ref |
| Selite | errorlabel <a name='errorlabel'></a> |   | errorlabel | STRING | [Kentän arvo](#kentän_arvo) |   |
| Kieli | errorlanguage <a name='errorlanguage'></a> |   | errorlanguage | SELECTION |   | tyyppi on REFERENCE arvot referenssissä errorlanguage_ref |
| Pitkä selite | errornotes <a name='errornotes'></a> |   | errornotes | STRING | [Kentän arvo](#kentän_arvo) |   |
| Osio | errorpartsection <a name='errorpartsection'></a> |   | errorpartsection | SELECTION |   | tyyppi on REFERENCE arvot referenssissä errorpartsection_ref |
| Pisteet | errorscore <a name='errorscore'></a> |   | errorscore | SELECTION | [Valintakentän arvo (literaali)](#valintakentän_arvo_literaali) | <table><thead><tr><th>Arvo</th></tr></thead><tbody><tr><td>1</td></tr><tr><td>2</td></tr><tr><td>3</td></tr><tr><td>4</td></tr><tr><td>5</td></tr></tbody></table> |
| Herätepäivämäärä | errortriggerdate <a name='errortriggerdate'></a> |   | errortriggerdate | DATE | [Aika](#aika) |   |
| Herätteen saaja | errortriggerpro <a name='errortriggerpro'></a> |   | errortriggerpro | SELECTION |   | tyyppi on REFERENCE arvot referenssissä errortriggerpro_ref |

## STUDY_VARIABLE (aineistomuuttuja)

|nimi käyttöliittymässä|kenttäavain|alikentät|indeksinimi|tyyppi|syntaksi|muuta|
|:--|:--|:--|:--|:--|:--|:--|
|   | study <a name='study'></a> |   | study (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
|   | studytitle <a name='studytitle'></a> |   | studytitle (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
|   | variables <a name='variables'></a> |   | variables (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Kieli | language <a name='language'></a> |   | language (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Nimi | varname <a name='varname'></a> |   | varname | STRING | [Kentän arvo](#kentän_arvo) |   |
|   | varid <a name='varid'></a> |   | varid | STRING | [Kentän arvo](#kentän_arvo) |   |
| Selite | varlabel <a name='varlabel'></a> |   | varlabel | STRING | [Kentän arvo](#kentän_arvo) |   |
|   | varinterval <a name='varinterval'></a> |   | varinterval | STRING | [Kentän arvo](#kentän_arvo) |   |
| Kysymystekstit | qstnlits <a name='qstnlits'></a> | [qstnlit](#qstnlit) |  ei haettavissa.  | CONTAINER |   |   |
| Kysymysteksti | qstnlit <a name='qstnlit'></a> |   | qstnlits.qstnlit | STRING | [Kentän arvo](#kentän_arvo) |   |
| Esitekstit | preqtxts <a name='preqtxts'></a> | [preqtxt](#preqtxt) |  ei haettavissa.  | CONTAINER |   |   |
| Esiteksti | preqtxt <a name='preqtxt'></a> |   | preqtxts.preqtxt | STRING | [Kentän arvo](#kentän_arvo) |   |
| Jälkitekstit | postqtxts <a name='postqtxts'></a> | [postqtxt](#postqtxt) |  ei haettavissa.  | CONTAINER |   |   |
| Jälkiteksti | postqtxt <a name='postqtxt'></a> |   | postqtxts.postqtxt | STRING | [Kentän arvo](#kentän_arvo) |   |
| Haastattelijan ohjeet | ivuinstrs <a name='ivuinstrs'></a> | [ivuinstr](#ivuinstr) |  ei haettavissa.  | CONTAINER |   |   |
| Haastattelijan ohje | ivuinstr <a name='ivuinstr'></a> |   | ivuinstrs.ivuinstr | STRING | [Kentän arvo](#kentän_arvo) |   |
| Huomiot | varnotes <a name='varnotes'></a> | [varnote](#varnote) |  ei haettavissa.  | CONTAINER |   |   |
| Huomiot | varnote <a name='varnote'></a> |   | varnotes.varnote | STRING | [Kentän arvo](#kentän_arvo) |   |
| Lisätiedot | vartexts <a name='vartexts'></a> | [vartext](#vartext) |  ei haettavissa.  | CONTAINER |   |   |
| Lisätiedot | vartext <a name='vartext'></a> |   | vartexts.vartext | STRING | [Kentän arvo](#kentän_arvo) |   |
| Tietosuoja-asiat | varsecurities <a name='varsecurities'></a> | [varsecurity](#varsecurity) |  ei haettavissa.  | CONTAINER |   |   |
| Tietosuoja-asiat | varsecurity <a name='varsecurity'></a> |   | varsecurities.varsecurity | STRING | [Kentän arvo](#kentän_arvo) |   |
|   | valuelabels <a name='valuelabels'></a> | [value](#value), [label](#label), [missing](#missing) |  ei haettavissa.  | CONTAINER |   |   |
| Arvojen selitteet | categories <a name='categories'></a> | [value](#value), [label](#label), [stat](#stat), [missing](#missing) |  ei haettavissa.  | CONTAINER |   |   |
|   | value <a name='value'></a> |   | categories.value | STRING | [Kentän arvo](#kentän_arvo) |   |
|   | label <a name='label'></a> |   | categories.label | STRING | [Kentän arvo](#kentän_arvo) |   |
|   | stat <a name='stat'></a> |   | categories.stat | INTEGER | [Kentän arvo](#kentän_arvo) |   |
|   | missing <a name='missing'></a> |   | categories.missing | STRING | [Kentän arvo](#kentän_arvo) |   |
| Statistiikka | statistics <a name='statistics'></a> | [statisticstype](#statisticstype), [statisticsvalue](#statisticsvalue) |  ei haettavissa.  | CONTAINER |   |   |
|   | statisticstype <a name='statisticstype'></a> |   | statistics.statisticstype | SELECTION | [Valintakentän arvo](#valintakentän_arvo) | <table><thead><tr><th>Arvo</th><th>Otsikko</th></tr></thead><tbody><tr><td>vald</td><td>Lukumäärä</td></tr><tr><td>min</td><td>Minimi</td></tr><tr><td>max</td><td>Maksimi</td></tr><tr><td>mean</td><td>Keskiarvo</td></tr><tr><td>stdev</td><td>Keskihajonta</td></tr></tbody></table> |
|   | statisticsvalue <a name='statisticsvalue'></a> |   | statistics.statisticsvalue | REAL |   |   |


## STUDY_VARIABLES (aineistomuuttujat)

|nimi käyttöliittymässä|kenttäavain|alikentät|indeksinimi|tyyppi|syntaksi|muuta|
|:--|:--|:--|:--|:--|:--|:--|
| Aineisto: | study <a name='study'></a> |   | study (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
|   | studytitle <a name='studytitle'></a> |   | studytitle (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Kieli | language <a name='language'></a> |   | language (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
|   | file <a name='file'></a> |   | file (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Tiedosto | filepath <a name='filepath'></a> |   | filepath (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
| Ohjelmisto | software <a name='software'></a> |   | software | STRING | [Kentän arvo](#kentän_arvo) |   |
| Ohjelmistoversio | softwareversion <a name='softwareversion'></a> |   | softwareversion | STRING | [Kentän arvo](#kentän_arvo) |   |
| Nimi | varfileid <a name='varfileid'></a> |   | varfileid | STRING | [Kentän arvo](#kentän_arvo) |   |
| Numero | varfileno <a name='varfileno'></a> |   | varfileno | STRING | [Kentän arvo](#kentän_arvo) |   |
| Tyyppi | varfiletype <a name='varfiletype'></a> |   | varfiletype | STRING | [Kentän arvo](#kentän_arvo) |   |
| Havaintojen lkm. | casequantity <a name='casequantity'></a> |   | casequantity | INTEGER | [Kentän arvo](#kentän_arvo) |   |
| Muuttujien lkm. | varquantity <a name='varquantity'></a> |   | varquantity | INTEGER | [Kentän arvo](#kentän_arvo) |   |
| Muuttujat | variables <a name='variables'></a> | [varlabel](#varlabel) | variables | REFERENCECONTAINER | [Referenssiarvo](#rerefenssiarvo) | REVISION (STUDY_VARIABLE)  |
| Muuttuja | varlabel <a name='varlabel'></a> |   | vargroupvars.varlabel (haettavissa subqueryllä) | REFERENCE | [Subquery](#subquery) |   |
|   | vargroups <a name='vargroups'></a> | [vargrouptitle](#vargrouptitle), [vargroupvars](#vargroupvars), [vargrouptexts](#vargrouptexts) |  ei haettavissa.  | CONTAINER |   |   |
|   | vargrouptitle <a name='vargrouptitle'></a> |   | vargroups.vargrouptitle | STRING | [Kentän arvo](#kentän_arvo) |   |
|   | vargroupvars <a name='vargroupvars'></a> | [varlabel](#varlabel) | vargroups.vargroupvars | REFERENCECONTAINER | [Referenssiarvo](#rerefenssiarvo) | REVISION (STUDY_VARIABLE)  |
|   | vargrouptexts <a name='vargrouptexts'></a> | [vargrouptext](#vargrouptext) |  ei haettavissa.  | CONTAINER |   |   |
| Teksti | vargrouptext <a name='vargrouptext'></a> |   | vargrouptexts.vargrouptext | STRING | [Kentän arvo](#kentän_arvo) |   |
