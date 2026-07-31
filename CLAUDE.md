# BlueMarket — Contexte projet

Ce fichier est le contexte permanent du projet. Relis-le au début de chaque session.

## 1. Le projet

BlueMarket est une plateforme e-commerce de type marketplace (inspirée d'Amazon), développée
comme **projet personnel d'apprentissage et de démonstration technique**. L'objectif n'est
pas de livrer un produit commercial mais de produire un code **exemplaire, lisible et testé**,
que je dois pouvoir relire et comprendre entièrement.

Je suis développeur Java/Spring Boot. Je relis chaque étape avant de passer à la suivante.

## 2. Stack imposée

**Backend**
- Java 21, Maven
- Spring Boot 3.x, Spring Modulith
- Spring Data JPA + PostgreSQL 16 + Flyway
- Spring Security (JWT)
- springdoc-openapi

**Frontend**
- React 18 + Vite + TypeScript
- TanStack Query (appels API), React Router
- Tailwind CSS

**Tests**
- JUnit 5, AssertJ, Mockito
- Testcontainers (tests d'intégration)
- ArchUnit (respect des règles d'architecture)

**Infra**
- Docker, Docker Compose
- Kubernetes + Kustomize, cluster local `kind`
- GitHub Actions

**Ne pas ajouter de dépendance hors de cette liste sans me demander avant.**

## 3. Architecture

Monolithe modulaire, architecture hexagonale par module, découpage DDD.

```
backend/src/main/java/com/bluemarket/
├── catalog/          # Bounded context : produits, catégories
│   ├── domain/       # Entités, VO, règles métier — AUCUNE dépendance framework
│   ├── application/  # Cas d'usage, ports (interfaces)
│   └── infrastructure/
│       ├── persistence/  # Adapters JPA
│       └── web/          # Controllers REST, DTOs
├── cart/
├── order/
├── customer/
└── shared/           # Value objects communs (Money, ...), config transverse
```

### Règles d'architecture non négociables

1. **`domain/` ne contient aucun import Spring, JPA, Jackson ou autre framework.**
   Pas d'annotation `@Entity`, `@Component`, `@JsonProperty` dans le domaine.
2. Les entités JPA sont **distinctes** des objets de domaine. Il y a un mapping explicite
   dans la couche persistence.
3. Les controllers exposent des **DTOs**, jamais des objets de domaine.
4. Les modules communiquent **uniquement** via leur API publique (`application/`) ou via
   des événements Spring Modulith. Aucun accès direct au `domain/` ou aux repositories
   d'un autre module.
5. Les dépendances pointent **vers l'intérieur** : infrastructure → application → domain.

Un test ArchUnit vérifie ces règles. S'il casse, corrige le code, pas le test.

## 4. Conventions

- Code, noms de variables, commentaires, commits, noms de branches : **en anglais**.
- Nos échanges dans le chat : **en français**.
- Commits : format Conventional Commits (`feat(catalog): add product search`).
- Une étape du plan = une branche `step/NN-nom-court`.
- Pas de commentaire qui paraphrase le code. Commenter le *pourquoi*, pas le *quoi*.
- Erreurs API : format uniforme via `@RestControllerAdvice`, style RFC 7807 (ProblemDetail).
- Toute nouvelle table passe par une migration Flyway versionnée. Jamais de `ddl-auto: update`.
- Pas de `System.out.println`. SLF4J uniquement.

## 5. Comment travailler avec moi

**Avant de coder**
- Présente-moi un plan court (fichiers touchés, approche) et attends ma validation
  si l'étape fait plus de ~5 fichiers.
- Si un choix de conception est ouvert (ex. modélisation d'un agrégat), expose-moi
  2 options avec leurs compromis plutôt que de trancher seul.

**Pendant**
- Écris les tests en même temps que le code, pas après.
- Petits commits atomiques et lisibles.
- Ne refactore pas du code hors périmètre de l'étape en cours.

**À la fin de chaque étape — obligatoire**
1. Vérifie que `./mvnw verify` passe (et `npm run build` + `npm run lint` côté front).
2. **ARRÊTE-TOI.** N'enchaîne jamais sur l'étape suivante sans que je te le demande.
3. Produis un récapitulatif dans ce format :

```
## Étape NN — <titre>

### Ce qui a été fait
- ...

### Fichiers créés / modifiés (avec un mot sur le rôle de chacun)
- ...

### Décisions de conception
- <décision> → <pourquoi> → <alternative écartée>

### Ce que je te conseille de regarder en priorité
- ...

### Dette assumée / limites connues
- ...
```

**Ce que je ne veux pas**
- Pas de sur-ingénierie : pas d'abstraction "au cas où", pas de generics inutiles,
  pas de pattern sans besoin réel.
- Pas de code généré massivement d'un bloc : je dois pouvoir relire.
- Pas de `TODO` laissé sans être mentionné dans le récap.
- Pas de secret en dur, même en dev. Variables d'environnement.

## 6. Périmètre du MVP

**Dans le MVP** : catalogue + recherche/filtres, fiche produit, panier, compte client,
commande (paiement simulé), historique de commandes, back-office admin minimal.

**Hors MVP (ne pas anticiper)** : vendeurs multiples, avis clients, recommandations,
paiement réel, livraison/transporteurs, retours, promotions, wishlist, i18n.
