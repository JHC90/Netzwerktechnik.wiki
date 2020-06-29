<h1>3-Way Handhshake</h1>


![](imgs/2020-06-29-08-15-14.png)

- 3-stufiger Verbindungsaufbau. 
- Start und Ausgangspunkt von jeder Kommunikation

hierbei werden
- Größe Empfangspuffer = windowsize
- SEQ& ACK-Number
ausgetauscht


# Aufbau einer Verbindung
1. Paket
- Anfrage Client an Server
- SYN-Flag
- Ports 
  1. Dynamischer Port der Applikation vom Clinet
  2. DST-Port
- Syn-Flag
  
2. Paket
   - Antowrt Server an Client
   - ACK & SYN-Flag
3. Paket
   - Bestätigung Client an Server
   - ACK-Flag-gesetzt

# Abbau einer Verbindung
1. FIN-FLag
   1. [FIN, ACK] | Sender ist fertig
   2. [ACK] | Bestätigung vom Empfänger
   3. Wird von beiden Seiten gemacht

2. Reset FLag
   1. Harter Verbindungsabruch
