# Säikeistys
Monimutkaiset ja prossesori-intensiiviset toiminnot voivat aiheuttaa käyttöliittymän jäätymisen. Sen estämiseksi sovellus voi käyttää **säikeitä (thread)**.  **Moniajoa (Multitasking)** tukevat käyttöjärjestelmät kuten MacOS, Windows ja Linux mahdollistavat ohjeman eri toimintojen sijoittaminen erillisiksi säikeiksi. Moniajossa prosessori suorittaa hetken jokaista säiettä vuorollaan. Ohjelmistokehittäjä voi tarvitaessa määritellä kuinka usein prosessoriaikaa hänen koodaamansa säie saa. Käyttöjärjestelmä kuitenkin muuttaa ohjelmoijan määrittämiä asetuksia tarpeen mukaan. ESIM. Windows koneessa aktiivisen ikkunan säie saa prosessoriaikaa useammin kuin muut säikeet (foreground boost). 

Windows-maailmassa käytettävät käsitteet

* **Prosessi (process)** on ohjelman tekemä muistivaraus koneen keskusmuistissa, sitä ei suoriteta.
* Säie on ohjelman osa jonka **prosessoriydin (core)** suorittaa.
* Jokaisella ohjelmalla on vähintään yksi säie ns. **pääsäie (thread 0)**, vaikkei ohjelmointikielessä olisikaan säiestyksen tukea.
* Jos pääsäikeissä tapahtuu virhe, koko ohjelma kaatuu.
* Pääsäie voi käynnistää **alisäkeitä (subthread)**, joiden virheet eivät kaada pääsiettä.
* Alisäikeitä luodaan yleensä tiedostonkäsittelyä, video- ja audiovirtaa (stream) varten.

QThread-säikeistys
PySide6-sovelluksissa kannattaa käyttää Qt:n omaa säikeistystä. Se saadaan käyttöön ottamalla QThreadPool ja Slot osaksi sovellusta. Toiminnolle, jota halutaan suorittaa omana säikeenään, luodaan slotti. Sen lisäksi luodaan toinen slotti, joka muodostaa säikeen ja puolestaan kutsuu ensimmäistä slottia, joka suorittaa varsinaisen toiminnon. Seuraavassa esimerkissä toistetaan wav-tiedosto omana säikeenään, jolloin käyttöliittymä pysyy responsiivisena myös äänitiedoston toiston aikana. playWavFile(self)-metodi on määritelty slotiksi käyttämällä erillistä dekoraattoria @Slot(). Tämä on varsinainen äänitiedoston toistorutiini. Sitä kutsutaan toisesta metodista playWavFileThread(self), joka luo säikeen, jossa kutsutaan playWavFile(self)-metodia.

