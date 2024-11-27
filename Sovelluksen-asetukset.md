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