# Build
FROM node:20-alpine as builder

WORKDIR /app

# Installer les dépendances
COPY package*.json ./
RUN npm install

# Copier le reste du projet
COPY . .

# Lancer les tests (si y en a)
RUN npm run test || true


# Image finale
FROM node:20-alpine

WORKDIR /app

# Installer un petit init pour gérer les processus
RUN apk add --no-cache dumb-init

# Copier les dépendances
COPY package*.json ./
RUN npm install --omit=dev

# Copier l'app depuis le build
COPY --from=builder /app .

# Créer un utilisateur simple (sécurité)
RUN adduser -D appuser
USER appuser

# Vérification simple de l'app
HEALTHCHECK CMD node -e "require('http').get('http://localhost:3000/health')"

EXPOSE 3000

ENTRYPOINT ["dumb-init", "--"]
CMD ["node", "server.js"]