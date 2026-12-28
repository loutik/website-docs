---
title: "Déploiement de NetBox via Docker Compose"
description: "Procédure d'installation et de configuration de NetBox avec PostgreSQL externe et Authentik OIDC."
---

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

:::note[Informations]
- **Auteur :** Louis MEDO
- **Date :** 28/12/2026
- **Domaine :** Infrastructure / IPAM
:::

---

## 1. Contexte

**NetBox** assure le rôle de *Source of Truth* (IPAM et DCIM) au sein de l'infrastructure Loutik. Cette procédure détaille son déploiement via Docker Compose à partir du dépôt interne [loutik/infrastructure-netbox](https://github.com/loutik/infrastructure-netbox.git).

La stack déployée sur l'hôte NetBox (VLAN OPS) repose sur les composants suivants :

- **NetBox & NetBox Worker** : Application Django et worker RQ.
- **Valkey (`redis` et `redis-cache`)** : File de tâches et cache applicatif locaux.
- **Nginx** : Reverse proxy local assurant la terminaison TLS sur les ports `80` et `443`.
- **Dépendances externes** : Base de données **PostgreSQL** dédiée (VLAN DATA, port `5432/TCP`) et fournisseur d'identité **Authentik** (OIDC, [sso.loutik.fr](https://sso.loutik.fr)).

## 2. Prérequis réseau, DNS et système

### 2.1. Créer les enregistrements DNS et ouvrir les flux (ACLs)

Avant toute installation sur le serveur, préparer les prérequis réseau :

1. **DNS (PowerDNS)** : Créer l'enregistrement `A` (et `PTR` si applicable) associant le FQDN de NetBox (ex. `ipma.infra.loutik.fr`) à l'adresse IP de la machine.
2. **Pare-feu (OPNsense)** : Vérifier que les ACLs autorisent les flux sortants depuis l'hôte NetBox (`HOST_IPAM`) vers :
   - `HOST_DB_PG` sur le port `5432/TCP` (PostgreSQL).
   - `HOST_SSO` sur le port `443/TCP` (Authentik OIDC).
   - Internet sur `443/TCP` (téléchargement des images Docker et du dépôt GitHub).
3. **PostgreSQL (`pg_hba.conf`)** : Créer la base de données et l'utilisateur dédiés, et autoriser l'adresse IP de NetBox dans `pg_hba.conf`.

:::caution[Point bloquant fréquent]
Si l'ACL OPNsense ou `pg_hba.conf` n'autorise pas l'IP de NetBox à joindre PostgreSQL, le conteneur `netbox` passera en état `unhealthy` au démarrage et bloquera le lancement de `netbox-worker` et `nginx`.
:::

### 2.2. Vérifier la connectivité DNS et PostgreSQL

Valider la résolution DNS et l'ouverture du port PostgreSQL depuis le futur hôte NetBox avant de poursuivre.

```bash title="Shell (Hôte NetBox)"
dig +short ipma.infra.loutik.fr
nc -zv pg.infra.loutik.fr 5432
```

- `dig +short` : Vérifie que l'enregistrement DNS résout bien vers l'IP locale du serveur.
- `nc -zv <IP_POSTGRESQL> 5432` : Teste l'ouverture TCP vers le serveur PostgreSQL (doit retourner `succeeded`).

### 2.3. Configurer le noyau pour Valkey (Redis)

Activer le *memory overcommit* sur l'hôte afin d'éviter les avertissements et les échecs de sauvegarde en arrière-plan (AOF/RDB) de Valkey sous faible mémoire.

```bash title="Shell (Hôte NetBox)"
echo "vm.overcommit_memory = 1" | sudo tee /etc/sysctl.d/99-valkey.conf
sudo sysctl -p /etc/sysctl.d/99-valkey.conf
```

- `/etc/sysctl.d/99-valkey.conf` : Rend le paramètre persistant après redémarrage.
- `sysctl -p` : Applique immédiatement le paramètre sans redémarrer la machine.

### 2.4. Installer Docker Engine

