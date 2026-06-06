# /cours — Gestion du catalogue de modules pédagogiques

## Déclenchement

Invoque ce skill dès qu'une session touche au catalogue de cours : création de modules, mise à jour de contenu, ajout de prérequis, extension vers une nouvelle stack.

**Première action obligatoire** : lire la page de contexte Notion avant tout autre action.

```
Page de contexte : 37776cbd-834e-81aa-a5c5-d80bb90f2d04
Outil : mcp__81a05fe2-2d3a-4bfb-8a06-e533d47c5e77__notion-fetch
```

Cette page contient : tous les IDs de modules, l'arbre de prérequis, les IDs de base/collection, et les décisions de session. Ne pas reconstituer ces informations depuis la base — les lire depuis cette page.

---

## Architecture en 3 couches (non négociable)

```
CC (Concepts)       → théorie pure, aucune dépendance vers les primitives ou composites
Primitives (P_)     → une compétence technique = un module, exemple minimal non lié à un domaine
Composites (CM)     → assemblages spécifiques à un contexte, dépendent de CC + Primitives
TP                  → mise en pratique intégrative, couvre plusieurs composites
```

### Règles d'appartenance de couche

**CC — Concept** : la notion est vraie indépendamment de tout langage ou framework. Ex : "HTTP", "CQRS", "Pub/Sub". Si le module mentionne un outil spécifique, ce n'est pas un CC.

**Primitive** : un seul outil, une seule opération. `PE01` = Express serveur. Pas `PE01` = Express + Axios + Docker. Si le module couvre deux outils, le couper.

**Composite** : combine une architecture (CC) et des outils (Primitives) pour résoudre un problème réel. Référence ses prérequis explicitement. Ne répète pas le contenu des primitives — renvoie vers elles.

**TP** : pas de nouveau concept. Juste de l'assemblage + des critères de validation clairs.

---

## Standards de contenu

### Structure obligatoire de chaque module

```
[1-2 phrases de contexte : pourquoi cette notion dans le parcours]

---

## 🎯 Outcome
[Une phrase : ce que l'étudiant peut FAIRE après ce module]

---

## 📖 Contenu
[Sections thématiques avec schémas ASCII et/ou code annoté]

---

## 🔗 Prérequis
[Liste des modules prérequis ou "Aucun prérequis technique."]

---

## 🧪 Exercice
[3-5 étapes précises et vérifiables]

---

## ✅ À retenir
- [3-5 bullets, chacun = une règle ou invariant mémorisable]
```

### Règles de style

- **Langue** : français
- **Ton** : direct, pédagogue, orienté code — pas de fioritures
- **Schémas** : ASCII art dans des blocs de code sans langage (``` ```)
- **Code** : blocs taggés (```js, ```yaml, ```bash) avec commentaires en ligne
- **Longueur** : 300-500 mots pour CC/Primitives, 400-600 pour CM, 600-800 pour TP
- **Exercice** : étapes numérotées, verbes d'action, résultat observable attendu

### Anti-patterns à éviter

- ❌ Mentionner un dépôt GitHub spécifique — les modules sont réutilisables
- ❌ Écrire "dans ce repo" ou "ce projet" — écrire "dans l'application" ou "dans ce contexte"
- ❌ Dupliquer le contenu d'une primitive dans un composite — faire référence au module
- ❌ Modules qui couvrent deux concepts distincts — les couper
- ❌ Exercices sans critère de succès observable
- ❌ Plus de 5 bullets dans "À retenir" — choisir l'essentiel

---

## Opérations disponibles

### Créer un ou plusieurs modules

1. Identifier la couche (CC / Primitive / Composite / TP)
2. Vérifier qu'aucun module existant couvre déjà ce sujet (chercher dans les tables de la page de contexte)
3. Créer la page dans la base Notion avec `notion-create-pages` (data_source_id: `421e0a56-dd13-428e-b566-dac6c23a872b`)
4. Rédiger le contenu selon la structure standard
5. Publier avec `notion-update-page` (command: `replace_content`)
6. Définir les prérequis via la propriété "Prérequis" (relation self-referencing)
7. **Mettre à jour la page de contexte** (ID: `37776cbd-834e-81aa-a5c5-d80bb90f2d04`) avec le nouveau module et ses dépendances

### Modifier le contenu d'un module existant

1. Récupérer l'ID depuis la page de contexte
2. Lire le contenu actuel avec `notion-fetch`
3. Modifier en respectant la structure standard
4. Publier avec `notion-update-page` (command: `replace_content`)

### Ajouter une nouvelle stack (ex: NestJS, GraphQL, Kafka)

1. Identifier les Concepts (CC) nécessaires — sont-ils déjà dans la base ?
2. Identifier les Primitives manquantes
3. Concevoir les Composites qui assemblent le tout
4. Créer dans l'ordre : CC → Primitives → Composites → TPs
5. Mettre à jour la page de contexte

---

## Propriétés Notion à renseigner à la création

```
Nom        : "[CODE] · [Titre]"  ex: "CC01 · HTTP — verbes, status codes"
Couche     : Concept | Primitive | Composite | TP
Domaine    : (multi-select) selon la stack couverte
Niveau     : Débutant | Intermédiaire | Avancé
Langue     : FR
Statut     : Complet (si contenu publié) | En cours | Incomplet
Prérequis  : (relation) IDs des modules prérequis
```

---

## Référence rapide

| Ressource | Valeur |
|-----------|--------|
| Page de contexte | `37776cbd-834e-81aa-a5c5-d80bb90f2d04` |
| Base Notion | `9131135c-a1b2-462d-90f2-23d88709e9bd` |
| Collection | `421e0a56-dd13-428e-b566-dac6c23a872b` |
| Modules existants | 44 (CC01-09, PE01-04, PC01-02, PR01, PD01-03, PK01-04, CM01-18, TP01-03) |
