<h1>Routing-Grundidee</h1>

Wenn man mit Hosts/Servern außerhalb des des eigenen LANs kommunizieren will, so muss die Routing-Logik herhalten. Dabei gehen die Pakete eben über unterschiedliche Subnetze bis hin zum richtigen Ziel

1. Anfrage an ein Adresse die wohl nicht im eigenen Netz hängt (Background, der Client muss über die Netzlogik wissen ob das Zeil im eignen netz ist)
   1. Ist das Ziel im eignen Netz, dann via [ARP](./../G_ARP.md) direkt die Kommunikation zum entsprechenden lokalen Ziel
   2. Ist das ziel nicht im eignen Netz geht Die Anfrage an den Router = Gateway
2. [Router](./../G_Router.md) hat zwei interfaces
   1. lokal
   2. Öffentlich
3. Client muss wissen wer der Router ist(in der Konfig als Standardgateway), client weis über arp-request die MAC-Adresse vom Router
4. Pakete werden an den Router gesendet
5. Router muss wissen wo es hingehen soll (ARP mit Server)
6. Pakete werden an Server geschickt
7. Server kennt als Antowrt adresse nur die des Routers
8. Router erhält Anwort von Server und weis 

----
Das ganze kann auch über merher Router laufen.

![](imgs/2020-06-27-11-50-34.png)

