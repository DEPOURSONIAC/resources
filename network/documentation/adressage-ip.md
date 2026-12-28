# Adressage IP

## 1. Introduction

L'adressage IP (Internet Protocol) est un mécanisme des réseaux informatiques permettant d'identifier les équipements et d'assurer la communication entre différents réseaux.

Chaque interface réseau utilisant IP possède une adresse IP logique qui permet d'identifier son emplacement dans une architecture réseau.

L'adressage IP intervient notamment dans :

- La communication entre équipements.
- Le routage des paquets.
- La segmentation des réseaux.
- L'interconnexion des réseaux locaux et distants.
- L'accès aux services et ressources réseau.

Il existe deux versions principales du protocole IP :

- **IPv4** : protocole utilisant des adresses de 32 bits.
- **IPv6** : protocole utilisant des adresses de 128 bits.

---

## 2. Fonctionnement de l'adressage IPv4

### 2.1 Structure d'une adresse IPv4

Une adresse IPv4 est composée de 32 bits, répartis en quatre octets de 8 bits.

Elle est généralement représentée sous forme décimale pointée.

Exemple :

```text
192.168.1.10
```

Représentation binaire :

```text
11000000.10101000.00000001.00001010
```

Chaque octet possède une valeur comprise entre 0 et 255.

### 2.2 Composition d'une adresse IPv4

Une adresse IPv4 est divisée en deux parties :

- **Partie réseau** : identifie le réseau auquel appartient l'équipement.
- **Partie hôte** : identifie l'interface au sein de ce réseau.

La séparation entre ces deux parties est déterminée par le masque de sous-réseau ou la longueur de préfixe CIDR.

Exemple :

```text
Adresse IP : 192.168.1.10
Masque     : 255.255.255.0
CIDR       : /24
Réseau     : 192.168.1.0
Hôte       : 10
```

### 2.3 Masque de sous-réseau

Le masque de sous-réseau permet de déterminer quelle partie de l'adresse IP correspond au réseau et quelle partie correspond aux hôtes.

Exemples :

| Masque | CIDR |
|---|---|
| 255.0.0.0 | /8 |
| 255.255.0.0 | /16 |
| 255.255.255.0 | /24 |
| 255.255.255.128 | /25 |
| 255.255.255.192 | /26 |
| 255.255.255.224 | /27 |
| 255.255.255.240 | /28 |
| 255.255.255.248 | /29 |
| 255.255.255.252 | /30 |

---

## 3. Notation CIDR

CIDR (Classless Inter-Domain Routing) est une méthode de représentation des réseaux IP utilisant une longueur de préfixe.

Exemple :

```text
192.168.1.0/24
```

Le `/24` indique que les 24 premiers bits identifient le réseau.

Les 8 bits restants sont disponibles pour les adresses des hôtes.

### 3.1 Calcul du nombre d'adresses

Pour IPv4, le nombre total d'adresses d'un sous-réseau est calculé avec :

```text
Nombre d'adresses = 2^(32 - préfixe)
```

Dans un sous-réseau IPv4 classique, deux adresses sont réservées :

- Adresse réseau.
- Adresse de broadcast.

Le nombre d'adresses utilisables est donc généralement :

```text
Nombre d'hôtes = 2^(32 - préfixe) - 2
```

Exemple avec un `/24` :

```text
2^(32 - 24) = 256 adresses

256 - 2 = 254 hôtes utilisables
```

Attention : cette règle ne s'applique pas telle quelle aux préfixes `/31` et `/32`, qui possèdent des usages particuliers.

### 3.2 Tableau des sous-réseaux IPv4

| CIDR | Adresses totales | Hôtes utilisables* |
|---|---:|---:|
| /8 | 16 777 216 | 16 777 214 |
| /16 | 65 536 | 65 534 |
| /20 | 4 096 | 4 094 |
| /21 | 2 048 | 2 046 |
| /22 | 1 024 | 1 022 |
| /23 | 512 | 510 |
| /24 | 256 | 254 |
| /25 | 128 | 126 |
| /26 | 64 | 62 |
| /27 | 32 | 30 |
| /28 | 16 | 14 |
| /29 | 8 | 6 |
| /30 | 4 | 2 |
| /31 | 2 | 2** |
| /32 | 1 | 1 adresse |

*Pour les sous-réseaux IPv4 classiques, hors exceptions particulières.

**Le `/31` est notamment utilisé pour les liaisons point à point conformément à la RFC 3021.

---

## 4. Classes historiques IPv4

Historiquement, IPv4 était organisé en cinq classes.

| Classe | Premier octet | Utilisation historique |
|---|---|---|
| A | 1 à 126 | Grands réseaux |
| B | 128 à 191 | Réseaux moyens |
| C | 192 à 223 | Petits réseaux |
| D | 224 à 239 | Multicast |
| E | 240 à 255 | Réservé / expérimental |

