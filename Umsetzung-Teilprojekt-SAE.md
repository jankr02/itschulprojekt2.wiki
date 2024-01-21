# Datenbank
Die vom Kunden gespeicherten Daten werden zuerst in einer lokalen Datenbank zwischengespeichert und können später von den Mitarbeitern in die remote Datenbank geladen werden. Beide Datenbanken haben einen identischen Aufbau.

In der Datenbank werden in einer Tabelle die Kunden gespeichert. Da mehrere Kunden dem gleichen Unternehmen angehören können, werden die Daten der Unternehmen in einer separaten Tabelle hinterlegt. Die Produktgruppen werden in einer weiteren Tabelle aufgenommen, da sowohl ein Kunde mehrere Produktgruppen auswählen kann als auch eine Produktgruppe von mehreren Kunden selektiert werden kann. Um zusätzliche Informationen zu den Bildern festhalten zu können, werden sie ebenfalls in einer eigenen Tabelle gespeichert.  
Darüber hinaus gibt es eine Tabelle, in der die User gespeichert sind, die Zugriff auf die abgesicherten Methoden haben.
## ER-Modell
![grafik](https://github.com/jankr02/itschulprojekt2/assets/122968334/20a303f2-a679-467d-bdcf-ec1e952ae11a)
## Relationenmodell
![grafik](https://github.com/jankr02/itschulprojekt2/assets/122968334/1fa03263-90eb-495a-8d48-074780756c84)
# Aufbau und Funktionsweise 
## Architektur 
![grafik](https://github.com/jankr02/itschulprojekt2/assets/122968334/4453e39a-16ad-4a4b-b4b9-33d40a68c06f)
## Use Case und UML-Diagramme 
![grafik](https://github.com/jankr02/itschulprojekt2/assets/122968334/e5e30bd8-ceac-4879-a633-174eb931d635)
## Voraussetzungen: Bibliotheken und Komponenten 
### Frontend
Die Aufnahmen der Kundenbilder werden mithilfe der Bibliothek **AForge** erstellt.  
Für das Seialisieren und Deserialisieren der JSON Dateien im http-Client wird das Package **Newtonsoft.JSON** verwendet.
### Backend
Beide Datenbanken verwenden dieselben Bibliotheken:  
Das Mapping der Objekte erfolgt durch **AutoMapper**.
Die REST Api wurde mithilfe von **ASP.NET Core** sowie diverser Unterbibliotheken erstellt.  
**SQLite** wird verwendet, um die beiden Datenbanken darzustellen.  
Auf die Datenbanken wird mithilfe von **Entity Framework Core** sowie verschiedener Unterbibliotheken zugegriffen.
## Inbetriebnahme vor Ort:
[Placeholder]
## Technische Beschreibung der WebCam-Anbindung 
[Placeholder]
## Anleitung für die Bedienung durch den Kunden 
[Placeholder]
## Anleitung für Datenabruf und Übermittlung 
[Placeholder]
## Testszenarien 

### Grundlegende Daten erfassen:

Szenario: Ein Kunde möchte eine Kundenkarte erstellen und gibt Nachname, Vorname, Anschrift und ein Bild ein.
Testfall: Überprüfe, ob die eingegebenen Daten korrekt erfasst und in der Datenbank gespeichert werden.

### Produktinteressen erfassen:

Szenario: Ein Kunde gibt ein oder mehrere Produktgruppen an, für die besonderes Interesse besteht.
Testfall: Stelle sicher, dass die ausgewählten Produktgruppen korrekt erfasst und mit der Kundenkarte verknüpft werden.

### Firmenvertreterdaten erfassen:

Szenario: Ein Firmenvertreter gibt zusätzlich Firmendaten ein.
Testfall: Überprüfe, ob die Firmendaten korrekt erfasst und mit der Kundenkarte des Firmenvertreters verknüpft werden.

### Offline-Funktionalität überprüfen:

Szenario: Die Anwendung wird offline verwendet, und ein Kunde erstellt eine Kundenkarte.
Testfall: Stelle sicher, dass die Daten lokal auf dem Laptop gespeichert werden und später an die Datenbank übermittelt werden, wenn die Netzwerkverbindung wiederhergestellt ist.

### Datenübermittlung an die Firmenzentrale:

Szenario: Der Benutzer fordert die Übermittlung der erfassten Daten an die Firmenzentrale über die REST-API an.
Testfall: Überprüfe, ob die Daten erfolgreich an den Firmenserver übermittelt werden und eine Bestätigung erhalten.

### Datenbankzugriff und -suche:

Szenario: MitarbeiterInnen möchten auf die gespeicherten Daten zugreifen und nach bestimmten Kunden suchen.
Testfall: Stelle sicher, dass die MitarbeiterInnen die Datenbank abfragen und Suchanfragen durchführen können.

### Zugriffskontrolle und Sicherheit:

Szenario: Ein nicht autorisierter Benutzer versucht, auf das System zuzugreifen.
Testfall: Überprüfe, ob das System sicherstellt, dass nur autorisierte Benutzer auf die Anwendung zugreifen können.

### Webcam-Integration testen:

Szenario: Ein Benutzer verwendet die Webcam zur Erfassung eines Fotos.
Testfall: Überprüfe, ob die Webcam ordnungsgemäß funktioniert und das aufgenommene Bild mit der Kundenkarte verknüpft wird.

### Tests für Design Patterns, Interfaces und Dependency Injection:

Szenario: Überprüfe die Verwendung von Design Patterns, Interfaces und Dependency Injection im Code.
Testfall: Stelle sicher, dass die Design Patterns korrekt implementiert sind und die Abhängigkeiten ordnungsgemäß verwaltet werden.

### Performance-Tests:

Szenario: Teste die Reaktionszeit und die Stabilität der Anwendung unter Last.
Testfall: Überprüfe, ob die Anwendung auch bei hoher Last reibungslos funktioniert und die Reaktionszeit akzeptabel bleibt.