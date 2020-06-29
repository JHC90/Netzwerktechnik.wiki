<h1>Aufbau einer IP-Adresse</h1>


IPV4 nutzt 32 Bits = 4 Bytes/Oktete => WerteRange von 0-255 = 256 Zustände<br>
Diese 4 Bytes werden dann Dezimal dargestellt. BSPW 192.168.178.1

**Aufbau einer IP-Adresse**
BSP, = muss nicht immer so sein
![](imgs/2020-06-25-09-51-58.png)
links Netzanteil / rechts = Hostanteil

Netzanteil = haben alle Teilnehmer eines Netzwerkes gleich
hostanteil = Individuell für jeden einzelen Host im Netz. Das heist es gibt keine zwei systeme, die den selben Hostanteil haben


im Kontext der IP-Adressierung = Konfiguration im OS gibt es immer drei wichtige Fragestellungen:
1. Ipadresse
2. Subnetzmaske (Standard / Subnetting)
3. Standardgateway (häufig [Router](./../G_Router.md))


ob diese Adresse via [DHCP](./../G_DHCP.md) oder statisch ([Windows](./../../Windows/Netzwerk-Konfiguration.md), [UNIX](./)) zustande kommen ist zunächst egal.

