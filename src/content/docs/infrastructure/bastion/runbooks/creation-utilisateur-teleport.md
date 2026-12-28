---
title: "Création et gestion des utilisateurs sur Teleport"
description: "Procédure de création, attribution des rôles et activation d'un compte utilisateur sur Teleport pour Loutik."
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

**Teleport** (`bastion.infra.loutik.fr`) impose une authentification nominative et forte (mot de passe + MFA) pour chaque personne accédant aux ressources de l'infrastructure **Loutik**. Un compte utilisateur Teleport ne possède aucun droit par défaut : ses accès aux serveurs Linux dépendent exclusivement des rôles RBAC (`grp-<profil>-<zone>`) qui lui sont assignés et de son identifiant nominatif (`logins`), injecté dynamiquement via `{{internal.logins}}` pour provisionner son compte Linux éphémère (`create_host_user`).

Cette procédure détaille la création et la gestion d'un utilisateur local via l'interface web et via l'outil CLI `tctl`, ainsi que l'activation initiale du compte.

## 2. Prérequis

- **Rôles RBAC déployés :** Les rôles cibles (`grp-<profil>-<zone>`) doivent préalablement être déployés sur le cluster Teleport (voir [Création des rôles utilisateurs sur Teleport](../../procedures/creation-groupes-utilisateurs-teleport)).
- **Droits d'administration :** Disposer d'un compte Teleport possédant le rôle `editor` sur l'interface web ([bastion.infra.loutik.fr](https://bastion.infra.loutik.fr)) ou d'un accès à l'outil CLI `tctl` depuis le serveur Bastion (`mlt1-btn-vm-prd-01`) ou un poste d'administration authentifié via `tsh` (voir [Installation et utilisation du client Teleport (tsh)](../installation-utilisation-client-teleport)).
- **Dispositif MFA (côté utilisateur) :** L'utilisateur cible doit disposer d'une application TOTP (Proton Authenticator, Bitwarden, FreeOTP, etc.) ou d'une clé matérielle WebAuthn/FIDO2 pour finaliser l'activation du compte.

## 3. Convention de nommage

Chaque compte utilisateur doit respecter la convention nominative suivante afin de garantir la traçabilité des sessions et la compatibilité avec le provisionnement automatique des comptes Linux.

| Paramètre | Convention | Exemple |
| :--- | :--- | :--- |
| **Identifiant Teleport** | `prenom.nom` (minuscules, sans accents ni espaces) | `louis.medo` |
| **Trait `logins`** | Identique à l'identifiant Teleport | `louis.medo` |
| **Rôles RBAC** | `grp-<profil>-<zone>` | `grp-adm-prd`, `grp-ops-data` |

:::caution[Compatibilité Linux et sensibilité à la casse]
Le trait `logins` est strictement sensible à la casse et doit respecter la syntaxe d'un nom d'utilisateur Unix valide afin que la création du compte éphémère (`create_host_user`) réussisse.
:::

## 4. Création d'un utilisateur via l'interface graphique

### 4.1. Accéder au menu de gestion des utilisateurs

1. Se connecter à l'interface web Teleport ([bastion.infra.loutik.fr](https://bastion.infra.loutik.fr)) avec un compte disposant du rôle `editor`.
2. Dans le menu latéral gauche, naviguer vers **Zero Trust Access** > **Users**.

![Menu latéral Zero Trust Access > Users sur `bastion.infra.loutik.fr`](./assets/creation-utilisateur-teleport/01-section-users-teleport.png)
*Menu latéral Zero Trust Access > Users sur `bastion.infra.loutik.fr`.*

### 4.2. Initialiser un nouvel utilisateur

Cliquer sur le bouton **Create New User** en haut à droite de l'écran.

![Page Users avec le bouton Create New User mis en évidence](./assets/creation-utilisateur-teleport/02-bouton-creer-utilisateur-teleport.png)
*Page Users avec le bouton Create New User mis en évidence.*

### 4.3. Renseigner l'identifiant, les rôles et le trait `logins`

1. Saisir le **Username** au format `prenom.nom` (ex. `louis.medo`).
2. Sélectionner un ou plusieurs rôles RBAC dans **User Roles** (ex. `grp-ops-prd`, `grp-ops-data`).
3. Dans **User Traits**, ajouter la clé `logins` avec pour valeur l'identifiant nominatif (`louis.medo`).
4. Cliquer sur **Save** (ou **Create User**).

![Fenêtre modale Create User avec Username, User Roles (`grp-<profil>-<zone>`) et User Traits (`logins`) renseignés](./assets/creation-utilisateur-teleport/03-configuration-utilisateur-teleport.png)
*Fenêtre modale Create User avec Username, User Roles (`grp-<profil>-<zone>`) et User Traits (`logins`) renseignés.*

### 4.4. Récupérer le lien d'invitation

Teleport affiche une fenêtre **Share Link** contenant l'URL d'invitation unique. Cliquer sur **Copy** et transmettre ce lien à l'utilisateur par un canal sécurisé.

