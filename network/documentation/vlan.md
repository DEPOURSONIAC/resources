# VLAN (Virtual Local Area Network)

## Présentation

Un VLAN (Virtual Local Area Network), ou réseau local virtuel, est une technologie permettant de segmenter logiquement un réseau physique en plusieurs réseaux distincts.

Les VLAN permettent de séparer les équipements d'un même réseau physique en différents domaines de diffusion (Broadcast Domains), indépendamment de leur emplacement physique.

Chaque VLAN constitue un réseau logique indépendant. Les équipements appartenant à des VLAN différents ne peuvent pas communiquer directement entre eux sans passer par un équipement de routage de couche 3.

Cette technologie est principalement utilisée dans les infrastructures d'entreprise afin d'améliorer l'organisation, la sécurité, les performances et l'administration du réseau.

## Fonctionnement

Un VLAN permet de regrouper plusieurs équipements au sein d'un même réseau logique, même s'ils sont connectés à différents switches.

La segmentation est réalisée au niveau de la couche 2 du modèle OSI, principalement à l'aide des switches réseau compatibles VLAN.

Chaque VLAN possède un identifiant unique appelé **VLAN ID**, permettant d'identifier le réseau logique auquel appartient une trame Ethernet.

Les commutateurs utilisent ces identifiants pour déterminer à quel VLAN appartient le trafic réseau et vers quels ports les trames peuvent être transmises.

### Exemple de segmentation

Dans une entreprise, plusieurs services peuvent être séparés en différents VLAN :

| VLAN ID | Nom | Utilisation | Réseau IP |
|---|---|---|---|
| 10 | ADMIN | Service administratif | 192.168.10.0/24 |
| 20 | IT | Service informatique | 192.168.20.0/24 |
| 30 | GUEST | Réseau visiteurs | 192.168.30.0/24 |
| 40 | SERVERS | Serveurs internes | 192.168.40.0/24 |
| 50 | VOICE | Téléphonie IP | 192.168.50.0/24 |

Chaque VLAN possède son propre réseau IP et son propre domaine de diffusion.

Les équipements d'un même VLAN peuvent communiquer directement au niveau Ethernet, sous réserve de la configuration réseau et des règles de sécurité.

Les communications entre VLAN nécessitent un routage inter-VLAN.

## Identifiants VLAN (VLAN ID)

Chaque VLAN est identifié par un numéro appelé VLAN ID.

Le standard IEEE 802.1Q utilise un champ de 12 bits pour identifier les VLAN.

Il permet donc de disposer de 4096 valeurs possibles, de 0 à 4095, avec certaines valeurs réservées.

| VLAN ID | Description |
|---|---|
| 0 | Réservé à la priorité des trames (Priority Tagging). |
| 1 | VLAN par défaut sur de nombreux équipements. |
| 2 à 1001 | Plage couramment utilisée pour les VLAN standards. |
| 1002 à 1005 | Réservés historiquement à certaines technologies Token Ring et FDDI. |
| 1006 à 4094 | Plage des VLAN étendus. |
| 4095 | Valeur réservée. |

Le VLAN 1 est généralement présent par défaut sur les commutateurs, mais il est recommandé de ne pas l'utiliser systématiquement pour les usages utilisateurs ou les flux sensibles.

## Types de ports VLAN

Les commutateurs réseau utilisent différents types de ports pour transporter le trafic VLAN.

### Port Access

Un port Access est associé à un seul VLAN.

Il est généralement utilisé pour connecter un équipement terminal :

- Ordinateur.
- Imprimante réseau.
- Serveur.
- Téléphone IP (selon la configuration).
- Point d'accès Wi-Fi (selon son mode de fonctionnement).

Les trames envoyées par l'équipement connecté sont généralement non taguées (Untagged).

Le commutateur associe automatiquement ces trames au VLAN configuré sur le port.

**Exemple :**

Un ordinateur connecté au port 5 d'un switch est associé au VLAN 10.

Toutes les trames reçues sur ce port appartiennent au VLAN 10.

### Port Trunk

Un port Trunk permet de transporter plusieurs VLAN sur une même liaison physique.

Il est principalement utilisé pour interconnecter :

- Deux commutateurs.
- Un commutateur et un routeur.
- Un commutateur et un hyperviseur.
- Un commutateur et un point d'accès Wi-Fi.

Le standard IEEE 802.1Q permet d'identifier les VLAN en ajoutant une balise (Tag) dans les trames Ethernet.

Cette balise contient notamment le VLAN ID.

Un port Trunk peut transporter plusieurs VLAN simultanément.

Il est recommandé de limiter les VLAN autorisés sur chaque liaison Trunk aux seuls VLAN nécessaires.

### Tableau comparatif

