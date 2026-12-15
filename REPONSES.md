# TP1 --- Docker et conteneurs

## 1. Couches et cache

Docker construit une image en plusieurs couches, correspondant aux
instructions du Dockerfile.

Les instructions qui changent rarement sont :

-   `FROM node:24-alpine`, car l'image de base change peu.
-   `COPY package*.json ./`, car les fichiers de dépendances changent
    seulement lorsqu'on modifie les dépendances.
-   `RUN npm ci`, car cette installation peut être réutilisée tant que
    les fichiers de dépendances ne changent pas.

Les instructions qui peuvent changer à chaque modification du projet
sont :

-   `COPY . .`, car elle copie les fichiers de l'application.
-   `RUN npm run build`, car la compilation doit être refaite si le code
    source change.

`EXPOSE` et `CMD` changent généralement peu.

On place `COPY package*.json ./` avant `COPY . .` pour profiter du cache
Docker. Ainsi, si on modifie uniquement le code source, Docker peut
réutiliser la couche qui installe les dépendances au lieu de refaire
`npm ci`.

## 2. .dockerignore

Le fichier `.dockerignore` permet d'exclure certains fichiers et
dossiers du contexte envoyé à Docker lors de la construction de l'image.

Si on le supprimait, des fichiers inutiles pourraient être copiés dans
l'image, notamment :

-   `.env`, qui peut contenir des informations sensibles ;
-   `node_modules`, qui contient les dépendances déjà installées ;
-   `dist`, qui contient les fichiers compilés et peut être régénéré ;
-   `.git`, qui contient l'historique du dépôt ;
-   `coverage`, qui contient les résultats des tests.

Cela pourrait augmenter la taille de l'image, ralentir sa construction
et exposer des informations sensibles.

## 3. Image vs conteneur

Une image Docker est un modèle qui contient les éléments nécessaires
pour exécuter une application : le système de base, les dépendances et
les fichiers de l'application.

Un conteneur est une instance créée à partir de cette image. C'est dans
ce conteneur que l'application s'exécute.

Une même image peut donc servir à créer plusieurs conteneurs.

Lorsqu'un conteneur est arrêté, il ne fonctionne plus. Sans l'option
`--rm`, il reste présent et peut être redémarré. Avec `--rm`, comme dans
les commandes utilisées pendant le TP, il est automatiquement supprimé à
son arrêt.

## 4. npm ci vs npm install

On utilise `npm ci` dans le Dockerfile parce que cette commande installe
les dépendances à partir du fichier `package-lock.json`, sans modifier
ce fichier.

Elle permet d'obtenir une installation reproductible et adaptée à la
construction d'une image Docker.

`npm install` peut modifier le fichier `package-lock.json` si les
dépendances doivent être réajustées.

Le fichier `package.json` indique les dépendances et leurs plages de
versions, tandis que `package-lock.json` enregistre les versions exactes
résolues et les informations nécessaires pour reproduire l'installation.

## 5. La taille de l'image

Une image de 400 Mo peut être problématique en production, car elle
demande davantage de temps et de ressources pour être transférée.

Lorsqu'on utilise `docker push`, une image volumineuse prend plus de
temps à envoyer vers GitHub Container Registry (GHCR).

De même, Render doit télécharger cette image avant de démarrer
l'application. Plus elle est lourde, plus le déploiement peut être long.

Une image plus légère permet donc de réduire les temps de transfert et
de déploiement, ainsi que l'espace de stockage nécessaire.

C'est l'intérêt du Dockerfile multi-stage : on conserve uniquement les
dépendances nécessaires en production et les fichiers compilés, sans
garder les éléments inutiles de l'étape de construction.

## 6. localhost

Dans un conteneur Docker, `localhost` désigne le conteneur lui-même et
non l'ordinateur hôte ou un autre conteneur.