Les classes A, B et C sont aujourd'hui remplacées par l'adressage CIDR dans les pratiques modernes.

---

## 5. Plages d'adresses IPv4 privées

Les plages privées sont définies par la RFC 1918.

Elles sont utilisées dans les réseaux locaux et ne sont pas directement routables sur Internet public.

| Plage | Préfixe | Utilisation |
|---|---|---|
| 10.0.0.0 – 10.255.255.255 | /8 | Grands réseaux |
| 172.16.0.0 – 172.31.255.255 | /12 | Réseaux intermédiaires |
| 192.168.0.0 – 192.168.255.255 | /16 | Réseaux locaux |

Autres plages particulières :

| Plage | Utilisation |
|---|---|
| 127.0.0.0/8 | Loopback |
| 169.254.0.0/16 | Link-local IPv4 |
| 100.64.0.0/10 | CGNAT |
| 224.0.0.0/4 | Multicast |
| 255.255.255.255 | Broadcast limité |

---

## 6. Calcul et découpage des sous-réseaux

Le subnetting consiste à diviser un réseau IP en plusieurs sous-réseaux plus petits.

Cette technique permet :

- D'organiser les infrastructures.
- De limiter les domaines de broadcast.
- D'optimiser l'utilisation des adresses.
- De segmenter les services et les équipements.
- De faciliter l'administration et la sécurité.

### 6.1 Exemple de découpage

Réseau initial :

```text
192.168.1.0/24
```

Découpage en quatre sous-réseaux `/26` :

| Sous-réseau | Adresse réseau | Première IP | Dernière IP | Broadcast |
|---|---|---|---|---|
| 1 | 192.168.1.0/26 | .1 | .62 | .63 |
| 2 | 192.168.1.64/26 | .65 | .126 | .127 |
| 3 | 192.168.1.128/26 | .129 | .190 | .191 |
| 4 | 192.168.1.192/26 | .193 | .254 | .255 |

Chaque sous-réseau possède 64 adresses, dont 62 utilisables dans un réseau classique.

### 6.2 VLSM

VLSM (Variable Length Subnet Mask) permet d'utiliser des masques différents au sein d'un même plan d'adressage.

Cela permet d'adapter la taille de chaque sous-réseau au nombre réel d'équipements nécessaires.

Exemple :

| Service | Besoin | Sous-réseau |
|---|---:|---|
| Administration | 100 hôtes | /25 |
| Utilisateurs | 50 hôtes | /26 |
| Serveurs | 20 hôtes | /27 |
| Liaison réseau | 2 hôtes | /30 |

Le VLSM permet de limiter le gaspillage d'adresses IPv4.

---

## 7. Fonctionnement de l'adressage IPv6

IPv6 a été développé pour répondre notamment à l'épuisement des adresses IPv4.

Une adresse IPv6 possède une longueur de 128 bits.

Elle est représentée en huit groupes de quatre caractères hexadécimaux.

Exemple :

```text
2001:0db8:0000:0000:0000:0000:0000:0001
```

### 7.1 Réduction d'une adresse IPv6

Deux règles principales permettent de simplifier l'écriture :

1. Supprimer les zéros en début de groupe.
2. Remplacer une séquence continue de groupes nuls par `::`, une seule fois dans une adresse.

Exemple :

```text
Adresse complète :
2001:0db8:0000:0000:0000:0000:0000:0001

Adresse simplifiée :
2001:db8::1
```

### 7.2 Types d'adresses IPv6

| Préfixe | Type | Utilisation |
|---|---|---|
| 2000::/3 | Global Unicast | Adresses globalement routables |
| FC00::/7 | Unique Local | Adresses privées IPv6 |
| FE80::/10 | Link-Local | Communication sur le lien local |
| FF00::/8 | Multicast | Communication multicast |
| ::1/128 | Loopback | Interface locale |
| ::/128 | Unspecified | Adresse non spécifiée |
| 2001:db8::/32 | Documentation | Exemples et documentation |

### 7.3 Structure d'une adresse IPv6

Une adresse IPv6 globale utilise généralement :

- Un préfixe de routage global.
- Un identifiant de sous-réseau.
- Un identifiant d'interface.

Exemple :

```text
2001:db8:1234:0001::10/64
```

Le `/64` est le préfixe couramment utilisé pour les réseaux LAN IPv6 classiques.

### 7.4 Méthodes d'attribution IPv6

Plusieurs méthodes permettent d'attribuer des adresses IPv6 :

- SLAAC : configuration automatique sans attribution individuelle par serveur DHCPv6.
- DHCPv6 Stateful : attribution des adresses par serveur DHCPv6.
- DHCPv6 Stateless : informations complémentaires fournies par DHCPv6.
- Configuration statique : configuration manuelle.

