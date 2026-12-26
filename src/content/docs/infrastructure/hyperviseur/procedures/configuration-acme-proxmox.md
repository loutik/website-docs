---
title: "Configuration ACME sur Proxmox"
description: "Déployer et automatiser les certificats TLS Proxmox VE via la PKI interne step-ca en GUI et CLI."
---

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

:::note[Informations]
- **Auteur :** Louis MEDO
- **Date :** 26/12/2026
- **Domaine :** Proxmox / Sécurité
:::

---

## 1. Contexte

Par défaut, l'interface web de Proxmox (`pveproxy`, port `8006`) utilise un certificat TLS auto-signé, générant des alertes de sécurité dans les navigateurs et compliquant l'automatisation des appels API.

Cette procédure détaille l'intégration du protocole **ACME** sur un cluster Proxmox VE afin d'obtenir et renouveler automatiquement des certificats TLS signés par la PKI interne **step-ca** (`https://ca.infra.loutik.fr/acme/acme/directory`). Elle couvre le déploiement via la ligne de commande ainsi que via l'interface graphique.

## 2. Prérequis

- **Confiance de la PKI :** Le certificat racine (`root_ca.crt`) de `step-ca` doit être installé dans le magasin de confiance du nœud Proxmox.
- **Résolution DNS :** Le nœud Proxmox doit résoudre `ca.infra.loutik.fr`, et le serveur `step-ca` doit résoudre les FQDN du nœud (ex. `mlt1-pve-bm-prd-01.infra.loutik.fr` et `pve1.infra.loutik.fr`).
- **Flux réseau :**
  - Nœud Proxmox vers `ca.infra.loutik.fr` : **TCP 443** (API ACME).
  - Serveur `step-ca` vers nœud Proxmox : **TCP 80** (validation du challenge `HTTP-01`).

## 3. Déploiement via la ligne de commande

### 3.1. Enregistrement du compte ACME

Déclaration de l'URL du provisioner ACME de la PKI interne et création de l'identité cryptographique associée au cluster.

```bash title="Shell (Nœud Proxmox)"
pvenode acme account register LoutikPKI contact@loutik.fr --directory https://ca.infra.loutik.fr/acme/acme/directory
```

- `LoutikPKI` : Nom d'identifiant local attribué au compte ACME sur le cluster Proxmox.
- `contact@loutik.fr` : Adresse de contact obligatoire pour la gestion du compte.
- `--directory` : Point de terminaison (Endpoint) de l'API ACME hébergé par la PKI intermédiaire.

### 3.2. Attribution du domaine au nœud

Configuration du FQDN (Fully Qualified Domain Name) et de son alias pour lesquels le nœud actuel demandera un certificat TLS.

```bash title="Shell (Nœud Proxmox)"
pvenode config set --acme account=LoutikPKI,domains="pve2.infra.loutik.fr;mlt1-pve-bm-prd-02.infra.loutik.fr"
```

- `account=LoutikPKI` : Associe le compte ACME précédemment enregistré au nœud.
- `domains` : Liste des noms de domaine complets (séparés par `;`) qui résolvent spécifiquement l'adresse IP de ce nœud.

### 3.3. Déclenchement de l'émission du certificat

Lancement du processus de validation du challenge `HTTP-01` de manière automatique.

```bash title="Shell (Nœud Proxmox)"
pvenode acme cert order
```

- `order` : Initie le serveur web éphémère sur le port `80` pour valider le challenge, télécharge le certificat généré, l'installe et redémarre le service d'interface `pveproxy`.

## 4. Déploiement via l'interface graphique

:::caution[Authentification requise]
Vous devez être connecté en tant que `root` sur l'interface Proxmox pour effectuer ces actions. Les identifiants sont disponibles dans le coffre de l'entreprise.
:::

### 4.1. Création du compte ACME

1. Sélectionnez un nœud (ex. `mlt1-pve-bm-prd-01`) > **System** > **Certificates** > **Add ACME Account**.

![Accès à l'ajout d'un compte ACME](./assets/configuration-acme-proxmox/01-add-account.png)

2. Renseignez les informations du serveur ACME :
   - **Account Name :** `LoutikPKI`
   - **E-Mail :** `contact@loutik.fr`
   - **URL :** `https://ca.infra.loutik.fr/acme/acme/directory` (validez les informations en cliquant sur **Query URL**).

![Configuration du compte ACME LoutikPKI](./assets/configuration-acme-proxmox/02-account-config.png)

### 4.2. Déclaration des domaines et du challenge

1. Dans la section **ACME**, cliquez sur **Add**.

![Ajout d'un domaine ACME](./assets/configuration-acme-proxmox/03-add-domain.png)

2. Créez le challenge afin d'obtenir le certificat TLS :
   - **Challenge Type :** `HTTP`
   - **Domain :** `mlt1-pve-bm-prd-01.infra.loutik.fr`

![Configuration du challenge HTTP-01](./assets/configuration-acme-proxmox/04-challenge-http.png)

:::note[Domaine alias]
Vous devrez répéter cette opération pour le domaine alias du nœud : `pve[id].infra.loutik.fr` (ex. `pve1.infra.loutik.fr`).
:::

![Résultat de la configuration des domaines ACME](./assets/configuration-acme-proxmox/05-domains-list.png)

### 4.3. Commande du certificat TLS

1. Cliquez sur **Order Certificates Now** pour déclencher la validation et l'installation du certificat.

![Bouton Order Certificates Now](./assets/configuration-acme-proxmox/06-order-cert.png)

Exemple de sortie attendue dans le journal de tâche :

```text title="Task Viewer (Proxmox VE)"
Loading ACME account details
Placing ACME order
Order URL: https://ca.infra.loutik.fr/acme/acme/order/MmXntRtkcwActj9gsfU7qryiAKH9g2aV

Getting authorization details from 'https://ca.infra.loutik.fr/acme/acme/authz/ZDSvV0unjipZ2eyddPEr0vPfPtJHJokA)'
The validation for mlt1-pve-bm-prd-01.infra.loutik.fr is pending!
Setting up webserver
Triggering validation
Sleeping for 5 seconds
Status is 'valid', domain 'mlt1-pve-bm-prd-01.infra.loutik.fr' OK!

Getting authorization details from 'https://ca.infra.loutik.fr/acme/acme/authz/IRbkG4TVm014igYhCLIWK2dIgJsV8wje'
The validation for pve1.infra.loutik.fr is pending!
Setting up webserver
Triggering validation
Sleeping for 5 seconds
Status is 'valid', domain 'pve1.infra.loutik.fr' OK!

All domains validated!

Creating CSR
Checking order status
Order is ready, finalizing order
```

## 5. Vérification et renouvellement

### 5.1. Contrôle du certificat actif

Vérifiez que le certificat installé est bien émis par la PKI interne `step-ca`.

```bash title="Shell (Nœud Proxmox)"
pvenode cert info
```

- `cert info` : Affiche les détails des certificats déployés sur le nœud (émetteur, SAN, dates de validité).

:::tip[Renouvellement automatique]
Proxmox VE vérifie quotidiennement l'expiration des certificats ACME via le timer systemd `pve-daily-update.timer` et déclenche automatiquement le renouvellement avant échéance.
:::
