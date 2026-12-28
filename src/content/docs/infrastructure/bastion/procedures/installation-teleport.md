---
title: "Installation de Teleport"
description: "Procédure de déploiement et de configuration du bastion Teleport avec intégration ACME Step-CA pour Loutik."
---

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

:::note[Informations]
- **Auteur :** Louis MEDO
- **Date :** 28/12/2026
- **Domaine :** Sécurité / Bastion (Debian)
:::

---

## 1. Contexte

Déploiement du service **Teleport** jouant le rôle de bastion d'infrastructure pour l'environnement **Loutik**. Ce composant centralise, sécurise et audite les accès privilégiés aux ressources (serveurs SSH, bases de données PostgreSQL, cluster Kubernetes). Il est intégré à l'infrastructure PKI interne (**Step-CA**) afin d'automatiser le provisionnement et le renouvellement de ses certificats TLS via le protocole **ACME**, garantissant un chiffrement de bout en bout sans intervention manuelle.

## 2. Préparation du système

### 2.1. Mise à jour des dépôts et des paquets

Assurez-vous que le système Debian dispose des derniers correctifs de sécurité avant d'installer un composant critique tel qu'un bastion.

```bash title="Shell (Bastion)"
sudo apt update && sudo apt upgrade -y
```

- `update` : Met à jour la liste des paquets disponibles et leurs versions.
- `upgrade -y` : Installe les nouvelles versions des paquets sans demander de confirmation.

## 3. Installation du binaire Teleport

### 3.1. Téléchargement et exécution du script d'installation

L'utilisation du script officiel garantit l'ajout des dépôts officiels et le déploiement d'une version spécifique afin d'éviter toute dérive de configuration.

:::caution[Vérification de la version]
Avant de lancer l'installation, vérifiez impérativement la dernière version stable disponible sur les releases officielles GitHub : [https://github.com/gravitational/teleport/releases](https://github.com/gravitational/teleport/releases), puis adaptez le numéro de version dans la commande ci-dessous.
:::

```bash title="Shell (Bastion)"
curl https://cdn.teleport.dev/install.sh | bash -s "18.11.10" "oss"
```

- `https://cdn.teleport.dev/install.sh` : URL du script de provisionnement officiel de Teleport.
- `"18.11.10"` : Version exacte de Teleport à installer (à mettre à jour selon la dernière release vérifiée).
- `"oss"` : Édition Open Source (Community).

### 3.2. Vérification de l'installation

Contrôler le bon déploiement du binaire et sa version installée.

```bash title="Shell (Bastion)"
teleport version
```

- `version` : Affiche la version actuelle, le commit Git et la version de Go utilisée lors de la compilation.

:::tip[Résultat attendu]
La sortie de la commande doit ressembler à : `Teleport v18.11.10 git:v18.11.10-0-g3e50964c go1.26.10`
:::

## 4. Configuration automatisée de Teleport

### 4.1. Génération du fichier de configuration principal

Créer ou éditer le fichier `/etc/teleport.yaml`. Les certificats HTTPS statiques sont remplacés par une configuration **ACME** afin de s'interfacer automatiquement avec l'autorité de certification interne **Step-CA**.

```bash title="Édition de la configuration"
sudoedit /etc/teleport.yaml
```

```yaml title="/etc/teleport.yaml" {4,20,21-23}
version: v3
teleport:
  nodename: bastion.infra.loutik.fr
  data_dir: /var/lib/teleport
  join_params:
    token_name: ""
    method: token
  log:
    output: stderr
    severity: INFO
    format:
      output: text
  ca_pin: ""
  diag_addr: ""
auth_service:
  enabled: "yes"
  listen_addr: 0.0.0.0:3025
  proxy_listener_mode: multiplex
ssh_service:
  enabled: "no"
proxy_service:
  enabled: "yes"
  web_listen_addr: 0.0.0.0:443
  public_addr: ['bastion.infra.loutik.fr:443']
  acme:
    enabled: "yes"
    uri: "https://ca.infra.loutik.fr/acme/acme/directory"
```

- `nodename` : Nom FQDN du nœud Teleport dans l'infrastructure Loutik.
- `public_addr` : Adresse publique (FQDN et port) utilisée par les utilisateurs et les agents pour joindre le Proxy Teleport.
- `uri` : Point de terminaison du répertoire ACME du serveur **Step-CA** interne pour la délivrance automatique des certificats TLS.

## 5. Initialisation et post-configuration

### 5.1. Démarrage et activation du service Teleport

Configurer Systemd pour exécuter et maintenir le daemon Teleport en fonctionnement.

```bash title="Shell (Bastion)"
sudo systemctl enable --now teleport
```

- `enable` : Configure le service pour démarrer automatiquement au boot du système.
- `--now` : Démarre le service immédiatement.

### 5.2. Création de l'utilisateur d'administration par défaut

Instancier le premier compte local sur le cluster Teleport avec les droits d'administration requis.

```bash title="Shell (Bastion)"
sudo tctl users add laxative --roles=editor,access --logins=laxative
```

- `users add laxative` : Demande à l'utilitaire d'administration `tctl` de créer un nouvel utilisateur nommé `laxative`.
- `--roles=editor,access` : Assigne les rôles internes Teleport pour la gestion de la configuration (`editor`) et la connexion aux ressources (`access`).
- `--logins=laxative` : Définit le compte système cible (login SSH) autorisé lors des connexions via le bastion.

### 5.3. Accéder à la page de connexion

Ouvrir le lien d'invitation généré par la commande précédente dans un navigateur web afin de finaliser l'initialisation du compte.

1. **Configuration du mot de passe :** Définir et confirmer le mot de passe du compte `laxative`, puis cliquer sur **Next**.

![Configuration du mot de passe (Set a Password) pour l'utilisateur](./assets/installation-teleport/01-set-password-teleport.png)
*Étape 1/2 — Configuration du mot de passe (Set a Password) pour l'utilisateur `laxative`.*

2. **Configuration de la MFA :** Scanner le QR Code avec une application d'authentification (Proton Authenticator, Google Authenticator, etc.), saisir le code généré, puis cliquer sur **Submit**.

![Configuration du mot de passe (Set a Password) pour l'utilisateur](./assets/installation-teleport/02-set-opt-teleport.png)
*Étape 1/2 — Configuration de l'authentification multifacteur (Set up Multi-Factor Authentication) avec QR Code masqué.*
