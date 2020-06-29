<h1>Installation von Wireshark</h1>

Wireshark ist ein Network-Sniffer, der sowohl auf Linux als auch auf Windows funktionsfähig ist. Konkrett schneidet der Sniffer nahezu alles mit, was auf einem entsprechenden [NIC](./../G_Nic.md) geschieht


# Linux

Die Installation von Wireshark im UNIX-Kontext ist etwas tricky. [Hier die Installationsanleitung](./../../Linux/Networking/wireshark-tshark.md). Außerdem wird hinter diesem Link 

# Windows
Straight forward

[Kann hier heruntergeladen werden](https://www.wireshark.org/download.html)

Während der Installation sollen dann die "Wireshark-Treiber" inform von **WinPCAP** installiert


---

* Wireshark ist ein Netzwerksniffer, der alle Datenpakete auf dem Netzwerk mit schneiden
kann, die an der eigenen Schnittstelle hereinkommen oder herausgehen
* Wireshark wird für Windows, Linux/Unix und MacOS angeboten
* Wireshark erfordert eine grafische Oberfläche (z.B. GNOME oder KDE)
* Wireshark unterstützt zahlreiche Filterregeln, sowohl während des Mitschnitts (CaptureFilter) als auch danach (Display-Filter)
* Wireshark stellt mitgeschnittene Pakete in drei Fenster dar:
  *  Paketliste: enthält jedes einzelne Paket
  *  Details: Enthält die Interpretation der Daten
  *  Rohdaten: Enthält eine hexadezimale Darstellung