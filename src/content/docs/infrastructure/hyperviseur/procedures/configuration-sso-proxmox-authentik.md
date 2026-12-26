---
title: "Configuration de l'authentification SSO OpenID Connect sur Proxmox avec Authentik"
description: "Procédure d'intégration SSO OIDC entre Authentik et Proxmox VE avec gestion des groupes et ACL."
---

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

:::note[Informations]
- **Auteur :** Louis MEDO
- **Date :** 23/12/2026
- **Domaine :** Proxmox / IAM
:::

---

## 1. Contexte

Cette procédure détaille la mise en place de l'authentification unique (SSO) via **OpenID Connect (OIDC)** sur un cluster **Proxmox VE** en s'appuyant sur **Authentik** comme fournisseur d'identité (IdP).

L'architecture repose sur deux mécanismes complémentaires :
- **Filtrage en amont (Authentik) :** une *Expression Policy* restreint l'accès à l'application aux seuls membres du groupe `inf-pve-prd-adm`.
- **Provisionnement et autorisation (Proxmox VE) :** le provisionnement *Just-In-Time* (JIT) crée automatiquement les comptes utilisateurs lors de la première connexion, et les droits d'administration sont attribués via la correspondance de groupe OIDC.

:::caution[Convention de nommage des groupes OIDC sur Proxmox]
Proxmox VE suffixe automatiquement les noms de groupes transmis par un fournisseur OpenID Connect avec le nom du Realm configuré, selon le format `<nom-du-groupe>-<realm>`. Pour un groupe Authentik `inf-pve-prd-adm` et un Realm nommé `loutiksso`, le groupe local Proxmox doit impérativement se nommer `inf-pve-prd-adm-loutiksso`.
:::

## 2. Configuration du fournisseur Authentik

### 2.1. Création du Scope Mapping

Dans l'interface d'administration Authentik, accédez à **Customization > Property Mappings** et créez un **OIDC Scope Mapping** afin d'exposer les groupes de l'utilisateur dans le jeton OIDC.