Installer Docker Engine et le plugin Docker Compose en suivant la documentation officielle : [https://docs.docker.com/engine/install/](https://docs.docker.com/engine/install/).

Vérifier le bon fonctionnement des binaires après l'installation :

```bash title="Shell (Hôte NetBox)"
docker --version && docker compose version
```

- `docker --version` : Confirme l'installation du moteur Docker.
- `docker compose version` : Confirme la disponibilité du plugin Compose v2.

## 3. Récupération des fichiers de déploiement

### 3.1. Créer le répertoire et télécharger le dépôt GitHub

Créer le répertoire de travail `/opt/netbox`, télécharger l'archive du dépôt [loutik/infrastructure-netbox](https://github.com/loutik/infrastructure-netbox.git), puis extraire les fichiers à la racine du répertoire.

```bash title="Shell (Hôte NetBox)"
sudo mkdir -p /opt/netbox
cd /opt/netbox
sudo curl -LO https://github.com/loutik/infrastructure-netbox/archive/refs/heads/main.zip
sudo unzip main.zip
sudo mv infrastructure-netbox-main/* infrastructure-netbox-main/.[!.]* . 2>/dev/null || true
sudo rm -rf infrastructure-netbox-main main.zip
```

- `curl -LO` : Télécharge l'archive en suivant les redirections HTTP de GitHub (`-L`) tout en conservant le nom de fichier `main.zip` (`-O`).
- `unzip main.zip` : Décompresse le dépôt (nécessite le paquet `unzip`).
- `mv ...` : Remonte l'ensemble des fichiers (`docker-compose.yml`, `env/`, `configuration/`, `nginx/`) directement dans `/opt/netbox`.

:::tip[-bash: unzip: command not found]
Cela veut dire que unzip n'est pas installé sur votre serveur. Dans ce cas, vous pouvez l'installer avec la commande suivante : `sudo apt install unzip -y`.
:::

## 4. Configuration des variables d'environnement

### 4.1. Configurer les mots de passe Valkey (Redis)

Éditer les fichiers d'environnement des deux instances Valkey pour définir des mots de passe forts.

```bash title="Shell (Hôte NetBox)"
sudoedit /opt/netbox/env/redis.env
sudoedit /opt/netbox/env/redis-cache.env
```

```ini title="/opt/netbox/env/redis.env (exemple)"
REDIS_PASSWORD=<mot_de_passe_fort_redis>
```

- `REDIS_PASSWORD` : Mot de passe exigé par `valkey-server --requirepass` ; doit correspondre exactement à celui renseigné dans `env/netbox.env`.

### 4.2. Configurer NetBox et l'authentification OIDC (Authentik)

Éditer le fichier principal `/opt/netbox/env/netbox.env` pour renseigner la connexion PostgreSQL, les accès Valkey/Redis, les secrets applicatifs NetBox et les paramètres OIDC d'Authentik.

```bash title="Shell (Hôte NetBox)"
sudoedit /opt/netbox/env/netbox.env
```

```ini title="/opt/netbox/env/netbox.env"
# Base de données
DB_HOST='pg.infra.loutik.fr'
DB_NAME=db_netbox
DB_PASSWORD='<mot_de_passe_db_netbox>'
DB_USER=usr_netbox

# Granian serveur ASGI
GRANIAN_BACKPRESSURE=256
GRANIAN_WORKERS=1

# Cache Redis
REDIS_CACHE_DATABASE=1
REDIS_CACHE_HOST=redis-cache
REDIS_CACHE_INSECURE_SKIP_TLS_VERIFY=false
REDIS_CACHE_PASSWORD='<mot_de_passe_redis_cache>'
REDIS_CACHE_SSL=false
REDIS_DATABASE=0
REDIS_HOST=redis
REDIS_INSECURE_SKIP_TLS_VERIFY=false
REDIS_PASSWORD='<mot_de_passe_redis>'
REDIS_SSL=false

# Configuration Netbox
CSRF_TRUSTED_ORIGINS=https://ipma.infra.loutik.fr,http://ipma.infra.loutik.fr
ISOLATED_DEPLOYMENT=True
SECRET_KEY='<secret_key_django_50_caracteres_min>'
SKIP_SUPERUSER=true
WEBHOOKS_ENABLED=true
API_TOKEN_PEPPER_1='<api_token_pepper_50_caracteres_min>'
CORS_ORIGIN_ALLOW_ALL=True
GRAPHQL_ENABLED=true
MEDIA_ROOT=/opt/netbox/netbox/media
METRICS_ENABLED=false

# Configuration for OIDC
REMOTE_AUTH_BACKEND='social_core.backends.open_id_connect.OpenIdConnectAuth'
SOCIAL_AUTH_OIDC_OIDC_ENDPOINT='https://sso.loutik.fr/application/o/netbox-prd/'
SOCIAL_AUTH_OIDC_KEY='<client_id_authentik>'
SOCIAL_AUTH_OIDC_SECRET='<client_secret_authentik>'
SOCIAL_AUTH_OIDC_SCOPE=openid profile email roles groups
REMOTE_AUTH_AUTO_CREATE_USER=true
```

| Variable | Valeur à renseigner |
| :--- | :--- |
| `DB_PASSWORD` | Mot de passe de l'utilisateur PostgreSQL `usr_netbox` |
| `REDIS_PASSWORD` / `REDIS_CACHE_PASSWORD` | Mots de passe définis respectivement dans `env/redis.env` et `env/redis-cache.env` |
| `SECRET_KEY` | Clé secrète aléatoire Django (50 caractères minimum, ex. `openssl rand -base64 48`) |
| `API_TOKEN_PEPPER_1` | Clé aléatoire servant au hachage des tokens API v2 (50 caractères minimum) |
| `SOCIAL_AUTH_OIDC_KEY` | **Client ID** du fournisseur OIDC dans Authentik |
| `SOCIAL_AUTH_OIDC_SECRET` | **Client Secret** du fournisseur OIDC dans Authentik |

## 5. Préparation des certificats TLS pour Nginx

### 5.1. Générer le certificat et la clé privée

Générer une paire certificat/clé au format PEM dans `/opt/netbox/nginx/` (ou y déposer les fichiers issus de la PKI interne) avec les droits adaptés.

:::danger[Ordre d'exécution impératif]
Cette étape doit impérativement être réalisée **avant** le premier `docker compose up`. Si les fichiers `nginx-selfsigned.crt` et `nginx-selfsigned.key` n'existent pas au lancement, Docker crée automatiquement des **dossiers vides** à leur place, provoquant le crash en boucle de Nginx (`PEM_read_bio_X509_AUX() failed`).
:::

```bash title="Shell (Hôte NetBox)"
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /opt/netbox/nginx/nginx-selfsigned.key \
  -out /opt/netbox/nginx/nginx-selfsigned.crt \
  -subj "/CN=ipma.infra.loutik.fr"

sudo chmod 644 /opt/netbox/nginx/nginx-selfsigned.crt
sudo chmod 600 /opt/netbox/nginx/nginx-selfsigned.key
```

- `-x509 -nodes` : Génère un certificat auto-signé sans mot de passe sur la clé privée (requis pour un démarrage non interactif de Nginx).
- `-subj "/CN=..."` : Définit le *Common Name* correspondant au FQDN de NetBox.
- `chmod 600` : Restreint la lecture de la clé privée au propriétaire uniquement.

Vérifier la validité du certificat généré :

```bash title="Shell (Hôte NetBox)"
openssl x509 -in /opt/netbox/nginx/nginx-selfsigned.crt -noout -subject
```

## 6. Déploiement et validation

### 6.1. Démarrer la stack Docker Compose

Lancer l'ensemble des services en arrière-plan depuis `/opt/netbox`. Le premier démarrage exécute les migrations PostgreSQL et peut prendre jusqu'à 90 secondes (`start_period: 90s`).

```bash title="Shell (Hôte NetBox)"
cd /opt/netbox
sudo docker compose up -d
```

- `up -d` : Crée et démarre les conteneurs en mode détaché en respectant l'ordre des dépendances (`redis` → `netbox` healthy → `netbox-worker` et `nginx`).

### 6.2. Vérifier l'état des services et l'accès web

Contrôler que les cinq conteneurs sont actifs (`Up`) et sains (`healthy`), puis valider la réponse HTTPS de Nginx.

```bash title="Shell (Hôte NetBox)"
sudo docker compose ps
curl -kI https://localhost/login/
```

- `docker compose ps` : Doit afficher `netbox-1`, `netbox-worker-1`, `redis-1`, `redis-cache-1` et `nginx-1` en état `Up` / `healthy`.
- `curl -kI https://localhost/login/` : Doit retourner un code HTTP `200 OK` (l'option `-k` ignore la vérification du certificat auto-signé en local).

Valider enfin la connexion depuis un navigateur sur `https://ipma.infra.loutik.fr` via le bouton d'authentification **Authentik (OIDC)**.

### 6.3. Dépannage en cas d'erreur au démarrage

En cas de blocage au démarrage, consulter les logs et l'état du healthcheck :

```bash title="Shell (Hôte NetBox)"
sudo docker compose logs --tail=100 netbox nginx
sudo docker inspect netbox-netbox-1 --format 'OOM={{.State.OOMKilled}} | {{json .State.Health.Log}}'
```

| Symptôme | Cause probable | Action corrective |
| :--- | :--- | :--- |
| `netbox-1 is unhealthy` | ACL OPNsense ou `pg_hba.conf` bloquant le port `5432` | Vérifier les flux réseau et tester avec `nc -zv <IP_PG> 5432` |
| `OOM=true` dans `docker inspect` | Limite mémoire `896M` insuffisante lors des migrations initiales | Augmenter `deploy.resources.limits.memory` (ex. `1536M`) dans `docker-compose.yml` |
| `PEM_read_bio_X509_AUX() failed` | Docker a créé des dossiers au lieu des fichiers `.crt` / `.key` | Supprimer avec `sudo rm -rf ./nginx/nginx-selfsigned.*`, régénérer (étape 5.1) et relancer `docker compose up -d --force-recreate nginx` |
