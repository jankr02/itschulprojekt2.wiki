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
### Use Case Diagramm  
![grafik](https://github.com/jankr02/itschulprojekt2/assets/122968334/e5e30bd8-ceac-4879-a633-174eb931d635)
### UML-Diagramme
**Backend**:
![Backend](https://github.com/jankr02/itschulprojekt2/assets/123003053/192bf68e-6582-4bb6-ad18-ac6c8b9dcec6)

**UI**:
![UI](https://github.com/jankr02/itschulprojekt2/assets/123003053/4dd81101-628f-4b67-bfe7-237a29ff0569)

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

### Systemübersicht
Das Erfassungssystem basiert auf einer C#-Applikation mit einer REST API, die in ASP.NET implementiert ist. Die Datenhaltung erfolgt über SQLite mit Entity Framework Core, wobei das Datenbankmodell sowohl ein ER-Modell als auch ein Relationenmodell umfasst. Design Patterns, Interfaces und Dependency Injection werden im Systemdesign berücksichtigt.

### Systemvoraussetzungen
* Windows Betriebssystem (Windows 7 oder höher)
* C# Applikation
* ASP.NET Core für REST API
* SQLite Datenbank
* Entity Framework Core
* Netzwerkverbindung

### Installation und Konfiguration
* Applikations-Setup: Installieren Sie die C#-Applikation auf den 4 firmeneigenen Laptops.
* Datenbank-Initiierung: Initialisieren Sie SQLite-Datenbanken lokal auf jedem Laptop.
* Webcam-Integration: Schließen Sie Webcams an jeden Laptop an und stellen Sie sicher, dass sie von der Applikation erkannt werden.
* API-Konfiguration: Konfigurieren Sie die REST API mit den entsprechenden Endpunkten für die Datenerfassung und -übermittlung.
* Offline-Funktionalität: Stellen Sie sicher, dass die Applikation auch offline nutzbar ist und die Daten synchronisiert werden können, sobald eine Netzwerkverbindung besteht.
* Benutzerrollen und Sicherheit: Definieren Sie Benutzerrollen und Authentifizierungsmechanismen, um sicherzustellen, dass nur autorisierte Personen Zugang zum System haben.
### Betrieb vor Ort
* Starten Sie die Applikation und führen Sie Tests mit der Datenerfassung durch.
* Überprüfen Sie die Offline-Datenerfassung und Synchronisierung mit der Firmenzentrale.
* Schulen Sie das Personal in der Handhabung der Applikation und des Datenschutzes.

## Technische Beschreibung der WebCam-Anbindung 
### CameraAPI-Klasse:

Diese Klasse dient zur Verwaltung der Webcam und zur Erfassung von Bildern.
Sie verwendet die AForge.NET-Bibliothek, um auf die Webcam zuzugreifen und Bilder zu erfassen.
Im Konstruktor der Klasse werden die verfügbaren Videoeingabegeräte aufgelistet und das erste Gerät ausgewählt, um die VideoCaptureDevice zu initialisieren.
Das **'video_NewFrame'**-Ereignis wird verwendet, um jedes neue Kamerabild zu erfassen und in einem Bitmap-Objekt zu speichern.
Mit der Methode **'CaptureImage'** kann ein aktuelles Kamerabild als Byte-Array abgerufen werden.
Die Methode **'StopCamera'** wird verwendet, um die Kameraaufnahme zu beenden und Ressourcen freizugeben, wenn sie nicht mehr benötigt wird.

### SendData_Button_Click-Methode:

Diese Methode wird aufgerufen, wenn der Benutzer Daten an die Anwendung senden möchte.
Sie überprüft zuerst, ob alle erforderlichen Eingabefelder ausgefüllt sind, und zeigt eine Meldung an, wenn fehlende Informationen vorliegen.
Dann werden die Kundendaten aus den Textfeldern in einem **'AddCompleteCustomerDto'**-Objekt gespeichert.
Wenn ein aufgenommenes Bild vorhanden ist (im **'_capturedImageBytes'**), wird es in ein **'AddPictureDto'**-Objekt konvertiert und den Kundendaten hinzugefügt.

### Image_Button_Click-Methode:

Diese Methode wird aufgerufen, wenn der Benutzer ein Bild aufnehmen möchte.
Sie verwendet die **'ToByteArray'**-Methode, um ein Bild in ein Byte-Array zu konvertieren (entweder aus der Testbildressource oder von der Webcam, je nachdem, welche Zeile auskommentiert ist).
Wenn ein Bild erfasst wurde und das Byte-Array nicht null ist, wird es in ein BitmapImage konvertiert und in einem **'Image'**-Steuerelement angezeigt (personalImage).

## Anleitung für die Bedienung durch den Kunden 

### Datenerfassungs-Panel: 
### Schritt 1: Persönliche Daten eingeben

1. Öffnen Sie das Anmeldeformular auf dem Bildschirm oder Tablet am Messestand.
2. Geben Sie Ihre persönlichen Daten in die entsprechenden Felder ein:
  * Vorname
  * Nachname
  * Straßenname
  * Hausnummer
  * Ort
  * PLZ 

### Schritt 2: Produktgruppe(n) auswählen

1. Klicken Sie auf das Dropdown-Menü unter "Produktgruppe(n) auswählen".
2. Wählen Sie eine oder mehrere Produktgruppen aus, die Sie interessieren.

### Schritt 3: Unternehmenszugehörigkeit angeben (optional)

1. Wenn Sie im Auftrag eines Unternehmens handeln, aktivieren Sie das Kontrollkästchen „Unternehmenszugehörig?“.
2. Geben Sie dann die Daten Ihres Unternehmens ein:
  * Firmenname
  * Straße
  * Hausnummer
  * Ort
  * PLZ

### Schritt 4: Foto aufnehmen 

1. Klicken Sie auf den "Bild"-Button, um ein Foto von sich aufzunehmen (falls diese Option verfügbar ist).

### Schritt 5: Daten senden

1. Überprüfen Sie alle eingegebenen Daten auf ihre Richtigkeit.
2. Klicken Sie auf den "Senden"-Button, um Ihre Daten zu übermitteln.

### Schritt 6: Bestätigung
1. Warten Sie auf eine Bestätigungsnachricht, dass Ihre Daten erfolgreich erfasst wurden.

### Hinweise für Kunden
* Falls Sie Fehler bei der Eingabe Ihrer Daten bemerken, können Sie diese jederzeit korrigieren, bevor Sie auf "Senden" klicken.
* Die Erfassung Ihrer Daten bei der Registrierung ermöglicht es uns, Ihnen personalisierte Gutscheine für Sonderangebote auf der Messe bereitzustellen. Ihre Informationen werden streng vertraulich behandelt und ausschließlich für die Zusendung relevanter Angebote genutzt.
* Falls Sie Hilfe benötigen, wenden Sie sich bitte an das Personal am Messestand.

### Admin-Panel: 
Das Admin Panel ist das zentrale Werkzeug zur Verwaltung der Daten, die während des Messeauftritts erfasst werden. Diese Anleitung zeigt den Mitarbeitern, wie sie das System effektiv nutzen können.

**Starten des Admin Panels**
1. Öffnen Sie das Admin Panel über das einloggen im Datenerfassungs-Fenster.
2. Die Login-Daten werden Ihnen bereitgestellt. 

**Kundenlisten anzeigen**
1. Sobald das Panel geöffnet ist, werden automatisch die lokalen Kundendaten geladen.
2. Die Kundenliste ist in zwei Tabs unterteilt: „Lokale Datenbank“ und „Remote Datenbank“.
3. Überprüfen Sie die Verbindungen zu beiden Datenbanken. Bei Fehlern kontaktieren Sie den technischen Support.

**Kundenfilterung**
1. Nutzen Sie die Suchfelder, um die Kundenlisten nach bestimmten Kriterien zu filtern, wie z.B. Nachname, Vorname oder Firma.
2. Wählen Sie aus der Dropdown-Liste „Produktgruppe“ eine oder mehrere Produktgruppen aus, um nur Kunden mit diesen Interessen anzuzeigen.

**Kundeninformationen bearbeiten**
1. Um einen Kunden zu bearbeiten, klicken Sie auf den Eintrag in der Tabelle und ändern Sie die Informationen direkt.

**Synchronisierung mit der Remote-Datenbank**
1. Um lokale Daten mit der Remote-Datenbank zu synchronisieren, stellen Sie sicher, dass eine Internetverbindung besteht.
2. Klicken Sie auf „Daten remote speichern“. Dies überträgt die lokalen Daten zur Remote-Datenbank.
3. Bestätigen Sie die erfolgreiche Übertragung durch die Meldung „Die Daten wurden erfolgreich in die Remote Datenbank gespeichert“.

**Rückkehr zur Hauptanwendung**
1. Wenn Sie zum Hauptbildschirm zurückkehren möchten, nutzen Sie den „Zurück“-Button.

## Anleitung für Datenabruf und Übermittlung 
Diese Anleitung bezieht sich auf die Interaktion mit einer RESTful API, die für eine lokale Datenbank konfiguriert ist, um Kundeninformationen zu verwalten und Authentifizierungsprozesse zu handhaben.

### Login
* **Endpoint**: /Auth/Login
* **Methode**: POST
* **Body**: JSON mit Username und Password
* **Rückgabe**: Bei Erfolg ein JWT-Token, der für authentifizierte Anfragen verwendet wird

### Abrufen aller Kunden
* **Endpoint**: /api/Customer
* **Methode**: GET
* **Header**: Authorization mit dem Bearer-Token
* **Rückgabe**: Eine Liste von GetCustomerDto-Objekten mit Kundendaten

### Hinzufügen eines vollständigen Kunden
* **Endpoint**: /api/Customer
* **Request Body**: Ein AddCustomerDto Objekt mit Kundendaten
* **Methode**: POST
* **Body**: JSON mit Kundendaten (AddCompleteCustomerDto)
* **Rückgabe**: GetCustomerDto-Objekt des hinzugefügten Kunden

### Aktualisierung eines neuen Kunden
* **Endpoint**: /api/Customer
* **Methode**: PUT 
* **Request Body**: Ein AddCustomerDto Objekt mit Kundendate
* **Rückgabe**: Ein ServiceResponse Objekt mit der aktualisierten Kundenliste.

### Abrufen der Details eines einzelnen Kunden anhand seiner ID
* **Endpoint**: /api/Customer/{id}
* **Methode**: GET 
* **Rückgabe**: Ein ServiceResponse Objekt mit dem GetCustomerDto Objekt des angefragten Kunden

### Löschen eines Kunden anhand seiner ID
* **Endpoint**: /api/Customer/{id}
* **Methode**: DELETE
* **Rückgabe**: Ein ServiceResponse Objekt, das den Erfolg der Operation anzeigt

### Hinzufügen von Produktgruppen zu einem Kunden 
* **Endpoint**: /api/Customer/ProductGroup
* **Methode**: POST 
* **Request Body**: Eine Liste von AddCustomerProductGroupDto Objekten, die Kunden-IDs und Produktgruppen-IDs enthalten
* **Rückgabe**: Ein ServiceResponse Objekt mit der aktualisierten Kundenliste einschließlich der neuen Produktgruppen

### Hinzufügen oder Aktualisieren der Unternehmensinformationen für einen Kunden
* **Endpoint**: /api/Customer/Business/{customerId}
* **Methode**: POST 
* **Rückgabe**: Ein ServiceResponse Objekt mit dem aktualisierten GetCustomerDto Objekt, das die neuen Unternehmensinformationen enthält

** Hinzufügen oder Aktualisieren eines Bildes für einen Kunden
* **Endpoint**: /api/Customer/Picture/{customerId}
* **Methode**: POST 
* **Rückgabe**: Ein ServiceResponse Objekt mit dem aktualisierten GetCustomerDto Objekt, das das neue Bild enthält

### Schritt-für-Schritt-Anleitung

1. Authentifizieren Sie sich, indem Sie Ihre Anmeldeinformationen an den Auth-Endpoint senden, um einen JWT-Token zu erhalten.
2. Führen Sie Anfragen aus, indem Sie die entsprechenden HTTP-Methoden (GET, POST, PUT, DELETE) verwenden, die für den jeweiligen Endpunkt erforderlich sind.
3. Setzen Sie den Authorization-Header, wenn erforderlich, mit dem erhaltenen JWT-Token, um Zugang zu geschützten Ressourcen zu erhalten.
4. Senden Sie den Request Body im JSON-Format, wenn Sie neue Daten hinzufügen oder vorhandene Daten aktualisieren.
5. Überprüfen Sie die Response von der API, die üblicherweise ein ServiceResponse Objekt enthält, um den Erfolg der Anfrage zu bestätigen und die angeforderten Daten zu erhalten.

## Testszenarien 

| Test Nr. | Beschreibung | Erwartetes Ergebnis | Status |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 1 | Grundlegende Daten erfassen: Ein Kunde möchte eine Kundenkarte erstellen und gibt Nachname, Vorname, Anschrift und ein Bild ein. | Die eingegebenen Daten werden korrekt erfasst und in der Datenbank gespeichert. | Bestanden |
| 2 | Produktinteressen erfassen: Ein Kunde gibt ein oder mehrere Produktgruppen an, für die besonderes Interesse besteht. | Die ausgewählten Produktgruppen werden korrekt erfasst und mit der Kundenkarte verknüpft. | Bestanden |
| 3 | Firmenvertreterdaten erfassen: Ein Firmenvertreter gibt zusätzlich Firmendaten ein. | Die Firmendaten werden korrekt erfasst und mit der Kundenkarte des Firmenvertreters verknüpft. | Bestanden |
| 4 | Offline-Funktionalität überprüfen: Die Anwendung wird offline verwendet, und ein Kunde erstellt eine Kundenkarte. | Die Daten werden lokal auf dem Laptop gespeichert und später an die Datenbank übermittelt, wenn die Netzwerkverbindung wiederhergestellt ist. | Bestanden |
| 5 | Datenübermittlung an die Firmenzentrale: Der Benutzer fordert die Übermittlung der erfassten Daten an die Firmenzentrale über die REST-API an. | Die Daten werden erfolgreich an den Firmenserver übermittelt und man erhält eine Bestätigung. | Bestanden |
| 6 | Datenbankzugriff und -suche: MitarbeiterInnen möchten auf die gespeicherten Daten zugreifen und nach bestimmten Kunden suchen. | Die MitarbeiterInnen können die Datenbank abfragen und Suchanfragen durchführen. | Bestanden |
| 7 | Zugriffskontrolle und Sicherheit: Ein nicht autorisierter Benutzer versucht, auf das System zuzugreifen. | Das System soll sicherstellen, dass nur autorisierte Benutzer auf die Anwendung zugreifen können. | Bestanden |
| 7 | Zugriffskontrolle und Sicherheit: Ein nicht autorisierter Benutzer versucht, auf das System zuzugreifen. | Das System soll sicherstellen, dass nur autorisierte Benutzer auf die Anwendung zugreifen können. | Bestanden |

### Webcam-Integration testen:

Szenario: Ein Benutzer verwendet die Webcam zur Erfassung eines Fotos.
Testfall: Überprüfe, ob die Webcam ordnungsgemäß funktioniert und das aufgenommene Bild mit der Kundenkarte verknüpft wird.

### Tests für Design Patterns, Interfaces und Dependency Injection:

Szenario: Überprüfe die Verwendung von Design Patterns, Interfaces und Dependency Injection im Code.
Testfall: Stelle sicher, dass die Design Patterns korrekt implementiert sind und die Abhängigkeiten ordnungsgemäß verwaltet werden.

### Performance-Tests:

Szenario: Teste die Reaktionszeit und die Stabilität der Anwendung unter Last.
Testfall: Überprüfe, ob die Anwendung auch bei hoher Last reibungslos funktioniert und die Reaktionszeit akzeptabel bleibt.