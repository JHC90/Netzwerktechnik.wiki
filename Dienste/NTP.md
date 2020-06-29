<h1>Network Time Protocoll NTP</h1>

![](imgs/2020-06-29-14-06-55.png)

[RFC5905](https://tools.ietf.org/html/rfc5905)

 Stratum = Level entlang dessen wer sich wo die Zeit holt

Im Netz ist es wichtig dass es eine genaue Zeit 
- Zertifikate
- Gülitigkeit
- Login braucht Zeitstempel
- Logevents
- Authentifizierungsmechanismen
  
NTP ermöglicht eine Zeitsynchronisiation mit bsp einem NTP server bzw einem Server in dem Internet


# Linux
Anzeigen des 
> sudo apt install ntpd
> ntpq -pn
![](imgs/2020-06-29-14-14-30.png)

Updaten der Zeit / dazu darf ntpd nicht laufen
> sudo ntpd -q -g

Einträge der NTP-Dateien
>less /etc/ntp.conf

Synchronisieren der HardwareZeit = BIOS
>sudo hwclock --systohc


# Windows
mit der GUI
![](imgs/2020-06-29-14-11-49.png)