# DHCP (Dynamic Host Configuration Protocol)

## 1. Présentation

Le **DHCP (Dynamic Host Configuration Protocol)** est un protocole réseau permettant d'attribuer automatiquement une configuration IP aux équipements connectés à un réseau informatique.

Il évite de devoir configurer manuellement chaque poste de travail, serveur, imprimante ou équipement réseau.

Le DHCP permet notamment de distribuer :

- Une adresse IPv4.
- Un masque de sous-réseau.
- Une passerelle par défaut.
- Un ou plusieurs serveurs DNS.
- Une durée de validité de l'adresse IP (bail DHCP).
- D'autres paramètres réseau selon les besoins.

Le protocole DHCP fonctionne principalement sur UDP :

| Élément | Valeur |
|---|---|
| Protocole | DHCP |
| Transport | UDP |
| Port serveur | 67 |
| Port client | 68 |
| Fonction principale | Attribution automatique de configuration IP |
| RFC principale | RFC 2131 |

## 2. Fonctionnement du DHCP

Le fonctionnement classique du DHCP repose sur quatre étapes principales, connues sous le nom de **DORA**.

### 2.1 DHCP Discover

Le client ne possède pas encore d'adresse IP valide.

Il diffuse une requête DHCP Discover sur le réseau afin de rechercher un serveur DHCP disponible.

Cette requête est généralement envoyée en broadcast.

### 2.2 DHCP Offer

Le serveur DHCP répond en proposant une configuration réseau disponible.

Cette proposition contient notamment :

- Une adresse IP disponible.
- Le masque de sous-réseau.
- La passerelle par défaut.
- Les serveurs DNS.
- La durée du bail.

### 2.3 DHCP Request

Le client répond en indiquant le serveur DHCP et l'adresse IP qu'il souhaite utiliser.

Cette requête permet également d'informer les autres serveurs DHCP que leur proposition n'a pas été retenue.

### 2.4 DHCP Acknowledgment (ACK)

Le serveur DHCP confirme l'attribution de l'adresse IP.

Le client peut alors utiliser la configuration réseau reçue.

### Schéma du fonctionnement DORA

```text
+-------------------+                 +-------------------+
|                   |                 |                   |
|   CLIENT DHCP     |                 |   SERVEUR DHCP    |
|                   |                 |                   |
+-------------------+                 +-------------------+
          |                                     |
          | -------- DHCP DISCOVER -----------> |
          |                                     |
          | <--------- DHCP OFFER ------------- |
          |                                     |
          | --------- DHCP REQUEST -----------> |
          |                                     |
          | <--------- DHCP ACK --------------- |
          |                                     |
          |                                     |
          |       Configuration IP reçue        |
          |                                     |
```

## 3. Les paramètres distribués par DHCP

Un serveur DHCP peut transmettre plusieurs informations au client.

| Paramètre | Description | Exemple |
|---|---|---|
| Adresse IP | Adresse attribuée au client | 192.168.1.100 |
| Masque | Détermine le réseau et les hôtes | 255.255.255.0 |
| Passerelle | Permet de joindre les autres réseaux | 192.168.1.1 |
| DNS | Serveur de résolution de noms | 192.168.1.10 |
| Domaine | Nom du domaine réseau | entreprise.local |
| Bail | Durée d'utilisation de l'adresse | 24 heures |

Ces paramètres sont notamment transmis à travers les options DHCP.

## 4. Le bail DHCP (Lease)

Une adresse IP attribuée par DHCP est généralement associée à une durée de validité appelée **bail DHCP**.

Lorsque le bail arrive à expiration, le client doit renouveler son attribution afin de conserver son adresse IP.

### 4.1 Renouvellement du bail

Le renouvellement s'effectue généralement selon deux temporisations :

- **T1 (50 %)** : le client tente de renouveler son bail auprès du serveur DHCP initial.
- **T2 (87,5 %)** : si le renouvellement échoue, le client tente de contacter un serveur DHCP disponible.

Si aucun serveur ne répond avant expiration du bail, le client ne peut plus utiliser cette adresse IP.

### 4.2 Libération d'une adresse IP

Lorsqu'un client n'a plus besoin de son adresse IP, il peut envoyer un message DHCP Release afin de libérer son bail.

## 5. Les types d'attribution DHCP

Il existe trois principaux modes d'attribution.

### 5.1 Attribution dynamique

