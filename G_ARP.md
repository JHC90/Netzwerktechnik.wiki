<h1>ARP - Adress-Resolution Protocol</h1>

[Basics zu Adressen](./G_Adressen-Allgemein.md)

Auf Layer 3 ([=Netowrking-Layer](./G_ISO-OSI.md) ) fungiert das [Internet-Protkoll](./G_InternetProtokoll.md). hier werden logische Adressen verwaltet

Auf Layer 2 ([=DataLink-Layer](./G_ISO-OSI.md)) fungiert das ARP. Hier werden physische Adressen verwaltet. => es gibt eine Namenseben von IP auf MAC. Jedes OS hat einen ARP-Cache. Dieser enthält in jedem OS eben das Mapping in einem Netz zwischen MAC & lokalen IPs. Somit kann 


## BSP IP vs MAC adress bei PING nach Außen
- IP Adressen bleiben gleich

- MAC-Adressen ändern sich über den Kommunikationsablauf hinweg. Je nachdem wo das Packet gerade ist, und das Packet weis ob es im Zielnetz ist oder nicht wird die MAC-Adresses des jeweiligen Routers, oder eben des Zielservers angewendet