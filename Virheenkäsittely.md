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

Pääohjelmassa tietokantamoduulin lähettämään virheilmoitukseen reagoidaan seuraavasti:

```python
  # Kutsutaan tallennusmetodia
        try:
            dbConnection.addToTable(tableName, vehicleDictionary)

        # Virheen tapahtuessa avataan msgBox openWarningt-metodin avulla
        except Exception as e:
            self.openWarning('Tallennus ei onnistunut', str(e))
```

Kun virheilmoitus näytetään käyttäjälle, se pitää muuttaa merkkijonoksi, koska virheilmoituksessa saattaa olla numeroita ja totuusarvoja.

Virheilmoitusdialogin koodi voidaan toteuttaa seuraavasti:

```python
   # Malli mahdollista virheilmoitusta varten
    def openWarning(self, title: str, text:str) -> None: 
        """Opens a message box for errors

        Args:
            title (str): The title of the message box
            text (str): Error message
        """
        msgBox = QtWidgets.QMessageBox()
        msgBox.setIcon(QtWidgets.QMessageBox.Critical)
        msgBox.setWindowTitle(title)
        msgBox.setText('Tapahtui vakava virhe')
        msgBox.setDetailedText(text)
        msgBox.setStandardButtons(QtWidgets.QMessageBox.Ok)
        msgBox.exec()
```