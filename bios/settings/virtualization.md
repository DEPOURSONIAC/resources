# Virtualization (Virtualisation matérielle)

## 1. Présentation

La virtualisation matérielle permet à un ordinateur d'exécuter plusieurs systèmes d'exploitation ou environnements isolés sur une même machine physique.

Elle est notamment utilisée par les logiciels de virtualisation tels que :

- VMware Workstation
- Oracle VirtualBox
- Microsoft Hyper-V
- Proxmox VE
- ESXi

Pour fonctionner correctement et bénéficier des performances optimales, ces logiciels peuvent avoir besoin de fonctionnalités de virtualisation intégrées au processeur.

Ces fonctionnalités doivent parfois être activées dans le BIOS/UEFI.

## 2. Les technologies de virtualisation

Les principaux fabricants de processeurs proposent leurs propres technologies.

| Fabricant | Technologie | Description |
|---|---|---|
| Intel | Intel VT-x | Virtualisation matérielle du processeur |
| Intel | Intel VT-d | Virtualisation des entrées/sorties et accès direct aux périphériques |
| AMD | AMD-V (SVM) | Virtualisation matérielle des processeurs AMD |
| AMD | AMD-Vi (IOMMU) | Gestion de la virtualisation des entrées/sorties |

### Intel VT-x

Intel VT-x permet au processeur d'exécuter des machines virtuelles avec une prise en charge matérielle de la virtualisation.

Cette technologie est notamment utilisée par VMware, VirtualBox et Hyper-V.

### Intel VT-d

Intel VT-d permet de gérer les accès directs aux périphériques depuis les machines virtuelles.

Elle est notamment utile pour le *PCI Passthrough*, qui permet d'attribuer certains périphériques physiques à une machine virtuelle.

### AMD-V (SVM)

AMD-V, également appelée SVM (Secure Virtual Machine), est la technologie de virtualisation matérielle proposée par AMD.

Elle permet aux hyperviseurs d'exécuter des machines virtuelles avec l'assistance du processeur.

### AMD-Vi (IOMMU)

AMD-Vi, généralement désignée sous le terme IOMMU, permet de gérer et d'isoler les accès aux périphériques matériels.

Elle est notamment utilisée pour le passthrough de périphériques.

## 3. Paramètres dans le BIOS/UEFI

Selon le fabricant de la carte mère ou de l'ordinateur, les options peuvent porter différents noms.

| Technologie | Noms possibles dans le BIOS/UEFI |
|---|---|
| Intel VT-x | Intel Virtualization Technology, VT-x |
| Intel VT-d | Intel VT-d, VT-d |
| AMD-V | SVM Mode, AMD-V, Secure Virtual Machine |
| IOMMU | IOMMU, AMD IOMMU |

Ces paramètres se trouvent généralement dans les menus :

- Advanced
- CPU Configuration
- Processor Configuration
- Security
- System Configuration

L'emplacement exact dépend du constructeur et du modèle.

## 4. Activer la virtualisation matérielle

### Sur un processeur Intel

1. Redémarrer l'ordinateur.
2. Accéder au BIOS/UEFI.
3. Ouvrir le menu Advanced ou CPU Configuration.
4. Rechercher Intel Virtualization Technology ou Intel VT-x.
5. Modifier le paramètre sur Enabled.
6. Si nécessaire, activer également Intel VT-d.
7. Enregistrer les modifications avec Save & Exit.

### Sur un processeur AMD

1. Redémarrer l'ordinateur.
2. Accéder au BIOS/UEFI.
3. Ouvrir le menu Advanced ou CPU Configuration.
4. Rechercher SVM Mode ou AMD-V.
5. Modifier le paramètre sur Enabled.
6. Si nécessaire, activer également IOMMU.
7. Enregistrer les modifications avec Save & Exit.

**Attention :** VT-d et IOMMU ne sont pas indispensables à toutes les machines virtuelles. Leur activation dépend des fonctionnalités recherchées et de la compatibilité du matériel.