Si l'application utilise `localhost` dans sa variable `DATABASE_URL`,
elle cherche donc PostgreSQL dans son propre conteneur. La connexion
échoue si PostgreSQL se trouve dans un autre conteneur.

Dans notre environnement Docker local, il faut utiliser le nom du
conteneur PostgreSQL, ici `db`, à condition que les deux conteneurs
soient sur le même réseau Docker (`excuses-net`).

L'adresse utilisée est donc de la forme :

`postgres://postgres:mot-de-passe@db:5432/excuses`

En production, notre application est hébergée sur Render et la base de
données sur Neon. On utilise alors la chaîne de connexion fournie par
Neon dans la variable d'environnement `DATABASE_URL`, avec
`sslmode=require`.

------------------------------------------------------------------------

# TP2 --- Intégration et déploiement continus (GitHub Actions)

## 1. actions/checkout et actions/setup-node

Dans GitHub Actions, `actions/checkout` récupère le contenu du dépôt
GitHub et le place dans le répertoire de travail du runner (la machine
qui exécute le workflow). Il permet au job d'accéder aux fichiers du
projet.

Cette action est nécessaire avant `npm ci`, car `npm ci` doit trouver
`package.json` et `package-lock.json`. Sans `checkout`, ces fichiers ne
seraient généralement pas présents dans le répertoire de travail et
l'installation échouerait.

`actions/setup-node` installe ou sélectionne la version de Node.js
demandée et configure le `PATH` pour que les commandes `node` et `npm`
utilisent cette version. On obtient ainsi un environnement cohérent avec
celui attendu par le projet.

Si on retirait `setup-node`, le runner utiliserait une version de
Node.js éventuellement déjà présente. Elle pourrait être différente de
celle du projet, ce qui peut provoquer des incompatibilités ou des
erreurs pendant l'installation, les tests ou le build. Le résultat
serait aussi moins reproductible.

## 2. Tag `sha-…` vs tag `latest`

Le tag `latest` est un nom générique qui désigne généralement l'image
considérée comme la plus récente. À chaque nouvelle publication, il peut
donc pointer vers une autre version de l'application. Il ne permet pas,
à lui seul, d'identifier précisément le code qui a produit l'image.

Un tag basé sur le SHA du commit, par exemple `sha-…`, identifie au
contraire une version précise du code source. Il est donc préférable en
production : on sait exactement quelle révision a été construite et on
évite qu'un tag mutable désigne silencieusement une autre image.

Cela facilite aussi le retour arrière (rollback). Si une nouvelle
version pose problème, on peut redéployer l'image portant le SHA de la
version précédente, au lieu de reconstruire cette ancienne version ou de
deviner ce que désigne `latest`. Il faut bien sûr que cette ancienne
image soit toujours disponible dans le registre et que la plateforme
permette de sélectionner ce tag.

## 3. GITHUB_TOKEN vs Personal Access Token (PAT)

`GITHUB_TOKEN` est un jeton temporaire créé automatiquement par GitHub
pour un workflow. Il est associé au dépôt et au contexte du workflow. On
peut lui attribuer des permissions limitées, par exemple
`packages: write` pour publier une image dans GHCR.

Il est généralement plus sûr qu'un PAT pour faire un `docker login`, car
on n'a pas besoin de créer et de stocker un jeton personnel à longue
durée de vie. Il est fourni automatiquement à l'exécution, puis devient
inutilisable à la fin du job ou du workflow. Sa durée de validité est
limitée (au maximum à la durée prévue par GitHub, généralement jusqu'à
la fin du workflow et au plus 24 heures).

Un PAT est au contraire lié à un compte utilisateur. S'il possède des
droits trop larges ou s'il fuite, il peut donner accès à davantage de
ressources que nécessaire. Il peut aussi rester valide longtemps, selon
son expiration et sa révocation.

