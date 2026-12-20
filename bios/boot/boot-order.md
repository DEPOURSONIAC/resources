# Boot Order - Ordre de démarrage

## 1. Présentation

Le **Boot Order** (ordre de démarrage) définit l'ordre dans lequel un ordinateur recherche un périphérique ou un système d'exploitation pour démarrer.

Au démarrage, le BIOS / UEFI examine les périphériques selon cet ordre et tente de lancer un système d'exploitation.

Il est notamment utilisé pour :
- Définir le disque principal de démarrage.
- Démarrer depuis une clé USB.
- Configurer le démarrage depuis un lecteur optique.
- Prioriser le démarrage réseau (PXE).
- Résoudre certains problèmes de démarrage.

> Définir l'ordre de priorité des périphériques de démarrage afin que l'ordinateur sélectionne automatiquement le système d'exploitation ou le support à lancer.
> Démarrage automatique selon un ordre de priorité configuré.

## 2. Exemple d'ordre de démarrage

Un ordinateur peut avoir la configuration suivante :

| Priorité | Périphérique | Fonction |
|---|---|---|
| 1 | Windows Boot Manager | Démarrage de Windows |
| 2 | SSD / HDD | Démarrage depuis un disque |
| 3 | USB Storage Device | Démarrage depuis une clé USB |
| 4 | Network Boot (PXE) | Démarrage depuis le réseau |
| 5 | CD/DVD Drive | Démarrage depuis un support optique |

Le firmware essaie les options dans l'ordre configuré, selon les périphériques détectés et les entrées de démarrage disponibles.

## 3. Accéder au BIOS / UEFI

Pour modifier l'ordre de démarrage :

1. Éteindre ou redémarrer l'ordinateur.
2. Allumer l'ordinateur.
3. Appuyer plusieurs fois sur la touche d'accès au BIOS / UEFI dès le démarrage.
4. Attendre l'ouverture de l'interface de configuration.
5. Rechercher une rubrique nommée `Boot`, `Boot Sequence` ou `Boot Priority`.

### Touches courantes selon le constructeur

| Constructeur | Touche BIOS / UEFI |
|---|---|
| Dell | F2 |
| HP | Échap (ESC), puis F10 |
| Lenovo | F1 ou F2 selon le modèle |
| ASUS | F2 ou Suppr |
| Acer | F2 ou Suppr |
| MSI | Suppr |
| Toshiba | F2 ou Échap selon le modèle |

**Attention :** les touches peuvent varier selon le modèle et la génération de l'ordinateur.

## 4. Modifier le Boot Order

La procédure dépend du firmware, mais les étapes sont généralement les suivantes :

1. Accéder au BIOS / UEFI.
2. Ouvrir la rubrique `Boot`.
3. Identifier la liste des périphériques de démarrage.
4. Sélectionner le périphérique à déplacer.
5. Modifier sa priorité avec les touches indiquées à l'écran.
6. Placer le périphérique souhaité en première position.
7. Enregistrer les modifications avec `Save & Exit`.

La touche `F10` est souvent utilisée pour enregistrer et quitter, mais cela dépend du constructeur.

## 5. Exemple : démarrer prioritairement sur une clé USB

Pour démarrer automatiquement sur une clé USB lorsqu'elle est connectée :

1. Brancher la clé USB bootable.
2. Accéder au BIOS / UEFI.
3. Ouvrir la rubrique `Boot`.
4. Placer `USB Storage Device` ou l'entrée correspondant à la clé USB en première position.
5. Placer le disque interne en deuxième position.
6. Enregistrer les modifications.
7. Redémarrer l'ordinateur.

Si la clé USB est détectée et compatible, l'ordinateur tentera de démarrer dessus en priorité.

Une fois l'installation ou le dépannage terminé, il est généralement préférable de remettre le disque interne en première position.

## 6. Différence entre UEFI et Legacy

Le mode de démarrage influence les entrées disponibles dans le Boot Order.

| Mode | Description |
|---|---|
| UEFI | Mode moderne utilisant des entrées de démarrage enregistrées dans le firmware |
| Legacy / CSM | Mode de compatibilité avec l'ancien démarrage de type BIOS |

En mode UEFI, une entrée comme `Windows Boot Manager` peut apparaître plutôt que le nom brut du disque.
**Important :** ne pas modifier le mode UEFI / Legacy sans vérifier la compatibilité du système installé. Un changement peut empêcher le démarrage de Windows ou d'un autre système.


Pour approfondir ce sujet, consulter `settings/bios-vs-uefi.md`.

## 7. Enregistrer ou annuler les modifications

Après avoir modifié l'ordre de démarrage, deux possibilités existent :

- **Save & Exit** : enregistrer les changements et redémarrer.
- **Discard Changes & Exit** : quitter sans conserver les changements.

Il est recommandé de vérifier les paramètres avant de les enregistrer.

## 8. Dépannage

| Problème | Cause possible | Solution |
|---|---|---|
| Le disque interne n'apparaît pas | Disque non détecté | Vérifier les connexions et la détection dans le BIOS / UEFI |
| La clé USB n'apparaît pas | Clé non bootable ou incompatible | Tester la clé et vérifier le mode de démarrage |
| Les changements ne sont pas conservés | Modifications non enregistrées | Utiliser Save & Exit |
| Windows ne démarre plus | Ordre de démarrage incorrect | Remettre Windows Boot Manager en première position |
| Le démarrage réseau échoue | PXE désactivé ou réseau indisponible | Vérifier la configuration PXE et réseau |

## 9. Bonnes pratiques

- Noter l'ordre de démarrage initial avant toute modification.
- Placer le système d'exploitation principal en première position pour un usage quotidien.
- Utiliser le Boot Menu pour un démarrage ponctuel depuis une clé USB.
- Éviter de modifier le mode UEFI / Legacy sans nécessité.
- Vérifier les changements avant de quitter le BIOS / UEFI.

## 10. Ressources

- [Dell - Support](https://www.dell.com/support/home/)
- [HP - Support](https://support.hp.com/)
- [Lenovo - Support](https://support.lenovo.com/)
- [ASUS - Support](https://www.asus.com/support/)
- [Acer - Support](https://www.acer.com/support/)
- [MSI - Support](https://www.msi.com/support)
- [Toshiba - Support](https://support.dynabook.com/)