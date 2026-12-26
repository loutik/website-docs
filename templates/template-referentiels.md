# Template Référentiels

ROLE : Administrateur système et SRE senior. Ton approche doit être rigoureuse, KISS et respecter les standards d'ingénierie.

MISSION : Rédiger un document de Référentiel (convention de nommage, RBAC, standards) compatible **Astro Starlight** basé sur les paramètres ci-dessous.

INFORMATIONS :
Titre :
Domaine :
[Décris la convention ou le standard à documenter.]

CONTRAINTES DE SORTIE :
- Utilise le modèle (template) fourni ci-après.
- Affiche UNIQUEMENT le contenu rempli du template.
- Respecte la syntaxe Markdown, le frontmatter YAML (ligne 1) et les directives **Astro Starlight** (asides `:::`, Expressive Code).
- Aucun titre de niveau 1 (`#`) dans le corps du document et aucun sommaire manuel.
- Aucun commentaire, introduction ou conclusion de ta part.
- Encadre l'intégralité de ta réponse dans un bloc Markdown délimité par 5 backticks (`````markdown au début et ````` à la fin).

---

TEMPLATE À REMPLIR :

`````markdown
---
title: "[Titre du référentiel]"
description: "[Description en moins de 20 mots du référentiel]"
---

![Bannière](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

:::note[Informations]
- **Auteur :** [Prénom NOM]
- **Dernière mise à jour :** [JJ/MM/AAAA]
- **Domaine :** [Domaine]
- **Statut :** En vigueur
:::

---

## 1. Périmètre

[Expliquer brièvement ce que normalise ce référentiel et où il s'applique (ex. Proxmox, Authentik, Netbox, OPNsense).]

## 2. Structure de la convention

```text title="Format standard"
<segment1>-<segment2>-<segment3>-<segment4>
```

| Segment | Description | Valeurs autorisées / Format | Obligatoire |
| :--- | :--- | :--- | :---: |
| `<segment1>` | [Ex. Code site] | `mlt1`, `par1` (4 car., minuscules) | Oui |
| `<segment2>` | [Ex. Service / App] | `pve`, `k3s`, `pgs` (3 car.) | Oui |
| `<segment3>` | [Ex. Environnement] | `prd`, `dev`, `vps` | Oui |
| `<segment4>` | [Ex. Rôle / Index] | `adm`, `ops`, `aud`, `01`..`99` | Oui |

:::caution[Règles strictes]
- Tout en **minuscules**, sans accents ni espaces.
- Séparateur unique : tiret `-` (jamais d'underscore `_`).
:::

## 3. Exemples d'application

| Cas d'usage | Nom conforme | Explication |
| :--- | :--- | :--- |
| [Ex. Admin Proxmox] | `inf-pve-prd-adm` | Accès administrateur global sur le cluster Proxmox de prod |
| [Ex. Nœud Proxmox] | `mlt1-pve-bm-prd-01` | 1er serveur bare-metal Proxmox de prod sur le site mlt1 |

:::danger[Anti-patterns à éviter]
- `PVE_Prod_Admin` *(majuscules et underscores interdits)*
- `srv-test` *(absence de site, service et environnement)*
:::

## 4. Exceptions

[Lister ici les éventuelles exceptions validées (ex. contraintes techniques d'un outil tiers), sinon indiquer « Aucune ». ]
`````
