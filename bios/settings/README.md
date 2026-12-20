# Settings - Configuration BIOS / UEFI

## 1. Présentation

Ce répertoire regroupe les documentations relatives aux paramètres de configuration du BIOS / UEFI.

Le BIOS Setup permet de configurer différents éléments du fonctionnement de l'ordinateur, notamment la sécurité, la virtualisation, les périphériques de stockage et les options de démarrage.

Il est notamment utilisé pour :
- Configurer les paramètres de sécurité.
- Activer ou désactiver la virtualisation matérielle.
- Configurer les modes de stockage.
- Gérer les options de démarrage UEFI et Legacy.
- Configurer certaines fonctionnalités matérielles.

## 2. Organisation

| Fichier | Description |
|---|---|
| `bios-vs-uefi.md` | Comprendre les différences entre BIOS Legacy et UEFI |
| `secure-boot.md` | Comprendre et configurer Secure Boot |
| `tpm.md` | Présentation et configuration du TPM |
| `virtualization.md` | Activer la virtualisation Intel VT-x / AMD-V |
| `sata-ahci-raid.md` | Comprendre les modes SATA, AHCI et RAID |
| `boot-mode.md` | Comprendre les modes de démarrage UEFI et Legacy |
| `fast-boot.md` | Comprendre et configurer Fast Boot |

## 3. Contenu

### BIOS vs UEFI
Présentation des différences entre l'ancien mode BIOS Legacy et le firmware UEFI moderne.

### Secure Boot
Fonctionnalité de sécurité qui vérifie les composants logiciels autorisés au démarrage de l'ordinateur.

### TPM
Présentation du Trusted Platform Module, une fonctionnalité de sécurité matérielle ou firmware notamment utilisée par Windows.

### Virtualization
Configuration des technologies de virtualisation matérielle Intel VT-x et AMD-V, nécessaires à certains hyperviseurs et machines virtuelles.

### SATA / AHCI / RAID
Présentation des différents modes de fonctionnement des contrôleurs de stockage et de leurs conséquences sur les systèmes installés.

### Boot Mode
Explication des modes de démarrage UEFI et Legacy / CSM et de leurs différences.

### Fast Boot
Présentation de la fonctionnalité permettant de réduire le temps de démarrage de l'ordinateur en limitant certaines vérifications au démarrage.

## 4. Bonnes pratiques

- Identifier le modèle de l'ordinateur avant de modifier les paramètres.
- Noter les valeurs initiales avant toute modification.
- Vérifier la compatibilité des paramètres avec le système d'exploitation.
- Éviter de modifier les paramètres de stockage sans connaître leur impact.
- Ne pas désactiver Secure Boot ou TPM sans raison précise.
- Enregistrer les modifications uniquement après vérification.

## 5. Attention

Les paramètres disponibles peuvent varier selon le constructeur, le modèle et la version du BIOS / UEFI.

Certaines modifications peuvent empêcher le démarrage du système d'exploitation ou provoquer des problèmes de compatibilité matérielle.

Il est recommandé de consulter la documentation du constructeur avant toute modification.