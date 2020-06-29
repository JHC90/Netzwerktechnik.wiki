# ARP im LAN


---
## LAN
![](imgs/2020-06-25-15-30-47.png), ARP läuft im Layer 2 = Data-Link-Layer

## Filter 
> (icmp or arp) and not host 192.168.178.

## Result
![](imgs/2020-06-25-15-31-18.png)

Analyse: 
1. paket 1+2 Frägt wer die IP hat und wie dazu die Mac-Adresse ist // die beiden Pakete sind außerdem Broadcasts
2. Paket 3 antwortet das Gerät mit der IP// das ist ein Unicast
3. anschließend kann der PIng gesehen werden
   1. In den ICMP kann ich nun auch erkennen, dass die MAC adresse aus den Paketen 1-3 zu finden sindsind
4. zuletzt habe ich dann die IP-Systemeben


Im LAN werden Pakete

## ARP über Subnet hinweg
ping von google // der Screenshot ist nicht von mir, in diesem system ist 192.168.178.254 das Standardgateway
![](imgs/2020-06-25-15-43-01.png)

IP eben redet mit mit google || MAC-Adresse ebene redet der client mit dem Router