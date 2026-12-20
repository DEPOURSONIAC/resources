# Secure Boot - Démarrage sécurisé

## 1. Présentation

**Secure Boot** (démarrage sécurisé) est une fonctionnalité de sécurité intégrée au firmware UEFI.

Son rôle est de vérifier que les composants logiciels exécutés pendant le démarrage de l'ordinateur possèdent une signature numérique reconnue et sont autorisés à s'exécuter.

Cette fonctionnalité permet notamment de limiter le lancement de logiciels malveillants avant le démarrage du système d'exploitation, comme certains bootkits et rootkits.

Secure Boot est notamment utilisé pour :
- Sécuriser le processus de démarrage.
- Vérifier les signatures numériques des composants de démarrage.
- Empêcher l'exécution de certains chargeurs de démarrage non autorisés.
- Renforcer la protection de Windows et des autres systèmes compatibles.

## 2. Fonctionnement

Lors du démarrage, le firmware UEFI vérifie les signatures numériques des composants qui doivent être exécutés.

Si un composant est reconnu comme autorisé, le processus de démarrage peut continuer.

Si sa signature n'est pas reconnue ou si elle figure dans la liste des signatures révoquées, le firmware peut bloquer son exécution.

### Principales clés et bases de données Secure Boot

| Élément | Rôle |
|---|---|
| PK (Platform Key) | Clé principale qui établit la relation de confiance avec la plateforme. |
| KEK (Key Exchange Key) | Clés autorisées à gérer les bases de données Secure Boot. |
| db (Signature Database) | Contient les signatures et certificats autorisés. |
| dbx (Forbidden Signature Database) | Contient les signatures et composants révoqués ou interdits. |

Ces éléments permettent au firmware de déterminer quels composants peuvent être exécutés au démarrage.

## 3. Options de sécurité disponibles dans le BIOS Setup

Selon le constructeur, la rubrique `Security` du BIOS / UEFI peut proposer plusieurs paramètres de sécurité.

| Option | Fonction |
|---|---|
| Administrator Password | Protège l'accès aux paramètres du BIOS / UEFI et leur modification. |
| Power-On Password | Demande un mot de passe avant de poursuivre le démarrage de l'ordinateur. |
| User Password | Définit un mot de passe utilisateur du firmware, selon le constructeur. |
| Secure Boot | Contrôle les signatures des composants de démarrage. |
| Secure Boot Keys | Permet de gérer les clés et certificats utilisés par Secure Boot. |
| TPM | Permet de configurer le module de sécurité TPM. |

**Remarque :** ces paramètres sont indépendants les uns des autres. Leur présence et leur emplacement varient selon les constructeurs et les modèles.

Les mots de passe BIOS et les paramètres TPM sont détaillés dans leurs documentations respectives.

## 4. Secure Boot et installation d'un système d'exploitation

Lors de l'installation ou du remplacement d'un système d'exploitation, Secure Boot peut parfois empêcher le démarrage du support d'installation.

Cela arrive notamment lorsqu'un chargeur de démarrage ne possède pas une signature reconnue par le firmware ou utilise un composant révoqué.

### Situations possibles

| Situation | Secure Boot |
|---|---|
| Installation de Windows avec un support officiel compatible | Peut rester activé. |
| Installation d'une distribution Linux compatible | Peut rester activé. |
| Installation d'un système ancien ou personnalisé | Peut nécessiter une désactivation. |
| Utilisation d'un outil de dépannage non signé | Peut nécessiter une désactivation. |

### Procédure en cas d'incompatibilité

1. Vérifier que le support d'installation est correctement créé.
2. Vérifier que le système prend en charge le démarrage UEFI.
3. Vérifier si son chargeur de démarrage est compatible avec Secure Boot.
4. Si nécessaire, désactiver temporairement Secure Boot dans le BIOS / UEFI.
5. Effectuer l'installation ou le dépannage.
6. Réactiver Secure Boot si le système installé le prend en charge.

**Important :** avant de modifier Secure Boot, vérifier les éventuelles dépendances avec BitLocker ou le chiffrement de l'appareil. Une modification des paramètres de démarrage peut déclencher une demande de clé de récupération BitLocker.

Il n'est pas systématiquement nécessaire de désactiver Secure Boot pour installer un autre système d'exploitation. De nombreuses distributions Linux sont compatibles avec cette fonctionnalité.

## 5. Conditions nécessaires

Pour utiliser Secure Boot, il faut généralement :

- Un ordinateur compatible UEFI.
- Un firmware UEFI prenant en charge Secure Boot.
- Un système d'exploitation compatible.
- Un chargeur de démarrage disposant d'une signature reconnue par le firmware.

