<h1>Routing-Tabelle</h1>

![](imgs/2020-06-27-11-52-04.png)

Routingtabelle besteht aus Ziel & next hop

Sprich kommt ein Paket an, so schaut er ob er das Zeil kennt 
   - Ja1(eigenes Netz) = weiterleiten des Paketes an den bekannten bereich
   - Ja(nicht eigenes netz, aber weis welcher Router nächste Router das weis) => weiterleiten an den entsprechenden Router
   - Nein = verwerfen

Auf Basis der Routingtabelle weis ein Router, wie er mit einem Rechner umzugehen hat(=eigenes Netz/Fremdes Netz / Nicht bekannt)

Jedes TCP/IP systemhat seine Eigene Routing-tabelle. 
Client = Standardgateway bzw arp

Standardgateway = eigentlich sowas wie eine Statische Route


## Aufbau eines Routingeintrages
route = Routing Eintrag

Wenn du zum Ziel x willst, sende ein Paket zum Router Y

Logik:
\<Zieladress>\<Subnetzmaske>\<Gateway>[\<Interface>][\<Metrik>]

- Zieladresse 
  - ein Host
  - konkretes Subnetz
  - zusammgefasste Route = Summary-Route

- metrik = gradmesser wie gut eine Route ist, wenn verschiedene routen zum selben ziel exisitieren = beste Route => wird in Routing-Tabelle eingetragen

**BSP Routing Eintrag**
![](imgs/2020-06-27-12-07-51.png)

[link Zum Einblick von routingtabellen](./../../Linux/CC/P_Networking-Abfragen.md)


----
![](imgs/2020-06-27-12-06-22.png)

