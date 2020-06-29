<h1>CIDR & VLSM</h1>
CIDR = Classles Inter Domain Rouing
Geregelt im RFC ****

der Nachteil beim klassischen Subneting ist, dass die Aufteilung immer in gleich großen Teilen geschieht. BSP:
![](../imgs/2020-06-26-10-04-28.png)
durch das CIDR soll ein Adressraum in Sub-Räume unterschiedlicher Größe aufgeteilt werden können. Somit Stellt CIDR(und somit VSLM) eine Erweiterung des klassische [Subnettings](./05_Subnetting.md) BSPW: 
![](../imgs/2020-06-26-10-05-25.png)

Um diese variable Aufteilung nun ermöglichen zu können, greift das CIDR auf das VLSM zurück

# VLSM
Variable Length Subbnet Mask
 => Beim [Subnetting](./IP-Adressing-Network-Broadcast-Subemtting/05_Subnetting.md) ist möglichst wenig "Verschnitt" zu rechnen

 ![](../imgs/2020-06-25-13-20-59.png)
  VLSM vs Subnetting => VLSM teilt optimal auf
  ![](../imgs/2020-06-25-13-23-39.png)
![](../imgs/2020-06-25-13-25-17.png)


**BSP VLSM-Aufgabenstellung**
![](../imgs/2020-06-25-13-30-30.png)

1. Greife auf die entsprechende VLSM-Tabelle zurück
![](../imgs/2020-06-25-13-26-11.png)
2. BIt-Tabelle
![](../imgs/2020-06-25-13-29-23.png)

**Lösung**

1. Ausgehend vom Größten Netz(laut Angabe Produktion mit ) bilde Ein Subnetz Hosts. Um heruaszufinden welches "kleinste Subnetz" dafür in Frage kommt nute die VLSM-Tabelle. Sobald man weis wieviele Bits im Host anteil sind, (Für Produktion mit120 Hosts brauchts 7 Hostbits = 32-7 Net-Bits ) kann die Subnetzmaske(man weis wieviel Net-Bits) existieren. erstellt werden. = 32-7 = 25 Netbits = 255.255.255.128 bzw /25 
   ![ Hosts](../imgs/2020-06-25-13-31-05.png)
   (Auf "6 Uhr" ist die 128)

2. Ausgehend von  dne nächst größeren Netzen verfahre nach Schritt 1)
   Vertrieb = /26
   Einkauf = /27
   Verwaltung = /27
![](../imgs/2020-06-25-13-31-58.png)
(auf 9 Uhr ist ist die 192)

=> nach diesem Schritt habe ich zu jeder Anzahl der Nötigen Host das entsprechende Subnetz ermittelt

1. Komlette Lösung:
   ![](../imgs/2020-06-25-13-33-19.png) 

