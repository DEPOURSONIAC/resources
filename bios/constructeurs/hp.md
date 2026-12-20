# HP

Documentation des accès BIOS / UEFI et des options de démarrage des ordinateurs HP.

## Accès BIOS / UEFI

| Action | Touche |
|---|---|
| Ouvrir le Startup Menu | `ESC` |
| Accéder au BIOS / UEFI | `F10` |
| Accéder au Boot Menu | `F9` |
| Diagnostics matériels UEFI | `F2` |
| Récupération système | `F11` |

## Procédure d'accès

1. Éteindre ou redémarrer l'ordinateur.
2. Allumer l'ordinateur.
3. Appuyer plusieurs fois sur `ESC` dès l'apparition du logo HP.
4. Le Startup Menu s'affiche.
5. Sélectionner la fonction souhaitée :
   - `F10` : BIOS Setup.
   - `F9` : Boot Device Options.
   - `F2` : Hardware Diagnostics.
   - `F11` : System Recovery.

## Paramètres importants du BIOS

Les options disponibles dépendent du modèle et de la version du BIOS.

| Paramètre | Description |
|---|---|
| Boot Order | Ordre de démarrage des périphériques |
| Secure Boot | Démarrage sécurisé |
| Legacy Support | Compatibilité avec les anciens modes de démarrage |
| TPM | Module de sécurité matériel |
| Virtualization Technology | Virtualisation matérielle |
| SATA Operation | Configuration du contrôleur de stockage |
| Fast Boot | Accélération de la séquence de démarrage |

## Navigation dans le BIOS

| Touche | Fonction |
|---|---|
| Flèches directionnelles | Naviguer dans les menus |
| `ENTER` | Valider une sélection |
| `ESC` | Revenir en arrière ou quitter |
| `F5` / `F6` | Modifier certaines valeurs |
| `F9` | Charger les paramètres par défaut (selon le modèle) |
| `F10` | Enregistrer et quitter (selon le modèle) |

## Démarrer sur une clé USB

1. Brancher la clé USB avant le démarrage.
2. Allumer ou redémarrer l'ordinateur.
3. Appuyer plusieurs fois sur `ESC`.
4. Appuyer sur `F9` pour ouvrir les options de démarrage.
5. Sélectionner la clé USB dans la liste.
6. Valider avec `ENTER`.

**Remarque :** la clé USB doit être correctement préparée et compatible avec le mode de démarrage configuré (UEFI ou Legacy).

## Secure Boot

Le Secure Boot permet de vérifier les composants logiciels chargés au démarrage.

Sur certains modèles HP :

1. Accéder au BIOS avec `ESC` puis `F10`.
2. Ouvrir les options de configuration du démarrage.
3. Rechercher Secure Boot.
4. Modifier le paramètre si nécessaire.
5. Enregistrer les modifications et quitter.

Sur certains modèles professionnels, le paramètre se trouve dans l'onglet Security.

**Attention :** la désactivation de Secure Boot peut réduire la protection du démarrage. Certaines modifications nécessitent également une confirmation par code affiché à l'écran.

## Réinitialisation des paramètres BIOS

1. Accéder au BIOS avec `ESC` puis `F10`.
2. Rechercher l'option Load Setup Defaults ou Restore Defaults.
3. Charger les paramètres par défaut.
4. Vérifier les modifications.
5. Enregistrer et quitter.

Les intitulés peuvent varier selon les générations de machines.

## Dépannage

| Problème | Vérification |
|---|---|
| BIOS inaccessible | Essayer `ESC` puis `F10` |
| Clé USB non détectée | Vérifier le support USB et les options de démarrage |
| Aucun périphérique de démarrage | Vérifier le disque et le Boot Order |
| Problème matériel | Lancer les diagnostics avec `ESC` puis `F2` |
| Démarrage impossible | Vérifier Secure Boot et le mode UEFI / Legacy |

## Documentation constructeur

- [Support HP](https://support.hp.com/fr-fr)
- [Informations sur le BIOS HP](https://support.hp.com/rs-en/document/ish_3900499-3190557-16)
- [Ordinateurs HP – Démarrage sécurisé](https://support.hp.com/fr-fr/document/ish_6930199-7044571-16)

## Remarques

Les touches et fonctionnalités peuvent varier selon les modèles HP, notamment entre les gammes Pavilion, EliteBook, ProBook, ZBook, Victus et EliteDesk,.

Toujours consulter la documentation correspondant au modèle exact avant de modifier un paramètre sensible.