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
[Placeholder]