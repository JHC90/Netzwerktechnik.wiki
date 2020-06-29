<h1>Router</h1>

Vermittelt zwischen unterschiedlichen Netzen. Stellt somit die Basis über utnerschiedliche Netzwerke hinweg. Dazu hat ein Router zwei [NIC](./G_Nic.md) und damit kann der Router zwischen diesen beiden Netzen vermitteln.

BSP: 
![](imgs/2020-06-25-17-12-17.png)

das ganze kann jetzt natürlich über mehrere Router arbeiten

![](imgs/2020-06-25-17-13-52.png)

**Entscheidung von Routern**
- gehört es zu ihm
- suche nach Eintrag in der eigenen Routingtabelle 
  - Ja => weiter zumn next hop
  - nein 
    - TTL = 0=> verwerfen
    - Frage den nächsten Router

**Stage1**
![](imgs/2020-06-25-17-16-33.png)

**Stage2**
![](imgs/2020-06-25-17-17-04.png)


**Zusammenfassung**
Router entscheidet ob das Packet 
- zu ihm gehört oder nicht
- oder weiterleitet auf Basis der Routingtabelle


Grundsätzlich hat jedes TCP/IP System eine Routing-Tabelle

## Routingeintrag in einer Routingtabell
Routigeintrag = Routen

"Wenn du zu Ziel x willst, sende deine pakete an Router Y" (Router Y muss iwie erreichbar sein == mit einem NIC in dem Jeweiligen SubNet sein)

Grundlegende Frage in einem Routingeitrag:


## Hersteller

### SOHO
Fritzbox

### Enterprise-Level
- Cisco



Metrik=Qualität der Route

![](imgs/2020-06-25-17-29-30.png)
![](imgs/2020-06-25-17-31-07.png)