Le serveur attribue automatiquement une adresse IP disponible dans une plage définie.

L'adresse est associée à un bail temporaire.

**Utilisation :**
- Ordinateurs professionnels.
- Smartphones.
- Tablettes.
- Équipements mobiles.

### 5.2 Attribution automatique

Le serveur attribue automatiquement une adresse IP à un client, généralement de manière permanente ou avec une durée de bail très longue selon son implémentation.

### 5.3 Réservation DHCP

Une réservation permet d'associer une adresse IP précise à un équipement identifié, généralement grâce à son adresse MAC.

**Exemple :**

| Équipement | Adresse MAC | Adresse IP réservée |
|---|---|---|
| Imprimante | 00:11:22:33:44:55 | 192.168.1.20 |
| Serveur | 00:AA:BB:CC:DD:EE | 192.168.1.30 |
| Poste administratif | 00:FF:11:22:33:44 | 192.168.1.50 |

La réservation permet de conserver une adresse IP connue tout en centralisant la gestion de l'adressage sur le serveur DHCP.

## 6. Organisation d'un serveur DHCP

Un serveur DHCP utilise généralement plusieurs éléments de configuration.

### 6.1 Étendue DHCP (Scope)

Une étendue définit une plage d'adresses IP pouvant être distribuées aux clients.

Exemple :

```text
Réseau : 192.168.1.0/24

Plage DHCP :
192.168.1.100 à 192.168.1.200

Passerelle :
192.168.1.1

DNS :
192.168.1.10

Masque :
255.255.255.0
```

### 6.2 Exclusions

Les exclusions permettent de retirer certaines adresses de la plage distribuée automatiquement.

Elles sont utiles pour les équipements nécessitant une configuration IP statique.

Exemple :

```text
192.168.1.1   Passerelle
192.168.1.10  Serveur DNS
192.168.1.20  Imprimante
192.168.1.30  Serveur
```

### 6.3 Options DHCP

Les options permettent de transmettre des paramètres supplémentaires aux clients.

| Option | Fonction |
|---|---|
| 003 | Passerelle par défaut |
| 006 | Serveurs DNS |
| 015 | Nom de domaine DNS |
| 042 | Serveur NTP |
| 066 | Nom du serveur TFTP |
| 067 | Nom du fichier de démarrage |

## 7. DHCP et VLAN

Dans une infrastructure réseau segmentée en VLAN, chaque VLAN possède généralement son propre réseau IP et sa propre étendue DHCP.

Exemple :

| VLAN | Service | Réseau | Plage DHCP |
|---|---|---|---|
| 10 | Administration | 192.168.10.0/24 | 192.168.10.100-200 |
| 20 | Informatique | 192.168.20.0/24 | 192.168.20.100-200 |
| 30 | Téléphonie | 192.168.30.0/24 | 192.168.30.100-200 |
| 40 | Invités | 192.168.40.0/24 | 192.168.40.100-200 |

Chaque VLAN peut utiliser une étendue DHCP différente.

### 7.1 DHCP Relay

Les requêtes DHCP sont initialement diffusées en broadcast et ne traversent normalement pas les routeurs.

Lorsqu'un serveur DHCP est situé sur un autre réseau, il est nécessaire d'utiliser un relais DHCP.

Le relais DHCP, également appelé DHCP Relay Agent, transmet les requêtes vers le serveur DHCP distant.

Exemple :

```text
+-------------------+
|   CLIENT VLAN 10  |
|   192.168.10.100  |
+-------------------+
          |
          |
+-------------------+
|   SWITCH / ROUTEUR|
|                   |
|   DHCP RELAY      |
+-------------------+
          |
          |
          | Réseau routé
          |
+-------------------+
|   SERVEUR DHCP    |
|   192.168.1.10    |
+-------------------+
```

Le relais renseigne notamment le champ `giaddr` afin que le serveur puisse identifier le réseau d'origine et choisir la bonne étendue.

## 8. Configuration DHCP

### 8.1 Configuration sous Windows Server

Sur Windows Server, le rôle DHCP permet de gérer les attributions d'adresses IP.

Étapes principales :

1. Ouvrir le Gestionnaire de serveur.
2. Ajouter le rôle DHCP.
3. Installer le service DHCP.
4. Autoriser le serveur DHCP dans Active Directory si nécessaire.
5. Ouvrir la console DHCP.
6. Créer une nouvelle étendue IPv4.
7. Définir la plage d'adresses.
8. Configurer les exclusions.
9. Définir la passerelle et les serveurs DNS.
10. Activer l'étendue.

