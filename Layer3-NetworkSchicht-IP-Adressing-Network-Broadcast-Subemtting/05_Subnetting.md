<h1>Subnetting</h1>


# Historisch



wenn nun ein Oktett einer IP-Adresse über die [Subnetzmaske](./../04_Subnetzmaske.md) vollständig zu einer Adresse gehört, so sind wir bei den *Standard-Netzen*.

![](imgs/2020-06-25-11-09-17.png)
A = das erste Oktett gehört VOLLSTÄNDIG zu der Subnetzmaske
B = die ersten beiden Oktette gehören VOLLSTÄNDIG zu der Subnetzmaske
C = die ersten drei Oktette gehören VOLLSTÄNDIG zu der Subnetzmaske

Kann man bspw im Windows Netzwerk zeigen
, hier werden die Standard-Subnetzmasken automatisch nach eingabe der statischen IP-Adresse dargestllt:

![Link](./../imgs/Standard-Subnetzmaske.gif)

Somit werden in Windows automatisch die [Standard-Subentzmaske](./04_Subnetzmaske.md) detektiert

## Hinführung zum Subentting
Wir können jetzt aber ein Oktett aufteilen => Subnetting
![](imgs/2020-06-25-11-14-32.png)


## Subnetting
Also es werden von dem Host-Berreich Bitsn an die Net-Bereich ausgeliehen.
Mit jedem Bit, das wir zu dne Hosts hinzufügen haben wir eine Verdoppelung der Möglichen Netzanteil => der mögliche Host Anteil wird somit halbiert. Dabei entsteht jeweils ein eigenständiges Netz(ggf dazwischen Routen)


![](imgs/2020-06-25-11-49-44.png)


 **BSP-Aufgabe1**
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

