<h1>Adressklassen</h1>

# Gründe für die Aufteilung in logische Bereiche
Ip-Netze = logsicher Bereich = logische Segmente

1. Bessere Administration und Delegation
2. Bessere Übersicht (Zusammenhängende Systeme in einem logischen Segment)
3. Höhere Sicherheit
4. Geringere Belastung (bei bspw. Broadcast / Multicast => würde ein imenses Rauschen erzeugen)
   

# Netzanteil & logisches Segment
Alle Systeme mit dem selben [Netzanteil](./01_Aufbau-Ip-Adressen.md)(Netzanteil != Subnet) gehören zu einem logischen Segment
![](imgs/2020-06-25-10-00-52.png)

# RFC 791
hier werden Netzklassen eingeführt(A,B,C). In der Netzklasse wird definiert wieviel Netz und wieviel Hostanteil besteht. 

Um zwischen den logischen Segmenten zu vermitteln gibt es die [Router](./)

# Liste der Netzklassen auf Basis von RFC791
![](imgs/2020-06-25-10-07-21.png)

**Erklärung**
![](imgs/2020-06-25-10-08-46.png)
(aus RFC791)
hab bei der Betrachtung der Grafik im Kopf das hier 4*bits = 32 Bits vorliegen.

**High-Order Bit**
Mit dem High Order / HO-Bit wird festgelegt ob eine Adresse zu Netzklasse A,B oder C gehört. HO sind die ersten Bits einer Adresse. Sind die linksseitigen Bits.


**Erklärung Klasse am BSP Klasse C**
Es kommt von links 110, der rest ist dann gleich. Das heist die ersten 3 (=110) und die nachfolgenden 21 Bits gehören dann zum Netzanteil, die restlichen 24 Bits sind dann Hostbits.
Analog die Erklärung von den Netzen A & B
![](imgs/2020-06-25-10-41-39.png)

**Erklärung "Netzklasse "von" Anteil "bis" Anteil**
wir betrachten immer Bytes. Sprich im Szenario von Klasse a Netz (= 1erste bit zwingend = 0) dann Kann zwingend mit den restlichen bits des ersten Oktetts nur ein wert zwischen 0 und 127 herauskommen. (der Wert 0 ist Reserviwert) => es gibt nur den Bereich zwischen 1 und 127. 

![](imgs/2020-06-25-10-30-30.png)
![](imgs/2020-06-25-10-30-17.png)

Wichtig hierbüber gibt es die ["Standard-Subnetzmaske"](./04_Subnetzmaske.md). Das [Subentting](./05_Subnetting.md)(Ausleihen/ Stehelen von Bits aus dem Hostanteil) findet an einer andern Stelle statt.

**Erklärung (Standard-) Subentzmaske**
Weis ich dass eine Adresse zur Klasse A gehört (weil das HO-Bit = 0 ist), so kann aus dem RFC791 abgeleitet, dass das erste Oktet zum Netzanteil gehört = > die folgenden 3 Oktette dann zum Hostanteil. Über dieses Wissen kann ich nun die Subnetzmaske bauen. (bis hierher nur mit 255 & 0, will man mehr so muss man Subnetting verstehen)


**Erklärung Netzklasse D&E**
nicht im RFC791 definiert
D = Multicast
E = Experimentell

**Kritik**
- Sehr starres Konzept
- Nicht flexibel


insgesamt stehen hier 4 Oktetten


**Hilfestellung**

![](imgs/2020-06-25-10-16-31.png)