---
title: "Initialisation du premier Control Plane K3s"
description: "Déploiement et validation du premier nœud Control Plane d'un cluster K3s haute disponibilité avec etcd intégré."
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

Cette procédure couvre l'amorçage (*bootstrap*) du premier nœud Control Plane d'un cluster K3s en haute disponibilité (HA). Ce nœud initialise la base de données distribuée **etcd** embarquée et expose l'API Kubernetes sur le port `6443`. La configuration est déclarée en amont dans `/etc/rancher/k3s/config.yaml` afin de garantir la reproductibilité, la sécurisation des certificats TLS (SAN) et l'isolation des charges de travail applicatives hors des Control Planes.

---

:::caution[Prérequis obligatoire]
Avant de suivre cette procédure, le nœud doit impérativement avoir été préparé en suivant la procédure de [Préparation système des nœuds K3s](../preparation-noeuds-k3s) (IP statique VLAN 30, résolution DNS, désactivation du swap et configuration noyau).
:::

## 2. Création de la configuration K3s

### 2.1. Créer le répertoire de configuration

Préparer l'arborescence attendue par l'installateur K3s sur le premier Control Plane :

```bash title="Création du répertoire /etc/rancher/k3s"
sudo mkdir -p /etc/rancher/k3s
```

- `mkdir -p` : crée le répertoire cible ainsi que tous les répertoires parents manquants sans renvoyer d'erreur s'ils existent déjà.

### 2.2. Rédiger le fichier `/etc/rancher/k3s/config.yaml`

Déclarer les paramètres d'initialisation du cluster, les plages réseau internes et les noms alternatifs TLS (SAN) avant le lancement du binaire :

```bash title="Création du fichier de configuration de k3s"
sudoedit /etc/rancher/k3s/config.yaml
```

- `sudoedit` : ouvre le fichier dans l'éditeur par défaut de manière sécurisée avec les privilèges administrateur.

```yaml title="/etc/rancher/k3s/config.yaml" {1-2, 4-5}
cluster-init: true
token: "<SECRET_CLUSTER_TOKEN>"
tls-san:
  - "k3s.prd.vip.infra.loutik.fr"
  - "10.10.30.4"
node-taint:
  - "CriticalAddonsOnly=true:NoExecute"
cluster-cidr: "10.42.0.0/16"
service-cidr: "10.43.0.0/16"
```

