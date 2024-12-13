# Tietokannan suojaaminen pahantahtoisilta käyttäjiltä
Erityisesti selaimella ilman käyttäjän luotettavaa tunnistautumista toimivat sovellukset ovat alttiita erillaisille hyökkäyksille. Yksi yleisimmistä hyökkäyksistä on **SQL-injektio**. Siinä hyökkääjä syöttää käyttöliittymään arvon, joka sisältää SQL-koodia. Jos sovellus on rakennettu huonosti ja sovelluksen käyttöoikeuksia ei ole rajoitettu, seuraukset voivat olla tuhoisia.

Sovelluskehittäjän ajatus SQL-lauseesta, joilla lisätään rivi asiakas-tauluun
```sql
INSERT INTO asiakas (nimi, ika) VALUES ('Jonne Janttari', 17)
```
Pahantahtoinen käyttäjä hyödyntää SQL-injektiota syöttämällä datan lisäksi myös SQL-koodia:


```sql
-- Tallennetaan asiakkaan tiedot asiakas-tauluun
INSERT INTO asiakas (nimi, ika) VALUES ('Jonne Janttari', 17); DELETE FROM asiakas --)
```

Koodikatkelmassa hakkeri on syöttänyt käyttöliittymään lineEdit-elementiin tiedon, mutta sen lisäksi myös muita merkkejä. Luvun `17` perään syötetty ylimääräinen `)` Se päättää alkuperäisen lauseen. `;`:n jälkeen on kirjoitettu toinen komento, jolla taulun tiedot pyyhitään. Jotta alkuperäisen koodin päättävä sulje ei aiheuttaisi virheilmoitusta haittakoodin perään on lisätty kommentin tunniste `--` 