`GITHUB_TOKEN` a toutefois des limites : ses permissions sont limitées
au dépôt et aux droits accordés dans le workflow. Il ne remplace donc
pas un jeton personnel lorsqu'une opération doit accéder à des
ressources externes ou à d'autres dépôts sans autorisation adaptée. Pour
publier dans GHCR, il faut notamment déclarer les permissions
nécessaires, comme `packages: write`, et utiliser les identifiants
attendus par `docker login`.

## 4. Secrets et variables : RENDER_DEPLOY_HOOK et APP_URL

`RENDER_DEPLOY_HOOK` est un secret parce qu'il contient une URL privée
qui permet de déclencher un déploiement sur Render. Toute personne qui
possède cette URL pourrait potentiellement déclencher un nouveau
déploiement du service, sans passer par notre procédure habituelle.

Si le hook fuit, une personne non autorisée pourrait l'utiliser pour
lancer des déploiements indésirables. Il faut alors le révoquer ou le
régénérer avec l'action « Regenerate » dans Render, puis mettre à jour
le secret correspondant dans les paramètres GitHub du dépôt. L'ancien
hook ne doit plus être considéré comme sûr.

`APP_URL` est une variable parce qu'elle contient l'adresse publique de
l'application. Cette information sert à configurer ou à consulter
l'application, mais elle ne donne pas à elle seule un droit d'accès ou
de modification. Elle n'a donc pas besoin d'être masquée comme un
secret.

En résumé, un secret protège une valeur qui donne un accès ou permet
d'effectuer une action privilégiée ; une variable sert à stocker une
configuration qui n'est pas confidentielle.

## 5. CI, CD, livraison continue et déploiement continu

La CI (*Continuous Integration*, ou intégration continue) consiste à
vérifier automatiquement les changements apportés au code. Dans notre
pipeline, le job `test` correspond à cette étape : il installe les
dépendances et exécute les vérifications ou les tests. Il permet de
détecter les erreurs avant de publier une nouvelle version.

La CD (*Continuous Delivery/Deployment*) concerne les étapes qui suivent
ces vérifications : construire et publier l'image Docker, puis
éventuellement la déployer sur Render. Le job `deploy` appartient à
cette partie du pipeline.

Il faut distinguer deux notions :

-   En **livraison continue** (*Continuous Delivery*), le pipeline
    prépare et publie un artefact prêt pour la production, par exemple
    une image Docker versionnée. Le déploiement en production attend
    ensuite une validation ou une action humaine.
-   En **déploiement continu** (*Continuous Deployment*), chaque
    changement qui passe les vérifications et les conditions du pipeline
    est déployé automatiquement en production, sans validation manuelle
    supplémentaire.

Dans notre pipeline, si le job `deploy` appelle automatiquement le
deploy hook Render après la réussite des étapes précédentes, il s'agit
de déploiement continu : la production est mise à jour par le workflow.
Si une approbation manuelle est nécessaire avant l'appel du hook, il
s'agit plutôt de livraison continue.

## 6. `if: failure()` et le job notify-ko

`if: failure()` est une condition GitHub Actions qui permet d'exécuter
un job ou une étape lorsque des étapes précédentes du workflow ont
échoué.

Dans notre pipeline, `notify-ko` sert à envoyer une notification en cas
d'échec. La condition est placée au niveau du job pour que GitHub
Actions autorise le job de notification à s'exécuter même si un job dont
il dépend a échoué. Sans cette condition, le comportement normal des
dépendances (`needs`) est de ne pas lancer les jobs dépendants lorsque
l'un des jobs précédents a échoué.

Si on plaçait `if: failure()` uniquement dans un step de `notify-ko`,
cela ne suffirait pas : le job `notify-ko` pourrait être ignoré à cause
de l'échec d'un job dont il dépend. Le step contenant la condition ne
serait alors jamais atteint.

En plaçant la condition au niveau du job, on indique explicitement que
le job de notification doit être évalué et exécuté dans le scénario
d'échec. Cela permet d'envoyer le message d'erreur même lorsque le
pipeline ne va pas jusqu'au déploiement.
