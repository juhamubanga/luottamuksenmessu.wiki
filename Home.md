# Luottamuksen messu

## Tarkoitus
Tiedottaa verkossa Taizé:n innoittamasta Luottamuksen messusta ja rukoushetkistä  paremmin kuin seurakuntien omilla verkkosivuilla on mahdollista. Luottamuksenmessu -verkkosivu löytyy hakukoneilla useammalla kielellä ja ohjaa etsijän paikkakuntakohtaisiin aika- ja paikkatietoihin. Verkkosivun suunnittelu ja toteutus heijastaa toiminnan arvoja: yksinkertaisuus, yhteisöllisyys, hiljaisuuden viljely.

## Ominaisuudet
### Yksinkertainen
- visuaalisesti yksinkertainen, toteutus mahdollisimman vähillä elementeillä
- tyhjä tila ryhmittelykeinona
- responsiivinen toteutus, sama sisältö skaalautuu erikokoisille näytöille ja päätelaitteille
- yksinkertainen ylläpitää
### Yhteisöllinen
- Puhutteleva suuri otsikkokuva, joka kutsuu katsojaa mukaan
- Sisällössä kutsutaan mukaan tekemään
- Käännetty useammalle kielelle, viestii luottamusta yli rajojen

## Tietosisältö

Luottamuksen messu & rukoushetki
|-1 Kuvaus
|-1 Kalenteri
     |-0..* Tapahtuma
            |-1 Tyyppi (messu,rukoushetki)
            |-1 Ajankohta
            |-1 Paikka (linkki: )
|-0..* Paikka
       |-0..1 Kuva
       |-1 Kuvaus
       |-1 Yhteystiedot
           |-0..1 Osa-alue
           |-1 Nimi
           |-1 Sähköposti
           |-1 Puhelin

|-1 = yhden suhde yhteen, pakollinen |-0..1 = yhden suhde yhteen, ei pakollinen |-0..* =  yhden suhde moneen, ei pakollinen |-1..* yhden suhde moneen, pakollinen eli vähintään 1 oltava 
