# Pääohjelman signaalit ja slotit

Kun käyttöliittymän elementti kohdistuu käyttäjän toiminto (event), sille määritellään signaali, joka käynnistää halutun metodin. Näitä metodeja kutsutaan nimellä slot. Signaalin mukana lähetetään dataa, jonka määrää vaihtelee elementin ja tapahtuman mukaan. Tästä syystä signaali ei voi käynnistää suoraa metodia, jolle on määritelty argumentteja. Seurauksena on argumenttien määrää koskeva virheilmoitus. 

```python
# Signaalin määritys
self.ui.pushButton.clicked.connect(self.updateSomething('value1', value2))
...
def updateSomething(self, argument1, argument2)
```

Edellisen esimerkin koodi johtaa virhetilanteeseen.

Korjauksena voidaan käyttää joko erillistä välittäjämetodia (agent) tai anonyymifunktio `lambdaa`.

```python
# Signaalin määritys
self.ui.pushButton.clicked.connect(self.updateSomething('value1', 'value2')
...
def agent(self):
    argument1 = 'value1'
    argument2 = value2
    self.updateSomthing(argument1, argument2)
...python
```
self.ui.pushButton.clicked.connect(self.updateSomething('value1', 'value2')
def updateSomething(self, argument1, argument2)
```
Edellisessä esimerkissä anonyymifunktio `lambda` toimii agenttina ja vastaanottaa signaalin lähettämän datan. Vastaanottamisen jälkeen se kutsuu varsinaista slot-metodia ja antaa sille sen vaatimat parametrit.

Runsas välittäjäfunktioiden määritteleminen saattaa hankaloittaa koodin lukemista, jolloin `lamdan` käyttäminen vähentää tarvittavien metodien määrittelyitä: