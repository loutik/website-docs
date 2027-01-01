---
title: "Installation de Semaphore UI et Ansible"
description: "Procédure de déploiement de Semaphore UI et Ansible sur Debian avec PostgreSQL, Authentik et SMTP."
---

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

:::note[Informations]
- **Auteur :** Louis MEDO
- **Date :** 01/01/2027
- **Domaine :** Infrastructure / Automatisation
:::

---

## 1. Contexte

**Semaphore UI** et **Ansible** assurent l'automatisation centralisée de l'infrastructure **Loutik**. Ils permettent d'exécuter les playbooks hébergés sur le dépôt Git [loutik/infrastructure-ansible](https://github.com/loutik/infrastructure-ansible) en s'appuyant sur l'inventaire dynamique **NetBox**, une base de données **PostgreSQL** centralisée, une authentification **OIDC (Authentik)** et les notifications par **e-mail (SMTP)**.

## 2. Prérequis réseau, SSO et base de données

### 2.1. Matrice des flux

Avant l'installation, créer l'alias `HOST_AUTO` correspondant à l'IP statique du serveur Semaphore et appliquer les règles suivantes sur **OPNsense** (les flux intra-VLAN OPS vers Unbound, step-ca et NetBox passent en L2) :

| Interface | Catégorie | Source | Destination | Protocole / Port | Finalité |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `OPS` | `apps` | `HOST_AUTO` | `HOST_DB_PG` | `TCP/5432` | Stockage de la base PostgreSQL de Semaphore |
| `OPS` | `admin` | `HOST_AUTO` | `NET_MGT`, `NET_PRD`, `NET_DATA`, `NET_DEV` | `TCP/22` | Exécution SSH des playbooks Ansible *(temporaire avant `tbot`)* |
| `OPS` | `egress` | `HOST_AUTO` | `!NET_RFC1918` | `TCP/80,443` | Accès GitHub, PyPI, Ansible Galaxy et dépôts APT |
| `OPS` | `egress` | `HOST_AUTO` | `HOST_INFOMANIAK_MAIL` | `TCP/587` | Envoi des notifications SMTP (STARTTLS) via Infomaniak |
| `OPS` | `socle` | `HOST_AUTO` | `HOST_SSO` | `TCP/443` | Validation OIDC / JWKS auprès d'Authentik *(si Split-DNS)* |
| `USR` | `admin` | `NET_USR` | `HOST_AUTO` | `TCP/443` | Accès administrateur à l'interface Web Semaphore |

:::caution[Enregistrement DNS]
Vérifier que l'enregistrement `A` pour `auto.infra.loutik.fr` pointe vers l'IP statique du serveur Semaphore dans **PowerDNS** avant de configurer Caddy et Authentik.
:::

### 2.2. Préparer le fournisseur OIDC dans Authentik

Dans l'interface d'administration **Authentik**, créer un groupe d'accès (ex. `inf-auto-prd-usr`), puis un **Provider OAuth2/OpenID** associé à une **Application** (`Semaphore UI`) :

| Paramètre Authentik | Valeur à configurer |
| :--- | :--- |
| **Client type** | `Confidential` |
| **Redirect URIs / Origins** | `https://auto.infra.loutik.fr/api/auth/oidc/authentik/redirect` |
| **Signing Key** | Clé de signature OIDC par défaut d'Authentik |
| **Scopes** | `openid`, `email`, `profile` |

Récupérer et conserver temporairement dans le gestionnaire de mots de passe les 3 éléments suivants :
- **`Client ID`**
- **`Client Secret`**
- **`OpenID Configuration Issuer`** (`https://sso.loutik.fr/application/o/semaphore-prd/`)

![Formulaire de création du fournisseur OAuth2/OIDC pour Semaphore dans Authentik](./assets/installation-semaphore-ansible/01-authentik-oidc-provider.png)
*Configuration du fournisseur OAuth2/OIDC et de l'URI de redirection dans Authentik.*

