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

# Espace d'adressage

![espace_dressage](./assets/espace_dressage.png)

## 172.24.245.25 = classe B (car dans les bornes)

- Masque par défaut : `255.255.0.0` : `111111111.111111111.00000000.000000000`
- Adresse réseau (**ET** logique entre adresse et masque): `10101100.00011000.00001010.11100110` = `172.24.0.0/16`
- Adresse de diffusion : `172.24.255.255`
- Nombre de machines : $2^{32-16}-2 = 2^{16} - 2 = 65534$ machines
- Plage : de `172.24.0.1` - `172.24.255.254`

## 212.122.245.25 = classe C

- Masque par défaut `255.255.255.0` :
- Adresse réseau (**ET** logique entre adresse et masque): `212.122.245.0/24`
- Adresse de diffusion : `212.122.245.255`
- Nombre de machines : $2^{32-24}-2 = 2^8 - 2 = 254$ machines
- Plage : de `212.122.245.1` - `212.122.245.254`

# Longueur préfixe

| Adresse           | Masque décimal | Réseau       | Diffusion      | Nombre d'hôtes               |
| ----------------- | -------------- | ------------ | -------------- | ---------------------------- |
| 131.108.78.235/21 | 255.255.248.0  | 131.108.72.0 | 131.108.79.255 | $2^{32-21} - 2 = 2^{11} - 2$ |
| 63.69.48.211/11   | 255.224.0.0    | 63.64.0.0    | 63.95.255.255  | $2^{32-11} - 2 = 2^{21} - 2$ |

# Compléments

Complément à 1 : Inverser tous les bits

Complément à 2 : Inverser tous les bits **et ajouter 1**

# Exercice

1. 3 bits
2. /19
3.

- SR1 : 132.45.0.0/19
- SR2 : 132.45.32.0/19
- SR3 : 132.45.64.0/19
- SR4 : 132.45.96.0/19
- SR5 : 132.45.128.0/19
- SR6 : 132.45.160.0/19
- SR7 : 132.45.192.0/19
- SR8 : 132.45.224.0/19
