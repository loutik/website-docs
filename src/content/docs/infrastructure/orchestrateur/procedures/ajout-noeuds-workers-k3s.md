---
title: "Ajout des nœuds Workers K3s"
description: "Configuration et jonction des nœuds Workers (k3s-agent) au cluster K3s haute disponibilité avec attribution des labels."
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

Cette procédure détaille l'ajout des nœuds **Workers** au cluster K3s. Les Control Planes étant protégés par un *taint* (`CriticalAddonsOnly=true:NoExecute`), les Workers assurent l'exécution de l'ensemble des charges de travail applicatives. Ils exécutent uniquement le service `k3s-agent` et se connectent au cluster via l'endpoint DNS de la VIP (`k3s.prd.vip.infra.loutik.fr:6443`).

---

:::caution[Prérequis obligatoire]
Avant de suivre cette procédure, le nœud doit impérativement avoir été préparé en suivant la procédure de [Préparation système des nœuds K3s](../preparation-noeuds-k3s) (IP statique VLAN 30, résolution DNS, désactivation du swap et configuration noyau).
:::

## 2. Création de la configuration K3s

Les opérations ci-dessous sont à répéter sur chaque nœud Worker à intégrer au cluster.

### 2.1. Créer le répertoire de configuration

Préparer le dossier de configuration attendu par l'agent K3s :

```bash title="Création du répertoire /etc/rancher/k3s"
sudo mkdir -p /etc/rancher/k3s
```

- `mkdir -p` : crée le répertoire cible ainsi que les répertoires parents manquants sans erreur s'ils existent déjà.

### 2.2. Rédiger le fichier `/etc/rancher/k3s/config.yaml`

Déclarer l'URL de l'API Kubernetes, le secret partagé et le label permettant d'identifier le nœud comme Worker :

```bash title="Création du fichier de configuration de k3s-agent"
sudoedit /etc/rancher/k3s/config.yaml
```

- `sudoedit` : ouvre le fichier dans l'éditeur par défaut de manière sécurisée avec les privilèges administrateur.

```yaml title="/etc/rancher/k3s/config.yaml" {1-4}
server: "https://k3s.prd.vip.infra.loutik.fr:6443"
token: "<SECRET_CLUSTER_TOKEN>"
node-label:
  - "role=worker"
```

- `server` : adresse de l'API Kubernetes (via le FQDN de la VIP) utilisée par l'agent pour s'enregistrer et communiquer avec les Control Planes.
- `token` : secret partagé identique à celui configuré sur les Control Planes pour authentifier la jonction du Worker.
- `node-label` : attribue automatiquement le label `role=worker` au nœud lors de son enregistrement, facilitant ensuite le ciblage par `nodeSelector` ou règles d'affinité.

Restreindre les permissions du fichier pour protéger le `token` :

```bash title="Sécurisation des permissions"
sudo chmod 600 /etc/rancher/k3s/config.yaml
```

- `chmod 600` : limite la lecture et l'écriture du fichier au seul utilisateur `root`.

---

## 3. Installation de l'agent K3s (`k3s-agent`)

### 3.1. Exécuter le script officiel en mode agent

:::caution[Version et intégrité]
La version installée sur les Workers doit être **strictement identique** à celle des Control Planes. Avant tout nouveau déploiement, vérifiez la dernière version stable sur les [releases officielles K3s](https://github.com/k3s-io/k3s/releases) et contrôlez son empreinte dans le fichier `sha256sum-amd64.txt` (le script `get.k3s.io` vérifie également ce hash automatiquement).
:::

Lancer l'installation de `k3s-agent` via le script officiel :

```bash title="Installation de K3s en mode agent"
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION="v1.37.4+k3s1" sh -s - agent
```

- `curl -sfL` : télécharge le script d'installation silencieusement (`-s`), échoue en cas d'erreur HTTP (`-f`) et suit les redirections (`-L`).
- `INSTALL_K3S_VERSION="..."` : fige la même version exacte que sur les Control Planes.
- `sh -s - agent` : exécute le script en mode Worker (`agent`), génère l'unité systemd `k3s-agent.service` et lit automatiquement `/etc/rancher/k3s/config.yaml`.

:::tip[Suivi des logs de l'agent]
Sur un Worker, le service systemd se nomme `k3s-agent` (et non `k3s`). Vous pouvez suivre son démarrage en temps réel avec `sudo journalctl -u k3s-agent -f`.
:::

---

## 4. Validation de l'intégration

### 4.1. Vérifier le service sur le Worker

Confirmer que le démon `k3s-agent` est bien actif sur le nœud :

```bash title="Contrôle du service systemd (sur le Worker)"
sudo systemctl is-active k3s-agent
```

- `systemctl is-active k3s-agent` : retourne `active` si l'agent K3s fonctionne correctement.

### 4.2. Vérifier l'état `Ready` et les labels

Depuis l'un des **Control Planes**, vérifier que le Worker apparaît avec le statut `Ready` et porte bien le label `role=worker` :

```bash title="Vérification des nœuds et des labels (sur un Control Plane)"
sudo k3s kubectl get nodes -l role=worker --show-labels
```

- `k3s kubectl get nodes` : affiche la liste des nœuds enregistrés dans le cluster ainsi que leur statut (`Ready`).
- `-l role=worker` : filtre l'affichage pour ne retourner que les nœuds possédant le label `role=worker`.
- `--show-labels` : affiche la colonne complète des labels appliqués à chaque nœud pour confirmer leur prise en compte.
