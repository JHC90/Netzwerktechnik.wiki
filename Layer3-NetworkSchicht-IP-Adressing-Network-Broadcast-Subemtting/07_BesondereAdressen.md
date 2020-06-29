<h1>Besondere Adressen</h1>

1. [Netzadresse](./03_Netz-Broadcast-Adress.md)
2. [Broadcast](./03_Netz-Broadcast-Adress.md)
3. Loopback-Netz (127.0.0.0) 
   ![](imgs/2020-06-25-13-37-58.png)
      - Jedes Linux-System hat eine Loopback-Schnittstelle (lo, 127.0.0.1/8 bzw. ::1/128), die zur systeminternen Kommunikation genutzt wird.
4. unspezfische Adresse (0.0.0.0),
   Wichtig für das [Routing](./../Routing/03_RoutingConfigure.md). Alle Komunikationen die da nicht exisitieren gehen dahin => [Standardgateway](./../Routing/02_StatischVsDynamischRouting.md
5. Multicast-Adressen => Klasse D Netz // wenn router Routingtabllen updaten
6. Automatische Adresszuweisung vom OS 
   - grundsätzlich heist das ZeroConf
     - Windows = Apipa
     - UNIX = 
ZeroConf: Wenn DHCP eingesetellt, aber kein DHCP antwortet  || Eigentlich Fehler => DHCP oder switch auf Statische Adresse