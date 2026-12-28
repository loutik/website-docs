---
title: "Création des rôles utilisateurs sur Teleport"
description: "Procédure de déploiement des rôles RBAC et comptes Linux éphémères sur Teleport pour Loutik."
---

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

:::note[Informations]
- **Auteur :** Louis MEDO
- **Date :** 28/12/2026
- **Domaine :** Sécurité / Bastion (Teleport)
:::

---

## 1. Contexte

**Teleport** (`bastion.infra.loutik.fr`) centralise les accès privilégiés aux serveurs Linux de l'infrastructure **Loutik** en appliquant le principe du moindre privilège.

Un rôle associe un périmètre réseau (VLAN/zone) à un niveau de privilège Linux en filtrant dynamiquement les nœuds sur leurs labels et en utilisant l'identifiant nominatif de l'utilisateur (`{{internal.logins}}`). Teleport provisionne automatiquement un compte Linux éphémère à la connexion (`create_host_user`) avec ses groupes et règles `sudo` associés, puis le supprime à la déconnexion (`drop`). La séparation des tâches garantit que seuls les rôles d'audit peuvent consulter les journaux et replays de sessions.

## 2. Référentiel des labels

L'accès aux machines repose sur les labels injectés automatiquement par **Ansible** dans `/etc/teleport.yaml` sur l'ensemble des nœuds enregistrés.

| Clé du label | Valeurs autorisées | Origine / Description |
| :--- | :--- | :--- |
| `zone` | `dmz`, `mgt`, `ops`, `backup`, `prd`, `data`, `dev`, `vps` | VLAN / zone réseau d'appartenance du nœud (utilisé pour le cloisonnement RBAC). |
| `role` | `btn`, `pki`, `dns`, `db`, `k3sc`, `k3sw`, `ipma`, etc. | Trigramme fonctionnel extrait du hostname (`mlt1-<role>-<support>-<env>-<num>`). |
| `env` | `prd`, `dev` | Environnement extrait du hostname. |

:::caution[Sensibilité à la casse]
Les identifiants nominatifs (`{{internal.logins}}`) et les valeurs de labels (`zone`, `role`, `env`) sont strictement sensibles à la casse. Toute divergence empêche la visibilité du nœud ou l'ouverture de session SSH.
:::

## 3. Référentiel des rôles

