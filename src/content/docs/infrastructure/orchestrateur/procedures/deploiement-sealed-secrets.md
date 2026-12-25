---
title: "Déploiement de Sealed Secrets (kubeseal)"
description: "Procédure d'installation de Sealed Secrets sur Kubernetes, gestion des clés de chiffrement et sauvegarde."
---

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

:::note[Informations]
- **Auteur :** Louis MEDO
- **Date :** 25/12/2026
- **Domaine :** Kubernetes
:::

---

## 1. Contexte

**Bitnami Sealed Secrets** permet de chiffrer des objets `Secret` Kubernetes en ressources `SealedSecret` grâce à une cryptographie asymétrique. Ces fichiers chiffrés peuvent être stockés en toute sécurité dans un dépôt Git.

Le fonctionnement repose sur deux composants :
- **Le contrôleur (`sealed-secrets-controller`)** : déployé dans le namespace `kube-system`, il détient la clé privée et déchiffre les `SealedSecret` en `Secret` standards à la volée.
- **L'outil CLI (`kubeseal`)** : utilisé sur le poste d'administration pour chiffrer les secrets localement à l'aide de la clé publique du contrôleur.

## 2. Prérequis

Avant de commencer, vérifier la disponibilité des outils suivants sur le poste d'administration :

| Outil | Rôle | Vérification |
| :--- | :--- | :--- |
| `kubectl` | Interaction avec l'API Kubernetes | `kubectl cluster-info` |
| `helm` | Déploiement du chart du contrôleur | `helm version` |
| `kubeseal` | Chiffrement des secrets côté client | `kubeseal --version` |

Procédure pour configurer votre poste administrateur : [Configuration du poste administrateur Kubernetes](../../runbooks/configuration-poste-administrateur-kubernetes)

## 3. Récupération d'une paire de clés existante

Cette étape permet d'exporter la paire de clés active d'un cluster existant (en vue d'une sauvegarde PRA ou d'une migration vers un nouveau cluster).

### 3.1. Exporter la clé active du cluster source

Récupérer le secret Kubernetes contenant la clé privée et le certificat public utilisés par le contrôleur.

```bash title="Export de la clé de chiffrement"
kubectl get secret -n kube-system \
  -l sealedsecrets.bitnami.com/sealed-secrets-key=active \
  -o yaml > master.key
```

- `-n kube-system` : cible le namespace où s'exécute le contrôleur Sealed Secrets.
- `-l sealedsecrets.bitnami.com/sealed-secrets-key=active` : filtre uniquement sur le secret contenant la clé de chiffrement active.
- `-o yaml > master.key` : exporte la ressource au format YAML dans le fichier local `master.key`.

:::danger[Fichier hautement sensible]
Le fichier `master.key` contient la **clé privée** permettant de déchiffrer l'ensemble des secrets du cluster. Ne jamais le versionner sur Git. Le stocker immédiatement dans un coffre-fort sécurisé (ex. : Bitwarden, Ansible Vault) puis supprimer la copie locale après usage.
:::

## 4. Déploiement du contrôleur sur le cluster

### 4.1. (Optionnel) Injecter une paire de clés existante

Si vous souhaitez réutiliser la clé d'un autre cluster (exportée à l'étape 3), appliquez-la **avant** d'installer le contrôleur. Si vous voulez générer une nouvelle clé, passez directement à l'étape **4.2**.

```bash title="Restauration de la clé sur le cluster cible"
kubectl apply -f master.key
```

- `apply -f master.key` : crée le `Secret` contenant la paire de clés dans le namespace `kube-system`.

:::caution[Ordre d'exécution]
Si le contrôleur est déjà installé lors de l'injection de `master.key`, il faut le redémarrer pour qu'il prenne en compte la clé importée : `kubectl rollout restart deployment/sealed-secrets-controller -n kube-system`.
:::

### 4.2. Installer le contrôleur (via Helm)

Déployer le contrôleur dans le namespace `kube-system`.

- **Si une clé a été injectée à l'étape 4.1** : le contrôleur la détecte et l'utilise automatiquement.
- **Si aucune clé n'est présente** : le contrôleur génère automatiquement une nouvelle paire de clés RSA 4096 bits au premier démarrage.

```bash title="Installation du contrôleur avec Helm"
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm install sealed-secrets bitnami/sealed-secrets \
  -n kube-system \
  --set-string fullnameOverride=sealed-secrets-controller
```

- `helm repo add / update` : enregistre le dépôt Helm officiel et met à jour l'index des charts.
- `helm install sealed-secrets ...` : déploie la release nommée `sealed-secrets`.
- `--set-string fullnameOverride=sealed-secrets-controller` : fixe le nom du déploiement et du service pour correspondre au nom par défaut attendu par la CLI `kubeseal`.

### 4.3. Vérification du déploiement

Contrôler que le pod du contrôleur est en état `Running` et qu'une clé active est bien présente.

```bash title="Validation du contrôleur et de la clé"
kubectl get pods -n kube-system -l app.kubernetes.io/name=sealed-secrets
kubectl get secrets -n kube-system -l sealedsecrets.bitnami.com/sealed-secrets-key=active
```

- `get pods ...` : vérifie la disponibilité du contrôleur.
- `get secrets ...` : confirme que la paire de clés active est bien chargée dans le cluster.

:::tip[Sauvegarde immédiate]
Dans le cas d'une nouvelle installation, exécuter immédiatement la procédure de la section **3.1** afin de sauvegarder la nouvelle clé générée.
:::

## 5. Chiffrement et déploiement d'un secret

### 5.1. Récupérer le certificat public

Télécharger la clé publique du contrôleur pour pouvoir chiffrer des secrets hors ligne.

```bash title="Récupération du certificat public"
kubeseal --fetch-cert \
  --controller-name=sealed-secrets-controller \
  --controller-namespace=kube-system > pub-sealed-secrets.pem
```

- `--fetch-cert` : récupère uniquement le certificat public (sans risque de sécurité, peut être partagé).
- `--controller-name` / `--controller-namespace` : indique l'emplacement du contrôleur sur le cluster.

### 5.2. Générer un SealedSecret

Créer un manifeste de secret standard en mode simulation (`dry-run`) et le rediriger directement dans `kubeseal`.

```bash title="Chiffrement d'un secret"
kubectl create secret generic mon-secret \
  --namespace default \
  --from-literal=PASSWORD='MotDePasseSecurise' \
  --dry-run=client -o yaml | \
kubeseal --cert pub-sealed-secrets.pem --format yaml > sealed-mon-secret.yaml
```

- `--dry-run=client -o yaml` : génère le YAML du secret localement sans l'envoyer au cluster.
- `--cert pub-sealed-secrets.pem` : chiffre le secret hors ligne à l'aide du certificat public téléchargé.
- `--format yaml` : produit le fichier `SealedSecret` final prêt à être versionné dans Git.

### 5.3. Appliquer et vérifier le déchiffrement

Déployer le `SealedSecret` et vérifier que le contrôleur a généré le `Secret` Kubernetes correspondant.

```bash title="Application et contrôle"
kubectl apply -f sealed-mon-secret.yaml
kubectl get secret mon-secret -n default
```

- `kubectl apply` : envoie la ressource chiffrée au cluster.
- `kubectl get secret` : confirme que le contrôleur a correctement déchiffré et créé le secret natif dans le namespace cible.
