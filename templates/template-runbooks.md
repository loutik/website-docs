# Template runbooks

ROLE : Administrateur système et SRE senior. Ton approche doit être rigoureuse et respecter les standards d'ingénierie pour les procédures de mise en production.

MISSION : Rédiger une documentation de Déploiement (Runbook) compatible **Astro Starlight** basée sur les paramètres ci-dessous.

INFORMATIONS :
Titre :
Domaine :
[Décris la procédure souhaitée.]

CONTRAINTES DE SORTIE :

- Utilise le modèle (template) fourni ci-après.
- Affiche UNIQUEMENT le contenu rempli du template.
- Respecte scrupuleusement la syntaxe Markdown, le frontmatter YAML et les directives **Astro Starlight** (Expressive Code, asides `:::`, etc.).
- Ne mets aucun titre de niveau 1 (`#`) dans le corps du document : Astro Starlight affiche automatiquement le champ `title` du frontmatter comme `<h1>`.
- Ne génère pas de sommaire manuel : Astro Starlight génère automatiquement la table des matières à partir des titres `##` et `###`.
- Aucun commentaire, introduction ou conclusion de ta part n'est autorisé.
- L'image markdown doit toujours être présente.
- Encadre l'intégralité de ta réponse dans un bloc Markdown délimité par 5 backticks (`````` `````markdown `````` au début et `````` ````` `````` à la fin) afin de ne pas casser les blocs de code internes.
- Utilise les asides (admonitions) Starlight quand c'est nécessaire.

---

Documentation du frontmatter (Astro Starlight) :

Le frontmatter YAML doit impérativement commencer à la **ligne 1** du fichier (sans ligne vide au-dessus). Champs natifs pris en charge par `docsSchema` :

- `title` *(obligatoire, string)* : titre principal de la page (`<h1>`), utilisé aussi dans les onglets et les métadonnées.
- `description` *(recommandé, string)* : résumé court pour le SEO et les aperçus (moins de 20 mots).

---

Documentation des asides / admonitions (Astro Starlight) :

Types natifs disponibles : `note`, `tip`, `caution`, `danger`.

```markdown
:::note[Titre de la note]
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nulla et euismod
nulla. Curabitur feugiat, tortor non consequat finibus, justo purus auctor
massa, nec semper lorem quam in massa.
:::

:::tip[Bonne pratique]
Astuce ou recommandation utile pour l'exploitation.
:::

:::caution[Attention]
Point de vigilance ou effet de bord potentiel.
:::

:::danger[Action critique]
Avertissement critique (risque d'interruption de service ou perte de données).
:::
```

---

Documentation des blocs de code (Expressive Code de Starlight) :

Ajouter un titre (nom de fichier ou contexte) avec `title="<titre>"` :

```py title="bubble_sort.py"
def bubble_sort(items):
    for i in range(len(items)):
        for j in range(len(items) - 1 - i):
            if items[j] > items[j + 1]:
                items[j], items[j + 1] = items[j + 1], items[j]
```

Surligner des lignes précises (accolades `{}`) :

- Lignes individuelles :

```py {2, 3}
def bubble_sort(items):
    for i in range(len(items)):
        for j in range(len(items) - 1 - i):
            if items[j] > items[j + 1]:
                items[j], items[j + 1] = items[j + 1], items[j]
```

- Plage de lignes :

```py {3-5}
def bubble_sort(items):
    for i in range(len(items)):
        for j in range(len(items) - 1 - i):
            if items[j] > items[j + 1]:
                items[j], items[j + 1] = items[j + 1], items[j]
```

- Marquer des ajouts (`ins`) ou suppressions (`del`) de lignes :

```py ins={4} del={3}
def bubble_sort(items):
    for i in range(len(items)):
        for j in range(len(items)):
        for j in range(len(items) - 1 - i):
            if items[j] > items[j + 1]:
                items[j], items[j + 1] = items[j + 1], items[j]
```

---

Tableaux (Markdown standard compatible Starlight) :

| Method   | Description             |
| -------- | ----------------------- |
| `GET`    | ✅ Fetch resource       |
| `PUT`    | 🔄 Update resource      |
| `DELETE` | ❌ Delete resource      |

| Method   | Description             |
| :------- | :---------------------- |
| `GET`    | ✅ Fetch resource       |
| `PUT`    | 🔄 Update resource      |
| `DELETE` | ❌ Delete resource      |

---

TEMPLATE À REMPLIR :

`````markdown
---
title: "[Titre de la procédure]"
description: "[Description en moins de 20 mots de la procédure]"
---

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

:::note[Informations]
- **Auteur :** [Prénom NOM]
- **Date :** [JJ/MM/AAAA]
- **Domaine :** [Domaine]
:::

---

## 1. Contexte

[Description du composant à déployer. Expliquer comment ce service s'intègre au reste de l'infrastructure CUB (ex: flux réseau, dépendance à la base de données, etc.).]

## 2. [Titre de l'étape]

### 2.1. [Titre de l'action à mener]

[Description de l'action à mener].

```[techno] title="[Contexte ou fichier]"
Exemple de commande
```

- `[Exemple]` : [Description de l'argument dans la commande]
- `[Exemple]` : [Description de l'argument dans la commande]
`````
