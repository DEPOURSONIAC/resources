# Git & GitHub — Initialiser et publier un projet

## 1. Initialiser Git

```bash
git init
```
> Initialise Git dans le dossier du projet.

```bash
git status
```
> Voir l'état du projet : fichiers modifiés, nouveaux fichiers, etc.

## 2. Configurer son identité

Voir le nom et l'adresse mail associés à Git :

```bash
git config --global user.name
git config --global user.email
```

Définir son nom et son mail :

```bash
git config --global user.name "son_nom"
git config --global user.email "son_adresse_mail@users.noreply.github.com"
```

> On peut utiliser son adresse mail privée ou celle fournie par GitHub dans `Settings > Emails`.

## 3. Créer le `.gitignore`

> Indique à Git les fichiers qu'il ne doit pas suivre ni envoyer sur GitHub.

```gitignore
__pycache__/
*.py[cod]
*.egg-info/
.pytest_cache/

.venv/
venv/

.vscode/
.idea/
.DS_Store
Thumbs.db
```

## 4. Préparer et enregistrer les fichiers

```bash
git add .
```
> Prépare les fichiers pour le prochain commit.

```bash
git commit -m "Initial commit: initialize the project"
```
> Enregistre une version du projet dans l'historique Git.

```bash
git log --oneline
```
> Vérifie que le commit a bien été créé.

## 5. Préparer la branche principale

```bash
git branch -M main
```
> Renomme la branche principale en `main`.

## 6. Relier Git à GitHub

```bash
git remote add origin https://github.com/DEPOURSONIAC/file_management.git
```
> Relie le dépôt local au dépôt GitHub.

```bash
git remote -v
```
> Vérifie l'adresse du dépôt distant.

## 7. Envoyer le projet sur GitHub

```bash
git push -u origin main
```
> Envoie le projet sur GitHub et associe la branche locale `main` à la branche distante.

---

## 8. Récupérer un dépôt depuis GitHub (`git clone`)

Pour récupérer un projet GitHub sur son ordinateur pour la première fois :

```bash
git clone https://github.com/DEPOURSONIAC/file_management.git
```

> Télécharge le projet et son historique Git dans un nouveau dossier `file_management`.

Entrer dans le dossier :

```bash
cd file_management
```

Vérifier le dépôt :

```bash
git status
```

## 9. Mettre à jour son projet (`git pull`)

Si le projet existe déjà sur ton ordinateur, inutile de refaire un `git clone`.

Se placer dans le dossier du projet :

```bash
cd ~/Bureau/SimSim/projet/file_management
```

Récupérer les dernières modifications depuis GitHub :

```bash
git pull
```

> Récupère les changements distants et les intègre dans ta copie locale.

### Différence entre les deux

| Commande | Utilité |
|---|---|
| `git clone URL` | Récupérer le projet pour la première fois |
| `git pull` | Mettre à jour un projet déjà récupéré |

**Exemple de fonctionnement :**

1. Un collaborateur modifie le README sur GitHub.
2. Tu ouvres ton projet file_management sur ton ordinateur.
3. Tu exécutes `git pull`.
4. Ton README local récupère les modifications.

## Commandes à retenir au quotidien

| Commande | Utilité |
|---|---|
| `git status` | Voir les modifications |
| `git add .` | Préparer les fichiers |
| `git commit -m "message"` | Enregistrer une version |
| `git push` | Envoyer sur GitHub |
| `git pull` | Récupérer les changements |

**Petit rappel :** après la première publication, le fonctionnement habituel est :

1. Modifier son code.
2. `git status` pour vérifier.
3. `git add .` pour préparer.
4. `git commit -m "description"` pour enregistrer.
5. `git push` pour publier sur GitHub.

**Git** gère l'historique du projet en local. **GitHub** héberge une copie distante de cet historique.