**Attention :** Secure Boot nécessite un démarrage en mode UEFI. Il n'est pas disponible en mode BIOS Legacy classique.

## 6. Activer Secure Boot

La procédure peut varier selon le constructeur et le modèle de l'ordinateur.

### Procédure générale

1. Redémarrer l'ordinateur.
2. Accéder au BIOS / UEFI Setup.
3. Ouvrir la rubrique `Security`, `Boot` ou `Authentication`.
4. Rechercher l'option `Secure Boot`.
5. Modifier son état sur `Enabled`.
6. Vérifier que le mode de démarrage est configuré en UEFI.
7. Si nécessaire, restaurer ou installer les clés Secure Boot par défaut.
8. Enregistrer les modifications avec `Save & Exit`.
9. Redémarrer l'ordinateur.

## 7. Désactiver Secure Boot

La désactivation peut être nécessaire dans certains cas particuliers :

- Installation d'un système d'exploitation non compatible.
- Utilisation de certains supports de dépannage.
- Démarrage d'un système ou chargeur non reconnu.
- Utilisation de certains outils techniques.

### Procédure générale

1. Accéder au BIOS / UEFI Setup.
2. Ouvrir la rubrique `Security`, `Boot` ou `Authentication`.
3. Rechercher `Secure Boot`.
4. Modifier son état sur `Disabled`.
5. Enregistrer les modifications.
6. Redémarrer l'ordinateur.

**Attention :** désactiver Secure Boot réduit la protection du processus de démarrage. Il est recommandé de le réactiver une fois l'opération terminée, si le système installé le prend en charge.

## 8. Vérifier l'état de Secure Boot sous Windows

Il est possible de vérifier si Secure Boot est activé directement depuis Windows.

### Méthode 1 : Informations système

1. Appuyer sur `Windows + R`.
2. Saisir `msinfo32`.
3. Valider avec `Entrée`.
4. Rechercher les lignes `Mode BIOS` et `État du démarrage sécurisé`.

Résultats possibles :

| État | Signification |
|---|---|
| Activé | Secure Boot est actif. |
| Désactivé | Secure Boot est inactif. |
| Non pris en charge | Le firmware ou le mode de démarrage ne permet pas son utilisation. |

### Méthode 2 : PowerShell

Ouvrir PowerShell et exécuter :

```powershell
Confirm-SecureBootUEFI
```

Résultats possibles :

| Résultat | Signification |
|---|---|
| `True` | Secure Boot est activé. |
| `False` | Secure Boot est désactivé. |
| Erreur | La fonctionnalité n'est pas disponible ou ne peut pas être interrogée, notamment en mode BIOS Legacy. |

## 9. Dépannage

| Problème | Cause possible | Solution |
|---|---|---|
| Secure Boot est grisé | Configuration du firmware ou mode Legacy actif | Vérifier le mode de démarrage UEFI et les restrictions du constructeur. |
| L'ordinateur ne démarre pas sur une clé USB | Support non reconnu par Secure Boot | Vérifier la compatibilité et la signature du support. |
| Secure Boot ne s'active pas | Clés Secure Boot absentes ou configuration incomplète | Vérifier la gestion des clés dans le firmware. |
| Linux ne démarre pas | Chargeur ou composant non reconnu | Vérifier la compatibilité de la distribution avec Secure Boot. |
| Windows indique « Non pris en charge » | Démarrage Legacy ou firmware incompatible | Vérifier le mode de démarrage et les capacités du firmware. |
| BitLocker demande une clé de récupération après modification | Changement des paramètres de démarrage ou de sécurité | Utiliser la clé de récupération BitLocker avant de poursuivre. |

## 10. Bonnes pratiques

- Garder Secure Boot activé lorsque cela est possible.
- Utiliser des systèmes et chargeurs de démarrage compatibles.
- Éviter de modifier les clés Secure Boot sans connaître leur fonctionnement.
- Ne pas désactiver Secure Boot sans nécessité.
- Vérifier la compatibilité d'un support USB avant de modifier les paramètres.
- Vérifier l'état de BitLocker avant toute modification du firmware.
- Documenter les modifications effectuées dans le BIOS / UEFI.
- Réactiver Secure Boot après une opération de maintenance lorsque cela est possible.

## 11. Ressources

- [Microsoft - Secure Boot](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/oem-secure-boot)
- [UEFI Forum](https://uefi.org/)
- [Microsoft - Windows Security](https://www.microsoft.com/en-us/security)