| Caractéristique | Access | Trunk |
|---|---|---|
| Nombre de VLAN | Généralement un | Plusieurs |
| Utilisation | Équipements terminaux | Interconnexion d'équipements réseau |
| Trames | Généralement non taguées | Généralement taguées en 802.1Q |
| VLAN natif | Pas de notion nécessaire dans le fonctionnement Access classique | Peut être configuré selon l'équipement |
| Exemple | PC, imprimante | Switch vers switch |

## Standard IEEE 802.1Q

IEEE 802.1Q est le standard permettant de transporter plusieurs VLAN sur une même liaison Ethernet.

Il fonctionne en ajoutant une balise VLAN de 4 octets dans la trame Ethernet.

Cette balise contient deux principaux champs :

- **TPID (Tag Protocol Identifier)** : identifie la présence d'une balise VLAN.
- **TCI (Tag Control Information)** : contient les informations de contrôle, notamment la priorité et le VLAN ID.

Le champ TCI comprend :

| Champ | Taille | Description |
|---|---|---|
| PCP | 3 bits | Priorité de la trame (QoS). |
| DEI | 1 bit | Indique si la trame peut être supprimée en cas de congestion. |
| VID | 12 bits | Identifiant du VLAN. |

Le VLAN ID permet d'identifier le VLAN auquel appartient la trame.

## Communication entre VLAN (Inter-VLAN Routing)

Par défaut, deux VLAN différents sont isolés au niveau de la couche 2.

Pour permettre la communication entre plusieurs VLAN, il est nécessaire d'utiliser un équipement capable d'effectuer du routage IP.

Cette opération est appelée **Inter-VLAN Routing**.

Il existe plusieurs méthodes pour réaliser ce routage.

### Routage avec un routeur (Router-on-a-Stick)

Cette méthode consiste à utiliser une seule interface physique du routeur, configurée avec plusieurs sous-interfaces logiques.

Chaque sous-interface est associée à un VLAN grâce à une balise IEEE 802.1Q.

Le lien entre le routeur et le commutateur fonctionne en mode Trunk.

Exemple :

- VLAN 10 : 192.168.10.0/24.
- VLAN 20 : 192.168.20.0/24.
- VLAN 30 : 192.168.30.0/24.

Le routeur possède une sous-interface pour chaque VLAN et sert de passerelle par défaut aux équipements concernés.

### Routage avec un commutateur de couche 3 (Layer 3 Switch)

Un commutateur de couche 3 peut effectuer directement le routage entre plusieurs VLAN.

Il utilise des interfaces virtuelles appelées SVI (Switched Virtual Interfaces).

Chaque SVI représente une interface logique associée à un VLAN.

Exemple :

| Interface | Adresse IP | VLAN |
|---|---|---|
| VLAN 10 | 192.168.10.1/24 | 10 |
| VLAN 20 | 192.168.20.1/24 | 20 |
| VLAN 30 | 192.168.30.1/24 | 30 |

Le commutateur assure alors le routage entre les différents réseaux IP.

Cette solution est couramment utilisée dans les infrastructures d'entreprise.

## VLAN natif (Native VLAN)

Sur une liaison Trunk IEEE 802.1Q, le VLAN natif correspond au VLAN dont les trames peuvent être transmises sans balise VLAN.

Son fonctionnement dépend de la configuration des équipements.

Il est important que les équipements situés aux deux extrémités d'une liaison Trunk utilisent une configuration cohérente du VLAN natif.

Une mauvaise configuration peut entraîner des problèmes de communication ou des risques de sécurité.

Bonnes pratiques :

- Éviter d'utiliser le VLAN 1 comme VLAN natif.
- Utiliser un VLAN dédié et inutilisé pour le VLAN natif.
- Ne pas attribuer d'équipements utilisateurs à ce VLAN.
- Vérifier la cohérence de configuration entre les commutateurs.

## VLAN voix (Voice VLAN)

Un Voice VLAN est un VLAN dédié au trafic de téléphonie IP.

Il permet de séparer les communications vocales du trafic informatique classique.

Cette séparation facilite :

- La gestion du trafic téléphonique.
- La mise en place de règles de qualité de service (QoS).
- L'administration des téléphones IP.
- L'isolation du trafic voix.

Un téléphone IP peut disposer d'un port de connexion permettant de raccorder également un ordinateur.

Dans cette configuration, le port du commutateur peut transporter simultanément un VLAN de données et un VLAN voix.

Exemple :

| Type de trafic | VLAN ID | Réseau |
|---|---|---|
| Données | 10 | 192.168.10.0/24 |
| Voix | 50 | 192.168.50.0/24 |

## VLAN et sécurité réseau

La segmentation VLAN constitue une première mesure d'organisation et d'isolation du réseau.

Elle permet notamment de limiter les communications directes entre différents groupes d'équipements.

Exemples d'utilisation :

