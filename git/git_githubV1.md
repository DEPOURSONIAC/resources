# Guide Git & GitHub

> Un guide pratique pour utiliser **Git en local** et **Git avec GitHub**.

---

# Sommaire

1. Qu'est-ce que Git ?
2. Installer Git
3. Configuration
4. Utiliser Git en solo
5. Utiliser Git avec GitHub
6. Les branches
7. Les commandes utiles
8. Les erreurs fréquentes

---

# 1. Qu'est-ce que Git ?

Git est un **gestionnaire de versions**.

Il permet de :

- sauvegarder différentes versions d'un projet ;
- revenir à une ancienne version ;
- travailler à plusieurs sans écraser le travail des autres.

> Git fonctionne entièrement sur votre ordinateur.

---

# 2. Installer Git

Sous Debian/Ubuntu :

```bash
sudo apt update
sudo apt install git
```

Vérifier l'installation :

```bash
git --version
```

Exemple :

```text
git version 2.39.5
```

---

# 3. Configuration (une seule fois)

Configurer son identité :

```bash
git config --global user.name "Votre Nom"
git config --global user.email "votre@email.com"
```

Vérifier :

```bash
git config --list
```

---

# 4. Utiliser Git en solo

## Créer un projet

```bash
mkdir MonProjet
cd MonProjet
```

Initialiser Git :

```bash
git init
```

Git crée un dossier caché :

```text
.git
```

Il contient tout l'historique du projet.

---

## Vérifier l'état

```bash
git status
```

Cette commande indique :

- les fichiers modifiés ;
- les fichiers ajoutés ;
- les fichiers non suivis.

---

## Ajouter un fichier

Ajouter un fichier :

```bash
git add fichier.txt
```

Ajouter tous les fichiers :

```bash
git add .
```

---

## Enregistrer une version

Créer un commit :

```bash
git commit -m "Premier commit"
```

Un commit est une **sauvegarde de votre projet**.

---

## Voir l'historique

```bash
git log
```

Version courte :

```bash
git log --oneline
```

---

## Voir les modifications

```bash
git diff
```

---

## Modifier un fichier

Après une modification :

```bash
git status
git add .
git commit -m "Modification du projet"
```

---

## Revenir à un ancien commit

Lister les commits :

```bash
git log --oneline
```

Revenir temporairement :

```bash
git checkout ID_DU_COMMIT
```

Revenir au dernier commit :

```bash
git checkout main
```

---

# Workflow Git (solo)

```text
Modifier un fichier
        ↓
git status
        ↓
git add .
        ↓
git commit -m "Description"
```

---

# 5. Utiliser Git avec GitHub

## Créer un dépôt GitHub

1. Se connecter à GitHub.
2. Cliquer sur **New Repository**.
3. Donner un nom.
4. Créer le dépôt.

---

## Associer un projet local

Ajouter le dépôt distant :

```bash
git remote add origin https://github.com/VotrePseudo/MonProjet.git
```

Vérifier :

```bash
git remote -v
```

---

## Envoyer le projet

Définir la branche principale :

```bash
git branch -M main
```

Envoyer le projet :

```bash
git push -u origin main
```

Le projet apparaît maintenant sur GitHub.

---

## Récupérer un projet

Télécharger un dépôt :

```bash
git clone https://github.com/utilisateur/projet.git
```

Entrer dans le dossier :

```bash
cd projet
```

---

## Récupérer les dernières modifications

```bash
git pull
```

---

## Envoyer ses modifications

Après avoir modifié le projet :

```bash
git add .
git commit -m "Ajout d'une fonctionnalité"
git push
```

---

# Workflow GitHub

```text
git clone
      ↓
Modifier le projet
      ↓
git status
      ↓
git add .
      ↓
git commit -m "Message"
      ↓
git push
```

---

# 6. Les branches

Créer une branche :

```bash
git branch nouvelle-branche
```

Changer de branche :

```bash
git checkout nouvelle-branche
```

Ou directement :

```bash
git switch nouvelle-branche
```

Créer et changer de branche :

```bash
git checkout -b nouvelle-branche
```

ou

```bash
git switch -c nouvelle-branche
```

Voir les branches :

```bash
git branch
```

Fusionner une branche :

```bash
git checkout main
git merge nouvelle-branche
```

Supprimer une branche :

```bash
git branch -d nouvelle-branche
```

---

# 7. Les commandes essentielles

| Commande | Description |
|----------|-------------|
| `git init` | Initialise un dépôt Git |
| `git status` | Affiche l'état du dépôt |
| `git add .` | Prépare les fichiers |
| `git commit -m "..."` | Sauvegarde les modifications |
| `git log` | Affiche l'historique |
| `git diff` | Affiche les différences |
| `git branch` | Liste les branches |
| `git switch` | Change de branche |
| `git merge` | Fusionne une branche |
| `git clone` | Télécharge un dépôt |
| `git pull` | Récupère les nouveautés |
| `git push` | Envoie les commits |
| `git remote -v` | Affiche les dépôts distants |

---

# 8. Les erreurs fréquentes

## Oublier le `git add`

Vous faites :

```bash
git commit -m "..."
```

mais Git répond :

```text
nothing to commit
```

Il faut d'abord :

```bash
git add .
```

---

## Oublier le `git push`

Les commits existent sur votre ordinateur mais pas sur GitHub.

Solution :

```bash
git push
```

---

## Modifier sans vérifier

Toujours commencer par :

```bash
git status
```

---

# Résumé

## Git en local

```text
Créer un projet
      ↓
git init
      ↓
Modifier les fichiers
      ↓
git status
      ↓
git add .
      ↓
git commit -m "Message"
```

---

## Git + GitHub

```text
git clone
      ↓
Modifier le projet
      ↓
git status
      ↓
git add .
      ↓
git commit -m "Message"
      ↓
git push
```

---

# Conseils

- Faites des commits régulièrement.
- Écrivez des messages de commit clairs.
- Vérifiez toujours `git status` avant un commit.
- Utilisez une branche pour développer une nouvelle fonctionnalité.
- Faites un `git pull` avant de commencer à travailler sur un projet partagé.

---

# Mémo ultra-court

```bash
# Initialiser un projet
git init

# Vérifier l'état
git status

# Ajouter les modifications
git add .

# Créer un commit
git commit -m "Message"

# Envoyer sur GitHub
git push

# Récupérer les nouveautés
git pull

# Télécharger un dépôt
git clone URL
```