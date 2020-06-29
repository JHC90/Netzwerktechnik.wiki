Basic Commands im Networking


---
Ping
Verbindung zwischen zwei geräten. Wenn ein Ping nicht zustande kommt kann das an folgenden Problemstellungen liegen:
1. Problem in der logischen "Verkabelung"
2. Nicht möglich aufgrund der jeweiligen Softwarekonfigurationen(bspw Windows Firewall)


---
Ausgabe Routing-Tabelle 

1. Windows
> route print
> netstar -nr
2. Linux
> ifconfig
> netstar -nr


--- 
[ARP](./../G_ARP.md)

1. Windows
anzeigen der ARP-Tabelle. Diese Tabele wir im ARP-Cache geführt:

> arp -a

löschen des arpCahce(dazu muss die CLI als Admin ausgeführt werden)

![](imgs/2020-06-25-15-23-51.png)
>arp -d *

![](imgs/2020-06-25-15-24-33.png)

2. Linux
> ip neigh show
> sudo ip neigh show all
