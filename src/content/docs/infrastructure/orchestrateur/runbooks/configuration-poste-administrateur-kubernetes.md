---
title: "Configuration du poste administrateur (kubectl et Helm)"
description: "Installation locale de kubectl et Helm via APT, récupération du kubeconfig K3s et commandes essentielles d'exploitation."
---

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

:::note[Informations]
- **Auteur :** Louis MEDO
- **Date :** 25/12/2026
- **Domaine :** Infrastructure / Kubernetes (K3s)
:::

---

## 1. Contexte

Cette procédure permet de configurer un poste d'administration Linux (Debian/Ubuntu ou WSL) afin de piloter le cluster K3s à distance sans ouvrir de session SSH sur les Control Planes. Les clients **`kubectl`** et **`helm`** sont installés via leurs dépôts APT officiels afin de simplifier et centraliser les mises à jour de sécurité.

:::note[Accès en production via Teleport]
La récupération directe du `kubeconfig` décrite ci-dessous concerne l'amorçage initial du cluster. Une fois le cluster Kubernetes pleinement déployé sur l'infrastructure, les accès d'administration s'effectuent via le bastion **Teleport** : [https://bastion.infra.loutik.fr](https://bastion.infra.loutik.fr).
:::

---

## 2. Installation des outils locaux (via APT)

### 2.1. Installer `kubectl`

Ajouter le dépôt APT officiel de Kubernetes ([documentation officielle](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/)) afin de bénéficier des mises à jour via `apt`.

Installer les prérequis système nécessaires à la gestion des dépôts HTTPS et des clés GPG :

```bash title="Installation des dépendances APT"
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gnupg
```

- `apt-transport-https` / `ca-certificates` : permettent à APT de télécharger des paquets via HTTPS en vérifiant les certificats TLS.
- `curl` / `gnupg` : utilisés pour récupérer et convertir la clé publique de signature du dépôt.

Télécharger la clé publique de signature Kubernetes et l'enregistrer dans `/etc/apt/keyrings/` :

```bash title="Ajout de la clé GPG Kubernetes"
sudo mkdir -p -m 755 /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.38/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
sudo chmod 644 /etc/apt/keyrings/kubernetes-apt-keyring.gpg
```

- `gpg --dearmor -o ...` : convertit la clé GPG du format ASCII vers le format binaire attendu par APT.
- `chmod 644` : autorise les processus APT non privilégiés à lire la clé publique.

Déclarer le dépôt APT Kubernetes puis installer `kubectl` :

```bash title="Ajout du dépôt et installation de kubectl"
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.38/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo chmod 644 /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
sudo apt-get install -y kubectl
```

- `signed-by=...` : restreint la confiance de cette clé GPG uniquement au dépôt Kubernetes.
- `tee /etc/apt/sources.list.d/kubernetes.list` : écrit la source du dépôt dans un fichier dédié.

:::caution[Montée de version mineure]
Pour passer `kubectl` à une version mineure supérieure (ex: `v1.38` vers `v1.39`), il faudra mettre à jour le numéro de version dans `/etc/apt/sources.list.d/kubernetes.list` avant d'exécuter `apt-get update && apt-get upgrade`.
:::

Vérifier l'installation :

```bash title="Vérification de la version client"
kubectl version --client
```

- `--client` : affiche uniquement la version locale de `kubectl` sans tenter de contacter un cluster.

### 2.2. Installer `helm`

Installer le gestionnaire de charts **Helm** via le dépôt APT Debian officiel ([documentation officielle](https://helm.sh/docs/intro/install/)) en vérifiant l'empreinte de la clé GPG :

```bash title="Installation de Helm via le dépôt APT (DEB822)"
HELM_BUILDKITE_APT_KEY_ID="DDF78C3E6EBB2D2CC223C95C62BA89D07698DBC6"

sudo apt-get install curl gpg --yes

curl -fsSL https://packages.buildkite.com/helm-linux/helm-debian/gpgkey > "${TMPDIR:-/tmp}/helm.asc"

# Ensure that the key ID matches to prevent a repository compromise from establishing an attacker controlled key
if [ "$(gpg --import --import-options=show-only --with-colons "${TMPDIR:-/tmp}/helm.asc" \
        | awk -F: '$1 == "fpr" {print $10}' | head -n 1)" != "${HELM_BUILDKITE_APT_KEY_ID}" ]; then
    echo "ERROR: Unexpected Helm APT key ID: potential key compromise"
    exit 1
fi

# Remove configuration left by earlier versions of these instructions
sudo rm -f /etc/apt/sources.list.d/helm-stable-debian.list /usr/share/keyrings/helm.gpg

sudo install -m 0644 -Dt /etc/apt/keyrings/ "${TMPDIR:-/tmp}/helm.asc"

sudo tee /etc/apt/sources.list.d/helm-stable-debian.sources > /dev/null <<EOF
Types: deb
URIs: https://packages.buildkite.com/helm-linux/helm-debian/any/
Suites: any
Components: main
Signed-By: /etc/apt/keyrings/helm.asc
EOF

sudo apt-get update
sudo apt-get install helm
```

- `gpg --import --import-options=show-only --with-colons` : inspecte l'empreinte (*fingerprint*) de la clé téléchargée sans l'importer dans le trousseau local afin de la comparer à `HELM_BUILDKITE_APT_KEY_ID`.
- `sudo rm -f ...` : nettoie d'éventuelles anciennes configurations de dépôt Helm.
- `sudo install -m 0644 -Dt /etc/apt/keyrings/` : copie la clé validée dans `/etc/apt/keyrings/` avec les permissions `644`.
- `/etc/apt/sources.list.d/helm-stable-debian.sources` : déclare le dépôt au format moderne **DEB822** lié à sa clé dédiée (`Signed-By`).

Vérifier l'installation :

```bash title="Vérification de Helm"
helm version
```

- `helm version` : confirme que le binaire est accessible dans le `PATH` et affiche sa version.

---

## 3. Récupération et configuration du `kubeconfig`

### 3.1. Récupérer le fichier `k3s.yaml` depuis un Control Plane

Créer le répertoire `~/.kube` sur le poste administrateur puis copier la configuration générée par K3s depuis l'un des Control Planes :

```bash title="Création du dossier et copie via SSH"
mkdir -p ~/.kube
ssh <user>@<IP_CONTROL_PLANE> "sudo cat /etc/rancher/k3s/k3s.yaml" >> ~/.kube/config
```

- `mkdir -p ~/.kube` : crée le répertoire par défaut lu automatiquement par `kubectl` et `helm`.
- `ssh ... "sudo cat ..."` : lit le fichier `/etc/rancher/k3s/k3s.yaml` (appartenant à `root`) sur le Control Plane et redirige son contenu vers `~/.kube/config` en local.

### 3.2. Adapter le fichier `kubeconfig`, gérer les contextes et sécuriser les droits

Par défaut, `k3s.yaml` pointe sur `https://127.0.0.1:6443` et nomme tous les éléments `default`. Ouvrir le fichier manuellement pour renseigner le FQDN de la VIP et attribuer un nom explicite au cluster et à son contexte :

```bash title="Édition manuelle du kubeconfig"
vim ~/.kube/config
```

- `vim ~/.kube/config` : ouvre le fichier de configuration Kubernetes dans l'éditeur (remplaçable par `nano`).

Adapter les champs suivants dans le fichier afin que le contexte pointe vers le bon nom de cluster :

```yaml title="~/.kube/config" {5-6, 9, 11-12}
apiVersion: v1
clusters:
- cluster:
    certificate-authority-data: <CERTIFICAT_CA>
    server: https://k3s.prd.vip.infra.loutik.fr:6443
  name: loutik-prd-k3s
contexts:
- context:
    cluster: loutik-prd-k3s
    user: default
  name: loutik-prd-k3s
current-context: loutik-prd-k3s
```

- `clusters[].name` : nom donné au cluster (ici `loutik-prd-k3s`).
- `contexts[].context.cluster` : doit correspondre **exactement** au `name` défini dans `clusters`.
- `contexts[].name` : nom du raccourci associant un `cluster` et un `user`.
- `current-context` : contexte actif utilisé par défaut par `kubectl` et `helm`.

Restreindre ensuite les permissions du fichier :

```bash title="Sécurisation des droits"
chmod 600 ~/.kube/config
```

- `chmod 600 ~/.kube/config` : limite la lecture et l'écriture à votre utilisateur uniquement (indispensable pour éviter les avertissements de sécurité de `helm` et protéger les certificats clients).

Si votre fichier `~/.kube/config` gère plusieurs clusters, utilisez les commandes suivantes pour lister et basculer d'un contexte à l'autre :

```bash title="Gestion des contextes kubectl"
kubectl config get-contexts
kubectl config use-context loutik-prd-k3s
kubectl config current-context
```

- `kubectl config get-contexts` : liste tous les contextes disponibles dans `~/.kube/config` (le contexte actif est marqué par `*`).
- `kubectl config use-context <nom>` : bascule le `current-context` sur le contexte spécifié (ne pas confondre avec `set-context`, qui modifie un contexte sans l'activer).
- `kubectl config current-context` : affiche uniquement le nom du contexte actuellement actif.

:::danger[Fichier critique]
Le fichier `~/.kube/config` contient le certificat client **cluster-admin**. Ne le partagez jamais et ne le versionnez jamais dans un dépôt Git.
:::

### 3.3. Valider la connexion au cluster

Tester la communication avec l'API Kubernetes depuis le poste local :

```bash title="Validation de l'accès distant"
kubectl cluster-info
kubectl get nodes -o wide
```

- `kubectl cluster-info` : affiche l'URL du Control Plane joint (`https://k3s.prd.vip.infra.loutik.fr:6443`) et des services cœur (CoreDNS, Metrics-server).
- `kubectl get nodes -o wide` : confirme la visibilité de tous les nœuds (Control Planes et Workers) depuis le poste administrateur.

---

## 4. Commandes pratiques au quotidien

### 4.1. Exploitation et diagnostic avec `kubectl`

| Commande | Utilité |
| :--- | :--- |
| `kubectl get pods -A` | Liste tous les pods de tous les namespaces (`-A` = `--all-namespaces`). |
| `kubectl get all -n <ns>` | Affiche pods, services, deployments et replicasets d'un namespace précis. |
| `kubectl describe pod <pod> -n <ns>` | Affiche les événements détaillés d'un pod (indispensable pour déboguer un `CrashLoopBackOff` ou `Pending`). |
| `kubectl logs -f <pod> -n <ns>` | Suit les logs d'un pod en temps réel (`-f` = *follow*). Ajouter `--previous` pour voir les logs avant un crash. |
| `kubectl exec -it <pod> -n <ns> -- /bin/sh` | Ouvre un shell interactif (`-it`) à l'intérieur d'un conteneur en cours d'exécution. |
| `kubectl top nodes` / `kubectl top pods -A` | Affiche la consommation CPU et RAM en temps réel (via Metrics Server inclus dans K3s). |
| `kubectl apply -f <fichier.yaml>` | Applique ou met à jour de manière déclarative une ressource Kubernetes depuis un manifeste YAML. |

:::tip[Confort d'utilisation (Alias et autocomplétion)]
Ajoutez ces deux lignes dans votre `~/.bashrc` (ou `~/.zshrc`) pour gagner du temps :
```bash
alias k=kubectl
source <(kubectl completion bash)
```
:::

### 4.2. Gestion des applications avec `helm`

| Commande | Utilité |
| :--- | :--- |
| `helm repo add <nom> <url>` | Enregistre un dépôt de charts Helm distant. |
| `helm repo update` | Met à jour l'index local des dépôts configurés (équivalent d'un `apt update`). |
| `helm upgrade --install <release> <chart> -n <ns> --create-namespace -f values.yaml` | Installe une application si elle n'existe pas, ou la met à jour de façon idempotente avec votre fichier `values.yaml`. |
| `helm list -A` | Liste toutes les releases Helm déployées sur l'ensemble du cluster avec leur version et statut. |
| `helm history <release> -n <ns>` | Affiche l'historique des révisions déployées pour une release. |
| `helm rollback <release> <revision> -n <ns>` | Revient immédiatement à une révision précédente en cas d'échec après une mise à jour. |
| `helm uninstall <release> -n <ns>` | Supprime proprement toutes les ressources Kubernetes liées à une release. |
