# Luottamuksen messu

## Tarkoitus
Tiedottaa verkossa Taizé:n innoittamasta Luottamuksen messusta ja rukoushetkistä paremmin kuin seurakuntien omilla verkkosivuilla on mahdollista. Luottamuksenmessu -verkkosivu löytyy hakukoneilla useammalla kielellä ja ohjaa etsijän paikkakuntakohtaisiin aika- ja paikkatietoihin. Verkkosivun suunnittelu ja toteutus heijastaa toiminnan arvoja: yksinkertaisuus, yhteisöllisyys, hiljaisuuden viljely.

## Ominaisuudet
1. Käännetty useammalle kielelle, viestii luottamusta yli rajojen
2. Responsiivinen toteutus, sama sisältö skaalautuu erikokoisille näytöille ja päätelaitteille
3. Yksinkertainen ylläpitää, vain kalenteritieto muuttuvaa, muu sisältö jokseenkin vakio
4. Visuaalisesti yksinkertainen, toteutus vähillä elementeillä, tyhjä tila ryhmittelykeinona
5. Puhuttelee vierailijaa ja kutsuu mukaan tekemään

## Tietosisältö

    |-1 Kuvaus
    |-1 Kutsu mukaan tekemään
    |-1 Linkit
        |-0..* Linkki
    |-1 Kalenteri
        |-0..* Tapahtuma
               |-1 Tyyppi (messu,rukoushetki)
               |-1 Ajankohta
               |-1 Paikka (google maps -linkki)
    |-0..* Paikka
           |-0..1 Kuva
           |-1 Kuvaus
           |-1..* Yhteystiedot
                  |-0..1 Osa-alue
                  |-1 Nimi
                  |-1 Sähköposti
                  |-1 Puhelin

|-1 = yhden suhde yhteen, pakollinen |-0..1 = yhden suhde yhteen, ei pakollinen |-0..* =  yhden suhde moneen, ei pakollinen |-1..* yhden suhde moneen, pakollinen eli vähintään 1 oltava 

## Avoimia kysymyksiä

* Mitkä kaikki tapahtumat tulisi olla mukana tällä sivustolla? Taizé:n yhteisö toivoo, että sen nimellä ei luotaisi uutta yhteisöä, vaan sen innoittamana ekumenian hengessä ihmisen toimisivat omissa paikallisseurakunnissaan ja yhteisöissään. Siksi messun nimenä on Luottamuksen messu, eikä esim. Taizé-messu. Toistaseksi mukana ovat Helsingin ja Turun messut, sekä Helsingissä järjestettävät rukoushetket. Muut paikat voivat halutessaan liittyä mukaan toimittamalla paikan ja ajankohtien tiedot toistaseksi osoitteeseen juha.jattu@gmail.com.