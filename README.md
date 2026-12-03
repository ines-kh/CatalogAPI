# TP n°1 – Culture DevOps & Conteneurisation avec Docker

## Lancer le projet

```bash
cp .env.example .env        
docker compose up -d --build
docker compose ps           
curl -i http://localhost:5000/health
```

Swagger : http://localhost:5000/swagger

---

## 1. Mesure et Observation (Measurement – CALMS)

### 1.1 Observation avec `docker stats`

```bash
docker stats --no-stream
```

| Conteneur    | CPU %  | Mémoire utilisée / limite | Réseau (I/O) | PIDs |
|--------------|--------|---------------------------|--------------|------|
| `catalog-api`| 0,02 % | 38,17 MiB / 7,667 GiB     | 4,04 kB / 2,9 kB | 29 |
| `catalog-db` | 1,88 % | 766,6 MiB / 7,667 GiB     | 4,84 kB / 3,4 kB | 243 |

![docker stats](docs/stats.png)

### 1.2 Comparaison API vs BD

- **Mémoire** : `catalog-db` utilise environ 767 MiB (9,76 % de la RAM) contre environ 38 MiB (0,49 %) pour `catalog-api`, soit une vingtaine de fois plus. SQL Server alloue un buffer pool et du cache pour ses données. Aucune limite n'est fixée dans `compose.yaml` (la limite affichée, 7,667 GiB, est celle de la machine) : sans `mem_limit` (ou `-m 2g` avec `docker run`), il peut prendre une grande partie de la RAM de l'hôte.
- **CPU** : faible pour les deux, mais plus élevé pour la BD (1,88 % contre 0,02 %). SQL Server a un pic au démarrage (recovery, bases système) et lors de `EnsureCreated()`. L'API ne consomme du CPU que lors des requêtes.
- **Réseau** : trafic faible et comparable (environ 4 à 5 kB reçus et 3 kB envoyés), ce qui correspond aux échanges API ↔ BD sur le port 1433. Les E/S disque (`BLOCK I/O`) ne concernent que la BD (36,4 MB lus, 30,2 MB écrits) ; l'API n'écrit rien sur disque.
- **PIDs** : 243 pour SQL Server contre 29 pour l'API. Le moteur de la BD est fortement multi-threadé (schedulers, I/O, checkpoint, etc.).

### 1.3 Pourquoi la mesure est-elle importante en DevOps ?

- On ne peut pas améliorer ce qu'on ne mesure pas : la mesure fournit des **données objectives** pour décider (dimensionner, optimiser, prioriser).
- Elle permet de **détecter tôt** les régressions, fuites mémoire et goulots d'étranglement, avant qu'ils impactent les utilisateurs.
- Elle ferme la **boucle de feedback** (le « M » de CALMS) entre exploitation et développement, et sert à définir des seuils d'alerte et des SLO.
- Elle permet de dimensionner correctement les ressources (limites CPU/RAM) et donc de maîtriser les coûts.

### 1.4 Trois métriques à suivre dans une vraie chaîne DevOps

1. **Fréquence de déploiement** (DORA) : combien de fois on met en production par jour/semaine.
2. **Lead time for changes** : durée entre le commit et sa mise en production.
3. **MTTR** (Mean Time To Recovery) : temps moyen pour rétablir le service après un incident.

*Autres métriques utiles :* taux d'échec des changements, taux d'erreurs HTTP 5xx, latence p95, utilisation CPU/mémoire, durée du pipeline CI.

### 1.5 Ping de port vs healthcheck applicatif

Un **ping de port** (TCP) vérifie seulement qu'un processus écoute sur le port : cela ne dit **rien sur l'état fonctionnel** du service. Par exemple, SQL Server peut ouvrir le port 1433 alors qu'il est encore en train de démarrer et ne peut pas accepter de connexions.

Un **healthcheck applicatif** (ici `sqlcmd ... SELECT 1`) vérifie que le service est **réellement prêt** et capable de répondre. Dans ce TP, il permet à `depends_on: condition: service_healthy` de ne démarrer l'API qu'une fois la BD prête. Sinon `EnsureCreated()` échouerait au démarrage et l'API planterait. De même, `/health` côté API sert aux orchestrateurs (redémarrage automatique, routage du trafic).

---

## 2. Automatisation et Lean

Le **multi-stage build** sépare la compilation de l'exécution :

- Les outils de build (SDK .NET, compilateur, NuGet) ne sont présents que dans les étapes `build`/`publish`. Il n'y a **aucune dépendance locale** à installer : ni le SDK sur la machine du développeur, ni sur l'agent CI. Docker seul suffit, ce qui garantit des builds **reproductibles** (« ça marche chez moi » éliminé).
- L'image finale (`aspnet`) ne contient que le runtime et les fichiers publiés : **image plus petite**, donc moins de disque utilisé et moins de réseau consommé à chaque `push`/`pull` dans le pipeline CI/CD (déploiements plus rapides).
- Le **cache des couches** est exploité : copier d'abord le `.csproj` puis faire `dotnet restore` permet de ne retélécharger les packages NuGet que si les dépendances changent.
- Le `.dockerignore` réduit le contexte de build (pas de `bin/`, `obj/`, `.git`), d'où des builds plus rapides.

C'est du **Lean** : on supprime le gaspillage (ressources, temps) et on automatise un empaquetage immuable.

---

## 3. Sécurité

La directive `USER app` fait tourner l'application avec un **utilisateur non-root** au lieu de `root`. C'est le principe du **moindre privilège**.

Risque limité : si une faille est exploitée dans l'application (RCE, injection...), l'attaquant n'obtient que les droits de l'utilisateur `app` et non ceux de root dans le conteneur. Cela limite :

- la modification du système de fichiers du conteneur et l'installation d'outils malveillants,
- l'**élévation de privilèges** et l'évasion du conteneur vers l'hôte (un root conteneur est plus dangereux en cas de faille du runtime),
- l'accès aux fichiers sensibles.

À noter : le port 8080 (> 1024) permet justement de ne pas avoir besoin de privilèges root pour écouter.

**Vérification :**

```bash
docker exec catalog-api whoami
# app
```

L'application tourne bien avec l'utilisateur `app` et non `root`.

![whoami](docs/whoami.png)

---

## 4. Analyse d'images

```bash
docker images
```

| Image                                    | Taille (à compléter) |
|------------------------------------------|----------------------|
| `product-catalog-api:latest` (image finale) | 358 MB (102 MB de contenu compressé) |
| `mcr.microsoft.com/dotnet/sdk:9.0`          | 1,25 GB (343 MB de contenu compressé) |

![docker images](docs/images.png)

L'image finale est environ **3,5 fois plus petite** que l'image SDK (358 MB contre 1,25 GB). Les tailles sont celles de la colonne *Disk usage* de Docker Desktop (taille décompressée sur disque).

**Justification de l'écart :**

- L'image **SDK** embarque tout l'outillage de développement : compilateur (Roslyn), MSBuild, NuGet, CLI `dotnet`, templates, packs de ciblage, en plus du runtime ASP.NET Core.
- L'image **finale** (basée sur `aspnet`) ne contient que le **runtime** ASP.NET Core et les binaires publiés de l'application (`/app/publish`). Le code source, les dépendances de build et les artefacts intermédiaires (`obj/`, `bin/`) sont laissés dans les étapes précédentes, non copiées dans l'image finale.

Conséquences : image environ 3,5 fois plus légère, **surface d'attaque réduite** (moins de binaires, moins de CVE potentielles) et déploiement plus rapide.
