\# Partie B — Sous le capot



\## 1. Couches et cache



Docker construit une image en plusieurs couches, correspondant aux instructions du Dockerfile.



Les instructions qui changent rarement sont :

\- `FROM node:24-alpine`, car l'image de base change peu.

\- `COPY package\*.json ./`, car les fichiers de dépendances changent seulement lorsqu'on modifie les dépendances.

\- `RUN npm ci`, car cette installation peut être réutilisée tant que les fichiers de dépendances ne changent pas.



Les instructions qui peuvent changer à chaque modification du projet sont :

\- `COPY . .`, car elle copie les fichiers de l'application.

\- `RUN npm run build`, car la compilation doit être refaite si le code source change.



`EXPOSE` et `CMD` changent généralement peu.



On place `COPY package\*.json ./` avant `COPY . .` pour profiter du cache Docker. Ainsi, si on modifie uniquement le code source, Docker peut réutiliser la couche qui installe les dépendances au lieu de refaire `npm ci`.



\## 2. .dockerignore



Le fichier `.dockerignore` permet d'exclure certains fichiers et dossiers du contexte envoyé à Docker lors de la construction de l'image.



Si on le supprimait, des fichiers inutiles pourraient être copiés dans l'image, notamment :

\- `.env`, qui peut contenir des informations sensibles ;

\- `node\_modules`, qui contient les dépendances déjà installées ;

\- `dist`, qui contient les fichiers compilés et peut être régénéré ;

\- `.git`, qui contient l'historique du dépôt ;

\- `coverage`, qui contient les résultats des tests.



Cela pourrait augmenter la taille de l'image, ralentir sa construction et exposer des informations sensibles.



\## 3. Image vs conteneur



Une image Docker est un modèle qui contient les éléments nécessaires pour exécuter une application : le système de base, les dépendances et les fichiers de l'application.



Un conteneur est une instance créée à partir de cette image. C'est dans ce conteneur que l'application s'exécute.



Une même image peut donc servir à créer plusieurs conteneurs.



Lorsqu'un conteneur est arrêté, il ne fonctionne plus. Sans l'option `--rm`, il reste présent et peut être redémarré. Avec `--rm`, comme dans les commandes utilisées pendant le TP, il est automatiquement supprimé à son arrêt.



\## 4. npm ci vs npm install



On utilise `npm ci` dans le Dockerfile parce que cette commande installe les dépendances à partir du fichier `package-lock.json`, sans modifier ce fichier.



Elle permet d'obtenir une installation reproductible et adaptée à la construction d'une image Docker.



`npm install` peut modifier le fichier `package-lock.json` si les dépendances doivent être réajustées.



Le fichier `package.json` indique les dépendances et leurs plages de versions, tandis que `package-lock.json` enregistre les versions exactes résolues et les informations nécessaires pour reproduire l'installation.



\## 5. La taille de l'image



Une image de 400 Mo peut être problématique en production, car elle demande davantage de temps et de ressources pour être transférée.



Lorsqu'on utilise `docker push`, une image volumineuse prend plus de temps à envoyer vers GitHub Container Registry (GHCR).



De même, Render doit télécharger cette image avant de démarrer l'application. Plus elle est lourde, plus le déploiement peut être long.



Une image plus légère permet donc de réduire les temps de transfert et de déploiement, ainsi que l'espace de stockage nécessaire.



C'est l'intérêt du Dockerfile multi-stage : on conserve uniquement les dépendances nécessaires en production et les fichiers compilés, sans garder les éléments inutiles de l'étape de construction.



\## 6. localhost



Dans un conteneur Docker, `localhost` désigne le conteneur lui-même et non l'ordinateur hôte ou un autre conteneur.



Si l'application utilise `localhost` dans sa variable `DATABASE\_URL`, elle cherche donc PostgreSQL dans son propre conteneur. La connexion échoue si PostgreSQL se trouve dans un autre conteneur.



Dans notre environnement Docker local, il faut utiliser le nom du conteneur PostgreSQL, ici `db`, à condition que les deux conteneurs soient sur le même réseau Docker (`excuses-net`).



L'adresse utilisée est donc de la forme :



`postgres://postgres:mot-de-passe@db:5432/excuses`



En production, notre application est hébergée sur Render et la base de données sur Neon. On utilise alors la chaîne de connexion fournie par Neon dans la variable d'environnement `DATABASE\_URL`, avec `sslmode=require`.





