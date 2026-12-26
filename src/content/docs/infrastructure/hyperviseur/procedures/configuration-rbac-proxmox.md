---
title: "Configuration du RBAC sur Proxmox"
description: "Procédure de configuration des groupes et rôles Proxmox (OIDC Authentik) via Web UI et CLI."
---

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

:::note[Informations]
- **Auteur :** Louis MEDO
- **Date :** 26/12/2026
- **Domaine :** Proxmox / IAM
:::

---

## 1. Contexte

Cette procédure détaille la mise en place du contrôle d'accès basé sur les rôles (**RBAC**) sur le cluster **Proxmox VE**. L'authentification est déléguée à **Authentik** (OIDC) : les groupes sont gérés manuellement en *allowlist* sur Proxmox et associés aux rôles natifs (`Administrator`, `PVEAuditor`, `PVEVMUser`, `PVEVMAdmin`, `PVESDNUser`, `PVEDatastoreUser`) selon les pools de ressources, SDN et stockages.

Deux méthodes équivalentes sont proposées ci-dessous : via l'**interface graphique (Web UI)** ou via la **ligne de commande (CLI)**.

:::caution[Prérequis]
- Le fournisseur OIDC (Authentik) doit être configuré dans Proxmox et transmettre le claim `groups`.
- Les pools de ressources (`developpement`, `production`, `vps`), les zones/VNets SDN et les stockages doivent déjà exister.
- En CLI, les commandes `pveum` s'exécutent en `root` sur l'un des nœuds du cluster (la configuration est répliquée automatiquement via `/etc/pve/user.cfg`).
:::

## 2. Méthode via l'interface graphique (Web UI)

### 2.1. Sécuriser la synchronisation OIDC

1. Dans le menu de gauche, naviguer vers **Datacenter → Permissions → Realms**.
2. Sélectionner le realm **`authentik`** puis cliquer sur **Edit**.
3. Configurer les options de gestion des groupes :
   - **Groups Autocreate :** décoché *(empêche la création automatique de groupes non déclarés)*.
   - **Groups Overwrite :** coché *(révoque automatiquement les groupes retirés dans Authentik à la prochaine connexion)*.
4. Valider avec **OK**.

### 2.2. Créer les groupes RBAC