### 2.3. Créer la base de données PostgreSQL

Se connecter sur le serveur **PostgreSQL** et créer un rôle et une base dédiés à Semaphore.

```bash title="Shell (Serveur PostgreSQL)"
sudo -u postgres psql
```

```sql title="PostgreSQL"
CREATE USER semaphore WITH PASSWORD '<MOT_DE_PASSE_FORT>';
CREATE DATABASE semaphore OWNER semaphore;
REVOKE ALL ON DATABASE semaphore FROM PUBLIC;
\q
```

- `CREATE USER` : Crée un compte applicatif dédié (principe du moindre privilège).
- `REVOKE ALL ... FROM PUBLIC` : Empêche tout autre rôle PostgreSQL non autorisé d'accéder à la base `semaphore`.

Vérifier dans `/etc/postgresql/*/main/pg_hba.conf` qu'une règle `hostssl semaphore semaphore <IP_HOST_AUTO>/32 scram-sha-256` (ou `host` si TLS n'est pas encore actif sur PostgreSQL) est présente, puis recharger PostgreSQL (`sudo systemctl reload postgresql`).

## 3. Préparation du serveur et d'Ansible

### 3.1. Installer les prérequis système

Mettre à jour le serveur Debian et installer les outils de base ainsi que **Caddy**.

```bash title="Shell (Serveur Semaphore)"
sudo apt update && sudo apt upgrade -y
sudo apt install -y git openssh-client python3 python3-venv curl ca-certificates caddy
```

- `python3-venv` : Permet d'isoler Ansible et ses bibliothèques Python du système Debian.
- `caddy` : Assure la terminaison TLS locale avec renouvellement ACME automatique auprès de `step-ca`.

### 3.2. Créer l'environnement virtuel Ansible

