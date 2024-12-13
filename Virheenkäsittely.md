# Virhetilanteiden generointi ja käsittely
Sovellukseen **PostgreSQL**-tietokannan hallintajärjestelmä generoi virheilmoitukset vääristä tietotyypeistä, puuttuvista pakollisista tiedoista tai
viite-eheys sääntöjen rikkomuksista. Ne pitää saada pääohjelman `adminstrative.py` käyttöön. Tämä edellyttää virhetilanteiden generointia kaikissa kirjastoissa ja moduuleissa joita pääohjelma käyttää. Seuraavassa kaaviossa on kuvattu koko ketju:


`dbOperations.py`-moduulissa on määriteltävä virhetilanne (raise error), jotta virhetieto välittyy pääohjelmalle `administrative.py`. Siellä ei enää saa käyttää `raise`-komentoa, koska se johtaisi ajoaikaiseen virheeseen. Pääohjelma reagoi virheeseen luomalla `msgBox`-olion.

Sama tilanne pätee myös kaikkiin muihin moduuleihin, joita sovellus käyttää. Jos niissä on generoitu virheilmoituksia, ne pitää muistaa välittää `raise`-komennolla pääohjelmalle käsiteltäväksi.

Koodikatkelmassa on `dbOperations.py`-moduulin koodi, joka välittää virheen pääohjelmalle. Se perii yleisen sisään rakennetun `Error`-luokan sekä `psycopg2`-kirjastossa määritellyn `Error`-luokan ominaisuudet

```python
# Jos tapahtuu virhe, välitetään se luokkaa käyttävälle ohjelmalle
        except (Exception, psycopg2.Error) as e:
            raise e  
```