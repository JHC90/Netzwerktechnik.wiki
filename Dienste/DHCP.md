<h1>DHCP - Dynamic Host Configuration Protocoll</h1>

![](imgs/2020-06-29-11-25-24.png)

1. C=> S , Via Broadcast, jeder DHCP server antwortet darauf
2. S=> C Angebot an C eine IP-Config
3. C=>S Annahme des Angebots
4. S=>C Server speichert die IP und Bestätigt die Config an den Client
----

DHCP dient Dazu die IP-Konfiguration von Clients zu automatisieren. 
Im Gegensatz dazu können IP-Adressen auch Statisch konfiguiert werden. 

Knoten = Router, ClientPC, 

DIE zentralen Paramter eine IP-Connection sind
1. IP-Adresse
2. Subnetzmaske
3. Default-Gateway

ggf 
- DNS-Server
- DNS-Suffix
- Lease = Wielange die IP gültig ist
  - Client versucht diese zu erneuern (0.5 bzw 7/8 der abgelaufenen Zeit)


Reservierungen sind möglich = Immer gleiche IP auf eine hinterleget MAC-Adresse

# DHCP-Server
Es darf in einem Subenetz nur ein DHCP Server hinterelgt sein, da es andernfalls zu inkonsitenzen kommen kann. Redundanzen sind aber selbstvestän

## Wireshark
Filter auf den [Port 67](./../Layer4-Transportschicht-TCP-UDP/03_Ports.md)
> port 67
![](imgs/2020-06-29-11-36-03.png)

1. Paket = DHC Discover || C => Braodcast
Client = unsepzeifsche Adresse
Broadcast
hier ist auch eine Transaction ID hinterlegt = eindeutige ID, Client hat ja noch keine Adresse
- requeste IP = Frage nach der gleichen IP wie die letzten male => nur wenn die noch frei ist
- Parameter 

2. Paket = DHCP OFFER|| S => Braodcast
- Auch ein Broadcast
- Angebot einer IP
- LeaseTime
- Angabe nach wieviel % vom Lease eine Anfrage anstehen soll
- Subnetzmaske
- DNS
  
3. Paket = DHCP Request || C => Braodcast
   - Der Client nimmt die IP-Adresse an, sprich er spiegelt das ganze von Packet 2

4. Paket = DHCP ACK|| S => Braodcast
   - Festlegen der IP in der Server-Logik
   - Damit ist auch die Lease in der Config des Servers hinterlegt
   - Client kann mit dem Erhalt dieses Paketes die IP eintragen und nutzen


# Kann konfiguriert werden
1. Fritzbox
2. Windows
   1. Server
3. [Linux](./../../Linux/DHCP-Server/00_Installation.md)