Créer un utilisateur système dédié `semaphore`, puis installer Ansible et les collections exactement comme définis dans le dépôt Git ([loutik/infrastructure-ansible](https://github.com/loutik/infrastructure-ansible)).

```bash title="Shell (Serveur Semaphore)"
# Créer le compte système non interactif dédié au service Semaphore
sudo useradd --system --home-dir /var/lib/semaphore --create-home --shell /usr/sbin/nologin semaphore

# Créer un environnement virtuel Python isolé pour Ansible
sudo python3 -m venv /opt/ansible-venv

# Mettre à jour pip dans le venv
sudo /opt/ansible-venv/bin/pip install --upgrade pip

# Installer ansible-core et ses dépendances Python (pynetbox, etc.) depuis le dépôt Git
sudo /opt/ansible-venv/bin/pip install -r https://raw.githubusercontent.com/loutik/infrastructure-ansible/main/requirements.txt

# Télécharger requirements.yml localement (ansible-galaxy n'accepte pas les URLs)
curl -fsSL https://raw.githubusercontent.com/loutik/infrastructure-ansible/main/requirements.yml -o /tmp/requirements.yml

# Installer les collections Ansible dans le répertoire home de l'utilisateur semaphore
sudo -u semaphore -H /opt/ansible-venv/bin/ansible-galaxy collection install -r /tmp/requirements.yml

# Supprimer le fichier temporaire
rm -f /tmp/requirements.yml
```

- `--system --shell /usr/sbin/nologin` : Compte de service non interactif pour exécuter le démon Semaphore.
- `/opt/ansible-venv` : Environnement Python isolé contenant `ansible-core`, `pynetbox`, `pytz` et `requests`.
- `-H` (`sudo`) : Force `HOME=/var/lib/semaphore` afin que les collections s'installent dans `/var/lib/semaphore/.ansible/collections`.

## 4. Installation et configuration de Semaphore UI

### 4.1. Installer le paquet `.deb` officiel

Consulter la dernière version stable sur [github.com/semaphoreui/semaphore/releases](https://github.com/semaphoreui/semaphore/releases), puis télécharger et installer le paquet Debian Community (adapter `VERSION` sans le préfixe `v`).

```bash title="Shell (Serveur Semaphore)"
VERSION="2.20.26"
curl -fsSL "https://github.com/semaphoreui/semaphore/releases/download/v${VERSION}/semaphore_community_${VERSION}_linux_amd64.deb" \
  -o "/tmp/semaphore_community_${VERSION}_linux_amd64.deb"
sudo apt install -y "/tmp/semaphore_community_${VERSION}_linux_amd64.deb"
rm -f "/tmp/semaphore_community_${VERSION}_linux_amd64.deb"
```

Vérifier ensuite que le binaire Semaphore est bien installé :

```bash title="Shell (Serveur Semaphore)"
semaphore version
```

Résultat attendu :

```text title="Sortie attendue"
2.20.26
```

### 4.2. Générer la configuration, les clés et le serveur SMTP

Créer les répertoires nécessaires et générer les trois clés de chiffrement requises par Semaphore (`cookie_hash`, `cookie_encryption`, `access_key_encryption`).

```bash title="Shell (Serveur Semaphore)"
sudo mkdir -p /etc/semaphore /var/lib/semaphore/tmp
sudo chown -R semaphore:semaphore /etc/semaphore /var/lib/semaphore/tmp
for i in 1 2 3; do openssl rand -base64 32; done
```

Éditer `/etc/semaphore/config.json` pour configurer la base PostgreSQL, le relais **SMTP Infomaniak (STARTTLS sur le port 587)** et le fournisseur **OIDC Authentik** :

```bash title="Shell (Serveur Semaphore)"
sudoedit /etc/semaphore/config.json
```

```json title="/etc/semaphore/config.json"
{
  "postgres": {
    "host": "pg.infra.loutik.fr:5432",
    "user": "semaphore",
    "pass": "<MOT_DE_PASSE_FORT>",
    "name": "semaphore",
    "options": {
      "sslmode": "require"
    }
  },
  "dialect": "postgres",
  "interface": "127.0.0.1",
  "port": "3000",
  "tmp_path": "/var/lib/semaphore/tmp",
  "web_host": "https://auto.infra.loutik.fr",
  "cookie_hash": "<CLE_ALEATOIRE_1>",
  "cookie_encryption": "<CLE_ALEATOIRE_2>",
  "access_key_encryption": "<CLE_ALEATOIRE_3>",
  "email_alert": true,
  "email_sender": "<ADRESSE_EXPEDITEUR>",
  "email_host": "mail.infomaniak.com",
  "email_port": "587",
  "email_username": "<COMPTE_MAIL_INFOMANIAK>",
  "email_password": "<MOT_DE_PASSE_MAIL>",
  "email_secure": true,
  "email_tls": false,
  "oidc_providers": {
    "authentik": {
      "display_name": "LoutikSSO",
      "provider_url": "https://sso.loutik.fr/application/o/semaphore-prd/",
      "client_id": "<CLIENT_ID_AUTHENTIK>",
      "client_secret": "<CLIENT_SECRET_AUTHENTIK>",
      "redirect_url": "https://auto.infra.loutik.fr/api/auth/oidc/authentik/redirect",
      "scopes": ["openid", "profile", "email"]
    }
  }
}
```

- `email_host` / `email_port` : Serveur SMTP Infomaniak (`mail.infomaniak.com`) sur le port `587` (toujours renseigné sous forme de chaîne de caractères dans Semaphore).
- `email_secure: true` et `email_tls: false` : Active **STARTTLS** sur le port `587` (sans TLS implicite).
- `email_sender` / `email_username` : Adresse e-mail Infomaniak autorisée à émettre les notifications.

Restreindre ensuite les permissions du fichier de configuration :

```bash title="Shell (Serveur Semaphore)"
sudo chmod 600 /etc/semaphore/config.json
sudo chown semaphore:semaphore /etc/semaphore/config.json
```

:::danger[Sauvegarde de `access_key_encryption`]
La clé `access_key_encryption` chiffre tous les secrets stockés dans la base PostgreSQL (clés SSH, tokens). En cas de perte, le Key Store devient illisible : conservez une copie chiffrée de `/etc/semaphore/config.json` dans le gestionnaire de mots de passe.
:::

### 4.3. Créer le compte administrateur initial (Break-Glass)

Initialiser le schéma PostgreSQL et créer un compte administrateur local de secours.

```bash title="Shell (Serveur Semaphore)"
sudo -u semaphore semaphore migrate --config /etc/semaphore/config.json
sudo -u semaphore semaphore user add \
  --admin \
  --login admin-local \
  --name "Admin Local" \
  --email "admin@loutik.fr" \
  --password "<MOT_DE_PASSE_BREAKGLASS>" \
  --config /etc/semaphore/config.json
```

- `semaphore migrate` : Applique les migrations SQL initiales dans la base `semaphore`.
- `--admin` : Attribue les droits d'administration globaux au compte de secours.

### 4.4. Créer et démarrer le service Systemd

Créer l'unité Systemd en injectant `/opt/ansible-venv/bin` en tête du `PATH` afin que Semaphore utilise automatiquement le `venv` Ansible.

```bash title="Shell (Serveur Semaphore)"
sudoedit /etc/systemd/system/semaphore.service
```

```ini title="/etc/systemd/system/semaphore.service" {11}
[Unit]
Description=Semaphore UI
Documentation=https://docs.semaphoreui.com/
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
User=semaphore
Group=semaphore
Environment="PATH=/opt/ansible-venv/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
ExecStart=/usr/bin/semaphore server --config /etc/semaphore/config.json
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target
```

```bash title="Shell (Serveur Semaphore)"
sudo systemctl daemon-reload
sudo systemctl enable --now semaphore
sudo systemctl status semaphore
```

## 5. Configuration du reverse proxy TLS (Caddy)

Configurer **Caddy** pour exposer Semaphore en HTTPS (`443/TCP`) avec un certificat délivré par la PKI interne **step-ca**.

```bash title="Shell (Serveur Semaphore)"
sudoedit /etc/caddy/Caddyfile
```

```caddy title="/etc/caddy/Caddyfile"
auto.infra.loutik.fr {
    tls {
        ca https://<FQDN_STEP_CA>/acme/acme/directory
        ca_root /usr/local/share/ca-certificates/loutik-root-ca.crt
    }
    reverse_proxy 127.0.0.1:3000
}
```

```bash title="Shell (Serveur Semaphore)"
sudo caddy validate --config /etc/caddy/Caddyfile
sudo systemctl enable --now caddy
sudo systemctl reload caddy
```

- `ca_root` : Chemin du certificat racine de la PKI interne `step-ca` présent sur le serveur.

## 6. Configuration du projet dans Semaphore UI

### 6.1. Connexion SSO, élévation administrateur et création du projet

1. Ouvrir `https://auto.infra.loutik.fr` depuis un poste administrateur et cliquer sur **LoutikSSO** afin de déclencher la création automatique du compte Authentik (`External`) dans Semaphore.
2. Se déconnecter, puis se connecter avec le compte de secours local (`admin-local`).
3. Dans le menu latéral **Users**, cliquer sur l'icône d'édition du compte généré par Authentik, cocher **Admin user** (et **Send alerts** pour recevoir les alertes SMTP) puis cliquer sur **Save**.
4. Se déconnecter de `admin-local` et se reconnecter via **LoutikSSO**.
5. Cliquer sur **New Project**, nommer le projet `Loutik Infrastructure`, activer **Allow alerts** dans les paramètres du projet si les notifications e-mail sont souhaitées, puis valider.

![Écran de connexion Semaphore UI avec le bouton Authentik OIDC](./assets/installation-semaphore-ansible/02-semaphore-login-oidc.png)
*Page de connexion Semaphore UI affichant l'authentification OIDC Authentik.*

![Fenêtre d'édition d'un utilisateur dans Semaphore UI avec Admin user et Send alerts cochés](./assets/installation-semaphore-ansible/03-semaphore-promote-admin.png)
*Promotion du compte SSO en `Admin user` et activation des alertes e-mail dans le menu Users.*

### 6.2. Configurer le Key Store

:::note[Key Store vs Variable Groups]
- **Key Store** stocke les identifiants utilisés directement par Semaphore pour accéder aux ressources : clés SSH pour les inventaires, accès aux dépôts Git ou mots de passe Ansible Vault.
- **Variable Groups** stocke les variables et secrets injectés dans l'environnement d'exécution d'Ansible et de ses plugins (comme les paramètres du plugin d'inventaire NetBox).
:::

Dans le menu latéral **Key Store**, créer les entrées suivantes :

| Nom | Type | Contenu |
| :--- | :--- | :--- |
| `github-public` | `None` | Accès en lecture seule au dépôt public GitHub |
| `ssh-svc-ansible` | `SSH Key` | Clé privée SSH du compte `svc-ansible` |

![Menu Key Store dans Semaphore UI listant les clés SSH et accès configurés](./assets/installation-semaphore-ansible/04-semaphore-keystore.png)
*Configuration des clés d'accès dans le Key Store de Semaphore UI.*

### 6.3. Déclarer le dépôt, l'environnement et l'inventaire

1. **Repositories → New Repository :**
   - **Name :** `infrastructure-ansible`
   - **URL :** `https://github.com/loutik/infrastructure-ansible.git`
   - **Branch :** `main`
   - **Access Key :** `github-public`
2. **Variable Groups → New Group (`ALL`) :**
   - **Environment Variables :** ajouter `NETBOX_URL` (URL de NetBox).
   - **Secrets :** ajouter `NETBOX_TOKEN` (jeton API NetBox en lecture seule, chiffré en base et injecté en variable d'environnement lors des exécutions).
3. **Inventory → New Inventory (`NetBox Dynamic Inventory`) :**
   - **User Credentials :** `ssh-svc-ansible`
   - **Type :** `File`
   - **Path to Inventory file :** `inventory/netbox.yml`
   - **Repository :** `infrastructure-ansible`

![Configuration de l'inventaire dynamique NetBox dans Semaphore UI](./assets/installation-semaphore-ansible/05-semaphore-inventory-netbox.png)
*Déclaration de l'inventaire dynamique pointant vers le plugin NetBox du dépôt Git.*

## 7. Validation de bout en bout

### 7.1. Créer et exécuter un Task Template témoin

1. Naviguer dans **Task Templates → New Template**.
2. Renseigner les paramètres :
   - **Name :** `recette-semaphore.yml`
   - **Playbook Filename :** `playbooks/recette-semaphore.yml`
   - **Inventory :** `NetBox Dynamic Inventory`
   - **Repository :** `infrastructure-ansible`
   - **Variable Groups :** `ALL`
3. Cliquer sur **Create**, puis lancer la tâche via le bouton **Run**.

![Résultat d'exécution au vert du playbook recette-semaphore.yml dans Semaphore UI](./assets/installation-semaphore-ansible/06-semaphore-task-recette-semaphore-success.png)
*Sortie de la tâche `recette-semaphore.yml` confirmant la résolution NetBox et la connectivité SSH.*

### 7.2. Critères de validation

- L'authentification OIDC via Authentik redirige vers le tableau de bord sans erreur TLS et le compte promu `Admin user` dispose des droits d'administration.
- La tâche `recette-semaphore.yml` passe au statut **Success** : le dépôt Git est cloné, l'inventaire dynamique NetBox retourne les hôtes attendus et `ansible.builtin.ping` répond `pong` sur les machines cibles.
- L'alerte e-mail de fin de tâche est bien reçue via le relais SMTP Infomaniak (aucune erreur SMTP dans `sudo journalctl -u semaphore -n 50`).
