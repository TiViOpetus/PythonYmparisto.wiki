# Näytteenottosovelluksen suunnittelu ja toteutus

Tässä harjoituksessa luodaan sovellus, jonka avulla lääkäri voi kirjoittaa lähetteen laboratoriotutkimukseen. Laboratoriohoitaja taas käyttää sovellusta asiakkaan tietojen hakemiseen ja näytepakkausten viivakoodietikettien tulostamiseen.

## Sovelluksen ohjelmointi
Sovellus toteutetaan **Python**-ohjelmointikielellä. Tietokantana, johon asiakkaan ja tutkimuksen tiedot tallennetaan, toimii **PostgreSQL**-palvelin. Käyttöliittymä totetutetaan **Qt**:n työkaluilla. Sovelluksen moduulien nimet ja käyttötarkoitukset ilmenevät seuraavasta taulukosta:

| Moduulin nimi | Käyttötarkoitus |
|---|---|
main.py | sovelluksen pääohjelma
labra.ui | Käyttöliittymän pääikkuna
barcode.py | Code128B viivakoodien tarkistus ja muodostaminen
identityCheck2.py | Henkilötunnusten tarkistus ja iän laskenta
sound.py | Sovelluksen äänet
dataBase.py | Tietokantayhteydet

Kirjastojen ja moduulien riippuvuudet ilmenevät seuraavasta kaaviosta. Vihreä väri tarkoittaa valmista kirjastoa. Sininen on itse koodattu moduuli ja violetti on QtDesignerilla luotu käyttöliittymätiedosto.

![Kirjastojen ja moduulien riippuvuudet](https://github.com/TiViOpetus/PythonYmparisto/blob/dev-code128B/Docs/Pictures/Riippuvuudet.drawio.png)

_Kuvassa sovelluksen riippuvuusmalli. PyQt6-kirjasto on korvattu lopullisessa versiossa **PySide6**-kirjastolla._

## Tarvittavat kirjastot
Sovellus käyttää sekä Pythonin sisäisiä kirjastoja että erikseen ladattavia ulkoisia kirjastoja. Tärkeimmät ulkoiset kirjastot ovat `PySide6` käyttöliittymään ja `psycopg2` tietokantayhteyksiin.

> :reminder_ribbon: Muista aina, kun lisäät ulkoisen kirjaston `pip install`-komennolla, päivitää myös `reqiremensts.txt` tiedosto komenolla `pip freeze > requirements.txt`.

# Dokumentaatio ja muut lähteet

Seuraavassa taulukossa on joitakin sivustoja ja repositorioita, joista löytyy tietoa käytettävistä työkaluista

| Linkki | Sisältö |
|---|---|
https://wiki.qt.io/Qt_for_Python | PySide6:n viralliset Wiki-sivut
https://www.riverbankcomputing.com/software/pyqt/ | PyQt:n viralliset sivut
https://github.com/MikaVainio/hirvigui/wiki | Harjoitus, jossa metsästysseuralle rakennettiin PyQt-sovellus ja tietokantayhteys