### 8.2 Configuration sous Linux (ISC DHCP)

Exemple de configuration avec ISC DHCP Server.

Fichier :

```bash
/etc/dhcp/dhcpd.conf
```

Exemple :

```conf
default-lease-time 600;
max-lease-time 7200;

authoritative;

subnet 192.168.1.0 netmask 255.255.255.0 {

    range 192.168.1.100 192.168.1.200;

    option routers 192.168.1.1;

    option subnet-mask 255.255.255.0;

    option domain-name-servers 192.168.1.10, 8.8.8.8;

    option domain-name "entreprise.local";
}
```

Redémarrage du service (selon la distribution) :

```bash
sudo systemctl restart isc-dhcp-server
```

Vérification :

```bash
sudo systemctl status isc-dhcp-server
```

**Remarque :** ISC DHCP est un logiciel historique dont le développement a été arrêté. Pour un nouveau déploiement, il est préférable d'étudier Kea DHCP, son successeur recommandé dans l'écosystème ISC.

## 9. Commandes de diagnostic DHCP

Plusieurs commandes permettent de vérifier la configuration IP et de diagnostiquer les problèmes DHCP.

### 9.1 Windows

Afficher la configuration IP :

```cmd
ipconfig /all
```

Libérer l'adresse IP :

```cmd
ipconfig /release
```

Demander une nouvelle adresse IP :

```cmd
ipconfig /renew
```

Vider le cache DNS :

```cmd
ipconfig /flushdns
```

### 9.2 Linux

Afficher les interfaces réseau :

```bash
ip addr
```

Afficher les routes :

```bash
ip route
```

Vérifier les services DHCP :

```bash
systemctl status isc-dhcp-server
```

Consulter les journaux :

```bash
journalctl -u isc-dhcp-server
```

Observer les échanges DHCP :

```bash
sudo tcpdump -ni eth0 'udp port 67 or udp port 68'
```

Cette dernière commande permet d'observer les échanges DHCP sur une interface réseau.

## 10. Pannes DHCP et dépannage

Un dysfonctionnement DHCP peut empêcher un équipement d'obtenir une configuration IP valide.

### 10.1 Absence d'adresse IP

**Symptôme :**

Un poste Windows reçoit une adresse de type `169.254.x.x`.

**Causes possibles :**
- Serveur DHCP indisponible.
- Câble réseau débranché.
- Port de switch désactivé.
- VLAN incorrect.
- Étendue DHCP épuisée.
- Relais DHCP mal configuré.

**Solutions :**
1. Vérifier la connexion physique.
2. Contrôler le VLAN du port switch.
3. Vérifier la disponibilité du serveur DHCP.
4. Contrôler les étendues disponibles.
5. Vérifier la configuration du DHCP Relay.
6. Renouveler le bail DHCP.

### 10.2 Conflit d'adresses IP

**Symptôme :**

Deux équipements utilisent la même adresse IP.

**Causes possibles :**
- Adresse statique située dans une plage DHCP.
- Réservation DHCP incorrecte.
- Plusieurs serveurs DHCP mal configurés.

**Solutions :**
- Vérifier les exclusions DHCP.
- Contrôler les réservations.
- Identifier les équipements utilisant l'adresse concernée.
- Vérifier les serveurs DHCP présents sur le réseau.

### 10.3 Serveur DHCP inaccessible

**Symptôme :**

Les clients ne reçoivent plus de configuration réseau.

**Solutions :**
- Vérifier l'état du service DHCP.
- Contrôler la connectivité réseau.
- Examiner les journaux du serveur.
- Vérifier les règles de pare-feu.
- Contrôler les relais DHCP.

### 10.4 Étendue DHCP saturée

**Symptôme :**

Le serveur ne dispose plus d'adresses IP disponibles.

**Solutions :**
- Examiner les baux actifs.
- Supprimer les réservations inutiles.
- Adapter la plage d'adresses.
- Réduire les durées de bail si cela correspond à l'usage.
- Agrandir le sous-réseau si nécessaire.

## 11. DHCP et sécurité réseau

Le DHCP représente un service essentiel, mais il peut également être exploité pour perturber le fonctionnement d'un réseau.

### 11.1 DHCP Rogue

Un serveur DHCP non autorisé peut distribuer de mauvaises configurations réseau.

