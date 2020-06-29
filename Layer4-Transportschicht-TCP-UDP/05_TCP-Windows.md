<h1>TCP-Windows</h1>
Sliding Window-Sizes

![](imgs/2020-06-29-10-47-46.png)

TCP-Window = die individuelle Größe eines Hosts für die Kommunikation. Kann soetwas wie ein Empfangspuffer sein
Diese Kennzahl muss vor einer Kommunikation ausgetauscht werden, mit dieser Information weis der Kommunikaitonspartner, nach wieviel übertragegen Zeichen(Bits/Bytes...) ein ACK von dem gegenwärtigen Host zu erwarten ist.

Sprich nachdem jeder der Kommunikationstn seine Eigene window-Size hat sind zahlreiche ACKs im Capture zu finden, da sich die beiden Gegenseitig regelmäßig via ACK den Status der gegenwärtigen Übertragung wissen lassen.

## Begriffe
- TCP-Window = 2 Bytes 
- Window-Scale-Wert 
- Calculated Window-Size... Kann varieren = Sliding Window-Size => wird jeweils um den Bereich verschoben um den das ACK eingetroffen ist. 

![](imgs/2020-06-29-10-56-35.png)

![](imgs/2020-06-29-10-58-08.png)
hierüber kann TCP effizient übertragen.

Je nach Datenflut am Host kann sich somit via der Window-Size hoch oder runter schraubern


