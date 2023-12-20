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
* In diesem Subnetz sind vier Kunden-Laptops direkt über Ethernet-Kabel an einen Switch angeschlossen. Diese physische Verbindung gewährleistet eine stabile und effiziente Anbindung externer Geräte. Ebenso wird durch diesen Verbindungstyp die Ausfallsicherheit und oftmals die Übertragungsgeschwindigkeit erhöht.

2. Subnetz 2 (Geräte Mitarbeiter):
* Subnetz: 192.168.4.192/26
* Gateway: 192.168.4.193
* Über eine Kupferkabel-Verbindung wird ein unternehmenseigener Access Point mit dem Router verbunden. Der Access Point spannt ein WLAN auf, um einen flexiblen drahtlosen Zugang für die 16 firmeneigenen Geräte zu ermöglichen. Eine Verbindung über WLAN ist sinnvoll für eine Messe-Umgebung, da die Mitarbeiter so flexibler sind. Sie können z.B. den Kunden an ihren Geräten etwas zeigen, ohne auf die Reichweite eines LAN-Kabels achten zu müssen.

Die IP-Adressen werden im jeweiligen Subnetz automatisch vergeben, was die Effizienz steigert. Es können ohne großen zusätzlichen Aufwand neue Geräte an das jeweilige Netzwerk angeschlossen werden. Das erfolgt durch Festlegen eines DHCP-Pools auf dem jeweiligen Interface des Routers:

1. Pool (Kunden-Pool)
* Netzwerk: 192.168.4.128 255.255.255.192

2. Pool (Mitarbeiter-Pool)
* Netzwerk: 192.168.4.192 255.255.255.192

In Cisco Packet Tracer wurden im Beispiel des Mitarbeiter-Netzes, die folgenden Befehle zur Konfiguration verwendet:

> Router>enable

> Router#configure terminal

> Router(config)# interface FastEthernet 1/0

> Router(config-if)# ip address 192.168.4.193 255.255.255.192

> Router(config-if)# no shutdown

> Router(config-if)# ip dhcp pool Mitarbeiter-Pool

> Router(dhcp-config)# network 192.168.4.192 255.255.255.192

> Router(dhcp-config)# default-router 192.168.4.192

> Router(dhcp-config)# exit

> Router(config)# end

> Router#

> write memory



```
Pool Mitarbeiter-Pool :
 Utilization mark (high/low)    : 100 / 0
 Subnet size (first/next)       : 0 / 0 
 Total addresses                : 62
 Leased addresses               : 15
 Excluded addresses             : 0
 Pending event                  : none
Total
 192.168.4.193        192.168.4.193    - 192.168.4.254     15   / 0     / 62
```

```
Pool Kunden-Pool :
 Utilization mark (high/low)    : 100 / 0
 Subnet size (first/next)       : 0 / 0 
 Total addresses                : 62
 Leased addresses               : 4
 Excluded addresses             : 0
 Pending event                  : none
Total
 192.168.4.129        192.168.4.129    - 192.168.4.190     4    / 0     / 62
```


## Routing 
Der Router übernimmt die Routing-Funktion zwischen den beiden Subnetzen, um die Kommunikation zwischen Kunden-Laptops und firmeneigenen Geräten sicherzustellen. Ebenso sind alle Geräte durch den Router der Firma und dem Router der Messe mit dem Internet verbunden, sodass z.B. die neu erhobenen Kundendaten jederzeit zur Zentrale geschickt werden könnten.

# WLAN
Der Access Point erstellt ein WLAN mit folgenden Details:

* SSID: Firmenname
* Frequenz: 2,4 GHz
* Kanal: 6
* Authentifizierung: WPA2-PSK
* Passphrase: PasswortFirma123
* Verschlüsselungstyp: AES

Eine SSID (Service Set Identifier) wird als Kennzeichnung eines drahtlosen Netzwerkes verwendet. Sie ist der Name, der einem WLAN-Netzwerk bei der Konfiguration eines WLAN-Routers oder eines Access-Points zugewiesen wird.
Die Frequenz von 2,4 GHz ist ideal für unsere Geräte, da die Endgeräte der Firma kompatibel mit ihr sind und sie sich durch eine gute Reichweite auszeichnet.

## Zugang und Sicherheit
Als Authentifizierung in unserem WLAN haben wir den Standard WPA2-PSK (Wi-Fi Protected Access 2 – Pre-Shared-Key oder WPA2-Personal) gewählt. Dieser gewährleistet eine sichere Verbindung und ist für Privathaushalte und kleine Büros oder z.B. Messestände konzipiert, wo eine sichere Datenübertragung auch ohne Unternehmensauthentifizierungsserver gegeben sein soll. Verschlüsselt werden kann das Netzwerk, indem unser Unternehmen eine "Passphrase" mit einer Länge von acht bis 63 Zeichen bereitstellt, die der Benutzer auf seinem Gerät ebenfalls angibt.
Der Verschlüsselungstyp von WPA2-PSK verwenden wir auf unserem Access Point AES (Advanced Encryption Standard).

## Anbindung von Clients
Die Endgeräte werden bereits vor der Messe durch manuelle Konfiguration vorbereitet. Dazu werden auf den beiden Interfaces des Routers IP-Adress-Bereiche aus dem vom Veranstalter vorgegebenen Subnetz festgelegt. Den vier Kunden-Laptops werden eine feste IP-Adresse zugewiesen. Der Access-Point wird mit den oben genannten Parametern konfiguriert. Auf den Geräten der Mitarbeitern wird die SSID "Firmenname" ausgewählt und das zuvor festgelegte Passwort "PasswortFirma123" eingegeben.

# Inbetriebnahme
Der Messeveranstalter verkabelt den Router. Der firmeneigene Router wird mit dem des Veranstalters verbunden. An den Port, der das Subnetz der Kunden aufspannt, wird der Switch angeschlossen, womit die vier Laptops für die Kunden nun verbunden werden. Der Access-Point wird an den Port des Routers angeschlossen, der für das Subnetz der Mitarbeiter geplant ist. Dieser spannt ein WLAN auf, das vor dem Messetermin bereits eingestellt wurde und von den 16 firmeneigenen Geräten direkt verwendet werden kann.