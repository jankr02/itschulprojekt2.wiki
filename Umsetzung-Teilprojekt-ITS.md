# Netzwerkinfrastruktur am Standort 
Auf dem Messegelände ist für die Firma neben einem Standplatz auch eine WLAN-Anbindung an das Messenetzwerk gegeben. Aus Sicherheitsgründen möchte die Firma allerdings nicht das öffentlich verfügbare WLAN nutzen, muss aber dennoch die neu erfassten Kundendaten an die Firmenzentrale übermitteln. Der Messeveranstalter bietet deshalb einen Router an, der eine Verbindung ins Internet gewährleistet.

## Netzwerkaufbau 
Um auf dem Messeauftritt ein eigenes WLAN-Netzwerk zu nutzen, bringen wir folgende Komponenten mit:
* 1x Router
* 1x Switch
* 1x Access-Point
* 4x Kundenlaptops
* 16x Geräte der Mitarbeiter (z.B. Laptops)
Der firmeneigene Router, welcher direkt an den Router des Veranstalters angeschlossen ist, verfügt über zwei Ethernet-Ports, über die wir zwei separate Subnetze konfigurieren können. Dadurch ist es möglich, die Geräte der Mitarbeiter von den Kunden-Laptops zu trennen. An dem Port, der das Kunden-Subnetz aufspannt, ist ein Switch angeschlossen. Mit ihm sind die 4 Laptops über Copper-Crossover Kabel verbunden, welche davor eine IP-Adresse aus dem Subnetz statisch zugewiesen bekommen haben.
An dem Port, der das Mitarbeiter-Subnetz aufspannt, ist ein Access-Point angeschlosse. Die Geräte der Mitarbeiter können sich durch diesen mit dem WLAN des Subnetzes verbinden.
## Anbindung an das Messenetzwerk 
Die Anbindung an das Messenetzwerk stellt die physische Verbindung des firmeneigenen Routers mit dem Netzwerk des Veranstalters dar. Diese Verbindung stellt sicher, dass unsere Geräte zuverlässig auf das Internet zugreifen können, ohne auf das öffentliche WLAN angewiesen zu sein.
## Netzwerkeinrichtung und IP-Zuweisung 
1. Subnetz 1 (Geräte Kunden):
* Subnetz: 192.168.4.128/26
* Gateway: 192.168.4.129
* In diesem Subnetz sind vier Kunden-Laptops direkt über Ethernet-Kabel an einen Switch angeschlossen. Diese physische Verbindung gewährleistet eine stabile und effiziente Anbindung externer Geräte.

2. Subnetz 2 (Geräte Mitarbeiter):
* Subnetz: 192.168.4.192/26
* Gateway: 192.168.4.193
* Über eine Kupferkabel-Verbindung wird ein unternehmenseigener Access Point mit dem Router verbunden. Der Access Point spannt ein WLAN auf, um einen flexiblen drahtlosen Zugang für die 16 firmeneigenen Geräte zu ermöglichen.
## Routing 
Der Router übernimmt die Routing-Funktion zwischen den beiden Subnetzen, um die Kommunikation zwischen Kunden-Laptops und firmeneigenen Geräten sicherzustellen. Ebenso sind alle Geräte durch den Router der Firma und dem Router der Messe mit dem Internet verbunden, sodass z.B. die neu erhobenen Kundendaten jederzeit zur Zentrale geschickt werden könnten.

# WLAN
Der Access Point erstellt ein WLAN mit folgenden Details:

    SSID: Firmenname
    Frequenz: 2,4 GHz
    Kanal: 6
    Authentifizierung: WPA2-PSK
    Passphrase: PasswortFirma123
    Verschlüsselungstyp: AES

Eine SSID
Als Authentifizierung haben wir den Standard WPA2-PSK (Wi-Fi Protected Access 2 – Pre-Shared-Key oder WPA2-Personal) gewählt. Dieser gewährleistet eine sichere Verbindung und ist für Privathaushalte und kleine Büros oder z.B. Messestände konzipiert, wo eine sichere Datenübertragung auch ohne Unternehmensauthentifizierungsserver gegeben sein soll. Verschlüsselt werden kann das Netzwerk, indem unser Unternehmen eine "Passphrase" mit einer Länge von acht bis 63 Zeichen bereitstellt, die der Benutzer auf seinem Gerät ebenfalls angibt.
## Zugang und Sicherheit 
[Placeholder]
## Anbindung von Clients
Die Endgeräte werden bereits vor der Messe durch manuelle Konfiguration der WLAN-Einstellungen mit dem Netzwerk verbunden. Die SSID "Firmenname" wird ausgewählt und das zuvor festgelegte Passwort "PasswortFirma123" wird eingegeben.

# Inbetriebnahme
[Placeholder]