---

## 8. Attribution des adresses IP

Les adresses IP peuvent être configurées de plusieurs manières.

### 8.1 Configuration statique

L'administrateur configure manuellement les paramètres réseau.

Paramètres nécessaires :

- Adresse IP.
- Masque ou préfixe.
- Passerelle par défaut.
- Serveurs DNS.

Utilisation fréquente :

- Serveurs.
- Équipements réseau.
- Imprimantes.
- Équipements nécessitant une adresse stable.

### 8.2 Configuration dynamique DHCP

DHCP (Dynamic Host Configuration Protocol) permet d'attribuer automatiquement les paramètres réseau aux clients.

Fonctionnement DHCP IPv4 (DORA) :

1. Discover : le client recherche un serveur DHCP.
2. Offer : le serveur propose une configuration.
3. Request : le client demande l'adresse proposée.
4. Acknowledge : le serveur confirme l'attribution.

Ports utilisés :

| Protocole | Port |
|---|---:|
| DHCP serveur | UDP 67 |
| DHCP client | UDP 68 |

---

## 9. Passerelle par défaut

La passerelle par défaut est l'équipement auquel un hôte envoie les paquets destinés à des réseaux qui ne sont pas directement connectés.

Dans un réseau d'entreprise, elle est généralement assurée par :

- Un routeur.
- Un switch de niceau 3.
- Un pare-feu.

Exemple :

```text
Adresse IP : 192.168.1.10
Masque     : 255.255.255.0
Passerelle : 192.168.1.1
```

Lorsqu'un équipement communique avec une adresse située hors de son sous-réseau, il transmet le paquet à sa passerelle.

---

## 10. ARP et résolution d'adresses

ARP (Address Resolution Protocol) permet d'associer une adresse IPv4 à une adresse MAC sur un réseau local.

Fonctionnement :

1. L'équipement consulte son cache ARP.
2. Si aucune entrée n'existe, il diffuse une requête ARP.
3. L'équipement possédant l'adresse IPv4 concernée répond.
4. L'adresse MAC est enregistrée dans le cache ARP.

IPv6 utilise un mécanisme différent appelé NDP (Neighbor Discovery Protocol), basé sur ICMPv6.

---

## 11. NAT et PAT

NAT (Network Address Translation) permet de traduire des adresses IP lors du passage entre réseaux.

### 11.1 NAT statique

Association permanente entre une adresse privée et une adresse publique.

### 11.2 NAT dynamique

Utilisation d'un ensemble d'adresses publiques pour effectuer les traductions.

### 11.3 PAT

PAT (Port Address Translation), également appelé NAT overload, permet à plusieurs équipements privés de partager une même adresse IPv4 publique grâce à la traduction des ports.

---

## 12. Outils de diagnostic

Plusieurs commandes permettent de vérifier et diagnostiquer une configuration IP.

### Windows

```powershell
ipconfig
ipconfig /all
ipconfig /release
ipconfig /renew
ipconfig /flushdns
ping 192.168.1.1
tracert 8.8.8.8
route print
arp -a
```

### Linux

```bash
ip a
ip addr
ip route
ping 192.168.1.1
traceroute 8.8.8.8
ss -tulnp
```

---

## 13. Bonnes pratiques d'administration

- Définir un plan d'adressage documenté.
- Utiliser des plages privées adaptées.
- Éviter les chevauchements de sous-réseaux.
- Réserver des plages spécifiques aux serveurs et équipements réseau.
- Documenter les passerelles et les VLAN.
- Utiliser DHCP pour les postes clients lorsque cela est pertinent.
- Mettre en place des réservations DHCP pour les équipements nécessitant une adresse stable.
- Prévoir l'évolution de l'infrastructure.
- Déployer IPv6 de manière cohérente et sécurisée.
- Contrôler régulièrement les conflits d'adresses IP.

---

## 14. Références techniques

- RFC 791 — Internet Protocol.
- RFC 1918 — Address Allocation for Private Internets.
- RFC 3021 — Using 31-Bit Prefixes on IPv4 Point-to-Point Links.
- RFC 4632 — Classless Inter-domain Routing (CIDR).
- RFC 4861 — Neighbor Discovery for IP Version 6.
- RFC 4862 — IPv6 Stateless Address Autoconfiguration.
- RFC 8200 — Internet Protocol, Version 6 (IPv6).
- RFC 8415 — Dynamic Host Configuration Protocol for IPv6 (DHCPv6).

Documentation complémentaire :

- [IETF RFC Editor](https://www.rfc-editor.org/)
- [RIPE NCC](https://www.ripe.net/)
- [Cisco Networking Documentation](https://www.cisco.com/c/en/us/support/index.html)
- [ARIN](https://www.arin.net/)