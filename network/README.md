# Network

Ce dossier regroupe la documentation et les ressources liées à l'administration et à l'infrastructure réseau.

Il a pour objectif de centraliser les connaissances sur les protocoles, les équipements, les architectures réseau, les configurations, les technologies de communication et les procédures de dépannage.

## Structure du dossier

### `documentation/`

Documentation technique sur les principaux concepts, protocoles et technologies réseau.

| Fichier | Description |
|---|---|
| `adressage-ip.md` | Comprendre l'adressage IPv4/IPv6, les masques et les sous-réseaux. |
| `vlan.md` | Présentation des VLAN, de la segmentation réseau et de leur configuration. |
| `dhcp.md` | Fonctionnement du protocole DHCP et attribution automatique des adresses IP. |
| `dns.md` | Fonctionnement du DNS, résolution de noms et enregistrements DNS. |
| `routage.md` | Principes du routage, passerelles et communication entre réseaux. |
| `wan.md` | Fonctionnement des réseaux WAN, interconnexion de sites et accès Internet. |
| `cloud.md` | Présentation du Cloud Computing, des infrastructures cloud et des services hébergés. |
| `voip.md` | Fonctionnement de la téléphonie IP, des protocoles VoIP et des communications réseau. |
| `reseaux-medicaux.md` | Présentation des infrastructures réseau médicales, des équipements connectés et des contraintes spécifiques aux environnements hospitaliers. |

### `schemas/`

Schémas et illustrations permettant de visualiser les architectures et les infrastructures réseau.

#### `logique/`

Schémas représentant l'organisation logique du réseau.

| Fichier | Description |
|---|---|
| `reseau-entreprise.jpg` | Exemple d'architecture réseau d'entreprise. |
| `segmentation-vlan.jpg` | Illustration de la segmentation d'un réseau avec des VLAN. |
| `reseau-multi-sites.jpg` | Exemple d'interconnexion de plusieurs sites. |
| `architecture-wan.jpg` | Illustration d'une architecture WAN reliant plusieurs réseaux distants. |
| `architecture-cloud.jpg` | Exemple d'interconnexion entre une infrastructure locale et des services Cloud. |
| `reseau-voip.jpg` | Illustration d'une infrastructure de téléphonie IP. |
| `reseau-hospitalier.jpg` | Exemple d'architecture réseau dans un établissement de santé. |

#### `physique/`

Schémas et illustrations représentant l'infrastructure physique.

| Fichier | Description |
|---|---|
| `baie-informatique.jpg` | Organisation d'une baie informatique. |
| `brassage-reseau.jpg` | Exemple de brassage et de raccordement réseau. |
| `infrastructure-lan.jpg` | Illustration d'une infrastructure réseau locale. |
| `infrastructure-wifi.jpg` | Exemple d'installation et de couverture d'un réseau Wi-Fi. |
| `infrastructure-telephonie.jpg` | Exemple de raccordement et d'organisation des équipements de téléphonie IP. |
| `infrastructure-medicale.jpg` | Illustration d'une infrastructure réseau intégrant des équipements médicaux connectés. |

#### `depannage/`

Schémas illustrant les pannes et les méthodes de diagnostic réseau.

| Fichier | Description |
|---|---|
| `diagnostic-reseau.jpg` | Méthodologie générale de diagnostic réseau. |
| `panne-dhcp.jpg` | Illustration d'un problème d'attribution d'adresse IP. |
| `panne-dns.jpg` | Illustration d'un problème de résolution DNS. |
| `perte-connectivite.jpg` | Exemple de perte de connectivité réseau. |
| `panne-wan.jpg` | Illustration d'une interruption de connexion entre plusieurs sites. |
| `panne-voip.jpg` | Exemple de dysfonctionnement d'un service de téléphonie IP. |

### `assets/`

Ressources et illustrations liées aux équipements réseau, aux technologies de communication et aux infrastructures connectées.

| Dossier | Description |
|---|---|
| `routers/` | Images et ressources sur les routeurs et équipements de routage. |
| `switches/` | Images et ressources sur les commutateurs réseau. |
| `firewalls/` | Images et ressources sur les pare-feu et solutions de sécurité réseau. |
| `servers/` | Images et ressources sur les serveurs et infrastructures informatiques. |
| `computers/` | Images et ressources sur les ordinateurs et postes clients. |
| `printers/` | Images et ressources sur les imprimantes réseau. |
| `wifi/` | Images et ressources sur les équipements et technologies Wi-Fi. |
| `phones/` | Images et ressources sur les téléphones fixes et appareils téléphoniques. |
| `mobile/` | Images et ressources sur les smartphones, tablettes et terminaux mobiles. |
| `voip/` | Images et ressources sur les équipements et technologies de téléphonie IP. |
| `wan/` | Images et ressources sur les équipements et technologies WAN, Internet et interconnexions distantes. |
| `cloud/` | Images et ressources sur les infrastructures Cloud, les fournisseurs et les services hébergés. |
| `medical/` | Images et ressources sur les équipements médicaux connectés aux infrastructures réseau. |
| `watch/` | Images et ressources sur les équipements audiovisuels, les caméras, les télévisions et les systèmes de diffusion vidéo. |
| `power/` | Images et ressources sur les équipements d'alimentation électrique, les onduleurs, les alimentations redondantes et les systèmes de secours. |
| `misc/` | Images et ressources diverses sur les icônes, symboles et éléments graphiques ne correspondant pas aux autres catégories. |

#### `medical/`

Organisation des ressources liées aux équipements médicaux.

| Dossier | Description |
|---|---|
| `imaging/` | Images et ressources sur les équipements d'imagerie médicale : IRM, scanners et radiologie. |
| `monitoring/` | Images et ressources sur les moniteurs patients et équipements de surveillance médicale. |
| `devices/` | Images et ressources sur les dispositifs médicaux connectés. |
| `workstations/` | Images et ressources sur les postes informatiques médicaux. |

### `troubleshooting/`

Documentation consacrée aux commandes et outils de diagnostic réseau.

| Fichier | Description |
|---|---|
| `ping.md` | Tester la connectivité entre deux équipements. |
| `traceroute.md` | Identifier le chemin emprunté par les paquets réseau. |
| `ipconfig.md` | Consulter et diagnostiquer la configuration IP sous Windows. |
| `nslookup.md` | Interroger les serveurs DNS et diagnostiquer la résolution de noms. |

## Objectifs

- Comprendre les principes fondamentaux des réseaux informatiques.
- Centraliser les informations sur les protocoles et les services réseau.
- Conserver des exemples d'architectures et de configurations.
- Identifier et diagnostiquer les problèmes de connectivité.
- Comprendre les infrastructures LAN, WAN et Cloud.
- Documenter les technologies de communication et de téléphonie IP.
- Identifier les équipements médicaux connectés et leurs interactions avec le réseau.
- Disposer de références utiles pour l'administration et la maintenance des infrastructures réseau.

## Évolution

Ce dossier sera enrichi progressivement avec de nouvelles documentations, des schémas, des exemples de configuration, des illustrations d'équipements et des procédures de dépannage.

L'organisation pourra évoluer en fonction des besoins et des sujets abordés, notamment autour des infrastructures Cloud, des réseaux multi-sites, de la téléphonie IP, de la cybersécurité et des environnements médicaux connectés.