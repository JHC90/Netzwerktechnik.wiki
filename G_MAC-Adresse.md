<h1>MAC-Adresse</h1>

- BIA = Burned IN Adresse
- Hardware-Adresse
- Physische-Adresse 

Mac-Adressen werden in Hex-Zahlen festgelegt. 48Bit / 6 Bytes

Auf [LAN-Ebene](./G_Network_Areas.md) für die Adressierung.

MAC-Adressen sind immer nur im lokalen Segment relevant. Wird eine IP-Adresse außerhalb des eigenen Subnetzes angesprochen, so wird die MAC-Adresse des Gateways als Ziel-MAC-Adresse genutzt.

---

Die ersten 3-Bytes sind die OUI Organizational Unique Identifier vom [IEEE](). Darüber ist der Netzwerkkartenhersteller definierbar. 

![](imgs/2020-06-26-10-32-08.png)

---

Physische Adresse (bei realen Bauteilen wird die gegossen/ in VM kann diese manuell gesetzt werden). Eigentlich ist diese Adresse unveränderlich. somit hat jede [NIC](./G_Nic.md) eine eigene MAC-Adresse. 

die MAC-Adresse ist im [ISO/OSI-Modell](./G_ISO-OSI.md) auf Stufe 1.


Die Mac-Adresse hat im LAN die Aufgabe der Entscheidungsfindung ob ein Packet an den Computer-Adressiert ist oder nicht

[Link zu den Networking Befehlen](./Commands/Basic-Networking-Commands.md)

---

Innerhalb von LANs kommunizieren Clients über die MAC-Adresse. Solang wir wissen, dass wir im gleichen Subnetz sind. Ein Client weis, dass der Server im gleichen Netz ist auf Basis der Subnetzmaske & der [Arptabelle](./G_ARP.md).

![](imgs/2020-06-25-17-07-42.png)

---

Wenn die Kommunikationspartner nicht im gleichen Netz sind, dann muss über [Router](./G_Router.md)

OUIs
