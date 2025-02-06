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