# Digiles

Lesmateriaal digitale vaardigheden: een website waarmee leerlingen zelfstandig lessen kunnen openen en waarmee docenten aftekenlijsten kunnen afdrukken.

## Wat het doet

- **Overzicht van lessen** (`index.html`, "Digiva Lesmateriaal"): een startpagina met tegels per module en per les. De lesinhoud wordt opgehaald van `digiles.nu/lessen/`, dus er is een internetverbinding nodig.
- **Lesweergave** (`lesontwerp.html`, "Klikstap"): de pagina waarmee één les wordt getoond, met navigatie door de onderdelen van de les (zoals "Wat ga je leren?" en "Moeilijke woorden").
- **Aftekenlijst** (`aftekenlijst.html`): een aftekenlijst digitale vaardigheden als PDF om te downloaden en te bekijken. Voor een hele klas kan één printbestand worden gemaakt met een lijst voor elk laptopnummer van 1 t/m 26.

## Voor wie

Voor leerlingen die digitale basisvaardigheden oefenen en voor docenten die bijhouden welke lessen een leerling heeft afgetekend. De huisstijl (paars, logo) is die van ROC Mondriaan (`logomondriaanwit.png`).

## Gebruik

Er is niets te installeren: dit is een statische website van HTML-bestanden. Open `index.html` in een browser. Let op: de lesinhoud komt van `digiles.nu/lessen/`, dus zonder verbinding met die site is het overzicht leeg.

## Bestanden

| Bestand | Wat het is |
| --- | --- |
| `index.html` | Startpagina met tegels per module en les ("Digiva Lesmateriaal") |
| `lesontwerp.html` | Sjabloon voor het tonen van één les ("Klikstap") |
| `aftekenlijst.html` | Aftekenlijst digitale vaardigheden, als PDF te downloaden of per klas af te drukken |
| `logomondriaanwit.png` | Logo van ROC Mondriaan |
| `README.md` | Deze beschrijving |

## Let op

Deze repository bevat alleen de weergavepagina's. De lesbestanden zelf (in Markdown) staan in de repository `digiles.eu`. Dezelfde pagina's (`index.html`, `lesontwerp.html` en `aftekenlijst.html`) staan ook in die repository.
