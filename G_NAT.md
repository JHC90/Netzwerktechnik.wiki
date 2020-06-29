<h1>NAT - Network Adress Translation</h1>


Übersetzung von lokalen Absender & externen Empfänger Adressen im IP-Header:
![](imgs/2020-06-25-18-01-43.png)
![](imgs/2020-06-25-13-52-49.png)

**BSP-Umwelt**
![](imgs/2020-06-25-13-52-08.png)

- [Router](./G_Router.md) ändert bei der Anfrage eines Clients aus dem privaten Bereich nach außen und leitet diese (geänderter Version) an den ursprünglich externen Server weiter. Router merkt sich auch, von wem aus dem lokalen Netz die Anfrage kam, die er modifiziert weitergeleitet hat. Dies wird in der NAT-Tabelle des Routers gespeichert
- Server antowrtet dem Router auf ~seine(eigentlich dem lokalen Client) Anfrage. Server kennt somit eigentlich nur den Router, aber nicht den Client
- Router leitet die Antwort von dem Server wieder weiter an den ursprünglichen Clinet (Entscheidung stand im NAT-Server)
 
Wenn nun von einem Netz ins andere Übersetz wird benötigt es NAT. Das geschieht überwiegend im SOHO.


# Versionen von Nat

## Static-NAT
Perspektive Nat-Device(meistens Router)
Übersetzung einer internen(lokalen Ip) in eine Externe IP || Z.b bei Webservern sinnvoll. Wenn es somit eben nur eine Route gibt


## Nat-Pool
Perspektive NAT-Device(meistens Router)
![](imgs/2020-06-25-13-58-33.png)

Interne Ips werden auf Pools externer Adressen gewählt
1. interne anfrage kommt am Nat an
2. Anfrage wird sequenziell auf eine Pool Adress zugewiesen
   1. wenn keine Adresse frei, dann bleiben interne anfragen unbeantwortet

## Source-NAT ~ HIDE-nat ~ PAT
Flussrichtung : LAN => öffentliches Netz
Das geschieht wenn ein Client aufruft, so wird die Source-adresse des Clients im Paket versteckt = 
Übersetzen der Absenderadresse

Standard im Home-Office/SOHO
Übersetzen des Absenderaddr auf eine öffentliche Adresse

## PAT / Nat OVerloadig
Port Adress Translation = Subform des Source/Hide Nats

wird meist ähnlich wie Hide Nat verwendet:
Ziel mehrere IPs hinter einer öffentlichen zu verstecken
![](imgs/2020-06-25-14-06-17.png)

1. lokale Adresse mit Client-Applikation Port
2. landet am Router => wandelt um in seine externe adresse + neuem Port => das geht in die Nattabelle
1. Kann den gleichen internen prot verwenden, solange es im LAN zu den Knoten eindeutig bleibt
2. Frage zwei device mit der gleichen Internen Port-Number durch, so müssen die Ports übersetzt werden
3. eintreffende Anfragen werden dann wieder via Nat-Tabelle zurück gemountet


## Destination NAT
Flussrichtung Öffentliches Netz => LAN
Übersetzen der Zieladresse. Kommt vor wenn eine Anfrage am Router eines Webservers eintrifft. die Anfrage besteht letztlich aus einer öffentlichen Ip (die,des Routers) und einem Port. Das wird dann entsprechend an die lokale Adresse des Webservers weitergeleitet.



Port-Forwarding 

[BSP PortForwarding mit der Fritzbox](./Commands/PortForwardungFirtzbox.md)

