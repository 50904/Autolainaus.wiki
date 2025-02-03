# Säikeistys
Monimutkaiset ja prossesori-intensiiviset toiminnot voivat aiheuttaa käyttöliittymän jäätymisen. Sen estämiseksi sovellus voi käyttää **säikeitä (thread)**.  **Moniajoa (Multitasking)** tukevat käyttöjärjestelmät kuten MacOS, Windows ja Linux mahdollistavat ohjeman eri toimintojen sijoittaminen erillisiksi säikeiksi. Moniajossa prosessori suorittaa hetken jokaista säiettä vuorollaan. Ohjelmistokehittäjä voi tarvitaessa määritellä kuinka usein prosessoriaikaa hänen koodaamansa säie saa. Käyttöjärjestelmä kuitenkin muuttaa ohjelmoijan määrittämiä asetuksia tarpeen mukaan. ESIM. Windows koneessa aktiivisen ikkunan säie saa prosessoriaikaa useammin kuin muut säikeet (foreground boost). 

Windows-maailmassa käytettävät käsitteet

* **Prosessi (process)** on ohjelman tekemä muistivaraus koneen keskusmuistissa, sitä ei suoriteta.
* Säie on ohjelman osa jonka **prosessoriydin (core)** suorittaa.
* Jokaisella ohjelmalla on vähintään yksi säie ns. **pääsäie (thread 0)**, vaikkei ohjelmointikielessä olisikaan säiestyksen tukea
* Jos pääsäikeissä tapahtuu virhe, koko ohjelma kaatuu.
* Pääsäikeessä tapahtuu virhe, koko ohjelma kaatuu.
* Pääsäie voi käynnistää **alisäkeitä (subthread)**, joiden virheet eivät kaada pääsiettä.
* Alisäikeitä luodaan yleensä tiedostonkäsittelyä, video- ja audiovirtaa (stream) varten.
