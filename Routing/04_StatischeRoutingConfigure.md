<h1>Routing Config</h1>

Routen werden normalerweise auf den Routern gepflegt und nicht auf den Endgeräten

<!-- TOC -->

- [Windows](#windows)
- [Linux](#linux)
- [Firtzbox](#firtzbox)

<!-- /TOC -->

# Windows

Anzeigen der gegenwärtigen IP-Adressen
   >route print
   
Wir wollen eine statische Route eintragen:
mein Pc ist der der PC :-), wir wollen die Statische route ins 10.0.0.0/24 via 192.168.178.254 eintragen

![](imgs/2020-06-28-07-43-32.png)

das standardgateway soll weiterhin für Internet anfrage exisiteren

command:
>route add 10.1.1.0 mask 255.255.255.0 192.168.178.254 -p

ist dann in der Registry zu sehen:
> Computer\HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters\PersistentRoutes
![](imgs/2020-06-28-07-47-07.png)

ist dann auch in den Routen hinteregt:
>route print
![](imgs/2020-06-28-07-47-48.png)

----
Es könnnen in Windows auch mit der Net-Shell Routen hinzugefügt werden

# Linux

1. Anzeigen der gegenwärtigen IP-Adressen
   >route
   >route -n

2. Hinzufügen einer Route zur Routingtabelle
   >route add -net 10.1.1.1.0 netmask 255.255.255.0 gw 192.168.1.254
   > route -n

   kann auch mit der GUI gemacht werden:

   ![](imgs/2020-06-28-08-06-54.png)

3. /etc/network/interfaces
![](imgs/2020-06-28-08-07-47.png)

4. [/etc/rc.local](./../../Linux/Autostart/Autostart.md)
![](imgs/2020-06-28-08-10-22.png)
   




# Firtzbox