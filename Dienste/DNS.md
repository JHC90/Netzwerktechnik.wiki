<h1>DNS - Domain-Name-System</h1>

In der Inernet-Technologie eines der Wichtigsten
Übersetzungsmechanismus von URL(strings / Namen ) in numerische Weirte (IP-Adressen)

**Relevante RFCs**
[RFC1034](https://tools.ietf.org/html/rfc1034)
[RFC1035](https://tools.ietf.org/html/rfc1035)
Namensauflösung von Human-Readable zu IP-Adressen(numersiche Werte), da für Menschen Namen(=bspw URLs) leichter zu merken sind als IP-Adressen. Somit ist DNS ein wichtiger Namensraum

Hier ein BSP für das Phänomen des DNS via Ping:
![](../imgs/2020-06-25-07-43-16.png)

Kann sowohl [TCP 53/tcp](./../G_TCP.md) als auch [UDP 53/udp](./G_UDP.md) nutzen

---

![](../imgs/2020-06-26-11-50-33.png)

verwaltendes config file:
Linux
> /etc/hosts

Windows 
> "C:\Windows\System32\drivers\etc\hosts"

mit DNS haben wir im Gegensatz zur Datei
   - Dezentral
   - skalierbar
   - Delegierung von Verantwortung



Die Daeteien gibt es heute noch


DNS Forward Lookup = Name in IP
DNS Reverse Lookup = IP in Name

---

# DNS-Hierarchie und das Zonenkonzept

![](imgs/2020-06-29-13-26-29.png)

es beginnt mit einer 
- Root ebene (.)
- Toplevel (.de /.org / ...)
- Domain(google, Microsoft, )
- Subsdomain
- Host

Bsp für einen [FQDN](./../../Linux/T_FQDN.md)

 <span style="color:red">www</span>.<span style="color:blue">sueddeutsche</span>.<span style="color:green">de</span>.
 <span style="color:mediumorchid">.</span>.


<span style="color:red">Host-Level</span>.
<span style="color:blue">Domain</span>
<span style="color:green">Top-LevelDomain</span>.
<span style="color:mediumorchid
 ">root // am Ende der URL ist noch ein "Punkt"</span>

 Vorteil der Strukru 
- Organisiation der Namen in Zonen 
- Zonen enthalten einen Teil des DNS-Namensraums
- Zonen entsprechen häufig einer Domain (ggf auch Subdomains)
- Via **Ressource Records** (RR) enthalten die Zuordnung
  - NS = Nameserver
  - A = IPv4-Adresse
  - AAAA = IPv6-Adresse
  - MX = Mail Exchanger
  - CNAME = Alias
  - PTR = Pointer

## Wireshark mit DNS


![](imgs/2020-06-29-13-52-28.png)
Filter
>port 53

1. Start Wireshark
2. Start CLI 
>nslookup
3. Analyse einer Anfrage
   1. Typ (A/AAAA usw)
   2. Name (www.google.de / www.suedeutsche.de)
4. Analyse eienr Antwort
   1. HIer wird eine IP zurückgeliefert
   2. TTL = Wielange kann die geliefert IP nun im DNS Cache des lokalen Clients gehalten werden

**DNS-Cache**
Lokale Datei die sich merkt welcher Name zu welche IP gehört

Anzeigen
> [ipconfig displaydns](./../Netzwerktechnik.wiki/Dienste/DNS.md)

löschen
> ipconfig flushdns 