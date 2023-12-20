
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
* Weitere Schritte: 

## Teammeeting 22.11.2023
- Security der Rest API in Betracht ziehen

## Teammeeting 29.11.2023

## Teammeeting 06.12.2023

## Teammeeting 13.12.2023
- UI Admin Panel Tabelle hinzufügen (Jan)
> - alle Kunden darin anzeigen
> - bei Klick auf Kunden Fenster mit mehr Informationen
- Fragen Routing, DHCP vs. statisch und WLAN Controller klären -> DHCP Pool überprüfen auf Subnetz Mitarbeiter über CLI in Router, falls IP-Adress-Vergabe aus Pool nicht möglich, Server hinzufügen in eines der beiden Subnets und über Command von Herr Serhan Austausch von DHCP über Subnetz-Grenzen erlauben, ansonsten statische Vergabe
- zusätzliche Issues zugeordnet (Jan +1, Emilie +1, Matthias +1)

## Teammeeting 20.12.2023
- Fragen
> - Befehl DHCP Pools von Subnets verbinden auf Router
> - Welche DB wird im Admin Panel dargestellt? Ist Spiegelung oder nur Backup? -> lokale DB darstellen, lokale wird auf remote gespiegelt und dient in Anwendung als Backup
> - Funktion zum Editieren benötigt? -> nein


Bugfixing für Puffer-Zeitraum:
- Window für Kamera

# Pull Requests 
[Placeholder] 

# Issues 
[Placeholder]