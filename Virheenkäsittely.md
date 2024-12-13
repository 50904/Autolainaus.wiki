# Virhetilanteiden generointi ja käsittely
Sovellukseen **PostgreSQL**-tietokannan hallintajärjestelmä generoi virheilmoitukset vääristä tietotyypeistä, puuttuvista pakollisista tiedoista tai
viite-eheys sääntöjen rikkomuksista. Ne pitää saada pääohjelman `adminstrative.py` käyttöön. Tämä edellyttää virhetilanteiden generointia kaikissa kirjastoissa ja moduuleissa joita pääohjelma käyttää. Seuraavassa kaaviossa on kuvattu koko ketju:
