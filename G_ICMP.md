<h1>ICMP</h1>


# Grundlagen

![](imgs/2020-06-28-08-38-42.png)

Wichtige Typen & Codes:
![](imgs/2020-06-28-08-39-01.png)

Gut um die Erreichbarkeit zu prüfen

>ping 8.8.8.8 -t | dauerhaftes Testen
>ping 8.8.8.8 -l 1200 | nutzlast geändert

Check DNS
>ping google.com || ggf DNS-Testen
>


## Wireshark
![](imgs/2020-06-28-08-49-05.png)

**Anzeige des Typs**
![](imgs/2020-06-28-08-50-40.png)

- request & reply => klar ping ....
- Dstination unreachable
BSP wenn ich einen "Server" nach einem Dienst frage, den es nicht gibt kann dieser Server mit ICMP typ 3 / Code 13 antworten
![](imgs/2020-06-28-09-00-28.png)
=> welcher inhalt im ICMP ist hängt vom typ und code ab, hier wird eine gescheiterte DNS-Anfrage von dem Server zurück an den Client via ICMP 
- Typ 5 = Redirect
![](imgs/2020-06-28-09-10-51.png)
Anders ausgedrückt sagt der Router. "Hey Absender, wir hängen im gleichen Subnetz mit meinem Kollegen-Router, der für deine Antwort verantwortlich ist. Ich leite zwar deine Anfrage jetzt an den Kollegen weiter, aber bitte schick doch künftig deine Anfrage direkt zum Kollegen"

## TTL
= Kennzahl wieviele Hops ein Packet noch hat. ist die TTL = 0, so antwortet das Device seine IP zurück


# Tracert
Mitschnitt von jedem Hop zu einer Desintation und deren IP bzw DNS-Namen. Tracert arbeitet mit loop vonTTL [1 bis |Anzahl Hops bis zur DST|] und ping sequenziell durch

In linux ist heist die Routenvefolgung traceroute
> sudo apt install traceroute
> traceroute google.com