## 5. Vérifier l'activation sous Windows

### Avec le Gestionnaire des tâches

1. Ouvrir le Gestionnaire des tâches avec `Ctrl + Shift + Échap`.
2. Aller dans l'onglet Performances.
3. Sélectionner Processeur.
4. Repérer la ligne Virtualisation.

Résultat attendu :

- Activée : la virtualisation matérielle est disponible et activée dans le firmware.
- Désactivée : la virtualisation matérielle n'est pas activée dans le firmware.

### Avec PowerShell

Exécuter la commande suivante :

```powershell
Get-CimInstance Win32_Processor |
    Select-Object Name, VirtualizationFirmwareEnabled,
                  VMMonitorModeExtensions,
                  SecondLevelAddressTranslationExtensions
```

Principales propriétés :

- `VirtualizationFirmwareEnabled` : indique si la virtualisation est activée dans le firmware.
- `VMMonitorModeExtensions` : indique la disponibilité des extensions nécessaires à l'exécution d'un hyperviseur.
- `SecondLevelAddressTranslationExtensions` : indique la prise en charge de la traduction d'adresses de second niveau (SLAT).

## 6. Vérifier la compatibilité du processeur

Avant d'utiliser un logiciel de virtualisation, vérifier que le processeur prend en charge les technologies nécessaires.

Sous Windows, on peut utiliser :

```powershell
systeminfo
```

La commande affiche notamment des informations sur les exigences Hyper-V.

Selon la version de Windows et la configuration de la machine, les informations peuvent indiquer si les fonctionnalités nécessaires sont disponibles.

Il est également possible de consulter les caractéristiques du processeur sur le site officiel du fabricant.

## 7. Dépannage

| Problème | Cause possible | Solution |
|---|---|---|
| Virtualisation indiquée comme désactivée | VT-x ou SVM désactivé dans le BIOS/UEFI | Activer la fonctionnalité correspondante |
| VirtualBox indique que la virtualisation matérielle est indisponible | Fonctionnalité désactivée ou processeur incompatible | Vérifier les paramètres du BIOS/UEFI et la compatibilité CPU |
| Hyper-V ne démarre pas | Fonctionnalités matérielles ou prérequis Windows manquants | Vérifier les exigences Hyper-V |
| Impossible d'activer SVM | Option absente ou BIOS/UEFI ancien | Vérifier la documentation constructeur et les mises à jour disponibles |
| Passthrough PCI impossible | IOMMU ou VT-d désactivé, ou matériel incompatible | Vérifier la prise en charge et les paramètres associés |

### Conflits entre hyperviseurs

Plusieurs technologies de virtualisation peuvent coexister, mais leur interaction dépend de l'hyperviseur, de sa version et de la configuration de Windows.

Par exemple, Hyper-V peut être utilisé avec certaines versions de VirtualBox ou VMware grâce aux mécanismes de compatibilité disponibles.

En cas de problème, vérifier les prérequis et les recommandations du logiciel utilisé avant de désactiver des fonctionnalités Windows.

## 8. Bonnes pratiques

- Activer la virtualisation matérielle uniquement si elle est nécessaire.
- Vérifier la compatibilité du processeur avant d'installer un hyperviseur.
- Activer VT-d ou IOMMU uniquement si les fonctionnalités utilisées le nécessitent.
- Consulter la documentation du constructeur pour identifier les bons paramètres.
- Éviter de modifier les autres paramètres du BIOS/UEFI sans connaître leur fonction.
- Conserver une trace des modifications effectuées.

## 9. Références

- [Intel Virtualization Technology](https://www.intel.com/content/www/us/en/virtualization/virtualization-technology/intel-virtualization-technology.html)
- [Intel VT-d](https://www.intel.com/content/www/us/en/architecture-and-technology/virtualization/virtualization-technology/intel-virtualization-technology.html)
- [AMD Virtualization](https://www.amd.com/)
- [Microsoft Hyper-V](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/overview)