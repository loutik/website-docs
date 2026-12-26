---
title: "Matrice RBAC Proxmox"
description: "Référentiel des droits et groupes Authentik appliqués au cluster Proxmox VE."
---

![Bannière](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

:::note[Informations]
- **Auteur :** Louis MEDO
- **Dernière mise à jour :** 26/12/2026
- **Domaine :** Virtualisation / IAM
- **Type :** Matrice RBAC
:::

---

## 1. Contexte

Cette matrice définit le modèle de contrôle d'accès basé sur les rôles (**RBAC**) pour le cluster **Proxmox VE**. L'authentification est déléguée à **Authentik** (OIDC) avec une séparation stricte entre l'accès SSO (coupe-circuit global) et les permissions applicatives dans Proxmox.

:::caution[Règles de sécurité OIDC]
- **Création automatique de groupes (`groups-autocreate`) :** Désactivée (gestion en *allowlist* manuelle sur Proxmox).
- **Écrasement des groupes (`groups-overwrite`) :** Activé (garantit la révocation immédiate des droits dès le retrait d'un groupe dans Authentik).
- **Politique par défaut :** *Deny All* sur `/` pour tout utilisateur hors `inf-pve-prd-adm` et `inf-pve-prd-aud`.
:::

## 2. Convention des suffixes de rôles

| Suffixe | Rôle métier | Rôle natif Proxmox | Périmètre d'action |
| :--- | :--- | :--- | :--- |
| **`-usr`** | Accès SSO | *(Aucun droit)* | Porte d'entrée Authentik uniquement (interface vide sans autre groupe) |
| **`-aud`** | Auditeur | `PVEAuditor` | Lecture seule (état, métriques, logs, configuration) |
| **`-ops`** | Opérateur (Run) | `PVEVMUser` | Start/Stop/Reboot, console, snapshots (sans modification matérielle) |
| **`-adm`** | Administrateur | `PVEVMAdmin` / `Administrator` | Gestion complète d'un pool ou administration globale du cluster (`/`) |

## 3. Matrice des permissions utilisateurs

| Groupe Authentik | Chemin Proxmox (Path) | Rôle Proxmox | Usage / Profil cible |
| :--- | :--- | :--- | :--- |
| `inf-pve-prd-adm` | `/` | `Administrator` | Administration globale du cluster (inclut le pool `infrastructure`) |
| `inf-pve-prd-usr` | *(Aucun)* | *(Aucun)* | Autorisation de connexion SSO au portail Proxmox |
| `inf-pve-prd-aud` | `/` | `PVEAuditor` | Visibilité globale en lecture seule (diagnostic / audit) |
| `inf-pve-prd-prd-ops` | `/pool/production` | `PVEVMUser` | Exploitation N1/N2 sur la production (reboot, console, snapshots) |
| `inf-pve-prd-dev-adm` | `/pool/developpement` | `PVEVMAdmin` | Autonomie complète sur les VMs de développement |
| `inf-pve-prd-dev-adm` | `/pool/developpement` | `PVEPoolUser` | Placement des VMs dans le pool |
| `inf-pve-prd-dev-adm` | `/sdn/zones/nml/vlan40` | `PVESDNUser` | Rattachement des VMs au VNet DEV uniquement |
| `inf-pve-prd-dev-adm` | `/storage/thin-vm` | `PVEDatastoreUser` | Allocation des disques et lecture des ISO/templates |
| `inf-pve-prd-dev-adm` | `/pool/templates` | `PVETemplateUser` | Accès aux templates de l'infrastructure |
| `inf-pve-prd-dev-adm` | `/pool/templates` | `PVETemplateUser` | Accès aux templates de l'infrastructure |
| `inf-pve-prd-dev-adm` | `/storage/local-iso` | `PVEDatastoreUser` | Accès aux templates et iso de l'infrastructure |
| `inf-pve-prd-vps-adm` | `/pool/vps` | `PVEVMAdmin` | Administration et support des VMs du pool VPS |
| `inf-pve-prd-vps-adm` | `/pool/vps` | `PVEPoolUser` | Placement des VMs dans le pool |
| `inf-pve-prd-vps-adm` | `/sdn/zones/nml/vlan50` | `PVESDNUser` | Rattachement des VMs au VNet VPS isolé (L2) |
| `inf-pve-prd-vps-adm` | `/storage/thin-vm` | `PVEDatastoreUser` | Allocation des disques |

:::tip[Simplification Authentik]
Les groupes de périmètre (`-aud`, `-ops`, `-dev-adm`, `-vps-adm`) peuvent être configurés en tant que **groupes enfants** de `inf-pve-prd-usr` dans Authentik afin d'accorder automatiquement l'accès SSO sans double affectation.
:::

## 4. Comptes de service (Accès applicatifs)

Les services tiers ne doivent jamais utiliser un compte humain Authentik. L'accès s'effectue via un compte local Proxmox associé à un **API Token** avec séparation des privilèges (*Privilege Separation* activée).

| Compte / Token | Chemin Proxmox (Path) | Rôle Proxmox | Usage |
| :--- | :--- | :--- | :--- |
| `svc-vps-portal@pve` | `/pool/vps` | `PVEVMAdmin` | Pilotage des VMs depuis le portail client VPS |
| `svc-vps-portal@pve` | `/sdn/zones/<zone>/<vnet-vps>` | `PVESDNUser` | Provisionnement réseau des VPS |
| `svc-vps-portal@pve` | `/storage/<stockage-vm>` | `PVEDatastoreUser` | Provisionnement disque et clonage de templates |