- Séparer les postes utilisateurs des serveurs.
- Isoler le réseau invité du réseau interne.
- Séparer les équipements administratifs des équipements techniques.
- Isoler les équipements IoT.
- Séparer les téléphones IP des ordinateurs.

Cependant, un VLAN ne constitue pas à lui seul une protection complète.

Les communications entre VLAN doivent être contrôlées à l'aide de règles de filtrage adaptées.

Bonnes pratiques :

- Mettre en place des ACL (Access Control Lists).
- Utiliser des règles de pare-feu entre les réseaux sensibles.
- Limiter les VLAN autorisés sur les ports Trunk.
- Désactiver les ports inutilisés.
- Éviter d'utiliser le VLAN 1 pour les équipements sensibles.
- Contrôler les accès aux interfaces d'administration des équipements.
- Documenter les VLAN et leurs plages d'adresses IP.

## Configuration VLAN

Les exemples suivants utilisent une syntaxe de type Cisco IOS. Les commandes peuvent varier selon le constructeur et le modèle de commutateur.

### Créer un VLAN

```bash
enable
configure terminal

vlan 10
 name ADMIN
exit

vlan 20
 name IT
exit

vlan 30
 name GUEST
exit
```

### Configurer un port Access

Associer le port FastEthernet 0/1 au VLAN 10 :

```bash
interface fastEthernet 0/1
 switchport mode access
 switchport access vlan 10
exit
```

### Configurer un port Trunk

Configurer le port GigabitEthernet 0/1 en mode Trunk :

```bash
interface gigabitEthernet 0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
exit
```

Sur certains modèles Cisco, une configuration supplémentaire du protocole d'encapsulation peut être nécessaire. Sur d'autres, 802.1Q est utilisé automatiquement.

### Vérifier la configuration

Afficher les VLAN existants :

```bash
show vlan brief
```

Afficher les interfaces Trunk :

```bash
show interfaces trunk
```

Afficher la configuration d'une interface :

```bash
show running-config interface gigabitEthernet 0/1
```

## Dépannage VLAN

Plusieurs problèmes peuvent empêcher le fonctionnement correct d'une infrastructure utilisant des VLAN.

### Problème de communication au sein d'un VLAN

Causes possibles :

- Port Access associé au mauvais VLAN.
- Mauvaise configuration IP.
- Problème de câblage.
- Interface réseau désactivée.

Vérifications :

```bash
show vlan brief
show interfaces status
show running-config interface fastEthernet 0/1
```

### Problème de communication entre deux VLAN

Causes possibles :

- Routage inter-VLAN non configuré.
- Passerelle par défaut incorrecte.
- Interface SVI désactivée.
- Règles ACL ou pare-feu bloquant les communications.

Vérifications :

```bash
show ip interface brief
show ip route
show running-config
```

### Problème sur une liaison Trunk

Causes possibles :

- Interface configurée en mode Access.
- VLAN absent de la liste des VLAN autorisés.
- VLAN natif incohérent entre les deux équipements.
- Problème de négociation ou de configuration du lien.

Vérifications :

```bash
show interfaces trunk
show interfaces gigabitEthernet 0/1 switchport
show vlan brief
```

### Problème d'attribution DHCP

Causes possibles :

- Serveur DHCP inaccessible depuis le VLAN.
- Étendue DHCP inexistante ou épuisée.
- DHCP Relay absent ou mal configuré.
- Mauvaise configuration du VLAN sur le port Access.

Vérifications :

- Vérifier l'adresse IP du poste.
- Vérifier la passerelle par défaut.
- Vérifier la configuration du serveur DHCP.
- Vérifier la configuration du relais DHCP si nécessaire.

## Bonnes pratiques

Pour conserver une infrastructure réseau organisée, sécurisée et facile à maintenir :

- Définir un plan d'adressage IP cohérent avec les VLAN.
- Utiliser une nomenclature claire pour les VLAN.
- Documenter chaque VLAN, son ID, son usage et son sous-réseau.
- Séparer les réseaux utilisateurs, serveurs, invités et administration.
- Limiter les VLAN autorisés sur les liaisons Trunk.
- Mettre en place des règles de filtrage entre les VLAN.
- Surveiller les équipements réseau et leurs interfaces.
- Sauvegarder régulièrement les configurations des commutateurs.
- Vérifier la cohérence des configurations sur l'ensemble des équipements.

## Références

- [IEEE 802.1Q - Bridges and Bridged Networks](https://standards.ieee.org/standard/802_1Q-2022.html)
- [Cisco - VLAN Configuration Guide](https://www.cisco.com/c/en/us/support/docs/lan-switching/vlans/10023-3.html)
- [Cisco - Inter-VLAN Routing](https://www.cisco.com/c/en/us/support/docs/lan-switching/inter-vlan-routing/14976-50.html)
- [RFC 791 - Internet Protocol](https://www.rfc-editor.org/rfc/rfc791)
- [RFC 826 - Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826)