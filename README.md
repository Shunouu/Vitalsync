# VitalSync – Chaîne CI/CD conteneurisée

> Application de suivi médical et sportif – Infrastructure DevOps complète

---

## Sommaire

1. [Description du projet](#description-du-projet)
2. [Architecture](#architecture)
3. [Prérequis](#prérequis)
4. [Lancer l'application en local](#lancer-lapplication-en-local)
5. [Pipeline CI/CD](#pipeline-cicd)
6. [Choix techniques et justifications](#choix-techniques-et-justifications)

---

## Description du projet

VitalSync est une application de suivi médical et sportif composée de trois services :

- **Backend** : API REST Node.js/Express (port 3000)
- **Frontend** : Application statique servie par Nginx (port 80)
- **Database** : PostgreSQL pour la persistance des données

L'objectif de ce dépôt est de fournir une chaîne DevOps complète : conteneurisation Docker, orchestration Compose, pipeline CI/CD automatisée et manifestes Kubernetes.

---

## Architecture

```mermaid
graph TD
    User["🌐 Utilisateur"]
    Nginx["Frontend\nNginx :80"]
    API["Backend\nNode.js :3000"]
    DB["Database\nPostgreSQL :5432"]

    User -->|HTTP| Nginx
    Nginx -->|proxy /api/*| API
    API -->|SQL| DB

    subgraph Docker Network vitalsync-net
        Nginx
        API
        DB
    end
```

---

## Prérequis

| Outil | Version minimale |
|-------|-----------------|
| Docker | 24.x |
| Docker Compose | 2.x |
| Git | 2.x |
| Node.js (dev local) | 20.x LTS |

---

## Lancer l'application en local

```bash
# 1. Cloner le dépôt
git clone https://github.com/OWNER/vitalsync.git
cd vitalsync

# 2. Créer le fichier d'environnement
cp .env.example .env
# Éditer .env avec vos valeurs

# 3. Lancer tous les services
docker compose up -d --build

# 4. Vérifier que tout tourne
docker compose ps
docker compose logs -f

# 5. Tester l'API
curl http://localhost:3000/health

# 6. Accéder au front-end
open http://localhost:80

# 7. Arrêter les services
docker compose down
# Pour supprimer aussi les volumes (données PostgreSQL) :
docker compose down -v
```

---

## Pipeline CI/CD

La pipeline GitHub Actions (`.github/workflows/ci-cd.yml`) comporte 3 étapes :

### Étape 1 – Lint & Tests
- Installation des dépendances (`npm ci`)
- Lint ESLint (qualité du code)
- Tests unitaires Jest avec couverture

### Étape 2 – Build & Push Docker
- Construction des images backend et frontend
- Tag par SHA de commit (traçabilité, rollback possible)
- Push vers GitHub Container Registry (GHCR)

### Étape 3 – Déploiement Staging
- `docker compose up` en environnement de staging
- Health check sur `/health` (60 secondes max)
- La pipeline échoue si le backend ne répond pas → pas de déploiement silencieux

**Déclencheurs :**
- Push sur `develop` → CI complète
- Pull Request vers `main` → CI complète (protection de branche)

---

## Choix techniques et justifications

| Choix | Justification |
|-------|--------------|
| **GitHub Actions** | Intégré nativement à GitHub, GHCR inclus, syntaxe YAML simple, marketplace d'actions riche |
| **GHCR** | Authentification via `GITHUB_TOKEN` sans secret supplémentaire, gratuit pour dépôts publics |
| **node:20-alpine** | Image ~50 MB vs ~350 MB pour node:20, moins de CVE, suffisante pour Node.js |
| **Multi-stage build** | Sépare build/test de production → image finale sans devDependencies, plus sécurisée et légère |
| **nginx:alpine** | Standard pour servir du statique, reverse proxy natif, image légère (~25 MB) |
| **postgres:16-alpine** | Version LTS stable, image Alpine légère |
| **Volume nommé PostgreSQL** | Persistance des données entre redémarrages et `docker compose down` |
| **Réseau bridge dédié** | Isolation du trafic, DNS interne par nom de service, séparation des responsabilités |
| **Gitflow** | Stratégie éprouvée pour gérer features, releases et hotfixes sur des projets en équipe |
| **Conventional Commits** | Historique lisible, génération de changelogs automatique, sémantique claire |
| **2 réplicas Kubernetes** | Haute disponibilité sans surcoût : 1 pod = SPOF, 3 pods = sur-provisionné pour ce projet |
| **Ingress vs NodePort** | Point d'entrée unique, support TLS, routing avancé, standard production |
| **Prometheus + Grafana** | Stack de monitoring open-source la plus répandue, intégration Kubernetes native |
