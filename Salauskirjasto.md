# Salauskirjasto
Salasanoja ei pitäisi koskaan tallentaa sovelluksen asetuksiin **selväkielisessä (plain text)**-muodossa. Python- kirjasto `cryptography`- mahdollistaa tiedostojen ja yksittäisten merkkijonojen salaamisen. Salatusta tekstistä käytetään termiä **salateksti (cryptotext)**. Salausta voidaan periaatteessa tehdä kahdella eri tekniikalla: **symmetrinen** tai **asymmetrinen** salauksella. Symmetrinen salausta ele ns. salaisen avaimen salausta tehdään siten, että salaamaton ns. selkoteksti muutetaan salakieliseksi kryptotekstiksi käyttämällä salausfunktiota ja salausavainta. Salakielinen teksti muutetaan takaisin selkotekstiksi salausfunktion käänteisfunktiolla käyttäen samaa avainta.

> 🗝️ Klassisin salaus lienee **Caesar**, jota Rooman keisarin Julius Caesarin kerrotaan käyttäen viesteissään roomalaisille sotapäälliköille. Esim. Viestin sisältö on selkotekstinä "MOI" salausfunktiona on yhteenlasku (+) ja avaimena on luku kolme. Salattaessa siirretään kirjaimin aakkosissa avaimen verran eteenpäin: "PRL" Viesti puretaan käänteisfunktiolla, joka on vähennyslasku (-) jolloin "PRL":stä saadaan alkuperäinen "MOI"

Asymmetrinen salaus taas perustuu funktioihin, joilla ei ole olemassa käänteisfunktiota. Silloin salusta ei voi purkaa enää sillä avaimella, jolla salaus on tehty. Tarvitaan toinen funktio ja toinen avain, jolla salaus puretaan. Avainta, jolla salakirjoitetaan kutsutaan **julkiseksi avaimeksi (public key** ja avainta, jolla purkaminen tapahtuuu **yksityisavaimeksi (private key)** Teknologia perustuvat matemaatikkojen Rivest, Shamir ja Adelman tekemisiin alkuluku (prime number) tutkimuksiin.

## Cryptography-kirjasto
Kirjasto on ulkoinen kirjasto, joka asennetaan kommennolla `pip install cryptography` ja se kannattaa samantien lisätä `requirements.txt`-tiedostoon. Kirjastossa on **Fernet**-salaus symmetrinen, seim. tallennettavien salasanojen, suojaukseen. Asymmetriseen salaukseen voi käyttää **RSA**-salausta, joka sisältää myös työkalut käyttäjän luotettavaan tunnistamiseen.

> :bulb: Tavanomaiseen sähköpostin tai tiedostojen salauksen kannattaa käyttää **GPG-WIN**-sovellusta. Sen mukana tulee pdf-ohje, jossa on kerrottu hauskasti erilaisista salaustekniikoista ja niiden toiminnasta. 
https://www.gpg4win.org/ Mac-käyttäjät löytävät vastaavat työkalut osoitteesta: https://gpgtools.org/

### Fernet-salaus 
Kirjastossa löytyvästä `fernet`-moduulista löytyy `Fernet`-luokka, jonka avulla voidaan suorittaa salaaminen, salauksen purkaminen sekä luoda oikean mittainen avain. Salaus käyttää tavukoodia (byte), jotta salausavaimen merkit ja salakirjoitettavan tekstin merkit ovat suoraan matemaattisesti yhdistettävissä loogisilla operaatioilla.

Seuraavassa esimerkissä on koodi, joka salakirjoittaa ja purkaa salasanan:

```python
# KIRJASTOJEN JA MODUULIEN LATAUS
# -------------------------------

# Fernet
from cryptography import fernet

# Luodaan oikean mittainen salausavain
chipherKey = fernet.Fernet.generate_key()

# Määritellään salausalgoritimi käyttämällä luotua avainta
chipher = fernet.Fernet(chipherKey)

# Määritellään teksti tavuiksi (8 bit)
plainPassword = b'Q2werty7'

# Suoritetaan salaus
encryptedPassword = chipher.encrypt(plainPassword)

print('Salatussa muodossa:', encryptedPassword)

# Puretaan salaus ja poistetaan byte code -merkintä merkkijonosta
decryptedPassword = chipher.decrypt(encryptedPassword).decode()

print('Salaus purettuna salasana on', decryptedPassword)
```


