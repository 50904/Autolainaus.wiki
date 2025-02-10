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
Jos palautus ei onnistu edellä kuvatulla tavalla, voi käyttää alkuperäistä SQL Power Architect-skriptiä (https://github.com/TiViOpetus/Autolainaus/blob/dev-admin/SQL/createTables.sql) tietokannan taulujen ja laskurien (sekvenssien) luomiseen.

```sql
-- Luo autolainaustietokannan taulut ja laskurit

CREATE TABLE auto (
                rekisterinumero VARCHAR(7) NOT NULL,
                merkki VARCHAR(30) NOT NULL,
                malli VARCHAR(20) NOT NULL,
                vuosimalli CHAR(4) NOT NULL,
                henkilomaara INT,
                CONSTRAINT auto_pk PRIMARY KEY (rekisterinumero)
);
COMMENT ON TABLE auto IS 'Ajoneuvon perustiedot';


CREATE TABLE ryhma (
                ryhma VARCHAR(50) NOT NULL,
                vastuuhenkilo VARCHAR(50),
                CONSTRAINT ryhma_pk PRIMARY KEY (ryhma)
);
COMMENT ON TABLE ryhma IS 'Opiskelijan luokka';
COMMENT ON COLUMN ryhma.ryhma IS 'Ryhmän nimi, esim. auto22B tai henkilökunta';
COMMENT ON COLUMN ryhma.vastuuhenkilo IS 'Vastuuopettaja tai lähiesimies';


CREATE TABLE lainaaja (
                hetu CHAR(11) NOT NULL,
                sahkoposti VARCHAR(30),
                etunimi VARCHAR(50) NOT NULL,
                sukunimi VARCHAR(50) NOT NULL,
                ryhma VARCHAR(50) NOT NULL,
                ajokorttiluokka VARCHAR(6) NOT NULL,
                CONSTRAINT lainaaja_pk PRIMARY KEY (hetu)
);
COMMENT ON TABLE lainaaja IS 'Lainaajan (opiskelija tai ope) perustiedot';
COMMENT ON COLUMN lainaaja.hetu IS 'Kansallinen henkiltunnus';
COMMENT ON COLUMN lainaaja.sahkoposti IS 'Rasekon sähköpostiosoite';
COMMENT ON COLUMN lainaaja.ryhma IS 'Ryhmän nimi, esim. auto22B tai henkilökunta';
COMMENT ON COLUMN lainaaja.ajokorttiluokka IS 'Esim AB tai ABCE';


CREATE SEQUENCE lainaus_lainausnumero_seq;

CREATE TABLE lainaus (
                lainausnumero INTEGER NOT NULL DEFAULT nextval('lainaus_lainausnumero_seq'),
                hetu CHAR(11) NOT NULL,
                rekisterinumero VARCHAR(7) NOT NULL,
                lainausaika TIMESTAMP NOT NULL,
                palautus TIMESTAMP,
                CONSTRAINT lainaus_pk PRIMARY KEY (lainausnumero)
);
COMMENT ON TABLE lainaus IS 'Lainaustapahtuman tiedot';
COMMENT ON COLUMN lainaus.lainausnumero IS 'Lainaustapahtumalle automaattisesti annettava juokseva numero';
COMMENT ON COLUMN lainaus.hetu IS 'Kansallinen henkiltunnus';
COMMENT ON COLUMN lainaus.lainausaika IS 'Päivämäära ja kellonaika, kun auto on otettu lainaan';
COMMENT ON COLUMN lainaus.palautus IS 'Palautuksen päivä ja kellonaika';


ALTER SEQUENCE lainaus_lainausnumero_seq OWNED BY lainaus.lainausnumero;

ALTER TABLE lainaus ADD CONSTRAINT auto_lainaus_fk
FOREIGN KEY (rekisterinumero)
REFERENCES auto (rekisterinumero)
ON DELETE NO ACTION
ON UPDATE NO ACTION
NOT DEFERRABLE;

ALTER TABLE lainaaja ADD CONSTRAINT ryhma_lainaaja_fk
FOREIGN KEY (ryhma)
REFERENCES ryhma (ryhma)
ON DELETE NO ACTION
ON UPDATE NO ACTION
NOT DEFERRABLE;

ALTER TABLE lainaus ADD CONSTRAINT lainaaja_lainaus_fk
FOREIGN KEY (hetu)
REFERENCES lainaaja (hetu)
ON DELETE NO ACTION
ON UPDATE NO ACTION
NOT DEFERRABLE;
```