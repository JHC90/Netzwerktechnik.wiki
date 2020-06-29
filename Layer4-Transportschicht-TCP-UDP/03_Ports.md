<h1>Ports</h1>

![](imgs/2020-06-29-08-30-23.png)

Vgl Laderampen für LKWs, hinter jeder Laderampe eine bestimmte Anwendung. Wenn ein Browser bei Laderampe SSH anklopft , können die nicht kommunizieren da keine gleiche Protkolle hinterlegt sind.


Geregelt nach [RFC 6335](https://tools.ietf.org/html/rfc6335)

Bereiche:
- System Ports: 1-1023
- Registered Ports: 1024-49151
- Dynamic Ports: 49152-65535





# Bekannte Ports = Wellknow Ports < 1024
SPRICH "Port 21 über TCP"

21/TCP = FTP
22/TCP = SSH
23/TCP = Telnet
25/TCP = SMTP
53/TCP && UDP = DNS 
67|68/UDP = DHCP
69/udp = TFTP => gern für Updates Verwendet
80/TCP && UDP = HTTP
110/TCP = POP3
123/UDP = NTP
143/TCP = IMAP4
161/UDP = SNMP
162/UDP = SN;P Trap
389//TCP = LDAP (BAsis von Active-Domain)
443/TCP = HTTPS = SSL / TLS  = HTTPS
445/TCP = CIFS (nachfolger von SMB)
514/udp+tcp = Syslog
636/tcp = LDAPS

![](imgs/2020-06-26-11-25-59.png)

# Anzeige von gebunden Ports auf einem System auf der CLI

[File: Reservierte Ports in Windows](./../../Windows/Portnummern.md)

>sudo netstat -tlpn

Multiplexing = auf einem OS können mehrere Anwendungen gleichzeitig via unterschiedlicher Ports nach Außen kommunizieren.