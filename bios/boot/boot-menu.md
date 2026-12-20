# Boot Menu

## 1. Présentation

Le **Boot Menu** (menu de démarrage) est un menu accessible au démarrage d'un ordinateur. Il permet de choisir le périphérique sur lequel l'ordinateur doit démarrer.

Il est notamment utilisé pour :
- Démarrer depuis une clé USB d'installation.
- Lancer un système d'exploitation depuis un autre disque.
- Démarrer sur un périphérique réseau (PXE).
- Accéder à un support de dépannage.

> Lancer un OS ou un périphérique précis
> Sélectionner manuellement le système d'exploitation ou le périphérique sur lequel démarrer.
> Choix manuel du périphérique pour le démarrage en cours.

## 2. Différence entre BIOS / UEFI et Boot Menu

Le BIOS / UEFI et le Boot Menu ont des rôles différents.

| BIOS / UEFI | Boot Menu |
|---|---|
| Environnement de configuration du firmware | Menu de sélection du périphérique de démarrage |
| Permet de modifier les paramètres matériels | Permet de choisir un périphérique |
| Permet de configurer l'ordre de démarrage | Permet un choix ponctuel |
| Les modifications sont généralement conservées | Le choix ne modifie généralement pas l'ordre permanent |

**Exemple :**

- Dans le BIOS / UEFI, on peut configurer le SSD comme premier périphérique de démarrage.
- Dans le Boot Menu, on peut choisir une clé USB pour démarrer dessus une seule fois.

Pour modifier durablement l'ordre de démarrage, consulter `boot-order.md`.

## 3. Touches d'accès selon le constructeur

La touche du Boot Menu dépend du fabricant et du modèle de l'ordinateur.

| Constructeur | Touche courante |
|---|---|
| Dell | F12 |
| HP | Échap (ESC), puis F9 |
| Lenovo | F12 ou bouton Novo selon le modèle |
| ASUS | F8 |
| Acer | F12 |
| MSI | F11 |
| Toshiba | F12 |

**Attention :** ces touches peuvent varier selon les modèles et les générations. Certains ordinateurs nécessitent d'activer l'option Boot Menu dans le BIOS / UEFI.

## 4. Procédure d'accès au Boot Menu

1. Éteindre ou redémarrer l'ordinateur.
2. Connecter le périphérique souhaité (clé USB, disque externe, etc.).
3. Allumer l'ordinateur.
4. Appuyer plusieurs fois sur la touche du Boot Menu dès l'apparition du logo constructeur.
5. Attendre l'affichage du menu.
6. Sélectionner le périphérique souhaité avec les flèches du clavier.
7. Valider avec `Entrée`.

## 5. Exemple de périphériques disponibles

Selon la configuration de l'ordinateur, le Boot Menu peut afficher :

| Entrée | Description |
|---|---|
| Windows Boot Manager | Démarrage de Windows via le gestionnaire UEFI |
| SSD / HDD | Démarrage depuis un disque interne |
| USB Storage Device | Démarrage depuis une clé USB |
| USB HDD | Démarrage depuis un disque USB |
| Network Boot / PXE | Démarrage depuis le réseau |
| CD/DVD Drive | Démarrage depuis un lecteur optique |

Les noms affichés dépendent du constructeur, du firmware et des périphériques détectés.

## 6. Cas pratique : démarrer depuis une clé USB

1. Préparer une clé USB bootable contenant un système d'exploitation ou un outil de dépannage.
2. Brancher la clé USB sur l'ordinateur.
3. Redémarrer l'ordinateur.
4. Accéder au Boot Menu.
5. Sélectionner la clé USB.
6. Valider avec `Entrée`.
7. Attendre le lancement du support USB.

Si la clé USB n'apparaît pas, vérifier :
- Que la clé est bien bootable.
- Qu'elle est correctement connectée.
- Que le port USB fonctionne.
- Que le mode de démarrage (UEFI ou Legacy) est compatible avec le support.
- Que les paramètres Secure Boot autorisent le démarrage du support, si nécessaire.

## 7. Dépannage

| Problème | Cause possible | Solution |
|---|---|---|
| Le Boot Menu ne s'affiche pas | Mauvaise touche utilisée | Vérifier la touche correspondant au modèle |
| La clé USB n'apparaît pas | Clé non détectée ou non bootable | Tester un autre port USB et vérifier la clé |
| L'ordinateur démarre directement sur Windows | Touche pressée trop tard | Redémarrer et appuyer dès le démarrage |
| Le démarrage USB échoue | Incompatibilité UEFI / Legacy ou Secure Boot | Vérifier les paramètres du firmware |
| Le périphérique réseau n'apparaît pas | PXE non disponible ou désactivé | Vérifier la configuration réseau et PXE |

## 8. Bonnes pratiques

- Vérifier le modèle de l'ordinateur avant de rechercher la touche d'accès.
- Brancher le périphérique avant d'ouvrir le Boot Menu.
- Privilégier le Boot Menu pour un démarrage ponctuel.
- Éviter de modifier les paramètres du BIOS / UEFI sans connaître leur rôle.
- Ne pas désactiver Secure Boot sans raison précise.

## 9. Ressources

- [Dell - Support](https://www.dell.com/support/home/)
- [HP - Support](https://support.hp.com/)
- [Lenovo - Support](https://support.lenovo.com/)
- [ASUS - Support](https://www.asus.com/support/)
- [Acer - Support](https://www.acer.com/support/)
- [MSI - Support](https://www.msi.com/support)
- [Toshiba - Support](https://support.dynabook.com/)