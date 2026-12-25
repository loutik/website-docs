---
title: "Initialisation des Control Planes secondaires K3s"
description: "Jonction des nœuds Control Plane secondaires (CP2 et CP3) et validation du quorum etcd d'un cluster K3s HA."
---

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

:::note[Informations]
- **Auteur :** Louis MEDO
- **Date :** 24/12/2026
- **Domaine :** Infrastructure / Kubernetes (K3s)
:::

---

## 1. Contexte

Cette procédure détaille l'intégration des nœuds Control Plane secondaires au cluster K3s initialisé précédemment. L'objectif est d'atteindre une architecture haute disponibilité à **3 Control Planes** afin d'établir un quorum **etcd** complet (tolérance à la perte d'un nœud sans interruption de l'API Kubernetes).

---

:::caution[Prérequis obligatoire]
Avant de suivre cette procédure, le nœud doit impérativement avoir été préparé en suivant la procédure de [Préparation système des nœuds K3s](../preparation-noeuds-k3s) (IP statique VLAN 30, résolution DNS, désactivation du swap et configuration noyau).
:::

## 2. Création de la configuration K3s

### 2.1. Créer le répertoire de configuration

Préparer le dossier de configuration K3s sur le nœud :

```bash title="Création du répertoire /etc/rancher/k3s"
sudo mkdir -p /etc/rancher/k3s
```

- `mkdir -p` : crée le répertoire cible ainsi que les répertoires parents manquants sans erreur s'ils existent déjà.

### 2.2. Rédiger le fichier `/etc/rancher/k3s/config.yaml`

Configurer le nœud pour qu'il rejoigne le cluster existant via l'endpoint VIP, sans directive `cluster-init` :

```bash title="Création du fichier de configuration de k3s"
sudoedit /etc/rancher/k3s/config.yaml
```

- `sudoedit` : ouvre le fichier dans l'éditeur par défaut de manière sécurisée avec les privilèges administrateur.

```yaml title="/etc/rancher/k3s/config.yaml" {1-2, 4-5}
server: "https://k3s.prd.vip.infra.loutik.fr:6443"
token: "<SECRET_CLUSTER_TOKEN>"
tls-san:
  - "k3s.prd.vip.infra.loutik.fr"
  - "10.10.30.4"
node-taint:
  - "CriticalAddonsOnly=true:NoExecute"
cluster-cidr: "10.42.0.0/16"
service-cidr: "10.43.0.0/16"
```

- `server` : pointe vers l'API Kubernetes du cluster existant via la VIP (`k3s.prd.vip.infra.loutik.fr:6443`) pour joindre le nœud au quorum **etcd**.
- `token` : doit être strictement identique au secret défini lors de l'initialisation du premier Control Plane.
- `tls-san` : garantit que le certificat TLS de l'API Server sur ce nœud inclut également le FQDN et la VIP (`10.10.30.4`).
- `node-taint` : empêche l'exécution de pods applicatifs standards sur le Control Plane.
- `cluster-cidr` / `service-cidr` : conserve des plages réseau cohérentes avec le premier Control Plane.

Restreindre les permissions du fichier pour protéger le `token` :

```bash title="Sécurisation des permissions"
sudo chmod 600 /etc/rancher/k3s/config.yaml
```

- `chmod 600` : limite la lecture et l'écriture du fichier au seul utilisateur `root`.

:::danger[Ne pas utiliser `cluster-init: true`]
N'ajoutez jamais `cluster-init: true` sur un Control Plane secondaire : le nœud créerait un cluster **etcd** indépendant au lieu de rejoindre le cluster existant.
:::

---

## 3. Installation séquentielle de K3s

### 3.1. Installer K3s

:::caution[Version et intégrité]
La version indiquée dans cette procédure doit être **strictement identique** à celle du premier Control Plane. Avant de déployer un nouveau cluster, vérifiez la dernière version stable sur les [releases officielles K3s](https://github.com/k3s-io/k3s/releases) et contrôlez son empreinte dans le fichier `sha256sum-amd64.txt` (le script `get.k3s.io` vérifie également ce hash automatiquement).
:::

Exécuter le script d'installation, attendre que le nœud passe `Ready` :

```bash title="Installation de K3s en mode server"
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION="v1.37.4+k3s1" sh -s - server
```

- `curl -sfL` : télécharge le script silencieusement (`-s`), échoue en cas d'erreur HTTP (`-f`) et suit les redirections (`-L`).
- `INSTALL_K3S_VERSION="..."` : fige la même version exacte que sur le premier Control Plane.
- `sh -s - server` : exécute le script en mode Control Plane (`server`) en lisant automatiquement `/etc/rancher/k3s/config.yaml`.

:::tip[Installation un nœud à la fois]
Ne lancez pas l'installation sur plusieurs noeud simultanément. Une jonction séquentielle évite les conflits d'adhésion au quorum **etcd** lors de la synchronisation initiale.
:::

---

## 4. Validation du quorum

### 4.1. Vérifier les nœuds et les rôles du cluster

Depuis l'un des Control Planes, contrôler que les nœuds apparaissent avec le statut `Ready` et les rôles `control-plane,etcd,master` :

```bash title="Vérification des Control Planes et du quorum"
sudo k3s kubectl get nodes -o wide
```

- `k3s kubectl get nodes` : affiche la liste des nœuds enregistrés dans le cluster, leur statut (`Ready`) et leurs rôles.
- `-o wide` : ajoute des colonnes détaillées (adresse IP interne, version du noyau, runtime de conteneur).

### 4.2. Vérifier l'état du service sur chaque nœud

Confirmer le bon fonctionnement du démon `k3s` :

```bash title="Contrôle du service systemd"
sudo systemctl is-active k3s
```

- `systemctl is-active k3s` : retourne `active` si le service fonctionne nominalement.
