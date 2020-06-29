<h1>Subnetzmaske</h1>

hier arbeiten wir noch mit den Standardsubnetzmasken und noch ohne das Subnetting

Definiert im [RFC-950]()

# Ausgangslage
- unzureichende Anzahl an Netzen
- RFC950 legt Subnetzmasken ein
- Netzklassen über Subnetzmaske in Subnetze aufgegliedert
- Einstellung in Windows:
![](imgs/2020-06-25-10-56-19.png)

- **Subnetz**maske wird auf die IP-Adresse gelegt, sprich wird mit der IP-Adresse verarbeitet, dabei kommt die [Netzadresse](./03_Netz-Broadcast-Adress.md) raus
  - Für jedes Bit das zum Netzanteil gehört ist eine 1
  - Da wo der Hostanteil liegt ist das Bit 0
  - Berechnugn mit logischem UND
  ![](imgs/2020-06-25-10-59-34.png)
  ![](imgs/2020-06-25-11-05-03.png)
  - BSP-Berechnung einer **Netzwerkadresse** mit **Hostadresse=Ip-Adresse**=155.212.134.75 und **Subnetzmaske**=255.255.0.0
  ![](imgs/2020-06-25-11-00-40.png)
    1. Beide werte in Binär umrechen
    2. Logisches UND Berechnen
    3. ggf zurück in das Dezimalsystem berechen => jetzt habe ich die Netzadresse
    4. Das BSP war noch mit der Standard-Subnetzmaske und ohne das tasächliche Subnetting

**Resultat**
über diesen Übergang kann man jetzt sehr flexibel festlegen wo host bzw netz anteil beginnen. Bisher haben wir immer sauber oktet weise zwischen un und 1 getauscht (weil wir folgende Subentzmasken hatten:
1. 255.0.0.0
2. 255.255.0.0
3. 255.255.255.0
 || 255 == 11111111 ) 
 Mit diesem Wissen können wir somit über die Subnetzmaske jetzt aber auch bits vom Hostanteil an den Netzteil übermitteln => Subnetting)