- `cluster-init: true` : initialise un nouveau cluster en mode haute disponibilité avec **etcd** intégré (à n'activer **que** sur le premier Control Plane).
- `token` : secret partagé utilisé pour authentifier les autres Control Planes et Workers lors de leur jonction au cluster.
- `tls-san` : ajoute le FQDN (`k3s.prd.vip.infra.loutik.fr`) et l'adresse IP virtuelle (`10.10.30.4`) dans le certificat TLS de l'API Server pour éviter les erreurs de validation lors des appels via la VIP.
- `node-taint` : empêche l'ordonnancement de pods applicatifs standards sur le Control Plane ; seuls les composants critiques disposant de la tolérance adaptée y sont exécutés.
- `cluster-cidr` : plage IPv4 dédiée à l'adressage interne des pods.
- `service-cidr` : plage IPv4 dédiée aux adresses `ClusterIP` des services Kubernetes.

Restreindre les droits d'accès du fichier pour protéger le `token` :

```bash title="Sécurisation des permissions"
sudo chmod 600 /etc/rancher/k3s/config.yaml
```

- `chmod 600` : limite la lecture et l'écriture du fichier au seul utilisateur `root`.

:::danger[Protection du token]
Ne versionnez jamais le `token` en clair dans un dépôt Git. Générez une chaîne aléatoire robuste (ex: `openssl rand -hex 128`) et stockez-la dans un gestionnaire de secrets (Bitwarden / Ansible Vault).
:::

---

## 3. Installation de K3s

### 3.1. Exécuter le script officiel avec version épinglée

Lancer l'installation via le script officiel en figeant la version cible. K3s lit automatiquement `/etc/rancher/k3s/config.yaml` et génère son unité `systemd` (`k3s.service`) :

:::caution[Version]
La version indiquée dans cette procédure peut ne plus être à jour. Avant de lancer l'installation, vérifiez la dernière version stable sur les [releases officielles K3s](https://github.com/k3s-io/k3s/releases) et contrôlez son empreinte dans le fichier `sha256sum-amd64.txt` de la release (le script `get.k3s.io` vérifie également ce hash automatiquement lors du téléchargement du binaire).
:::

```bash title="Installation du premier Control Plane"
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION="v1.37.4+k3s1" sh -s - server
```

- `curl -sfL` : télécharge le script d'installation silencieusement (`-s`), échoue proprement en cas d'erreur HTTP (`-f`) et suit les redirections (`-L`).
- `INSTALL_K3S_VERSION="..."` : épingle une version précise de K3s afin d'assurer l'homogénéité entre tous les nœuds du cluster.
- `sh -s - server` : exécute le script reçu sur l'entrée standard (`-s`) en mode Control Plane (`server`).

:::tip[Vérification du service systemd]
K3s active et démarre automatiquement `k3s.service`. Vous pouvez suivre l'amorçage en temps réel avec `sudo journalctl -u k3s -f`.
:::

---

## 4. Validation de l'initialisation

### 4.1. Vérifier l'état du nœud

Confirmer que le service est actif et que le nœud est enregistré avec le statut `Ready` :

```bash title="Contrôle du service et du nœud"
sudo systemctl is-active k3s
sudo k3s kubectl get nodes -o wide
```

- `systemctl is-active k3s` : retourne `active` si le démon K3s fonctionne correctement.
- `k3s kubectl get nodes -o wide` : liste les nœuds du cluster avec leur statut (`Ready`), leurs rôles (`control-plane,etcd,master`), leur IP interne et leur version.

### 4.2. Vérifier la disponibilité de l'API sur la VIP

Tester l'accès HTTPS à l'API Kubernetes sur le port `6443` via l'endpoint VIP :

```bash title="Test de l'endpoint API Kubernetes"
curl -k https://k3s.prd.vip.infra.loutik.fr:6443/livez
```

- `curl -k` : effectue une requête HTTPS en ignorant la vérification de l'autorité de certification auto-signée du cluster (`--insecure`).
- `/livez` : sonde de vivacité (*liveness probe*) native de l'API Server Kubernetes ; la commande doit retourner `ok`.

:::caution[Disponibilité de la VIP]
Si la VIP (`k3s.prd.vip.infra.loutik.fr`) est portée par **kube-vip**, elle ne répondra qu'après le déploiement du manifeste statique `kube-vip` dans `/var/lib/rancher/k3s/server/manifests/`. Avant cela, validez l'API localement sur `https://127.0.0.1:6443/livez`.
:::

---

## 5. Harmonisation post-initialisation

### 5.1. Remplacer `cluster-init` par `server`

Une fois les autres Control Planes joints au cluster et le quorum `etcd` établi, remplacer la directive `cluster-init: true` par `server` sur ce premier nœud afin d'uniformiser la configuration sur l'ensemble du Control Plane :

```yaml title="/etc/rancher/k3s/config.yaml" del={1} ins={2}
cluster-init: true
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

- `server` : indique l'URL de l'API Kubernetes (via la VIP) à rejoindre pour les Control Planes, garantissant que tous les nœuds partagent un fichier `config.yaml` strictement identique.

:::tip[Pourquoi cette bonne pratique ?]
Une fois la base `etcd` initialisée, K3s ignore `cluster-init: true` lors des redémarrages normaux. En revanche, si ce nœud venait à être réinstallé à neuf (disque vierge) avec `cluster-init: true`, il amorcerait un **nouveau cluster isolé** au lieu de rejoindre l'existant. Basculer sur `server:` élimine ce risque.
:::