![Capture d'écran - OIDC Scope Mapping](./assets/configuration-sso-proxmox-authentik/proc-configuration-sso-proxmox-authentik-01-scope-mapping.png)

```python title="Expression - Proxmox-Groups-Claim"
return request.user.ak_groups.values_list('name', flat=True)
```

- `Name` : `Proxmox-Groups-Claim`
- `Scope name` : `groups`

### 2.2. Création du Provider OAuth2/OpenID

Accédez à **Applications > Providers** et créez un nouveau **OAuth2/OpenID Provider**.

![Capture d'écran - OAuth2/OpenID Provider 01](./assets/configuration-sso-proxmox-authentik/proc-configuration-sso-proxmox-authentik-02-oauth2-oid-provider.png)
![Capture d'écran - OAuth2/OpenID Provider 02](./assets/configuration-sso-proxmox-authentik/proc-configuration-sso-proxmox-authentik-03-oauth2-oid-provider.png)
![Capture d'écran - OAuth2/OpenID Provider 03](./assets/configuration-sso-proxmox-authentik/proc-configuration-sso-proxmox-authentik-04-oauth2-oid-provider.png)

- `Name` : `Provider-Proxmox`
- `Authorization Flow` : `default-provider-authorization-implicit-consent (Authorize Application)`
- `Client Type` : `Confidential`
- `Scopes` : sélectionner `openid`, `email`, `profile` ainsi que le scope personnalisé `groups` (`Proxmox-Groups-Claim`).
- `Redirect URIs` : `https://<FQDN_PROXMOX>:8006`

:::tip[Conservation des secrets]
Conservez le **Client ID** et le **Client Secret** générés par le Provider : ils seront requis lors de la configuration du Realm sur Proxmox VE.
:::

## 3. Configuration de l'application Authentik et restriction d'accès

### 3.1. Création de la Policy d'accès

Accédez à **Customization > Policies** et créez une **Expression Policy** pour bloquer l'authentification des utilisateurs n'appartenant pas au groupe d'administration Proxmox.

![Capture d'écran - Expression Policy](./assets/configuration-sso-proxmox-authentik/proc-configuration-sso-proxmox-authentik-05-expression-policy.png)

```python title="Expression - Policy-Proxmox-Admin-Only"
return ak_is_group_member(request.user, name="inf-pve-prd-adm")
```

- `Name` : `Policy-Proxmox-Admin-Only`

### 3.2. Création et liaison de l'application

Accédez à **Applications > Applications**, créez l'application et associez-lui le Provider `Provider-Proxmox`. Ensuite, ouvrez l'onglet **Policy / Group / User Bindings** de l'application et liez la Policy `Policy-Proxmox-Admin-Only`.

![Capture d'écran - Application](./assets/configuration-sso-proxmox-authentik/proc-configuration-sso-proxmox-authentik-06-application.png)

- `Name` : `Proxmox VE`
- `Slug` : `proxmox`

## 4. Configuration du groupe, des ACL et du Realm sur Proxmox

### 4.1. Création du groupe local et attribution des ACL

Connectez-vous en SSH sur un nœud du cluster Proxmox VE afin de créer le groupe local correspondant au groupe Authentik suffixé par le nom du Realm (`loutiksso`), puis attribuez-lui le rôle `Administrator` sur la racine `/`.

```bash title="Shell - Nœud Proxmox VE"
pveum group add inf-pve-prd-adm-loutiksso
pveum acl modify / -group inf-pve-prd-adm-loutiksso -role Administrator
```

- `pveum group add` : crée un groupe d'utilisateurs dans la base de permissions Proxmox.
- `inf-pve-prd-adm-loutiksso` : nom du groupe cible, composé du groupe Authentik (`inf-pve-prd-adm`) suivi du nom du Realm (`-loutiksso`).
- `pveum acl modify /` : applique une règle de contrôle d'accès (ACL) sur la racine du datacenter.
- `-role Administrator` : rôle natif Proxmox accordant l'ensemble des privilèges d'administration.

### 4.2. Ajout du Realm OpenID Connect

Dans l'interface web Proxmox VE, naviguez vers **Datacenter > Permissions > Realms** et cliquez sur **Add > OpenID Connect Server**.

![Capture d'écran - Realm OIDC](./assets/configuration-sso-proxmox-authentik/proc-configuration-sso-proxmox-authentik-07-realm-oidc.png)

- `Realm` : `loutiksso` (doit correspondre exactement au suffixe utilisé dans le nom du groupe local).
- `Issuer URL` : `https://<FQDN_AUTHENTIK>/application/o/proxmox/`
- `Client ID` : identifiant généré par le Provider Authentik.
- `Client Key` : secret généré par le Provider Authentik.
- `Username Claim` : `preferred_username`
- `Default` : coché (sélectionne ce Realm par défaut sur l'écran de connexion).
- `Scopes` : `openid profile email groups`
- `Autocreate Users` : coché (active le provisionnement JIT de l'utilisateur dans Proxmox).
- `Overwrite Groups` : coché (permet de supprimer un groupe si l'utilisateur n'en fait plus partie)

## 5. Validation post-déploiement

### 5.1. Tests de connexion

Déconnectez-vous de l'interface Proxmox VE et vérifiez le comportement de l'authentification via le Realm `loutiksso` selon la matrice de test suivante.

![Capture d'écran - Connexion realm](./assets/configuration-sso-proxmox-authentik/proc-configuration-sso-proxmox-authentik-08-connexion-realm.png)

| Scénario | Compte de test | Résultat attendu |
| :--- | :--- | :--- |
| **Cas nominal** | Utilisateur membre du groupe `inf-pve-prd-adm` | Authentification réussie, création automatique du compte et accès complet (`Administrator`). |
| **Cas de rejet** | Utilisateur Authentik valide hors groupe `inf-pve-prd-adm` | Blocage immédiat par la Policy Authentik (*Access denied*). |
