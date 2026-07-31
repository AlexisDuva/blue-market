# BlueMarket — Plan de développement par étapes

Chaque étape est conçue pour être **relue en 20 à 45 minutes**. Une étape = une branche.
Ne lance jamais deux étapes dans la même session sans avoir relu la première.

**Mode d'emploi de chaque prompt** : copie le bloc `Prompt` dans Claude Code, en une seule
fois. Le `CLAUDE.md` fournit déjà le contexte général, inutile de le répéter.

---

## Étape 0 — Bootstrap du dépôt

**Objectif** : poser la structure et les conventions avant toute ligne de code métier.

**Périmètre**
- Monorepo : `backend/`, `frontend/`, `deploy/`, `docs/adr/`
- `README.md` (comment lancer le projet), `.gitignore`, `.editorconfig`
- `docker-compose.yml` avec un seul service : PostgreSQL 16 + volume nommé
- Template d'ADR (Architecture Decision Record) dans `docs/adr/0001-record-architecture-decisions.md`

**Ne pas faire** : aucun code applicatif.

**Critères d'acceptation**
- `docker compose up -d` démarre Postgres, `docker compose down` nettoie proprement.
- Le README explique en 10 lignes comment démarrer.

**À relire** : la structure de dossiers, rien de plus. C'est une étape de 10 minutes.

```
Prompt :
Étape 0 du plan. Initialise la structure du dépôt : dossiers backend/, frontend/,
deploy/, docs/adr/. Crée le .gitignore (Java + Node + IDE), un .editorconfig,
un README.md minimal, un docker-compose.yml avec uniquement PostgreSQL 16
(port 5432, volume nommé, variables d'env), et un template d'ADR.
Aucun code applicatif à cette étape. Arrête-toi et fais ton récapitulatif.
```

---

## Étape 1 — Squelette backend qui démarre

**Objectif** : une application Spring Boot qui démarre, se connecte à Postgres, et dont
la chaîne de tests fonctionne. C'est le socle de tout le reste.

**Périmètre**
- Projet Maven Spring Boot 3.x, Java 21
- Dépendances : web, data-jpa, validation, flyway, postgresql, modulith, actuator,
  springdoc, testcontainers, archunit
- Profils `application.yml` / `application-local.yml`, config par variables d'env
- Packages vides des 5 modules (`catalog`, `cart`, `order`, `customer`, `shared`)
  avec un `package-info.java` par module
- Première migration Flyway (peut être vide/table de sanity)
- Un test Testcontainers qui démarre le contexte Spring contre un vrai Postgres
- Un test ArchUnit qui vérifie les règles du CLAUDE.md (§3)
- Un test Spring Modulith qui vérifie la structure des modules

**Critères d'acceptation**
- `./mvnw verify` vert, Testcontainers inclus.
- `GET /actuator/health` répond `UP`.
- `/swagger-ui.html` accessible.

**À relire attentivement**
- `pom.xml` : est-ce que je comprends chaque dépendance ? Si non, demande.
- Le test ArchUnit : c'est ton garde-fou pour tout le projet. Vérifie qu'il **échoue**
  bien si tu ajoutes volontairement un `@Entity` dans un package `domain`. Fais-le, vraiment.
- La config : aucun mot de passe en dur ?

```
Prompt :
Étape 1 du plan. Crée le squelette du backend Spring Boot (Java 21, Maven) avec les
dépendances listées dans CLAUDE.md, les packages vides des 5 modules, la configuration
Postgres via variables d'environnement, une première migration Flyway, et trois tests :
(1) un test de démarrage du contexte avec Testcontainers, (2) un test ArchUnit couvrant
les 5 règles d'architecture du CLAUDE.md, (3) un test Spring Modulith de vérification
des modules. Pas de code métier. Arrête-toi et fais ton récapitulatif.
```

---

## Étape 2 — Domaine Catalog (pur, sans framework)

**Objectif** : modéliser le cœur métier du catalogue sans aucune infrastructure. C'est
l'étape la plus intéressante à relire, et la plus formatrice.

**Périmètre** — uniquement `catalog/domain/` et `shared/domain/`
- Value objects : `Money` (montant + devise, opérations arithmétiques, pas de `double`),
  `Sku`, `ProductId`, `CategoryId`, `Slug`
- Agrégat `Product` : identité, nom, description, prix, SKU, catégorie, stock, statut
  (`DRAFT` / `PUBLISHED` / `ARCHIVED`), images
- Entité `Category` (arborescence simple parent/enfant)
- Règles métier : on ne peut pas publier un produit sans prix ni image ; le stock ne peut
  pas devenir négatif ; le prix doit être strictement positif
