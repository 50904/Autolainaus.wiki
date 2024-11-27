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