1. Naviguer vers **Datacenter → Permissions → Groups**.
2. Cliquer sur **Create** et créer chaque groupe actif (le nom doit être strictement identique à celui d'Authentik, sensible à la casse) :

:::caution[Nom des groupes]
Sur Proxmox, lors de la lecture des groupes, l'hyperviseur ajoute le nom du **realm** soit ici `loutiksso`. De ce fait, nous devons l'ajouter à la fin de nos groupes afin que Proxmox puisse les lier correctement aux utilisateurs.
:::

| Group ID | Comment |
| :--- | :--- |
| `inf-pve-prd-adm-loutiksso` | Administrateurs globaux du cluster Proxmox |
| `inf-pve-prd-aud-loutiksso` | Auditeurs en lecture seule globale |
| `inf-pve-prd-prd-ops-loutiksso` | Opérateurs Run/Support sur le pool production |
| `inf-pve-prd-dev-adm-loutiksso` | Administrateurs du pool developpement |
| `inf-pve-prd-vps-adm-loutiksso` | Administrateurs du pool vps |

:::tip[Groupe d'accès SSO]
Ne pas créer le groupe `inf-pve-prd-usr` dans Proxmox : il sert uniquement de coupe-circuit d'authentification dans Authentik et ne porte aucun droit Proxmox.
:::

### 2.3. Attribuer les permissions (ACLs)

1. Naviguer vers **Datacenter → Permissions**.
2. Cliquer sur **Add → Group Permission**.
3. Répéter l'opération pour chaque ligne ci-dessous (laisser **Propagate** coché) :

| Path | Group | Role |
| :--- | :--- | :--- |
| `/` | `inf-pve-prd-adm-loutiksso` | `Administrator` |
| `/` | `inf-pve-prd-aud-loutiksso` | `PVEAuditor` |
| `/pool/production` | `inf-pve-prd-prd-ops-loutiksso` | `PVEVMUser` |
| `/pool/developpement` | `inf-pve-prd-dev-adm-loutiksso` | `PVEVMAdmin` |
| `/sdn/zones/nml/vlan40` | `inf-pve-prd-dev-adm-loutiksso` | `PVESDNUser` |
| `/storage/thin-vm` | `inf-pve-prd-dev-adm-loutiksso` | `PVEDatastoreUser` |
| `/pool/vps` | `inf-pve-prd-vps-adm-loutiksso` | `PVEVMAdmin` |
| `/sdn/zones/nml/vlan50` | `inf-pve-prd-vps-adm-loutiksso` | `PVESDNUser` |
| `/storage/thin-vm` | `inf-pve-prd-vps-adm-loutiksso` | `PVEDatastoreUser` |

:::danger[Isolation du stockage]
Ne jamais attribuer `PVEDatastoreUser` sur le stockage de sauvegarde (PBS) ou sur un stockage réservé à l'infrastructure critique.
:::

## 3. Méthode via la ligne de commande (CLI)

### 3.1. Sécuriser la synchronisation OIDC

Désactiver la création automatique de groupes et activer la synchronisation stricte sur le realm OIDC.

```bash title="Nœud Proxmox (SSH)"
pveum realm modify authentik --groups-autocreate 0 --groups-overwrite 1
```

- `authentik` : Nom du realm OIDC configuré dans Proxmox.
- `--groups-autocreate 0` : Empêche Proxmox de créer automatiquement les groupes Authentik non déclarés localement.
- `--groups-overwrite 1` : Synchronise strictement l'appartenance aux groupes à chaque authentification OIDC.

### 3.2. Créer les groupes RBAC

Déclarer les groupes autorisés en *allowlist*.

```bash title="Nœud Proxmox (SSH)"
pveum group add inf-pve-prd-adm --comment "Administrateurs globaux du cluster Proxmox"
pveum group add inf-pve-prd-aud --comment "Auditeurs en lecture seule globale"
pveum group add inf-pve-prd-prd-ops --comment "Opérateurs Run/Support sur le pool production"
pveum group add inf-pve-prd-dev-adm --comment "Administrateurs du pool developpement"
pveum group add inf-pve-prd-vps-adm --comment "Administrateurs du pool vps"
```

- `inf-pve-prd-<périmètre>-<rôle>` : Identifiant du groupe conforme à la convention de nommage.
- `--comment` : Description du périmètre d'action du groupe.

### 3.3. Attribuer les permissions (ACLs)

Appliquer les droits globaux, les droits d'exploitation sur la production, ainsi que le triptyque **Pool + SDN + Stockage** pour les pools autonomes (`developpement` et `vps`).

```bash title="Nœud Proxmox (SSH) — Droits globaux et Production"
pveum acl modify / --groups inf-pve-prd-adm --roles Administrator
pveum acl modify / --groups inf-pve-prd-aud --roles PVEAuditor
pveum acl modify /pool/production --groups inf-pve-prd-prd-ops --roles PVEVMUser
```

```bash title="Nœud Proxmox (SSH) — Pool Développement"
pveum acl modify /pool/developpement --groups inf-pve-prd-dev-adm --roles PVEVMAdmin
pveum acl modify /sdn/zones/<zone>/<vnet-dev> --groups inf-pve-prd-dev-adm --roles PVESDNUser
pveum acl modify /storage/<stockage-vm> --groups inf-pve-prd-dev-adm --roles PVEDatastoreUser
```

```bash title="Nœud Proxmox (SSH) — Pool VPS"
pveum acl modify /pool/vps --groups inf-pve-prd-vps-adm --roles PVEVMAdmin
pveum acl modify /sdn/zones/<zone>/<vnet-vps> --groups inf-pve-prd-vps-adm --roles PVESDNUser
pveum acl modify /storage/<stockage-vm> --groups inf-pve-prd-vps-adm --roles PVEDatastoreUser
```

- `PVEVMAdmin` : Gestion complète du cycle de vie des VMs dans le pool.
- `PVESDNUser` : Rattachement d'une interface réseau VM au VNet ciblé sans pouvoir modifier le SDN.
- `PVEDatastoreUser` : Allocation de disques virtuels et lecture des ISO/templates sur le stockage spécifié.

## 4. Vérification et audit

### 4.1. Contrôler les ACLs appliquées

- **Web UI :** Vérifier la liste complète dans **Datacenter → Permissions**.
- **CLI :** Lister l'ensemble des règles actives sur le cluster :

```bash title="Nœud Proxmox (SSH)"
pveum acl list
```

### 4.2. Vérifier les droits effectifs d'un utilisateur

Après une première connexion OIDC d'un utilisateur de test, contrôler ses permissions calculées :

- **Web UI :** Aller dans **Datacenter → Permissions → Users**, sélectionner `<utilisateur>@authentik` puis cliquer sur **Permissions**.
- **CLI :**

```bash title="Nœud Proxmox (SSH)"
pveum user permissions <utilisateur>@authentik
```

- `<utilisateur>@authentik` : Identifiant complet de l'utilisateur dans le realm OIDC.
