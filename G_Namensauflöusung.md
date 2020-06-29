<h1>Namensauflösung</h1>

Es geht eigentlcih darum, dass System "String-Namen" erhält und diese dann in numiersche "INT-Werte" übersetzt werden muss.

Dazu wird zunächst lokale Dateien abgefragt. Das wird in /etc/nsswitch.conf geregelt


![](imgs/2020-06-27-09-40-02.png)


!!! das ganze betrifft AUCH aber nicht AUSSCHLIESSLICH den [DNS-Dienst](./Diensete/DNS.md)


mit getent kann gezielt etwas aus einer der oberen FIles ausgelesen werden:

![](imgs/2020-06-27-09-43-59.png)

