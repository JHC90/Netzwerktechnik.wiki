<h1>Sequence-/Acknowledge- Number</h1>


![](imgs/2020-06-29-08-45-01.png)

1. Sequence Number = 
Hier gibt es die Seq Number von 
    - Client
    - Server
Beide werden grundsätzlich als Relativer Darsetllung als 0 dargestellt
1. Acknowledgment Number = Bestätigung, **zeigt** auf entweder
    - die nächste Erwartete Number(innerhalb des Handshake)
    - Die nächste Anzahl an Bytes(Bei der Datenübertragug)

ich erweiter die SEq & ACK Flags hier um den jeweiligen Host in der Kommunikation zeigen zu können. Das gibt es logischerweise nicht im Capture 

# Analyse einer BSP- TCP-Connection
---
**3-Way-Handshake**
1. Paket (C=>S)
   - Seq [SEQC] = 0 (Relative 0== für die Menschliche Nachvollziehabrkeit)
   - [Next SEQC] = Antwort auf dieses erste Paket der Länge 1
   - Ack[ACKC] = 0 => logisch, da der Server ja noch ncihts geschickt hat

   ![](imgs/2020-06-29-10-21-57.png)

   
2. Paket [SEQS] (S=>C)
   - Seq = 0 (Eigene Seq vom Server)
   - [Next SEQS] = 1 (sprich das was im Nächsten Paket vom Client als 1 erwaret wird)
   - Ack [ACKS] = 1 (Antwort an Client)
   Kommmt vom Server an den Client
   ![](imgs/2020-06-29-10-28-12.png)
3. Paket(C=>S)
   - Seq[SEQC] = 1
   - Ack[ACKC] = 1 (erwartet eine 1)

--- 
**Datenübertraung**

---
BASIC= 1 Nachricht = 1 Paket
4. Paket(S=> Client)
   - Seq[SEQS] = 1 // Das was Client in paket 3 erwartet
   - [Next SEQ-Number <span style="color:red">43</span>.](Das ist jene Zahl, die man vom Kommunikationspartner als nächstes in der Antwort erwartet) = wird von ws berechnet = Nutzlast von Paket(hier 42=Größe des TCP-Segments(=Nutzlast) ist auch im WS zu erkennen) + aktuelle Seq-Länge = 1
   - Ack = 1 (auch 1, da der Client noch keine Daten gesendet hat)

---
SPLIT = 1 Nachricht = 2 Pakete
5. Paket **(C => S)** // 1. Teil des TCP-Segment
   Seq[SEQC] = 1 
   - [Next SEQ-Number <span style="color:blue">481</span>] = wird von ws berechnet, da Client weis es überträgt 480 Bytes(Nutzlast) = 480(Nutzlast) + 1
   - Ack = <span style="color:red">43</span> (auch 1, da der Client noch keine Daten gesendet hat)
   
6. Paket **AUCH (C => S)** // 2. Teil des TCP-Segments
   Seq[SEQC] = <span style="color:blue">481</span> 
   - [Next SEQ-Number <span style="color:green">1133</span>] = wird von ws berechnet, da Client weis es überträgt<span style="color:blue">481</span> + <span style="color:orange">652</span> Bytes = <span style="color:green">1133</span>
   - Ack = <span style="color:red">43</span> (auch 1, da der Client noch keine Daten gesendet hat)

---
7. Paket **(S => C)** 
   - SEQ[SEQS] = <span style="color:red">43</span>
   - ACK =  <span style="color:blue">481</span> 
  Hier die Antwort des Servers auf das 5 Paket, aber er checkt dass noch etwas Upgedatet werden muss, daher paket 8

  ---
8. Paket
     - SEQ[SEQS] = <span style="color:red">43</span> // hat nach wie vor keine Daten geschickt
     - ACK =  <span style="color:green">1133</span>
  Hier die Antwort des Servers auf das 5 Paket, aber er checkt dass noch etwas Upgedatet werden muss, daher paket 8
  


  ## Ändern der Ansicht

  ![GifSwitchView](imgs/RelativeSEQ-Number.gif)