```Python
# PYSIDE6-MALLINE SOVELLUKSEN PÄÄIKKUNAN LUOMISEEN
# KÄÄNNETYSTÄ KÄYTTÖLIITTYMÄTIEDOSTOSTA (mainWindow_ui.py)
# =====================================================

# KIRJASTOJEN JA MODUULIEN LATAUKSET
# ----------------------------------
import os # Polkumääritykset
import sys # Käynnistysargumentit

from PySide6 import QtWidgets # Qt-vimpaimet
from PySide6.QtCore import QThreadPool, Slot # Säikeistys ja Slot-dekoraattori
from threadedSound_ui import Ui_MainWindow # Käännetyn käyttöliittymän luokka

from lendingModules import sound # Äänipalaute

# Määritellään luokka, joka perii QMainWindow- ja Ui_MainWindow-luokan
class MainWindow(QtWidgets.QMainWindow, Ui_MainWindow):
    """A class for creating main window for the application"""
    
    # Määritellään olionmuodostin ja kutsutaan yliluokkien muodostimia
    def __init__(self):
        super().__init__()

        # Luodaan säievaranto (thread pool)
        self.threadPool = QThreadPool()

        # Luodaan käyttöliittymä konvertoidun tiedoston perusteella MainWindow:n ui-ominaisuudeksi. Tämä suojaa lopun MainWindow-olion ylikirjoitukselta, kun ui-tiedostoa päivitetään
        self.ui = Ui_MainWindow()

        # Kutsutaan käyttöliittymän muodostusmetodia setupUi
        self.ui.setupUi(self)

        # OHJELMOIDUT SIGNAALIT
        # ---------------------
        
        # Kun Lainaaja-kentästä poistutaan soitetaan äänitiedosto readKey.WAV
        self.ui.lenderLineEdit.returnPressed.connect(self.playWavFileThread)

    # OHJELMOIDUT SLOTIT
    # ------------------


    # Soitetaan äänitiedosto, huom! @Slot() dekoraattori
    # Äänelle luodaan oma slot dekoraattoria käyttäen, jotta säikeistys
    # onnistuu. Jos yritetään kutsua suoraan sound.playWav-metodia, sen suoritus
    # jäädyttää käyttöliittumän. Tästä syystä on tehty erillinen slot, jota ei kutsuta
    # suoraan vaan playWavFileThread slotin kautta.

    @Slot()
    def playWavFile(self):
        sound.playWav('sounds\\readKey.WAV')

    # Luodaan säie, joka suorittaa äänitiedoston soittamisen   
    @Slot()
    def playWavFileThread(self):
        self.ui.carLineEdit.setFocus()
        self.threadPool.start(self.playWavFile)


# Luodaan sovellus
app = QtWidgets.QApplication(sys.argv)

# Luodaan objekti pääikkunalle ja tehdään siitä näkyvä
window = MainWindow()
window.show()

# Käynnistetään sovellus ja tapahtumienkäsittelijä
app.exec()

    
Pages 12
Find a page…
[Home](https://github.com/TiViOpetus/Autolainaus/wiki)
[Käyttöliittymän automatisointia](https://github.com/TiViOpetus/Autolainaus/wiki/K%C3%A4ytt%C3%B6liittym%C3%A4n-automatisointia)
[Käännetty UI‐tiedosto](https://github.com/TiViOpetus/Autolainaus/wiki/K%C3%A4%C3%A4nnetty-UI%E2%80%90tiedosto)
[Resurssit](https://github.com/TiViOpetus/Autolainaus/wiki/Resurssit)
[Salauskirjasto](https://github.com/TiViOpetus/Autolainaus/wiki/Salauskirjasto)
[Signal‐Slot](https://github.com/TiViOpetus/Autolainaus/wiki/Signal%E2%80%90Slot)
[Sovelluksen asetukset](https://github.com/TiViOpetus/Autolainaus/wiki/Sovelluksen-asetukset)
[SQL‐injektio](https://github.com/TiViOpetus/Autolainaus/wiki/SQL%E2%80%90injektio)
[Säikeistys](https://github.com/TiViOpetus/Autolainaus/wiki/S%C3%A4ikeistys)
[Säikeistys](https://github.com/TiViOpetus/Autolainaus/wiki/S%C3%A4ikeistys#s%C3%A4ikeistys)
[QThread-säikeistys](https://github.com/TiViOpetus/Autolainaus/wiki/S%C3%A4ikeistys#qthread-s%C3%A4ikeistys)
[Testaus](https://github.com/TiViOpetus/Autolainaus/wiki/Testaus)
[Tietokanta](https://github.com/TiViOpetus/Autolainaus/wiki/Tietokanta)
[Virheenkäsittely](https://github.com/TiViOpetus/Autolainaus/wiki/Virheenk%C3%A4sittely)
Clone this wiki locally
https://github.com/TiViOpetus/Autolainaus.wiki.git
Footer
© 2025 GitHub, Inc.
Footer navigation
[Terms](https://docs.github.com/site-policy/github-terms/github-terms-of-service)
[Privacy](https://docs.github.com/site-policy/privacy-policies/github-privacy-statement)
[Sec](https://github.com/security)
```