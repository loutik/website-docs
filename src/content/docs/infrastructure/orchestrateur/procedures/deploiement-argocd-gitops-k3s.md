---
title: "Déploiement d'ArgoCD sur k3s"
description: "Déploiement manuel d'ArgoCD via Helm avec OIDC Authentik, RBAC, Traefik et amorçage App of Apps."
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

ArgoCD est le contrôleur GitOps chargé de synchroniser de manière déclarative l'état du cluster K3s depuis un dépôt Git privé central.

Dans l'infrastructure, il s'intègre avec les composants suivants :
- **Traefik (Ingress Controller) :** Gère la terminaison TLS (`offloading`) et redirige le trafic HTTPS vers le serveur ArgoCD en mode non sécurisé interne (`server.insecure: "true"`).
- **Authentik (SSO) :** Assure l'authentification des utilisateurs via le protocole OIDC (`openid`, `profile`, `email`, `groups`) couplé aux règles RBAC d'ArgoCD.
- **Pattern App of Apps :** Une application racine (`loutik-infrastructure`) pointe vers le dossier `bootstrap` du dépôt GitOps afin de déployer automatiquement l'ensemble des autres applications du cluster.

:::tip[Prérequis]
Cette procédure s'exécute intégralement depuis votre **poste administrateur**. Avant de commencer, assurez-vous de disposer :
- De `kubectl` et `helm` installés et connectés au cluster K3s (si ce n'est pas encore le cas, suivez la procédure [Configuration du poste administrateur Kubernetes](../../runbooks/configuration-poste-administrateur-kubernetes)).
- Du hash **bcrypt** du mot de passe administrateur ArgoCD (générable via `htpasswd -nbBC 10 "" "<mot_de_passe>" | tr -d ':\n'`).
- Des identifiants OIDC créés dans Authentik (`Issuer URL`, `Client ID`, `Client Secret`).
- D'un **token d'accès (PAT)** en lecture seule pour le dépôt GitOps privé.
:::

## 2. Préparation du dépôt Helm

### 2.1. Vérifier l'accès au cluster et ajouter le dépôt Argo

Vérifiez que votre poste administrateur communique bien avec le cluster K3s, puis ajoutez le dépôt Helm officiel du projet Argo.

```bash title="Shell (poste administrateur)"
kubectl get nodes
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
```

- `kubectl get nodes` : Confirme que le contexte Kubernetes actif pointe bien vers votre cluster K3s.
- `helm repo add argo ...` : Enregistre le dépôt officiel contenant le chart `argo-cd` sous l'alias `argo`.
- `helm repo update` : Met à jour l'index local des charts disponibles.

## 3. Configuration et déploiement d'ArgoCD

### 3.1. Préparer le fichier `argocd-values.yaml`

Créez le fichier de valeurs Helm contenant la configuration publique (domaine, Ingress Traefik, OIDC Authentik et RBAC). Aucun secret ne doit figurer dans ce fichier.

```bash title="Création du fichier agrocd-values.yaml"
vim argocd-values.yaml
```

```yaml title="argocd-values.yaml"
global:
  domain: "<votre-domaine-argocd>"

configs:
  params:
    server.insecure: "true" # Offloading du TLS vers Traefik
  cm:
    url: "https://<votre-domaine-argocd>"
    oidc.config: |
      name: Authentik
      issuer: <url-issuer-authentik>
      clientID: <client-id-authentik>
      clientSecret: $oidc.authentik.clientSecret
      requestedScopes: ["openid", "profile", "email", "groups"]
  rbac:
    policy.default: ""
    policy.csv: |
      g, <groupe-admin-authentik>, role:admin

server:
  ingress:
    enabled: true
    annotations:
      ingress.kubernetes.io/force-ssl-redirect: "true"
      traefik.ingress.kubernetes.io/router.tls: "true"
    hosts:
      - "<votre-domaine-argocd>"
```

- `server.insecure: "true"` : Désactive le chiffrement TLS interne d'ArgoCD pour éviter une boucle de redirection, Traefik assurant déjà la terminaison HTTPS.
- `clientSecret: $oidc.authentik.clientSecret` : Référence la clé qui sera injectée dans le Secret Kubernetes `argocd-secret` via le fichier temporaire de secrets.
- `policy.default: ""` : Refuse tout accès par défaut aux utilisateurs authentifiés qui n'appartiennent à aucun groupe explicitement autorisé dans `policy.csv`.

### 3.2. Préparer le fichier temporaire `argocd-secrets.yaml`

Créez un fichier séparé pour stocker les secrets le temps du déploiement. Utiliser un fichier YAML évite les erreurs d'échappement des caractères spéciaux (comme les `$` du hash bcrypt) dans le terminal.

```bash title="Création du fichier argocd-secrets.yaml"
vim argocd-secrets.yaml
```

```yaml title="argocd-secrets.yaml"
configs:
  secret:
    argocdServerAdminPassword: '<hash-bcrypt-admin>'
    extra:
      oidc.authentik.clientSecret: '<client-secret-authentik>'
```

- `argocdServerAdminPassword` : Hash bcrypt du mot de passe administrateur local (utilisez des apostrophes simples `'...'` pour éviter toute interprétation des caractères `$`).
- `extra.oidc.authentik.clientSecret` : Secret client fourni par Authentik, automatiquement lu par la variable `$oidc.authentik.clientSecret` dans `argocd-values.yaml`.

:::caution[Sécurité des secrets]
Ne versionnez jamais `argocd-secrets.yaml` dans Git. Ce fichier doit être supprimé immédiatement après le déploiement Helm.
:::

### 3.3. Déployer ArgoCD via Helm

Lancez le déploiement en combinant les deux fichiers de valeurs, puis supprimez immédiatement le fichier contenant les secrets.

[Dernière version du chart ArgoCD](https://github.com/argoproj/argo-helm/releases)

```bash title="Shell (poste administrateur)"
helm upgrade --install argocd argo/argo-cd \
  --namespace argocd \
  --create-namespace \
  --version "<version-du-chart>" \
  -f argocd-values.yaml \
  -f argocd-secrets.yaml

rm -f argocd-secrets.yaml
```

- `helm upgrade --install` : Installe la release `argocd` si elle n'existe pas, ou la met à jour de manière idempotente.
- `--namespace argocd --create-namespace` : Déploie ArgoCD dans le namespace `argocd` en le créant automatiquement.
- `--version` : Fige la version exacte du chart Helm pour garantir la reproductibilité (Ex. `10.20.14`).
- `-f` : Fusionne `argocd-values.yaml` et `argocd-secrets.yaml` lors du déploiement.
- `rm -f argocd-secrets.yaml` : Supprime le fichier sensible du poste administrateur dès que Helm a injecté les secrets dans le cluster.

### 3.4. Vérifier l'état des pods ArgoCD

Attendez que l'ensemble des composants ArgoCD soient prêts (`Running` et `READY`).

```bash title="Shell (poste administrateur)"
kubectl get pods -n argocd -w
```

- `-n argocd` : Filtre les ressources sur le namespace `argocd`.
- `-w` : Observe les changements d'état en temps réel (quittez avec `Ctrl+C` une fois tous les pods prêts).

## 4. Connexion au dépôt GitOps privé

### 4.1. Créer le Secret d'authentification du dépôt

Pour permettre à ArgoCD de cloner votre dépôt privé, créez un fichier temporaire décrivant le Secret Kubernetes muni du label officiel `argocd.argoproj.io/secret-type: repository`.

```bash title="Création du fichier argocd-repo-secret.yaml"
vim argocd-repo-secret.yaml
```

```yaml title="argocd-repo-secret.yaml"
apiVersion: v1
kind: Secret
metadata:
  name: loutik-gitops-repo
  namespace: argocd
  labels:
    argocd.argoproj.io/secret-type: repository
stringData:
  type: git
  url: "<url-depot-gitops>"
  username: "<utilisateur-git-ou-oauth2>"
  password: "<votre-token-acces-git>"
```

- `argocd.argoproj.io/secret-type: repository` : Label indispensable pour qu'ArgoCD détecte automatiquement ce Secret comme un dépôt Git configuré.
- `stringData` : Permet de renseigner les valeurs en clair dans le manifeste ; Kubernetes les encode automatiquement en Base64 lors de l'application.
- `url` : Doit correspondre exactement à l'URL qui sera utilisée dans le manifeste `argocd-app-of-apps.yaml`.

### 4.2. Appliquer et nettoyer le Secret

Appliquez le Secret dans le cluster puis supprimez le fichier local contenant le token.

```bash title="Shell (poste administrateur)"
kubectl apply -f argocd-repo-secret.yaml
rm -f argocd-repo-secret.yaml
```

- `kubectl apply -f` : Crée le Secret dans le namespace `argocd`.
- `rm -f argocd-repo-secret.yaml` : Supprime le fichier local contenant le token Git en clair.

## 5. Amorçage du pattern App of Apps

:::caution[Prérequis Sealed Secrets]
Avant d'appliquer le manifeste `argocd-app-of-apps.yaml`, assurez-vous que le contrôleur **Sealed Secrets** est bien déployé et configuré avec la bonne clé privée sur le cluster afin de pouvoir déchiffrer les `SealedSecret` du dépôt git.

Consultez la procédure [Déploiement de Sealed Secrets (kubeseal)](../deploiement-sealed-secrets) si ce n'est pas encore fait.
:::

### 5.1. Créer le manifeste `argocd-app-of-apps.yaml`

Créez le manifeste de l'application racine chargée de surveiller le dossier `bootstrap` de votre dépôt GitOps.

```bash title="Création du fichier argocd-app-of-apps.yaml"
vim argocd-app-of-apps.yaml
```

```yaml title="argocd-app-of-apps.yaml"
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: loutik-infrastructure
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: default
  source:
    repoURL: "<url-depot-gitops>"
    targetRevision: HEAD
    path: bootstrap
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

- `finalizers` : Garantit la suppression en cascade des ressources déployées si l'application racine est supprimée.
- `path: bootstrap` : Dossier du dépôt Git contenant les manifestes des autres applications ArgoCD.
- `prune: true` : Supprime automatiquement sur le cluster les ressources retirées du dépôt Git.
- `selfHeal: true` : Corrige automatiquement toute dérive manuelle détectée sur le cluster par rapport à l'état Git.
- `CreateNamespace=true` : Autorise ArgoCD à créer les namespaces cibles s'ils n'existent pas encore.

### 5.2. Appliquer le manifeste et vérifier la synchronisation

Appliquez le manifeste sur le cluster puis contrôlez la synchronisation de l'application racine et des applications enfants générées.

```bash title="Shell (poste administrateur)"
kubectl apply -f argocd-app-of-apps.yaml
kubectl get applications -n argocd
```

- `kubectl apply -f` : Crée l'objet `Application` `loutik-infrastructure` dans le namespace `argocd`.
- `kubectl get applications -n argocd` : Liste toutes les applications gérées par ArgoCD avec leur état (`SYNC STATUS` et `HEALTH STATUS`).

| Indicateur      | État attendu | Signification                                                        |
| :-------------- | :----------- | :------------------------------------------------------------------- |
| `SYNC STATUS`   | `Synced`     | Le cluster correspond exactement au contenu du dossier `bootstrap`.  |
| `HEALTH STATUS` | `Healthy`    | Toutes les ressources Kubernetes associées fonctionnent normalement. |
