# Käsitemalli
Tietokannan käsitemalli (ER-kaavio) on seuraava: 

![AutolainausArchitect](https://github.com/user-attachments/assets/634f7e82-31f1-415c-839b-cc83e702a58c)

Tietokanta koostuu kahdesta pääkäsitteestä `lainaaja` ja `auto`. Välittävänä käsitteenä toimii `lainaus` joka yhdistää käsitteet toisiinsa
1-moneen-relaatiolla. Käsitemallia luetaan sanallisesti: "Yhdellä lainaajalla on monta lainausta ja autolla on monta lainausta" Lainaustapahtumassa `lainaus` voi olla kerralllaan vain yksi `lainaaja` ja yksi `auto`. 

# Tietokannan hallintojärjestelmä
Sovelluksen tietokannaksi on ennalta valittu **PostgreSQL**. joka on valmiiksi asennettuna työasemissa. Hallinta tapahtuu **PG-Admin**-ohjelman avulla.

> :bulb: opekoneeseen on asennettu myös PostgreSQL versio 17. Se käyttää porttia `5433` ja salasana on se tuttu vakiosalasana.

> :bulb: Jos SQL Power Architect - ohjelma hukkaa tietokanta-ajureita, poista `pl.ini`-tiedosto ja käynnistä ohjelma uudelleen. Tiedosto on käyttäjän profiilipolussa esim `C:\Users\JoonatanPaijo\pl.ini`. Polkumääritys löytyy ohjelman valikosta: `File - user Preferences - General`

# Moduuli tietokannan käsittelyyn
Autolainaussovellusta varten on tehty moduuli `dbOperation.py`, joka mahdollistaa sovelluksen vaatimien tietokantaoperaatioiden tekemisen

# Tietokannan palauttaminen
Tämänhetkisessä PGAdmin-sovelluksessa on virhe, jonka takia sriptiä, jolla tietokanta luodaa ei voi suorittaa. Myöskään tietokannan varmuuskopiointi ei voi suoraan palauttaa. Tästä syystä tietokanta on luotava uudelleen graafisessa käyttöliittymästä käsin. Seuraavassa kuvassa on oikeat asetukset.

![pgAdmin4_ebGeNvievI](https://github.com/user-attachments/assets/fae71381-6460-4fd7-940b-5343c0bbf2a5)

Graafinen käyttöliittymä luo seuraavan skriptin tietokannan luomiseksi:

```sql
CREATE DATABASE autolainaus
    WITH
    OWNER = postgres
    TEMPLATE = template0
    ENCODING = 'WIN1252'
    LC_COLLATE = 'Finnish_Finland.1252'
    LC_CTYPE = 'Finnish_Finland.1252'
    LOCALE_PROVIDER = 'libc'
    CONNECTION LIMIT = -1
    IS_TEMPLATE = False;
```