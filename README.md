### TP3 – Application web Docker + PostgreSQL

**Auteurs**  
- Nom : _à compléter_  
- Groupe : _à compléter_

### But de l’application

Cette application est une petite application web de prise de notes :

- **Page web** accessible sur `http://localhost:3000`
- Possibilité d’**ajouter une note**
- Affichage de la **liste des notes** stockées dans une base PostgreSQL

Elle est développée en **Node.js / Express** avec une base **PostgreSQL**.

### Structure du projet

- `package.json` : configuration du projet Node.js
- `src/server.js` : serveur Express + accès à la base
- `src/views/index.ejs` : vue HTML principale
- `Dockerfile` : image Docker de l’application
- `docker-compose.yml` : lancement en production (app + base)
- `docker-compose-develop.yml` : lancement en développement (montage du code)

### Image Docker

- **Nom suggéré sur Docker Hub** : `votre-login-docker/tp3-docker-webapp:1.0.0`
- **Port exposé dans le conteneur** : `3000`

#### Construction locale de l’image

```bash
docker build -t tp3-docker-webapp:1.0.0 .
```

#### Lancement direct de l’image (sans docker-compose)

> Attention : ici la base PostgreSQL n’est pas fournie, ce mode est surtout utile
> pour vérifier que l’image démarre. En utilisation réelle, utilisez plutôt
> `docker-compose`.

```bash
docker run --rm -p 3000:3000 \
  -e DB_HOST=db \
  -e DB_PORT=5432 \
  -e DB_USER=tpuser \
  -e DB_PASSWORD=tppassword \
  -e DB_NAME=tp3db \
  tp3-docker-webapp:1.0.0
```

### Utilisation avec docker-compose (mode “production”)

Ce fichier lance :

- le service `app` (notre application Node.js)
- le service `db` (PostgreSQL)

#### Lancer l’application

Depuis le répertoire du projet :

```bash
docker compose up --build
```

Puis ouvrir le navigateur à l’adresse : `http://localhost:3000`.

#### Arrêter les services

```bash
docker compose down
```

### Utilisation avec docker-compose-develop (mode “développement”)

Le fichier `docker-compose-develop.yml` monte le code local dans le conteneur
et lance `npm run dev` (avec `nodemon`) pour recharger automatiquement
le serveur lors des modifications.

#### Lancer en mode développement

```bash
docker compose -f docker-compose-develop.yml up --build
```

L’application est accessible sur `http://localhost:3000`.

#### Arrêter les services de développement

```bash
docker compose -f docker-compose-develop.yml down
```

### Publication de l’image Docker

1. Se connecter à Docker Hub :

```bash
docker login
```

2. Taguer l’image locale avec votre login Docker Hub :

```bash
docker tag tp3-docker-webapp:1.0.0 votre-login-docker/tp3-docker-webapp:1.0.0
```

3. Pousser l’image :

```bash
docker push votre-login-docker/tp3-docker-webapp:1.0.0
```

Indiquer dans le mail au professeur **l’URL de l’image Docker Hub**, par exemple :  
`https://hub.docker.com/r/votre-login-docker/tp3-docker-webapp`.

### Mise en ligne du projet sur GitHub ou GitLab

Depuis le dossier du projet :

```bash
git init
git add .
git commit -m "TP3 Docker – application web"
```

Créer ensuite un dépôt vide sur **GitHub** ou **GitLab**, puis lier le dépôt local :

```bash
git remote add origin https://gitlab.com/votre-login/tp3-docker-webapp.git
git push -u origin main
```

(Adapter l’URL selon GitHub ou GitLab.)

### Informations à fournir au professeur

- Lien du dépôt GitHub ou GitLab (en public ou avec accès donné à :
  - GitLab : `@Torvald`
  - GitHub : `@Torvaldi`)
- Lien Docker Hub de l’image
- Mail envoyé à `ql2697@gmail.com` indiquant que le projet est prêt

