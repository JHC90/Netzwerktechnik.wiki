<h1>Subnetting</h1>


Das Thema Subnetting ist erheblich komplexer. Daher gibte es hierzu nicht nur ein einzlnes Erklärungs Markdown sondern gleich eine ganze Serie dazu. Diese können hier eingesehen werden [./IP-Adressing-Network-Broadcast-Subemtting](./IP-Adressing-Network-Broadcast-Subemtting)

Probelm bei dem Subnetting fehlt die flexibilität. Dazu hat man CIDR und VLSM entwickelt

**Problemstellung von RFC 950 = Subnettung**

  ![](imgs/2020-06-25-13-06-48.png)
  ![](imgs/2020-06-25-13-09-19.png)
* es wird eben immer halbiert / geviertelt / geachtelt....
* Fehlende Felxibilität 
  * Wir brauchen nicht notgedrungen in jedem Netz die gleiche Anzahl an Hostst
* Klassenbasiertes Subnetting löst nicht alle probleme des Internets
  * Die adressen sind vermeintlich direkt nebeneinander laut dem Klassen, jedoch können diese geografisch komplett um die Welt reichen

 ## Vermeintliche Lösungen 
[CIDR & VLSM](./G_CIDR.md)

![](imgs/2020-06-25-13-10-40.png)


# Bsp vergabe von IP-Adressen

## Struktur
1. oben IANA = globale verwaltung von IP-Ranges => 
2. RIR(= Regional Internet Registry) bspw RIPE/ARIN =
   1. Ripe = Eurpäische
3. weiter an die Provider in der jeweiligen Region
4. Kunden / Endanwender
![](imgs/2020-06-25-13-14-05.png)

## BSP Vergabe eines Netzes
![](imgs/2020-06-25-13-15-49.png)