![Fenêtre Share Link affichant l'URL `https://bastion.infra.loutik.fr/web/invite/...` et le bouton Copy.](./assets/creation-utilisateur-teleport/04-code-invitation-teleport.png)
*Fenêtre Share Link affichant l'URL `https://bastion.infra.loutik.fr/web/invite/...` et le bouton Copy.*

:::caution[Validité du lien d'invitation]
Le lien d'invitation généré par Teleport est à usage unique et expire automatiquement au bout d'**1 heure**.
:::

## 5. Création et gestion via la ligne de commande

Cette méthode est recommandée pour l'automatisation ou l'administration rapide depuis le serveur Bastion (`mlt1-btn-vm-prd-01`) ou un poste d'administration authentifié via `tsh`.

### 5.1. Créer l'utilisateur avec ses rôles et son login

Exécuter la commande `tctl users add` en spécifiant les rôles RBAC et le trait `logins`.

```bash title="Shell (Bastion ou poste d'administration)"
tctl users add louis.medo \
  --roles=grp-adm-prd,grp-ops-data \
  --logins=louis.medo
```

- `users add <nom>` : Crée le compte utilisateur dans la base du serveur Auth et génère un jeton d'invitation.
- `--roles` : Liste des rôles RBAC attribués à l'utilisateur (séparés par des virgules).
- `--logins` : Définit le compte système nominatif injecté dans la variable `{{internal.logins}}`.

### 5.2. Récupérer le lien d'invitation

La commande retourne directement dans le terminal l'URL d'activation complète à transmettre à l'utilisateur.

```text title="Exemple de sortie terminal"
User "louis.medo" has been created but requires a password. Share this URL with the user to complete user setup, link is valid for 1h:
https://bastion.infra.loutik.fr/web/invite/<token_unique>
```

### 5.3. Modifier les rôles d'un utilisateur existant

Mettre à jour la liste des rôles assignés à un compte Teleport existant (en cas de changement de périmètre ou d'accès).

```bash title="Shell (Bastion ou poste d'administration)"
tctl users update louis.medo --set-roles=grp-adm-prd,grp-adm-data
```

- `users update <nom>` : Modifie les attributs d'un compte local Teleport.
- `--set-roles` : Définit la liste complète des rôles attribués (séparés par des virgules).

:::caution[Écrasement des rôles et retrait du rôle `access`]
L'option `--set-roles` remplace l'intégralité des rôles actuels de l'utilisateur : incluez toujours les rôles existants à conserver. N'attribuez jamais le rôle natif `access` aux comptes standards, car il autoriserait l'accès à tous les nœuds (`*`).
:::

### 5.4. Réinitialiser un lien expiré

Si l'utilisateur n'a pas activé son compte dans le délai d'une heure, régénérer un nouveau lien sans recréer le compte.

```bash title="Shell (Bastion ou poste d'administration)"
tctl users reset louis.medo
```

- `users reset <nom>` : Invalide les jetons précédents et génère une nouvelle URL d'initialisation de mot de passe et de MFA.

## 6. Activation du compte

### 6.1. Ouvrir le lien d'invitation

L'utilisateur ouvre l'URL transmise dans son navigateur web et clique sur **Get Started**.

### 6.2. Définir le mot de passe

L'utilisateur saisit et confirme un mot de passe robuste conforme à la politique de sécurité interne, puis clique sur **Next**.

### 6.3. Configurer le second facteur (MFA)

L'utilisateur enregistre son dispositif d'authentification multifacteur (application TOTP comme Proton Authenticator / Bitwarden / FreeOTP ou clé matérielle WebAuthn/FIDO2) en scannant le QR Code, saisit le code généré, puis clique sur **Submit**.

## 7. Vérification et validation

### 7.1. Lister les utilisateurs enregistrés

Vérifier que le compte apparaît dans le cluster avec les rôles attendus et le trait `logins` conforme.

```bash title="Shell (Bastion ou poste d'administration)"
tctl users ls
```

- `users ls` : Affiche tous les utilisateurs locaux, leurs rôles assignés et leurs logins système autorisés.

### 7.2. Valider l'accès aux ressources

Se connecter avec le nouveau compte via l'interface web ([bastion.infra.loutik.fr](https://bastion.infra.loutik.fr)) ou le client CLI (`tsh login --proxy=bastion.infra.loutik.fr:443 --user=louis.medo`) et contrôler les points suivants :

1. **Cloisonnement des nœuds :** Seuls les serveurs correspondant aux labels `zone` des rôles assignés sont visibles (`tsh ls`).
2. **Compte Linux éphémère :** L'identifiant nominatif (`louis.medo`) est proposé à la connexion SSH, les privilèges `sudo -l` correspondent au profil (`adm`, `ops` ou `aud`) et le compte est supprimé après déconnexion.
3. **Séparation des tâches (Audit) :** Le menu **Audit** et les replays de sessions sont inaccessibles pour les rôles `adm` et `ops`, et accessibles en lecture seule pour les rôles `aud`.
