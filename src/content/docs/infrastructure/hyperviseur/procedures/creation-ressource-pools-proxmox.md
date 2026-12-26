---
title: "Création des Resource Pools sur Proxmox VE"
description: "Procédure de segmentation des droits et des ressources par Resource Pools sur Proxmox VE."
---

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

:::note[Informations]
- **Auteur :** Louis MEDO
- **Date :** 26/12/2026
- **Domaine :** Proxmox
:::

---

## 1. Contexte

Les **Resource Pools** (pools de ressources) de Proxmox VE permettent de regrouper logiquement des machines virtuelles (VMs), des conteneurs (CTs) et des espaces de stockage. Contrairement au SDN qui segmente la couche réseau, les Resource Pools servent de base au contrôle d'accès (**RBAC**) pour déléguer des droits strictement limités par projet, service ou utilisateur.

| Pool d'exemple | Périmètre | Usage RBAC |
| --- | --- | --- |
| `infrastructure` | DNS, PKI, IPAM, supervision, Teleport, PBS, Tailscale | Réservé aux administrateurs système. |
| `production` | Reverse proxy, cluster Kubernetes, PostgreSQL, S3 | Équipe d'exploitation / Production. |
| `developpement` | VMs de test et environnements de dev (VS Code) | Développeurs / Tests. |
| `vps` | VMs hébergées et isolées (L2) | Administrateurs de la plateforme VPS. |
| `vps-<nom>` | VMs isolées dédiées à un projet ou utilisateur précis | Accès restreint au propriétaire du projet `<nom>`. |
| `templates` | Images modèles Cloud-Init et templates de VMs/LXCs | Clonage en lecture seule (`PVETemplateUser`) pour les groupes autorisés. |

:::caution[Limitation Proxmox]
Une VM ou un conteneur ne peut appartenir qu'à **un seul Resource Pool** à la fois. Un espace de stockage, en revanche, peut être rattaché à plusieurs pools simultanément.
:::

## 2. Création d'un Resource Pool

### 2.1. Déclaration du pool via l'interface Web

1. Dans le menu de gauche, sélectionnez **Datacenter → Permissions → Pools**.
2. Cliquez sur **Create**.

![Accès aux ressources pools sur Proxmox](./assets/creation-ressource-pools-proxmox/01-acces-ressource-pools-proxmox.png)

3. Renseignez les champs suivants puis validez avec **Create** :

| Champ | Valeur d'exemple | Description |
| :--- | :--- | :--- |
| **Pool ID** | `infrastructure` | Identifiant unique du pool (alphanumérique, tirets et underscores autorisés). |
| **Comment** | `Services d'infrastructure critiques (DNS, PKI, IPAM, supervision, Teleport, PBS, Tailscale). Accès admin uniquement.` | Description libre précisant le périmètre du pool (optionnel). |

![Exemple de configuration du pool de ressource](./assets/creation-ressource-pools-proxmox/02-exemple-configuration-pool.png)

## 3. Affectation des ressources au pool

### 3.1. Ajout de VMs, conteneurs ou stockages existants

1. Dans l'arborescence de gauche, cliquez sur le pool nouvellement créé.

![Accès à la gestion des pools de ressource sur Proxmox](./assets/creation-ressource-pools-proxmox/03-acces-gestion-pool-proxmox.png)

2. Allez dans l'onglet **Members**.
3. Cliquez sur **Add** et choisissez le type de ressource à intégrer :
   * **Virtual Machine** : sélectionnez une ou plusieurs VMs/CTs dans la liste puis cliquez sur **Add**.
   * **Storage** : sélectionnez le ou les stockages autorisés pour ce pool puis cliquez sur **Add**.

![Configuration des membres du pools de ressource sur proxmox](./assets/creation-ressource-pools-proxmox/04-configuration-membre-pool-ressource-proxmox.png)

:::tip[Bonne pratique]
Lors de la création d'une nouvelle VM ou d'un conteneur, vous pouvez directement sélectionner son pool cible dans le champ **Resource Pool** de l'onglet **General** de l'assistant.
:::

## 4. Attribution des permissions (RBAC)

### 4.1. Association d'un utilisateur, groupe ou API Token au pool

Pour restreindre un compte aux seules ressources du pool, appliquez une permission directement sur le chemin `/pool/<Pool ID>`.

1. Rendez-vous dans **Datacenter → Permissions** (ou dans l'onglet **Permissions** directement sur le pool).
2. Cliquez sur **Add** puis choisissez **User Permission**, **Group Permission** ou **API Token Permission**.
3. Renseignez les paramètres suivants puis cliquez sur **Add** :

| Champ | Valeur d'exemple | Description |
| :--- | :--- | :--- |
| **Path** | `/pool/pool-prod` | Chemin du pool ciblé (pré-rempli si ajouté depuis le pool). |
| **User / Group / Token** | `grp-prod` | Identité à laquelle accorder les droits. |
| **Role** | `PVEVMUser` | Rôle Proxmox définissant les actions autorisées (ex. : `PVEVMUser`, `PVEVMAdmin`, `PVEAuditor`). |
| **Propagate** | Coché | Applique automatiquement les droits à toutes les ressources contenues dans le pool. |

:::note[Combinaison avec le SDN]
Les droits sur un Resource Pool n'autorisent pas un utilisateur à brancher une VM sur un réseau SDN. Si l'utilisateur doit pouvoir modifier les cartes réseau, ajoutez une permission distincte avec le rôle `PVESDNUser` sur le chemin `/sdn/zones/<zone>/<vnet>`.
:::

## 5. Vérification

### 5.1. Contrôle de l'isolation des droits

1. Connectez-vous à l'interface Web Proxmox avec un compte membre du groupe ou de l'utilisateur configuré (ou testez le token via l'API).
2. Vérifiez dans l'arborescence de gauche que seules les VMs, conteneurs et stockages membres du pool sont visibles.
3. Vérifiez que les actions autorisées correspondent strictement au rôle attribué (ex. : impossibilité de modifier la configuration d'une VM hors du pool).

:::danger[Suppression d'un pool]
Un Resource Pool ne peut être supprimé que s'il est **vide**. Retirez préalablement l'ensemble de ses membres depuis l'onglet **Members** (cette action ne supprime pas les VMs, elle les détache simplement du pool).
:::
