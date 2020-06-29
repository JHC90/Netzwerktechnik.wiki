<h1>Aufgaben Subnetting</h1>


# BSP-Aufgabe1
 Das C-Netz 192.168.125.0/24 == 192.168.125.0(255.255.255.0) soll in 3 Subnetze zerlegt werden. [Link zur Checklist](./XX_Checkliste-Subnetting.md)

- [x] Wieviele Subnetze werden benötigt?
  wir brauchen 2 Bits ausgeborgen um 4 Netze zu erstellen
- [ ] Wie lautet die Subnetzmaske?
  2 Bits werden ausgebort (2 Bits = 128 + 64 =192) und ich sehe anhand der gegebn Standard-Subnetzmaske dass ich die aus dem 4ten Byter nehme 
  => **255.255.255.192**
- [ ] Wie lauten die Subnetze, 1, und lezter Host, Broadcas.t-Adresse?

  1. Ermittlung der neuen Netzadressen - Ermittlung der Subnetze:
   ![](imgs/2020-06-25-11-59-49.png)
   es wird gezeigt wie die zwei Bits an den Hostbereich überegeben (via der neuen Subnetzmaske)werden und somit dann 
  2.  Erstellen der Subnetztabelle
    ![](imgs/2020-06-25-12-00-50.png)
      1. Übertrage die Subnetze die bereits ermittelt wurden
      2. Ermittle den ersten Host = einfch subnetz +1
      3. Ermittle die Broadcast = nachfolgende Sub-Adresse -1
      4. Ermittle den Letzen Host eines Netzes = Broadcast -1
    
- [ ] Wieviel Host-Adressen sind pro Subnetz verfügbar?

pro Subnetz sind 64 -2(Netz&Broadcast) = 62 Hostadressen verfügbar

![](imgs/2020-06-25-12-06-00.png)


# BSP-Aufgabe2
Gegeben:
b-Netz mit 172.31.0.0/16 
brauchen 6 Subnetztabelle

[Link zur Checklist](./XX_Checkliste-Subnetting.md)

- [ ] Wieviele Subnetze werden benötigt?
  6 => es werden 3 Bits übergeben => max können somit 8 Netze erstellt werden
- [ ] Wie lautet die Subnetzmaske?
  3 Bits = 128 +64 +32 = 224
  Neue Subnetzmaske = 255.255.244.0 => das 3te Oktett ist das Interesting Oktett
- [ ] Wie lauten die Subnetze, 1, und lezter Host, Broadcast-Adresse?
  1. Ermittlung der neuen Netzadressen - Ermittlung der Subnetze:

![](imgs/2020-06-25-12-19-53.png)
1. 
  2. Erstellen der Subnetztabelle
   ![](imgs/2020-06-25-12-20-31.png) 
   1. Übertrage die Subnetze die bereits ermittelt wurden
   2. Ermittle den ersten Host = einfch subnetz +1
   3. Ermittle die Broadcast = nachfolgende Sub-Adresse -1
   4. Ermittle den Letzen Host eines Netzes = Broadcast -1



- [ ] Wieviel Host-Adressen sind pro Subnetz verfügbar?