Afin de respecter le principe du moindre privilège (ex. autoriser uniquement l'accès SSH au VLAN `data` pour PostgreSQL ou au VLAN `prd` pour Kubernetes), les rôles sont découpés par **zone (VLAN)** et par **profil de droits** selon la convention suivante :

```text title="Convention de nommage des rôles"
grp-<profil>-<zone>
```

| Profil (`<profil>`) | Groupes Linux (`host_groups`) | Privilèges `sudo` (`host_sudoers`) | Audits & Replays Teleport |
| :--- | :--- | :--- | :--- |
| **`adm`** | `sudo` | Complet (`ALL=(ALL) NOPASSWD: ALL`) | **Interdit (`deny`)** |
| **`ops`** | `adm`, `systemd-journal` | Restreint (`systemctl status/restart`, `journalctl`) | **Interdit (`deny`)** |
| **`aud`** | `adm`, `systemd-journal` | Aucun (lecture seule) | **Lecture seule (`allow`)** |

:::danger[Séparation des tâches (Audit)]
Le bloc `deny` sur `event`, `session` et `audit_query` intégré aux rôles `adm` et `ops` prime toujours sur tout `allow`. Ne conservez le rôle natif `editor` que sur un compte d'administration dédié, car un utilisateur `editor` peut modifier les définitions de rôles.
:::

### 3.1. Manifestes YAML de référence

Quelle que soit la méthode de déploiement (Web UI ou CLI), les fichiers YAML ci-dessous constituent l'unique source de vérité :

- **Global (`all`) :** [grp-adm-all.yaml](https://github.com/loutik/infrastructure-teleport/blob/main/groupes/grp-adm-all.yaml) | [grp-aud-all.yaml](https://github.com/loutik/infrastructure-teleport/blob/main/groupes/grp-aud-all.yaml)
- **VLAN PRD (`prd` — Kubernetes) :** [grp-adm-prd.yaml](https://github.com/loutik/infrastructure-teleport/blob/main/groupes/grp-adm-prd.yaml) | [grp-ops-prd.yaml](https://github.com/loutik/infrastructure-teleport/blob/main/groupes/grp-ops-prd.yaml) | [grp-aud-prd.yaml](https://github.com/loutik/infrastructure-teleport/blob/main/groupes/grp-aud-prd.yaml)
- **VLAN DATA (`data` — PostgreSQL / S3) :** [grp-adm-data.yaml](https://github.com/loutik/infrastructure-teleport/blob/main/groupes/grp-adm-data.yaml) | [grp-ops-data.yaml](https://github.com/loutik/infrastructure-teleport/blob/main/groupes/grp-ops-data.yaml) | [grp-aud-data.yaml](https://github.com/loutik/infrastructure-teleport/blob/main/groupes/grp-aud-data.yaml)
- **VLAN DEV (`dev`) :** [grp-adm-dev.yaml](https://github.com/loutik/infrastructure-teleport/blob/main/groupes/grp-adm-dev.yaml) | [grp-ops-dev.yaml](https://github.com/loutik/infrastructure-teleport/blob/main/groupes/grp-ops-dev.yaml) | [grp-aud-dev.yaml](https://github.com/loutik/infrastructure-teleport/blob/main/groupes/grp-aud-dev.yaml)
- **VLAN DMZ (`dmz` — Reverse Proxy) :** [grp-adm-dmz.yaml](https://github.com/loutik/infrastructure-teleport/blob/main/groupes/grp-adm-dmz.yaml) | [grp-ops-dmz.yaml](https://github.com/loutik/infrastructure-teleport/blob/main/groupes/grp-ops-dmz.yaml) | [grp-aud-dmz.yaml](https://github.com/loutik/infrastructure-teleport/blob/main/groupes/grp-aud-dmz.yaml)
- **VLAN OPS (`ops` — Socle / Supervision) :** [grp-adm-ops.yaml](https://github.com/loutik/infrastructure-teleport/blob/main/groupes/grp-adm-ops.yaml) | [grp-ops-ops.yaml](https://github.com/loutik/infrastructure-teleport/blob/main/groupes/grp-ops-ops.yaml) | [grp-aud-ops.yaml](https://github.com/loutik/infrastructure-teleport/blob/main/groupes/grp-aud-ops.yaml)
- **VLAN MGT (`mgt` — Hyperviseurs) :** [grp-adm-mgt.yaml](https://github.com/loutik/infrastructure-teleport/blob/main/groupes/grp-adm-mgt.yaml) | [grp-ops-mgt.yaml](https://github.com/loutik/infrastructure-teleport/blob/main/groupes/grp-ops-mgt.yaml) | [grp-aud-mgt.yaml](https://github.com/loutik/infrastructure-teleport/blob/main/groupes/grp-aud-mgt.yaml)
- **VLAN BACKUP (`backup` — PBS) :** [grp-adm-backup.yaml](https://github.com/loutik/infrastructure-teleport/blob/main/groupes/grp-adm-backup.yaml) | [grp-ops-backup.yaml](https://github.com/loutik/infrastructure-teleport/blob/main/groupes/grp-ops-backup.yaml) | [grp-aud-backup.yaml](https://github.com/loutik/infrastructure-teleport/blob/main/groupes/grp-aud-backup.yaml)

## 4. Création d'un rôle via l'interface graphique

### 4.1. Accéder au menu de gestion des rôles

1. Se connecter à l'interface web Teleport ([bastion.infra.loutik.fr](https://bastion.infra.loutik.fr)) avec un compte disposant du rôle `editor`.
2. Dans le menu latéral gauche, naviguer vers **Zero Trust Access** > **Roles**.

![Menu latéral Zero Trust Access > Roles sur `bastion.infra.loutik.fr`](./assets/creation-groupes-utilisateurs-teleport/01-roles-teleport.png)
*Menu latéral Zero Trust Access > Roles sur `bastion.infra.loutik.fr`.*

### 4.2. Initialiser un nouveau rôle

Cliquer sur le bouton **Create New Role** en haut à droite, puis basculer sur l'éditeur YAML (`</>`).

![Page Roles avec le bouton Create New Role mis en évidence](./assets/creation-groupes-utilisateurs-teleport/02-creer-nouveau-role.png)
*Page Roles avec le bouton Create New Role mis en évidence.*

### 4.3. Importer le manifeste YAML et enregistrer

1. Récupérer le contenu du fichier YAML correspondant au rôle souhaité depuis la section **3.1**.
2. Remplacer intégralement le contenu par défaut dans l'éditeur YAML.
3. Cliquer sur **Create Role** pour appliquer immédiatement le rôle sur le cluster.

![Éditeur YAML Create a New Role rempli avec un manifeste `grp-<profil>-<zone>` et le bouton Create Role.](./assets/creation-groupes-utilisateurs-teleport/03-configurer-role.png)
*Éditeur YAML Create a New Role rempli avec un manifeste `grp-<profil>-<zone>` et le bouton Create Role.*

## 5. Création d'un rôle via la ligne de commande

Cette méthode est recommandée en production afin de versionner les manifestes RBAC dans Git et garantir l'idempotence des déploiements.

### 5.1. Récupérer le manifeste YAML

Créer ou télécharger localement le fichier YAML de référence (`grp-<profil>-<zone>.yaml`) sur le serveur Bastion (`mlt1-btn-vm-prd-01`) ou sur un poste d'administration authentifié via `tsh`.

```yaml title="Structure générique — grp-<profil>-<zone>.yaml" {4,7-9,12,17-18}
kind: role
version: v8
metadata:
  name: grp-<profil>-<zone>
spec:
  options:
    create_host_user: true
    create_host_user_mode: drop
    create_host_user_default_shell: /bin/bash
  allow:
    logins:
      - "{{internal.logins}}"
    host_groups:
      - "<groupe_linux>"
    host_sudoers:
      - "<regle_sudoers>"
    node_labels:
      zone: "<zone>"
```

- `metadata.name` : Identifiant unique du rôle dans Teleport (`grp-<profil>-<zone>`).
- `create_host_user` / `create_host_user_mode: drop` : Provisionne le compte système Linux à la connexion SSH et le supprime automatiquement à la déconnexion.
- `create_host_user_default_shell` : Définit le shell par défaut attribué au compte Linux éphémère créé à la connexion SSH (ex. `/bin/bash`).
- `logins: ["{{internal.logins}}"]` : Injecte dynamiquement le login nominatif défini dans les traits de l'utilisateur Teleport.
- `host_groups` / `host_sudoers` : Définit les groupes Linux et les règles temporaires `/etc/sudoers.d/` appliquées à la session.
- `node_labels.zone` : Filtre les nœuds cibles sur le label `zone` (ou `*` pour les rôles globaux).

### 5.2. Déployer le rôle sur le cluster

Appliquer le manifeste YAML via l'utilitaire d'administration `tctl`.

```bash title="Shell (Bastion ou poste d'administration)"
tctl create -f grp-<profil>-<zone>.yaml --force
```

- `create -f <fichier>` : Crée la ressource Teleport décrite dans le manifeste YAML.
- `--force` : Met à jour le rôle sans erreur s'il existe déjà sur le cluster.

:::tip[Déploiement en masse]
Si tous vos manifestes YAML sont stockés dans un même dossier (ex. `roles/`), vous pouvez les appliquer en une seule commande : `for f in roles/*.yaml; do tctl create -f "$f" --force; done`.
:::

## 6. Vérification et validation

### 6.1. Lister les rôles déployés

Vérifier que le rôle est bien enregistré dans le serveur Auth Teleport.

```bash title="Shell (Bastion ou poste d'administration)"
tctl get roles --format=text
```

- `get roles` : Récupère l'ensemble des rôles configurés sur le cluster.
- `--format=text` : Affiche le résultat sous forme de tableau synthétique.

### 6.2. Inspecter le manifeste appliqué

Contrôler la syntaxe, les filtres `node_labels` ainsi que les blocs `allow` / `deny` enregistrés par Teleport.

```bash title="Shell (Bastion ou poste d'administration)"
tctl get role/grp-<profil>-<zone>
```

- `get role/<nom>` : Affiche le manifeste complet du rôle stocké sur le serveur Auth.
