# Aufbau des Fensters

# Ablauf
1. Start Capture mit Filter auf ausgewähltem NIC & FIlter ICMP
2. Über diesen gesetzten Filter können somit gezielte Captures erstellt werden
3. generiere Traffic via Ping
4. Beende Capture manuell
![Alt Text](../imgs/WS-Ex-Capture.gif)



# Aufbau Fenster
![](imgs/2020-06-25-06-37-27.png)

1. Paketlisten
   
   Spalten:
    * No. = anzahl im Stream
    * time = Relativ zu erstem Packet vergangene Zeit
    * SRC (IP)
    * DST (IP)
    * Höchstes beteiligtes Protokoll
    * Length
    * Info
  * Detailbereich 
  das ist die interpreation der Hex-Daten
    * Als erstes wird der gesamte Frame dargestellt (HInweis der Trailer wurde bereits von der NIC entfernt => kann somit nicht beobachtet werden)
    * Danach entlang des ISO-OSI-Modelles alle  


  * Rohdaten in Hex
  Auf diese Art werden die Bytes dargesetellt


  ![](imgs/2020-06-25-07-45-07.png)

