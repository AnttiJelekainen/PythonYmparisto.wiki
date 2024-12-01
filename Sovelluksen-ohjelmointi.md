# Näytteenottosovelluksen suunnittelu ja toteutus

Tässä harjoituksessa luodaan sovellus, jonka avulla lääkäri voi kirjoittaa lähetteen laboratoriotutkimukseen. Laboratoriohoitaja taas käyttää sovellusta asiakkaan tietojen hakemiseen ja näytepakkausten viivakoodietikettien tulostamiseen.

## Sovelluksen ohjelmointi
Sovellus toteutetaan **Python**-ohjelmointikielellä. Tietokantana, johon asiakkaan ja tutkimuksen tiedot tallennetaan, toimii **PostgreSQL**-palvelin. Käyttöliittymä toteutetaan **Qt**:n työkaluilla. Sovelluksen moduulien nimet ja käyttötarkoitukset ilmenevät seuraavasta taulukosta:

| Moduulin nimi | Käyttötarkoitus |
|---|---|
main.py | Sovelluksen pääohjelma
labra.ui | Käyttöliittymän pääikkuna
barcode.py | Code128B viivakoodien tarkistus ja muodostaminen
identityCheck2.py | Henkilötunnusten tarkistus ja iän laskenta
sound.py | Sovelluksen äänet
dataBase.py | Tietokantayhteydet

Kirjastojen ja moduulien riippuvuudet ilmenevät seuraavasta kaaviosta. Vihreä väri tarkoittaa valmista kirjastoa. Sininen on itse koodattu moduuli ja 
violetti on QtDesignerilla luotu käyttöliittymätiedosto.

![Kirjastojen ja moduulien riippuvuudet](https://github.com/AnttiJelekainen/PythonYmparisto/blob/dev-code128b/Docs/Pictures/Riippuvuudet.drawio.png)

## Tarvittavat kirjastot
Sovellus käyttää sekä Pythonin sisäisiä kirjastoja, että erikseen ladattavia ulkoisia kirjastoja. Tärkeimmät ulkoiset kirjastot ovat `PyQt6` käyttöliittymään ja `psycopg2` tietokantayhteyksiin.

> :reminder_ribbon: Muista aina kun lisäät ulkoisen kirjaston `pip install` -komennolla. Päivitä myös `requirements.txt` tiedosto komennolla `pip freeze > requirements.txt`

# Dokumentaatio ja muut lähteet

Seuraavassa taulukossa on joitakin sivustoja ja repositorioita, joista löytyy tietoa käytettävistä työkaluista

| Linkki | Sisältö |
|---|---|
https://riverbankcomputing.com/software/pyqt/ | PyQt:n viralliset sivut
https://github.com/MikaVainio/hirvigui/wiki | Harjoitus, jossa metsästysseuralle rakennettiin PyQt-sovellus ja tietokantayhteydet