- Ports (interfaces) dans `catalog/application/port/` : `ProductRepository`, etc.
- Tests unitaires exhaustifs du domaine — rapides, sans Spring

**Ne pas faire** : JPA, controllers, DTOs, base de données.

**Critères d'acceptation**
- Aucun import de framework dans `catalog/domain/`. Le test ArchUnit le prouve.
- Les tests du domaine s'exécutent en moins d'une seconde.

**À relire attentivement**
- **`Money`** : `BigDecimal` avec une échelle maîtrisée, pas de `double`. Que se passe-t-il
  si on additionne deux devises différentes ?
- Les invariants : est-ce qu'on peut construire un `Product` dans un état invalide ?
  La validation est-elle dans le constructeur / la factory ?
- L'agrégat `Product` a-t-il des setters publics ? Il ne devrait pas — uniquement des
  méthodes métier (`publish()`, `decreaseStock(qty)`, `changePrice(newPrice)`).
- Est-ce que les tests testent des **comportements** ou juste des getters ?

```
Prompt :
Étape 2 du plan. Implémente uniquement le domaine du bounded context Catalog :
value objects (Money, Sku, ProductId, CategoryId, Slug), agrégat Product avec ses
invariants et ses méthodes métier, entité Category, et les ports du package application.
Aucun framework, aucune annotation, aucun setter public sur l'agrégat.
Avant de coder, propose-moi ta modélisation d'agrégat en quelques lignes et attends
ma validation. Puis écris le code et les tests unitaires.
```

---

## Étape 3 — Persistance + API REST du catalogue

**Objectif** : brancher le domaine sur Postgres et l'exposer en HTTP. Première verticale
backend complète.

**Périmètre**
- Migration Flyway : tables `product`, `category`, index sur le slug et la catégorie
- Entités JPA distinctes du domaine + mappers explicites (mapping manuel, pas de MapStruct)
- Implémentation des ports dans `catalog/infrastructure/persistence/`
- Cas d'usage : lister (paginé, filtré par catégorie, recherche texte simple),
  récupérer par slug
- Controllers REST + DTOs + validation
- `@RestControllerAdvice` global avec `ProblemDetail` (RFC 7807)
- Jeu de données de démo (migration Flyway séparée, activée par profil `local`)
- Tests d'intégration Testcontainers sur les endpoints

**API attendue**
```
GET /api/v1/products?page=0&size=20&category=laptops&q=thinkpad&sort=price,asc
GET /api/v1/products/{slug}
GET /api/v1/categories
```

**Critères d'acceptation**
- Réponse paginée avec métadonnées (page, size, totalElements, totalPages).
- Un slug inexistant renvoie un 404 au format ProblemDetail.
- Aucun objet de domaine ne fuit dans les réponses JSON.

**À relire attentivement**
- Le **mapping domaine ↔ entité JPA** : c'est le point sensible de l'hexagonal.
  Est-ce lisible ? Où vit-il ? Y a-t-il duplication ?
- La pagination est-elle faite **en base** (SQL `LIMIT/OFFSET`) ou en mémoire ?
  Si c'est en mémoire, c'est un bug.
- Y a-t-il un problème N+1 sur la relation produit/catégorie ? Active
  `spring.jpa.show-sql` et compte les requêtes sur la liste.
- Le `Money` est-il stocké en `NUMERIC` avec la devise dans une colonne à part ?

```
Prompt :
Étape 3 du plan. Implémente la persistance JPA et l'API REST du catalogue :
migration Flyway (tables + index), entités JPA séparées du domaine avec mapping manuel
explicite, implémentation des ports, cas d'usage de listing paginé/filtré et de
récupération par slug, controllers + DTOs + validation, gestion d'erreurs globale
en ProblemDetail, données de démo sous profil local, et tests d'intégration Testcontainers.
Attention : pagination et filtrage doivent être faits en base, pas en mémoire.
```

---

## Étape 4 — Front : socle + page catalogue

**Objectif** : première verticale complète, du navigateur à la base. À la fin de cette
étape tu as quelque chose à montrer.

**Périmètre**
- Vite + React 18 + TypeScript strict, ESLint + Prettier
- Tailwind, structure de dossiers par feature
- Client HTTP centralisé, TanStack Query, types TS alignés sur l'API
- Page liste produits : grille, pagination, filtre catégorie, recherche
- États de chargement (skeletons), état vide, état d'erreur
- Variables d'env pour l'URL de l'API, proxy Vite en dev

**Critères d'acceptation**
- `npm run build` et `npm run lint` passent, aucun `any`.
- La page fonctionne en mode dégradé : API éteinte → message d'erreur propre, pas d'écran blanc.