Il peut notamment fournir :
- Une mauvaise passerelle.
- Un serveur DNS malveillant.
- Une configuration réseau incorrecte.

### 11.2 DHCP Starvation

Une attaque DHCP Starvation consiste à épuiser la plage d'adresses disponibles en multipliant les demandes d'attribution.

Cela empêche les clients légitimes d'obtenir une adresse IP.

### 11.3 DHCP Snooping

Le DHCP Snooping est une fonctionnalité de sécurité disponible sur de nombreux commutateurs administrables.

Elle permet notamment de :
- Identifier les ports de confiance.
- Bloquer les réponses DHCP provenant de ports non autorisés.
- Limiter certaines demandes DHCP.
- Construire une table de correspondance entre IP, MAC, VLAN et port.

### 11.4 Bonnes pratiques

- Utiliser uniquement des serveurs DHCP autorisés.
- Activer DHCP Snooping lorsque disponible.
- Protéger l'accès administratif aux serveurs.
- Surveiller les journaux DHCP.
- Segmenter le réseau avec des VLAN.
- Contrôler régulièrement les étendues et les réservations.
- Documenter les plages d'adresses utilisées.

## 12. DHCP dans les infrastructures médicales

Dans un établissement de santé, DHCP participe à la connectivité de nombreux équipements informatiques et médicaux.

Exemples :
- Postes informatiques des soignants.
- Imprimantes médicales.
- Terminaux mobiles.
- Moniteurs de surveillance connectés.
- Équipements d'imagerie médicale.
- Téléphones IP.
- Postes informatiques des services administratifs.

### Points de vigilance

Certains équipements médicaux nécessitent une configuration réseau stable et documentée.

Il convient notamment de :
- Prévoir des réservations DHCP lorsque le constructeur le permet.
- Respecter les recommandations réseau des fabricants.
- Séparer les équipements médicaux des réseaux utilisateurs.
- Contrôler les dépendances DNS et les passerelles.
- Éviter les modifications d'adressage non planifiées.
- Maintenir une documentation à jour.

Toute modification du DHCP sur un réseau médical doit être réalisée avec précaution afin de ne pas interrompre les communications entre les équipements et les systèmes hospitaliers.

## 13. Schémas et illustrations

Les illustrations associées à cette documentation peuvent être stockées dans :

```text
resources/network/schemas/logique/
resources/network/schemas/depannage/
```

Illustrations recommandées :

| Fichier | Description |
|---|---|
| dhcp-fonctionnement.jpg | Échanges DORA entre client et serveur |
| dhcp-vlan.jpg | Attribution DHCP sur plusieurs VLAN |
| dhcp-relay.jpg | Fonctionnement d'un relais DHCP |
| panne-dhcp.jpg | Exemple de panne DHCP et diagnostic |

## 14. Bonnes pratiques d'administration

Pour maintenir une infrastructure DHCP fiable :

- Centraliser la gestion des adresses IP.
- Documenter chaque étendue DHCP.
- Définir des exclusions cohérentes.
- Utiliser des réservations pour les équipements nécessitant une adresse stable.
- Surveiller l'utilisation des plages IP.
- Mettre en place des mécanismes de redondance lorsque nécessaire.
- Sauvegarder régulièrement la configuration DHCP.
- Contrôler les journaux et les événements.
- Sécuriser les ports des commutateurs.
- Tester les modifications avant leur mise en production.

## 15. Conclusion

Le DHCP est un service fondamental des infrastructures réseau modernes.

Il simplifie l'administration des adresses IP, réduit les erreurs de configuration et facilite la gestion des équipements connectés.

Sa bonne configuration est particulièrement importante dans les infrastructures professionnelles comprenant plusieurs VLAN, des sites distants, des services Cloud ou des équipements médicaux connectés.

La surveillance du service, la sécurisation des échanges et la documentation des étendues permettent de garantir une infrastructure réseau plus fiable et plus facile à maintenir.

## 16. Références techniques

- RFC 2131 — Dynamic Host Configuration Protocol.
- RFC 2132 — DHCP Options and BOOTP Vendor Extensions.
- RFC 3046 — DHCP Relay Agent Information Option.
- RFC 3118 — Authentication for DHCP Messages.
- RFC 8415 — DHCP for IPv6 (DHCPv6).
- Documentation Microsoft Learn — DHCP Server.
- Documentation officielle ISC — Kea DHCP.