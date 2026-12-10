# Encapsulation

**Couches TCP/IP** :

- **Application :** Données brute
- **Transport :** TCP/UDP $\rightarrow$ Interprocessus de la machine
- **Internet :** IP transport des paquets
- **Network Access :** Ethernet (identification de l'@mac source et destination, contrôle les périphériques matériels et les supports qui constituent
  le réseau.

---

**OSI :** Open-System-Intercommunications, sert à décomplexifier les communications, grâce à un découpage fort

**PDU :** Protocol Data Unit : Unité transportée entre chaque couches

**PDU de chaque couches :**

| Osi Model          | PDU           |
| ------------------ | ------------- |
| 7 Application      | Data          |
| 6 Presentation     | Data          |
| 5 Session          | Data          |
| 4 Transport        | Segment       |
| 3 Network (Réseau) | Packet        |
| 2 Data link        | Frame (Trame) |
| 1 Physical         | Bits          |

**Quels PDU circulent dans un réseau local ?** Packets & Segments

**Encapsulation :** Processus par lequel les protocoles ajoutent leurs informations aux données

**Protocoles :** Ensemble de règles qui fournissent des fonctionnalités

**Modèle utilisé par l'Internet :** Métro Ethernet

**Serveur :** Ordinateurs qui fournissent des informations aux appareils terminaux (serveur de messagerie, serveur web, serveur de fichier).

**Clients :** Disposent d'un logiciel pour demander et afficher les informations obtenues à partir du serveur (page web, email).

**Peer to Peer :** Périphérique étant un serveur et un client dans un réseau Peer-to-Peer (recommandé que pour des très petits réseaux).

**LAN :** Réseau local

**WLAN :** Réseau étendu
