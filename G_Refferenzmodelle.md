<h1>Refferenzmodelle</h1>

Sinn und Zweck:
1. Verstehen = Didaktisch
2. Implementierung
3. Fehlersuche

Diente als Vereinheitlichungskonzept, sodass unterschiedliche Hersteller nach dem gleichen Konzept arbeiten => Ineroperabilität ist gewährleistet.

Kommunikation via Schichten bzw Ebenen

# ISO-OSI-Modell
![](imgs/2020-06-25-07-20-51.png)

## Kommunikation im ISO-OSI
![](imgs/2020-06-25-07-38-35.png)
Der Absender fügt bei der Encapsulation für jede der Schichten einen Header mit Verwaltungsinformationen dazu.
Dann werden die Daten inklusiver aller Header auf den Physical-Layer übertragen.
Der Empfänger entfernt bei der De-Encapsulation auf jeder Schicht den korrespondierenden Header wieder.
Jede Schicht kann nur mit der jeweiligen Schicht darunter oder darüber kommunizieren.




# TCP-Modell
![](imgs/2020-06-25-07-37-54.png)

# Gegenüberstellung
![](imgs/2020-06-25-07-09-46.png)