**À relire attentivement**
- Où vit l'état serveur ? Il devrait être **entièrement** dans TanStack Query, pas
  recopié dans des `useState`.
- Les filtres sont-ils reflétés dans l'URL (query params) ? Ils devraient l'être :
  une recherche doit être partageable et survivre à un refresh.
- Y a-t-il des appels API dispersés dans les composants, ou centralisés dans une couche `api/` ?

```
Prompt :
Étape 4 du plan. Initialise le frontend (Vite + React + TypeScript strict + Tailwind +
ESLint/Prettier + TanStack Query + React Router) et implémente la page catalogue :
grille de produits, pagination, filtre par catégorie, recherche, avec états loading /
vide / erreur. Les filtres et la page doivent être synchronisés avec les query params
de l'URL. Centralise les appels API dans une couche dédiée avec des types TS explicites.
```

---

## Étape 5 — Fiche produit

**Objectif** : petite étape de consolidation, bonne pour vérifier que la structure du
front tient la route.

**Périmètre** : route `/products/:slug`, galerie d'images simple, indication de stock,
bouton "Ajouter au panier" (désactivé pour l'instant), breadcrumb, gestion du 404.

**À relire** : le composant est-il découpé raisonnablement ? Le 404 côté API se
traduit-il bien en page "produit introuvable" et pas en erreur générique ?

```
Prompt :
Étape 5 du plan. Ajoute la page de détail produit (/products/:slug) : galerie d'images,
informations produit, disponibilité, breadcrumb, bouton "Ajouter au panier" désactivé
avec un TODO, et gestion propre du cas produit introuvable.
```

---

## Étape 6 — Authentification

**Objectif** : comptes clients et sécurisation de l'API. Étape à cadrer serré, c'est
celle qui dérape le plus facilement.

**Périmètre**
- Module `customer` : agrégat `Customer` (email, mot de passe hashé, nom, rôles)
- Hash BCrypt, migration Flyway
- `POST /api/v1/auth/register`, `POST /api/v1/auth/login`, `GET /api/v1/me`
- JWT signé HS256, secret par variable d'environnement, expiration courte
- Spring Security : filtre JWT, endpoints publics vs protégés, rôles `CUSTOMER` / `ADMIN`
- Front : pages login/register, stockage du token, intercepteur HTTP, routes protégées,
  déconnexion automatique sur 401

**Ne pas faire** : refresh tokens, OAuth2, reset de mot de passe, vérification d'email.
Note-les comme dette assumée.

**Critères d'acceptation**
- Un endpoint protégé sans token renvoie 401, avec un token de rôle insuffisant renvoie 403.
- Le mot de passe n'apparaît jamais dans une réponse ni dans les logs.

**À relire très attentivement** (c'est de la sécurité)
- Le secret JWT a-t-il une valeur par défaut en dur dans le code ? Il ne doit pas.
- Que contient le payload du JWT ? Rien de sensible.
- Le message d'erreur de login distingue-t-il "email inconnu" de "mauvais mot de passe" ?
  Il ne devrait pas (énumération de comptes).
- Où est stocké le token côté front ? Demande à Claude Code de t'expliquer le compromis
  `localStorage` vs cookie `httpOnly` et de le documenter dans un ADR.
- La config Spring Security : liste blanche explicite des routes publiques, ou tout ouvert
  par défaut ?

```
Prompt :
Étape 6 du plan. Implémente l'authentification : module customer (agrégat Customer,
BCrypt, migration), endpoints register/login/me, JWT HS256 avec secret en variable
d'environnement, configuration Spring Security avec liste blanche explicite des routes
publiques et rôles CUSTOMER/ADMIN. Côté front : pages login et register, intercepteur
HTTP, routes protégées, gestion du 401.
Pas de refresh token, pas d'OAuth2, pas de reset de mot de passe — note-les en dette.
Écris un ADR documentant le choix de stockage du token côté client.
```

---

## Étape 7 — Panier

**Objectif** : gérer l'état du panier, y compris le cas anonyme puis connecté.

**Périmètre**
- Domaine `cart` : agrégat `Cart`, `CartLine`, quantités, total calculé
- Panier anonyme identifié par un identifiant en cookie/localStorage ;
  **fusion** avec le panier du compte à la connexion
- API : ajouter, modifier quantité, retirer, vider, consulter
- Front : icône panier avec compteur, page panier, mise à jour optimiste

**Critères d'acceptation**
- Je remplis un panier anonyme, je me connecte, je retrouve mes articles fusionnés
  avec ceux déjà présents sur le compte.
- Ajouter deux fois le même produit incrémente la ligne au lieu d'en créer une seconde.

**À relire attentivement**
- La **stratégie de fusion** : que se passe-t-il si le même produit est dans les deux
  paniers ? Somme des quantités ou max ? La décision doit être explicite et testée.
- Le total est-il calculé dans le domaine, ou recalculé côté front ? Le front ne doit
  jamais être la source de vérité sur un montant.
- Que se passe-t-il si un produit du panier est archivé ou en rupture entre-temps ?

```
Prompt :
Étape 7 du plan. Implémente le panier : domaine cart (agrégat Cart, lignes, calcul du
total dans le domaine), persistance, API complète (ajouter/modifier/retirer/vider/consulter),
support du panier anonyme avec fusion à la connexion. Côté front : compteur dans le header,
page panier avec mise à jour optimiste.
Avant de coder, propose-moi 2 stratégies de fusion des paniers avec leurs compromis.
Prévois et teste le cas d'un produit devenu indisponible.
```

---

## Étape 8 — Commande et checkout

**Objectif** : le cœur transactionnel. C'est l'étape la plus riche du projet.

**Périmètre**
- Domaine `order` : agrégat `Order`, `OrderLine` avec **snapshot** du libellé et du prix
  au moment de la commande, adresse de livraison, machine à états
  (`PENDING` → `PAID` → `SHIPPED` → `DELIVERED`, et `CANCELLED`)
- Cas d'usage `PlaceOrder` : validation du panier, vérification et décrémentation du stock,
  création de la commande, vidage du panier — le tout transactionnel
- Paiement **simulé** derrière une interface `PaymentGateway` (implémentation factice
  qui réussit toujours, sauf un montant sentinelle qui échoue, pour tester le chemin d'erreur)
- Événement Spring Modulith `OrderPlaced` publié à la validation
- API : passer commande, consulter une commande, historique
- Front : tunnel de checkout (adresse → récapitulatif → confirmation), page de confirmation,
  historique des commandes

**Critères d'acceptation**
- Le prix d'une commande passée ne change pas si le prix du produit change ensuite.
  **Écris un test qui le prouve.**
- Une commande sur un produit en stock insuffisant échoue proprement, sans décrémenter
  partiellement le stock ni vider le panier.
- Les transitions d'état invalides sont rejetées par le domaine.

**À relire très attentivement**
- Le **snapshot de prix** : c'est le point clé de l'étape.
- Les frontières transactionnelles : où est le `@Transactional` ? Le cas d'usage, pas
  le controller ni le repository.
- La gestion de la concurrence sur le stock : deux commandes simultanées sur le dernier
  article. Demande explicitement quelle stratégie a été retenue (verrou optimiste avec
  `@Version`, `SELECT FOR UPDATE`, contrainte en base) et pourquoi.
- L'événement `OrderPlaced` est-il publié dans la transaction ou après commit ?

```
Prompt :
Étape 8 du plan. Implémente la commande : domaine order (agrégat Order avec snapshot
du prix et du libellé, machine à états, invariants), cas d'usage PlaceOrder transactionnel
(validation panier, décrémentation de stock, création commande, vidage du panier),
interface PaymentGateway avec une implémentation factice testable, événement Spring
Modulith OrderPlaced, API et tunnel de checkout côté front.
Avant de coder, explique-moi la stratégie retenue pour la concurrence sur le stock et
documente-la dans un ADR. Écris un test qui prouve qu'une commande passée est immunisée
contre un changement de prix ultérieur.
```

---

## Étape 9 — Back-office admin

**Objectif** : CRUD produits réservé aux administrateurs.

**Périmètre** : endpoints `/api/v1/admin/products` (POST, PUT, DELETE, publish/archive),
gestion des catégories, consultation des commandes ; interface front minimale sous `/admin`
avec formulaires et validation ; contrôle du rôle `ADMIN` côté API **et** côté navigation.

**À relire** : la sécurité est-elle appliquée côté serveur, ou seulement en masquant des
boutons dans le front ? Teste un appel direct à un endpoint admin avec un token `CUSTOMER`.

```
Prompt :
Étape 9 du plan. Implémente le back-office : endpoints admin de gestion des produits
(création, modification, publication, archivage), gestion des catégories, consultation
des commandes, réservés au rôle ADMIN. Interface front minimale sous /admin.
Écris des tests d'intégration prouvant qu'un utilisateur CUSTOMER reçoit 403 sur chaque
endpoint admin.
```

---

## Étape 10 — Qualité, observabilité, finitions

**Objectif** : rendre le projet présentable et professionnel.

**Périmètre** : couverture JaCoCo avec seuil minimal sur le domaine, logs structurés JSON
avec correlation ID, Actuator (health, info, metrics), documentation OpenAPI complète et
annotée, README enrichi (schéma d'architecture, captures, instructions), pages 404/500
côté front, accessibilité de base.

**À relire** : le README. C'est ce qu'un recruteur ouvrira en premier. Est-ce qu'il donne
envie et est-ce qu'on comprend l'architecture en 2 minutes ?

```
Prompt :
Étape 10 du plan. Finitions qualité : JaCoCo avec seuil de couverture sur les packages
domain, logs structurés avec correlation ID propagé, Actuator, documentation OpenAPI
complète et annotée, README enrichi avec un schéma d'architecture en Mermaid et les
instructions de lancement, pages d'erreur et accessibilité de base côté front.
```

---

## Étape 11 — Dockerisation et CI

**Objectif** : `git clone` + une commande = application qui tourne.

**Périmètre** : Dockerfiles multi-stage (backend avec layered jar, frontend servi par Nginx),
utilisateur non-root, `.dockerignore`, `docker-compose.yml` complet avec healthchecks et
`depends_on: condition: service_healthy`, workflow GitHub Actions (build, tests, lint,
build des images, cache des dépendances).

**À relire** : la taille des images (`docker images`), l'ordre des couches dans les
Dockerfiles, et l'absence de secret dans les images (`docker history`).

```
Prompt :
Étape 11 du plan. Dockerise le projet : Dockerfiles multi-stage optimisés pour le cache
(backend avec layered jar, frontend buildé puis servi par Nginx), utilisateur non-root,
.dockerignore, docker-compose complet avec healthchecks et dépendances conditionnelles.
Ajoute un workflow GitHub Actions : build, tests avec Testcontainers, lint front,
construction des images, mise en cache des dépendances.
```

---

## Étape 12 — Déploiement Kubernetes

**Objectif** : capitaliser sur ta préparation CKAD avec un cas concret.

**Périmètre** : `deploy/k8s/base/` (Deployments, Services, ConfigMaps, Secrets,
StatefulSet ou Deployment + PVC pour Postgres, Ingress), overlays Kustomize `dev` et `prod`,
probes readiness/liveness/startup, requests/limits, script d'installation sur `kind`,
NetworkPolicy restreignant l'accès à la base au seul backend.

**À relire** : les probes pointent-elles vers les bons endpoints Actuator ? Les Secrets
sont-ils réellement externalisés ? La NetworkPolicy bloque-t-elle bien le trafic — teste-la
en essayant de joindre Postgres depuis un pod tiers.

```
Prompt :
Étape 12 du plan. Crée les manifests Kubernetes dans deploy/k8s : base Kustomize
(Deployments backend et frontend, Services, ConfigMaps, Secrets, Postgres avec stockage
persistant, Ingress) et overlays dev/prod. Ajoute readiness/liveness/startup probes basées
sur Actuator, requests et limits, et une NetworkPolicy n'autorisant l'accès à Postgres
que depuis le backend. Fournis un script de déploiement sur un cluster kind et
documente la procédure dans le README.
```

---

## Extensions possibles (après le MVP)

À traiter comme des étapes indépendantes, seulement si le MVP est réellement terminé :

| Extension | Ce que ça démontre |
|---|---|
| Extraire le catalogue en microservice + Kafka | Communication asynchrone, cohérence éventuelle |
| Migrer le catalogue sur MongoDB | Polyglot persistence, attributs variables par catégorie |
| Remplacer le JWT maison par Keycloak | OAuth2/OIDC, identity provider |
| Recherche full-text (Postgres `tsvector` puis Elasticsearch) | Indexation, pertinence |
| Observabilité (OpenTelemetry, Prometheus, Grafana) | Instrumentation, SRE |
| Tests E2E Playwright dans la CI | Qualité bout en bout |

---

## Rappel : bonnes pratiques de session

1. **Une étape par session.** Contexte propre à chaque fois.
2. **Relis avant de merger.** Si tu ne comprends pas une ligne, demande une explication
   plutôt que de laisser passer. C'est tout l'intérêt du projet.
3. **Fais échouer les tests volontairement** de temps en temps pour vérifier qu'ils
   testent vraiment quelque chose.
4. **Tiens les ADR à jour** : sur un entretien, pouvoir expliquer *pourquoi* tu as choisi
   telle approche vaut plus que le code lui-même.
5. Si Claude Code déborde du périmètre d'une étape, arrête-le et redemande. Laisser filer
   une étape de 5 fichiers à 30 fichiers, c'est perdre le contrôle du projet.
