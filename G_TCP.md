<h1>TCP</h1>
Transmission-Controll Protocoll
Arbeitet mit Verbundungen

Flusskontrolle = Sitzungsaufbau & Verwaltung der Sitzung


# BSP SSH Verbindung

![](imgs/2020-06-26-10-45-09.png)
hier wurde mit WS(Filter port=22)


**Know-How-3-Way Handshake**
1. paket 1 => Syn-Flag => initiierung eines Handshake
2. paket 2 => SYN, ACK => Antwort Server
3. Paket 3 => ACK => Bestätigung

Findet in jeder TCP-Verbindung statt, was danach passier (ab Paket 4) ist abhängig vom jeweiligen Anwendungsprotokoll(Layer 4-7)


SEQ- und ACK-Nummern werden zur Fehlerkorrektur (Error Correction) genutzt. Für das Multitasking werden Ports definiert und die Flusskontrolle wird durch das TCP-Window durchgeführt.


**Betrachtung TCP in Wireshark**


