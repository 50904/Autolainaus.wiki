# Projektin alkutoimet
Projektin aluksi luodaan repositorioon virtuaaliympäristö komennolla `python -m venv venv`. Ympäristö aktivoidaan `venv\script`-hakemistosta komennolla `.\Activate.ps1`. Aktivoinnin jälkeen varmistetaan, että käytetään venv:n python tulkkia. Sen varmistamiseksi voi luoda Python-tiedoston, jolloin tulkki ja sen versiotiedot näkyvät Visual Studio Coden tilarivissä.

Virtuaaliympäristön luonnin jälkeen päivitetään pakettienhallintasovellus **pip** kommennolla `python -m pip install --
upgrade pip`

Kun pakettien hallinta on päivitetty asennetaan **PySide6**:n kirjastosta komennolla `pip install PySide6`. Uusien kirjastojen latauksen jälkeen päivitetään `requirements.txt`-tiedosto komennolla `pip freeze > requirements.txt`. Muut sovelluskehittäjät voivat tämän jälkeen päivittää oman repositorionsa riippuvuudet kommennolla `pip install -r requirements.txt`

# Käyttöliittymätiedoston kääntäminen Python-koodiksi
Visual Studio Code -laajennus **Qt for python** mahdollistaa `.ui`-tiedostojen automaattisen konvertoinnin. Jos laajennus ei käynnisty: 

1. Sulje Visual Studio Code
2. Avaa se uudelleen
3. Tallenna ui-tiedosto QtDesignerissa uudelleen. Varmista, että tallennuskansio on VSCodessa projektin juurikansio.
4. Kuittaa laajennukset ilmoitusikkuna OK-painikkeella.

Jos `_ui.py`-tiedostoa ei muodostu, sen voi myös tehdä kometoriviltä `pyside6-uic tiedosto.ui -o tiedosto_ui.py`, jossa `tiedosto` on Qtdesignerin käyttöliittymätiedosto nimi.

# Sovelluksen moduulirakenne

Ohjelmisto hyödyntää **PostgreSQL**-tietokantapalvelinta. Siinä on kaksi erillistä sovellusta:


![Riippuvuudet-Sovellukset drawio](https://github.com/user-attachments/assets/2c99fd47-f921-491f-be7c-cb96b8e195d7)

1. Opiskelijan sovellus, joka mahdollistaa ainoastaan auton lainaamisen ja palauttamisen. Sen pääikkunan sisältö on määritelty tiedostossa `vechileLending.ui`. Python kielelle käännetty tiedosto on `vechileLending_ui.py ja varsinainen ohjelmatiedosto `vechileLending.py`
2. Opettajan sovellus, joka mahdollistaa uusien opiskelijoiden ja autojen rekisteröinnin. Pääikkuna on `administrative.ui`. Python kielelle käännetty tiedosto on `administrative_ui.py` ja varsinainen ohjelmatiedosto `administrative.py`.

Lisäksi sovellukset käyttävät yhteisiä moduuleita, jotka ilmenevät seuraavasta taulukosta:

| Tiedosto | Käyttötarkoitus |
|---|---|
`chipher.py` | moduuli, jonka funktioiden avulla salataan ja puretaan asetustiedostoissa olevat salasanat
`settings.json` | Tietokantapalvelimen asetukset on tallennettu JSON-objektiin 

Tiedostojen väliset riippuvuudet ilmenevät seuraavasta kaaviosta:


![Riippuvuudet-Moddulit drawio](https://github.com/user-attachments/assets/d1b8aca8-33de-4983-be74-dbee5dca75a2)



