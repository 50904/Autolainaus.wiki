# Projektin alkutoimet
Projektin aluksi luodaan repositorioon virtuaaliympäristö komennolla `python -m venv venv`. Ympäristö aktivoidaan `venv\script`-hakemistosta komennolla `.\Activate.ps1`. Aktivoinnin jälkeen varmistetaan, että käytetään venv:n python tulkkia. Sen varmistamiseksi voi luoda Python-tiedoston, jolloin tulkki ja sen versiotiedot näkyvät Visual Studio Coden tilarivissä. 

> :bulb: Jos et saa skriptiä suoritettua, muuta koneen asetuksia niin, että skriptien suorittaminen on sallittua. Se tehdään pääkäyttäjän Powershell-ikkunassa komennolla `Set-ExcecutionPolicy -EcecutionPolicy RemoteSigned`. Komento tarvitsee antaa vain kerran. Komento muokkaa Windows-ryhmäkäytäntöä (Group policy) joka oletuksena estää Powershell- skriptien suorittamisen tyäasemassa. Windows- palvelimessa saa oletuksena suorittaa PS-skriptejä.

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
> ❗ Korjaa kuvasta `lending.py` muotoon `user.py`

1. Opiskelijan sovellus, joka mahdollistaa ainoastaan auton lainaamisen ja palauttamisen. Sen pääikkunan sisältö on määritelty tiedostossa `user.ui`. Python kielelle käännetty tiedosto on `user_ui.py ja varsinainen ohjelmatiedosto `user.py`
2. Opettajan sovellus, joka mahdollistaa uusien opiskelijoiden ja autojen rekisteröinnin. Pääikkuna on `administrative.ui`. Python kielelle käännetty tiedosto on `administrative_ui.py` ja varsinainen ohjelmatiedosto `administrative.py`.

Lisäksi sovellukset käyttävät yhteisiä moduuleita, jotka ilmenevät seuraavasta taulukosta:

| Tiedosto | Käyttötarkoitus |
|---|---|
`barcode.py` | Moduuli, joka Muodostaa viivakoodin ja siihen liittyvät tarkisteet. Avaimenperien tulostamiseen.
`chipher.py` | moduuli, jonka funktioiden avulla salataan ja puretaan asetustiedostoissa olevat salasanat
`dbOperations.py` | Moduuli, joka mahdollistaa tietojen lukemisen, tallentamisen ja muuttamisen tietokantapalvelimella.
`identityCheck2.py` | Moduulin henkilötunnusten oikeellisuuden tarkistaminen.
`sound.py` | Moduuli äänipalautteen antamiseen
`settings.json` | Tietokantapalvelimen asetukset on tallennettu JSON-objektiin 

Moddulit on tallennettu kirjastoiksi kansioon `lendingModules`. Jotta kansiota voi käyttää kirjastona sinne on luotava `__init__.py` -tiedosto.

Tiedostojen väliset riippuvuudet ilmenevät seuraavasta kaaviosta:


![Riippuvuudet-Moddulit drawio](https://github.com/user-attachments/assets/ef89e289-276b-4678-ac08-3b43021bfa5f)



