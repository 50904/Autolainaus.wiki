# Resurssitiedostot

Kuvat ja kuvakkeet kannattaa tallentaa erilliseen resurssitiedostoon, jolloin sovelluksen muuntaminen `exe`-tiedostoksi **PyInstaller**-ohjelmalla yksinkertaistuu. QtDesigner sisältää **Resource Browser** työkalun, jonka avulla resurssitiedosto luodaan:

![designer_ixKOEuKmaQ](https://github.com/user-attachments/assets/952d8c48-4457-4cf4-a54c-d2bfad513413)


Esimerkissä on `user.py` ohjelmaan liittyvä kansio `uiPictures` ja siinä olevista kuvista luotu resurssitiedosto. Klikkaamalla kiintoavain-kuvaketta saadaan näkyviin työkalu, jolla resurssitiedostot luodaan:

![chrome_onTC2cc5Et](https://github.com/user-attachments/assets/91e724be-0294-44fd-ba7e-1e23c6b613ee)

Luodaan uusi resurssitiedosto (1), jonka jälkeen luodaan virtuaalinen alikansio eri tyyppisille resursseille (2). Tämän jälkeen lisätään varsinaiset kuvatiedostot (3).

Resurssitiedosto kannattaa sijoittaa projektin juurihakemistoon. Kuville voi määritellä oman kansion (`uiPictures`), jolloin juuren tiedostomäärä pysyy järkevänä. `Prefix / Path` on resurssitiedoston virtuaalinen kansio, joka mahdollistaa erilaisten resurssien ryhmittelyn. Kuvassa se on `pictures`. Työkalu luo juurihakemistoon tiedoston `userUiResources.qrc`. Käyttöliittymän kääntämisen jälkeen syntyy myös `userUiResources_rc.py`-tiedosto.

Tämän jälkeen resurssitiedostosta voi valita kuvia ja kuvakkeita käyttöliittymän elementeille.

![image](https://github.com/user-attachments/assets/4072cf17-721b-463a-879a-6cecec3b1e0c)


