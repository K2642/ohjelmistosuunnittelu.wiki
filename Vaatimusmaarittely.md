# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](Asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions))
* [Sidosryhmäkuva](Sidosryhmäkuva (Stakeholder map))
* [Asiakaspolku](Asiakaspolku (Customer Journey))
* [Yleinen käyttötapaus](Yleiset käyttötapaukset (General Use Cases))
* [Yleiset toiminnalliset vaatimukset](Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements))
* [Yleiset ei-toiminnalliset vaatimukset](Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements))
* [Palvelu MockUp](Palvelu MockUp-prototyyppi)
* [Tärkeimmät ominaisuudet](Tärkeimmät tunnistetut ominaisuudet (Features))
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus
Toimeksiantona on rakentaa vaatimusmäärittely Jyväskylän Ammattikorkeakoulun opinnäytetyö käsittely- ja arvosteluprosessiin. Tavoitteena on muokata koko opinnäytetyön arvioimisprosessi sähköiseksi.


### Palvelukuvaus
Jyväskylän Ammattikorkeakoulusta valmistumiseen vaaditaan opinnäytetyö. Opinnäytetyön arviointiprosessi tehdään tällä hetkellä manuaalisesti.

Tavoitteena olisi saada aikaan sähköinen palvelu, mitä voisi hyödyntää kaikissa koulutusyksiköissä. Näin opinnäytetöitä olisi helpompi arvioida, sekä opinnäytetöistä saatuja arvosanoja on helpompi arkistoida ja silmäillä.

Arviointityökalun ominaisuuksia:

* pystyä tallentamaan opinnäytetyöhön osallistuvien nimet ja yhteystiedot
* lähettää ja vastaanottaa kommentteja ja opinnäytetyön korjattuja versioita
* laskea saatujen arvioiden mukaan painotettu keskiarvo

### Vaatimusmäärittelytyön tilaaja

Karo Saharinen

### Vaatimusmäärittelyn toimittaja

Minä

## Asiakastarina

Opiskelija X on sopinut työnantajan kanssa opinnäytetyön tekemisestä ja esittää ehdotuksen koulutusvastaavalle. Koulutusvastaava hyväksyy aiheen ja määrää työlle kaksi ohjaajaa.

Opiskelija X tekee työtään sovitussa aikataulussa ja kun se alkaa olemaan valmis hän lähettää sen ohjaajalle 1, joka arvioi sen uudella arviointityökalulla. Arviointityökalu sitten lähettää tiedot opinnäytetyöstä opiskelijalle itselleen, työn tilaajalle, 1. ja 2. ohjaajalle, sekä vertaisarvioijalle.

Tämän jälkeen jokainen arvioija käy kirjaamassa oman arvionsa työkaluun. Kun arvioit on saatu, työkalu laskee keskiarvon opinnäytetyölle. Tämän jälkeen opinnäytetyö arvioidaan vielä palaverissa, minkä perusteella opiskelija X saa numeron opinnäytetyöstään.

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

* Opiskelijat
  * [profiili 1](https://github.com/K2642/ohjelmistosuunnittelu/wiki/Profiili-1)
  * [profiili 2](https://github.com/K2642/ohjelmistosuunnittelu/wiki/Profiili-2)
* Vertaisarvioijat
  * [profiili 3](https://github.com/K2642/ohjelmistosuunnittelu/wiki/Profiili-3)
* Ohjaajat
  * [profiili 4](https://github.com/K2642/ohjelmistosuunnittelu/wiki/Profiili-4)
* Toimeksiantaja
  * [profiili 5](https://github.com/K2642/ohjelmistosuunnittelu/wiki/Profiili-5)
* Mahdolliset ongelmien aiheuttajat
  * [profiili 6](https://github.com/K2642/ohjelmistosuunnittelu/wiki/Profiili-6)

## Sidosryhmäkuva (Stakeholder map)


[[https://github.com/K2642/ohjelmistosuunnittelu/blob/master/sidosryhma1.png]]

## Asiakaspolku (Customer Journey)

[[https://github.com/K2642/ohjelmistosuunnittelu/blob/master/asiakaspolku.png]]


## Yleiset käyttötapaukset (General Use Cases)

* [Sisäänkirjautuminen](https://github.com/K2642/ohjelmistosuunnittelu/wiki/Use-Case-1)
* [Työn lataaminen](https://github.com/K2642/ohjelmistosuunnittelu/wiki/Use-Case-2)




## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ001 | Täytyy voida kirjautua Asio- tunnuksilla |
| REQ002 | Kielivalinnat (englanti,suomi,ruotsi) | 
| REQ003 | Työtä ei voi palauttaa kirjautumatta |  
| REQ004 | Työn palautuksesta kuittaus | 
| REQ005 | Opinnäytetyö koko ajan luettavissa |  
| REQ006 | Järjestelmän täytyy pystyä ilmoittamaan jos tarkastus jää "roikkumaan" |  
| REQ007 | Jokaisesta arvioinnista tulee kuittaus |  
| REQ008 | Muokkausmahdollisuus(esim. uusi ohjaaja) |  
| REQ009 | Mahdollisuus lukea opinnäytetyötä ilman, että lataa sen aina koneelle |  
| REQ0010 | Mahdollisuus poistaa opinnäytetyö järjestelmästä esim. jos opiskelijalla tapahtuu jotain |  



## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ001 | Palvelun täytyy toimia kaikilla selaimilla | 
| REQ002 | Palvelun pitää toimia kaikkialla |  
| REQ003 | Palvelun tulee ilmoittaa kaikille osapuolille muutoksista | 
| REQ004 | Palvelu ei saa kaatua, niin että tiedot häviää | 
| REQ005 | Ylläpito|  

### Suorituskyky? (Performance)

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ001 | Täytyy hakea tiedot nopeasti |  
| REQ002 | Toimii vaikka paljon käyttäjiä samaan aikaan |  

### Luotettavuus?

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ001 | Varmuuskopioita tarpeeksi | 



### Tietoturva?

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ001 | Yhteys aina salattu | 
| REQ002 | Backuppeja säännöllisin väliajoin |  


## Palvelu MockUp-prototyyppi




![](https://github.com/K2642/ohjelmistosuunnittelu/blob/master/etusivu.PNG)
[Mockup](https://ninjamock.com/s/N3KKL)

## Tärkeimmät tunnistetut ominaisuudet (Features)



| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1 (sisäänkirjautuminen)](https://github.com/K2642/ohjelmistosuunnittelu/wiki/Ominaisuus-1) | Erittäin tärkeä| Pakko toimia sovitulla tavalla |
| [Ominaisuus 2 (työn lataaminen järjestelmään)](https://github.com/K2642/ohjelmistosuunnittelu/wiki/Ominaisuus-2) |Erittäin tärkeä | Tulee tukea eri tiedostomuotoja|
| [Ominaisuus 3 (arviointi)](https://github.com/K2642/ohjelmistosuunnittelu/wiki/Ominaisuus-3) |Tärkeä | Tärkeää noudattaa sovittua kaavaa |



# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet



*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 

