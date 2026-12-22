# Cours théorique complet — Docker & Docker Compose (Édition E-Banking)

> Objectif : comprendre **pourquoi** Docker existe, **comment** on assemble une stack complète avec `docker-compose.yml`, ce que contient chaque `Dockerfile` selon son contexte, comment fonctionnent les fichiers annexes (`realm-export.json`, mapping des rôles, `nginx.conf`, `application.properties`), comment lire les ports/réseaux, et garder le mémo des commandes utiles au quotidien.

---

## 1. À quoi sert Docker et à quel problème ça répond ?

### Le problème historique : « Ça marche sur ma machine »

Avant la conteneurisation, faire tourner une application complète (ex. Angular + Spring Boot + Keycloak + PostgreSQL) sur un poste développeur ou sur un serveur relevait du parcours du combattant :

* versions incompatibles de Java, Node, Maven, PostgreSQL ou Keycloak ;
* dépendances système manquantes ou modifiées par d'autres projets ;
* configurations éparpillées (variables d'environnement, ports occupés, fichiers de config locaux) ;
* écarts entre le poste du développeur, la préproduction et la production.

### Ce que résout Docker

Docker isole chaque composant logiciel dans un **conteneur** : un environnement autonome qui embarque le code (ou l'artefact compilé), son runtime et ses dépendances minimales, tout en partageant le noyau de la machine hôte (via la VM Linux de Docker Desktop sur Windows/macOS).

* **Reproductibilité** : la même image produit le même comportement d'un poste à l'autre.
* **Isolation** : deux services n'entrent pas en conflit de bibliothèques globales.
* **Cycle de vie maîtrisé** : on peut créer, démarrer, arrêter, reconstruire ou supprimer un service sans polluer le système hôte.
* **Portabilité** : un conteneur peut tourner en local, en CI ou sur un serveur cloud.

---

## 2. Vue d'ensemble de l'architecture E-Banking

```text
                Navigateur (hôte : localhost)
       ┌───────────────────┼───────────────────┐
       │ :4200             │ :8080             │ :8081 (ou port exposé)
       ▼                   ▼                   ▼
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  frontend   │     │  keycloak   │     │   backend   │
│ (Nginx/SPA) │     │ (OIDC/JWT)  │     │(Spring Boot)│
└──────┬──────┘     └──────┬──────┘     └──────┬──────┘
       │                   │                   │
       │            réseau Docker interne      │
       │             (DNS : nom de service)    │
       │                   │            ┌──────┴──────┐
       │                   │            │  postgres   │
       │                   │            │ (BDD 16)    │
       └───────────────────┴────────────┴─────────────┘

```

Règle d'or à garder en tête :

* **Depuis ton navigateur (hors Docker)** : tu utilises `localhost` + le **port hôte** (la partie gauche de `HOTE:CONTENEUR`).
* **Entre conteneurs (dans Docker)** : tu utilises le **nom du service** (`postgres`, `keycloak`, `backend`, `frontend`) + le **port interne** du conteneur.

---

## 3. Le fichier `docker-compose.yml` : anatomy et rôle de chaque bloc

Un `docker-compose.yml` déclare l'ensemble des services d'une plateforme et leurs liens.

### Les blocs structurants

1. **`services`** : la liste des conteneurs à orchestrer (`postgres`, `keycloak`, `backend`, `frontend`).
2. **`build` / `image`** :
* `image` : télécharge une image prête à l'emploi (ex. `postgres:16-alpine`, `quay.io/keycloak/keycloak:26.x`).
* `build.context` + `dockerfile` : compile une image locale à partir d'un dossier et d'un `Dockerfile`.


3. **`ports`** : mappe un port de ta machine vers un port du conteneur (`"hôte:conteneur"`).
4. **`environment`** : injecte des variables d'environnement au démarrage (prioritaires sur `application.properties` en Spring Boot).
5. **`volumes`** :
* *Volume nommé* (ex. `pgdata:/var/lib/postgresql/data`) : persistance gérée par Docker, survivant aux redémarrages.
* *Bind mount* (ex. `./realm-export.json:/opt/keycloak/data/import/realm-export.json:ro`) : montage d'un fichier/dossier hôte dans le conteneur (`:ro` = lecture seule).


6. **`depends_on`** : définit l'ordre de démarrage (attention : « démarré » ne veut pas toujours dire « prêt à accepter des requêtes » sans `healthcheck`).
7. **`networks`** : réseau privé virtuel où Docker active la résolution DNS par nom de service.

### Exemple type (logique E-Banking)

```yaml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: ebanking
      POSTGRES_USER: ebanking
      POSTGRES_PASSWORD: ebanking_secret
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

  keycloak:
    image: quay.io/keycloak/keycloak:26.0
    command: start-dev --import-realm
    environment:
      KC_BOOTSTRAP_ADMIN_USERNAME: admin
      KC_BOOTSTRAP_ADMIN_PASSWORD: admin
    ports:
      - "8080:8080"
    volumes:
      - C:/chemin/vers/e-banking-backend/realm-export.json:/opt/keycloak/data/import/realm-export.json:ro
    depends_on:
      - postgres

  backend:
    build:
      context: C:/chemin/vers/e-banking-backend
      dockerfile: Dockerfile
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/ebanking
      SPRING_DATASOURCE_USERNAME: ebanking
      SPRING_DATASOURCE_PASSWORD: ebanking_secret
      SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_ISSUER_URI: http://localhost:8080/realms/ebanking-realm
      SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_JWK_SET_URI: http://keycloak:8080/realms/ebanking-realm/protocol/openid-connect/certs
    ports:
      - "8081:8080"
    depends_on:
      - postgres
      - keycloak

  frontend:
    build:
      context: C:/chemin/vers/digital-bank
      dockerfile: Dockerfile
    ports:
      - "4200:80"
    depends_on:
      - backend

volumes:
  pgdata:

```

---

## 4. Les `Dockerfile` selon leur contexte

Un `Dockerfile` décrit les étapes de fabrication d'une image (couche par couche).

### A. Contexte Backend (Spring Boot)

* **Objectif** : compiler l'application Java (ou embarquer le `.jar`) puis l'exécuter avec un JRE léger.
* **Pratique courante (multi-stage)** :
1. Étape `build` (image Maven/Gradle + JDK) : compile et produit le `.jar` sans laisser le cache de build dans l'image finale.
2. Étape finale (image JRE) : copie uniquement le `.jar` et lance `java -jar app.jar`.


* **Pourquoi ce contexte est particulier** : il doit contenir le driver JDBC PostgreSQL et exposer le port interne utilisé par Spring (`server.port`), tout en recevant les URLs DB/Keycloak par variables d'environnement.

### B. Contexte Frontend (Angular + Nginx)

* **Objectif** : builder le bundle statique Angular, puis le servir via un serveur web léger.
* **Pratique courante (multi-stage)** :
1. Étape `build` (`node:22-alpine`) : `npm ci` puis `npm run build` -> génère `dist/<projet>/browser/`.
2. Étape finale (`nginx:alpine`) : copie `nginx.conf` vers `/etc/nginx/conf.d/default.conf` et copie les fichiers statiques dans `/usr/share/nginx/html/`.


* **Point critique** : Node disparaît de l'image finale ; Nginx ne fait que livrer des fichiers statiques et gérer le routage SPA.

### C. Contexte Keycloak (IAM)

* **Souvent sans `Dockerfile` dédié** : on utilise directement l'image officielle `quay.io/keycloak/keycloak` avec `start-dev --import-realm` et un montage de volume vers `/opt/keycloak/data/import/`.
* **Quand créer un `Dockerfile` Keycloak** : uniquement si tu ajoutes des thèmes custom, des providers JAR ou un build optimisé (`kc.sh build`) pour la production.

---

## 5. Les fichiers de configuration clés et leur rôle

### 1. `realm-export.json`, rôles, utilisateurs et mapping

* **Rôle du fichier** : décrit la configuration déclarative d'un realm Keycloak (`ebanking-realm`) :
* `clients` : le client `ebanking-frontend` (public, PKCE S256, `redirectUris` et `webOrigins` sur `http://localhost:4200`).
* `roles.realm` : déclaration des rôles métier (`USER`, `ADMIN`).
* `users` : comptes de test (`testuser`) avec mot de passe et `realmRoles` **à l'intérieur de l'objet utilisateur** (pas à la racine du JSON).


* **Chaîne de mapping complète** :
1. Keycloak met les rôles dans le claim JWT `realm_access.roles`.
2. Côté Spring Boot, un `JwtAuthenticationConverter` (convertisseur custom) lit `realm_access.roles` et les convertit en `GrantedAuthority` (ex. préfixe `ROLE_USER`, `ROLE_ADMIN`).
3. Les règles `SecurityFilterChain` / `@PreAuthorize` autorisent ou refusent l'accès (**403** si le rôle manque ou si le mapping est absent).



### 2. `nginx.conf` (fallback SPA et routage)

```nginx
server {
    listen 80;
    server_name _;

    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }
}

```

* **Pourquoi c'est indispensable** : après connexion Keycloak, le navigateur revient sur `/dashboard` avec des paramètres/hash OIDC. Sans `try_files ... /index.html`, Nginx cherche un fichier physique `/dashboard` et renvoie **404**.
* **Ce que Nginx ne gère pas ici** : la validation cryptographique du JWT ni les autorisations `USER`/`ADMIN`.

### 3. `application.properties` (hygiène côté Spring Boot)

* Garder une configuration cohérente avec la cible actuelle (PostgreSQL, `spring.jpa.hibernate.ddl-auto=update`, `spring.jpa.show-sql=false` par défaut, syntaxe uniforme `=`).
* Supprimer les restes obsolètes (H2, anciennes URL MySQL, commentaires contradictoires) pour éviter les confusions hors Docker.
* Retenir la priorité : **variables d'environnement Compose > `application.properties`**.

### 4. Séparation des bases de données

* Une base PostgreSQL dans Docker (volume `pgdata`) est **complètement étanche** vis-à-vis d'un moteur MySQL installé sur la machine hôte. Les écritures faites via l'API conteneurisée n'apparaissent pas dans MySQL local.

---

## 6. Mise en place des ports : logique « un point d'entrée par service »

Chaque service expose un port interne (celui qu'il écoute dans son conteneur) et peut être publié sur un port différent sur l'hôte pour éviter les collisions :

| Service | Port interne (conteneur) | Port hôte (exemple) | Rôle |
| --- | --- | --- | --- |
| `frontend` (Nginx) | `80` | `4200` | Accès SPA Angular + fallback routes |
| `keycloak` | `8080` | `8080` | Console admin + endpoints OIDC / émission JWT |
| `backend` (Spring Boot) | `8080` (ou `8081`) | `8081` (ou `8080` si Keycloak est ailleurs) | API REST protégée par JWT |
| `postgres` | `5432` | `5432` | Persistance relationnelle (accès local/DBeaver si besoin) |

* **Astuce** : en production ou sur un serveur exposé, on évite souvent de publier `postgres` sur l'hôte et on passe par un reverse proxy / ingress unique.

---

## 7. Mémo commandes essentielles (quotidien & maintenance)

### Mettre à jour uniquement le backend (sans toucher au reste)

```bash
docker compose up -d --build --force-recreate backend

```

### Mettre à jour uniquement le frontend (ex. après modif `nginx.conf` / `Dockerfile`)

```bash
docker compose up -d --build --force-recreate frontend

```

### Observer et diagnostiquer

```bash
docker compose ps
docker compose logs -f --tail=100 backend
docker compose exec frontend cat /etc/nginx/conf.d/default.conf

```

### Cycle de vie complet et reset des données

```bash
# Démarrer / mettre à jour l'ensemble
docker compose up -d --build

# Arrêter sans effacer les volumes (BDD conservée)
docker compose down

# Arrêter ET purger les volumes (réimport Keycloak / BDD vierge)
docker compose down -v

```
