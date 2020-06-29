<h1>Statisch VS Dynamisch</h1>

Fragestellung wie die [Routingtablle](./02_Routingtabelle.md) im Router erstellt wird, manuell oder automatisch. Bei Stiatischen Routen wird das GW verwendet, welches ich konfiguiriert habe, Bei Anfragen, die nicht konfiguirert sind wird das Standardgateway verwendet.

![](imgs/2020-06-28-07-20-59.png)

Es kann auch dynamisches und statisches Routing kombiniert werden.


![](imgs/2020-06-28-07-23-12.png)

RIP = berücksichtigt nur die HopCounts
OSPF = berücksichtigt Hop-Counts & Bandbreiten 


## Default-Route
Standardgateway
Default Gateway
Gateway of last resort

hat jedes Endgerät konfiguriert, 
Weg aus dem eigenen Subnetz. 

Hat das Ziel 0.0.0.0/0.0.0.0 =0.0.0.0/0

![](imgs/2020-06-28-07-31-19.png)
@ Routing einträge, der zweite Eintrag ist spezifischer als der der erste => werden für das gesuchte Netz 10.1.1.0/24 erst via dem *.254 Gateway gehandhabt