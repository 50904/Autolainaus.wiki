# Salauskirjasto
Salasanoja ei pitäisi koskaan tallentaa sovelluksen asetuksiin **selväkielisessä (plain text)**-muodossa. Python- kirjasto `cryptography`- mahdollistaa tiedostojen ja yksittäisten merkkijonojen salaamisen. Salatusta tekstistä käytetään termiä **salateksti (cryptotext)**. Salausta voidaan periaatteessa tehdä kahdella eri tekniikalla: **synkronisella** tai **asynkronisella** salauksella. Synkronista salausta ele ns. salaisen avaimen salausta tehdään siten, että salaamaton ns. selkoteksti muutetaan salakieliseksi kryptotekstiksi käyttämällä salausfunktiota ja salausavainta. Salakielinen teksti muutetaan takaisin selkotekstiksi salausfunktion käänteisfunktiolla käyttäen samaa avainta.

> 🗝️ Klassisin salaus lienee **Caesar**, jota Rooman keisarin Julius Caesarin kerrotaan käyttäen viesteissään roomalaisille sotapäälliköille. Esim. Viestin sisältö on selkotekstinä "MOI" salausfunktiona on yhteenlasku (+) ja avaimena on luku kolme. Salattaessa siirretään kirjaimin aakkosissa avaimen verran eteenpäin: "PRL" 


