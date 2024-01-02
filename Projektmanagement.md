
***
# Kanban Board
[Kanban Board](https://messeschulprojekt.atlassian.net/jira/software/projects/MES/boards/1)

# Epic Struktur 
![Epic Diagram](https://github.com/jankr02/itschulprojekt2/assets/122968348/c18666ef-2e8a-4e92-a6fe-9d022fdb8416)

# Teammeeting Protokolle 
## Teammeeting 12.11.2023 
* Diskussion: Aufbau Kanban-Board, Zielsetzung des Projektes, Software-Architektur
* Ergebnis: Issues erstellen, Übereinkunft, Software-Architektur offene Punkte/ Fragen formuliert:
> * Was passiert nach der Registrierung? (Auflistung oder Anzeigen von Gutscheinen …)
> * Wie sehen die Kundenkarten aus? Was können wir darunter verstehen?
> * Was sind das für Produktgruppen?
> * Was gehört dazu, z.B. eine Beschreibung?
> * Was kommt in den Datensatz der Firma rein?
> * Wie werden die Daten lokal gespeichert? Über ein File z.B.?
> * Gehören die 4 Kundenlaptops zu den 16 firmeneigenen Laptops dazu oder ist es 16+4, also 20 Laptops?
> * Sind alle Punkte bei der Umsetzung auch umzusetzen im ITS Teil oder hat man es vergessen rauszumachen?
> * Was ist mit Komponenten im Punkt 4.2.3 gemeint?
> * Können wir die Dokumentation im selben Strukturaufbau auch über GitHub Wiki abgeben?
* Aufgaben: [#MES-4, #MES-6, #MES-2, #MES-5]
* Weitere Schritte: Besprechen offener Punkte mit Herr Serhan (15.11.2023)

## Teammeeting 15.11.2023 
* Diskussion: Offene Fragen klären, Backlog-Refinement
* Ergebnis:
> | Frage | Antwort |
> | ----------- | ----------- |
> | Was passiert nach der Registrierung? | Keine separaten Gutscheine notwendig |
> | Wie sehen die Kundenkarten aus? Was können wir darunter verstehen? | Kundenkarte ist Datensatz |
> | Was sind das für Produktgruppen / Datensatz der Firma? | Selbstständig entscheiden |
> | Wie werden die Daten lokal gespeichert? Über ein File z.B.? | Lokale Datenbank (oder json-Datei) |
> | Gehören die 4 Kundenlaptops zu den 16 firmeneigenen Laptops dazu oder ist es 16+4, also 20 Laptops? | Ja, 20 insgesamt |
> | Sind alle Punkte bei der Umsetzung auch umzusetzen im ITS Teil oder hat man es vergessen rauszumachen? | Ja, alle Punkte dokumentieren |
> | Was ist mit Komponenten im Punkt 4.2.3 gemeint? | Fertige Teillösungen |
> | Können wir die Dokumentation im selben Strukturaufbau auch über GitHub Wiki abgeben? | Ja, aber als Datei sichern bei Abgabe |
* Aufgaben: Issues erstellen
* Weitere Schritte: -

## Teammeeting 22.11.2023
* Diskussion: Security der Rest API, lokales Speichern und push zu remote DB
* Ergebnis: 2 DB (remote und lokal), wobei lokale DB auf Befehl gespiegelt werden kann in remote DB
* Aufgaben: Issues weiter bearbeiten
* Weitere Schritte: -

## Teammeeting 29.11.2023
* Diskussion:
> - Fortschritte bei Issues
> - WLAN (Access Points, WLAN Controller, DHCP Pool für Kunden-Subnet)
> - Kamera und UI-Vorschlag
* Ergebnis:
> - Abschluss Packet Tracer mit einem Access Point, keinem WLAN Controller und zwei DHCP Pools, die zentral über den ROuter verwaltet werden
> - Funktion zum Bild aufnehmen verständlich und funktionsfähig
> - UI abgenommen von allen Teammitgliedern
> - Requirements für Admin Panel notiert
* Aufgaben:
> - Admin Panel erstellen
> - Routing zwischen Fenstern
> - Issues zugewiesen (Authentifizierung, DB duplizieren für lokale DB)
> - Dokumentation ITS
* Weitere Schritte: -

## Teammeeting 06.12.2023
* Diskussion:
> - Fortschritte
> - Abnahme Netzwerkarchitektur und Grundidee von Datensicherung durch Herr Serhan
* Ergebnis: Bei Konzepten bleiben
* Aufgaben: Issues weiter bearbeiten
* Weitere Schritte: -

## Teammeeting 13.12.2023
* Diskussion:
- Restliche Fragen Routing, DHCP vs. statisch und WLAN Controller, sowie Speicherkonzept klären
- Vorstellen UI
* Ergebnis:
- zusätzliche Issues zugeordnet:
> - UI Admin Panel Tabelle hinzufügen (alle Kunden darin anzeigen, bei Klick auf Kunden Fenster mit mehr Informationen)
* Aufgaben: Fertigstellen ITS-Teil, Issues weiter bearbeiten
* Weitere Schritte: -

## Teammeeting 20.12.2023
* Diskussion: 
> | Frage | Antwort |
> | ----------- | ----------- |
> | Welche DB wird im Admin Panel dargestellt? Ist Spiegelung oder nur Backup? | lokale DB darstellen, lokale wird auf remote gespiegelt und dient in Anwendung als Backup |
> | Funktion zum Editieren benötigt? | nein
* Ergebnis: Abgenommen durch Teammitglieder und Herr Serhan, Fragen beantwortet
* Aufgaben: Merge Requests erstellen (ITS-Teil, HTTP CLient), Backend-Anbindung 
* Weitere Schritte: Teammeeting über Ferienzeit

Bugfixing für Puffer-Zeitraum:
- Separates Fenster zum Aufnehmen von Bild

# Pull Requests 
[Placeholder] 

# Issues 
[Placeholder]