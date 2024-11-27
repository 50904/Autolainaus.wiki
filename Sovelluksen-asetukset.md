Sovellusasetukset
Ohjelman asetuksia ei tallenneta ohjelmakoodiin, vaan ne löytyvät erillisestä asetustiedostosta settings.json. Ohjelmaan luodaan oma lomake (sivu), jonka kautta asetukset syötetään. Ne muutetaan ohjelmallisesti Python-sanakirjaksi:

```
asetuksetDict = {
    'server': 'autolaina.raseko.fi',
    'port': 5432,
    'database': 'autolainaus',
    'userName': "postgres",
    'password': "Q2werty"
                 }
```
Koodikatkelmassa on joitakin tietokantaan liittyviä asetuksia Python-sanakirjana. Kun tiedot tallennetaan levylle, JSON on kätevä esitystapa. Sanakirja voidaan muuntaa JSON-objektiksi json-kirjaston avulla komennolla asetuksetJson = json.dumps(asetuksetDict).

Levylle kirjoittamisessa kannattaa hyödyntää with-rakennetta. Se huolehtii tiedoston sulkemisesta ja muistin vapauttamisesta tallennusoperaation jälkeen: