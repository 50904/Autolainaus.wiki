# Sovelluksen testaaminen
Testit on sijoitettu oman kansioon `test`. Silloin, kun testit sijaitsevat muualla kuin juurikansiossa, testikanioon luodaan `__init__.py`-tiedosto, jotta Python-tulkki löytää tiedostot. Projektissa käytetään testaamiseen **pytest**-kirjaston työkaluja. Testausympäristön on määriteltävä ennen testien kirjoittamista. Jos määritystä ei kysytä automaattisesti, annetaan komento `ctrl + shift + P` ja syötetään hakuikkunaan `Python: Gonfigure Tests`. Testauskirjastoksi valitaan `Pytest` ja testaushakemistoksi `tests`-kansio. Joskus saatetaan joutua asentamaan testauskirjasto uudelleen. Se tapahtuu komennolla `pip install pytest`.

## Testien kirjoittaminen
Testiä varten luodaan Python-tiedosto. Esim. kun testataan moduulin `cipher.py` toimintoja luodaan tiedosto `test_cipher.py`. Testitiedostojen nimen pitää alkaa `test_`-alkuliitteellä (prefix). Yksikkötestit (unit test) ovat funktioita, joiden nimen alta myös `tets_`-alkuliitteellä. Seuraavassa esimerkissä on  `cipher.py`-moduulin testejä:

```Python
# CIPHER.PY -MODDULIN YKSIKKÖTESTIT
# =================================

import pytest # Järjestelmätason virheiden testaus
from lendingModules import cipher # Testattavan moduulin lataus

# Tehdään testaamista varten salakirjoitettu teksti
plainText = b'Selkokielitesti'
key = b'XX1jpDo7aQeDExbSlFGoSDCpSv2OMPDcGrU9YYNLx9Q='
cipherEngine = cipher.createChipher(key)
cryptoText = cipher.encrypt(cipherEngine, plainText)

# Testataan, että salakirjoitettu teksti muuttuu takaisin selkokieliseksi
def test_decrypt():
    assert cipher.decrypt(cipherEngine, cryptoText, True) == plainText


```