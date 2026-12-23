---
title: "Sauvegarde Proxmox VE vers Infomaniak kDrive via Rclone"
description: "Procédure d'automatisation des sauvegardes Proxmox VE vers Infomaniak kDrive avec Rclone et Systemd."
---

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

:::note[Informations]
- **Auteur :** Louis MEDO
- **Date :** 21/12/2026
- **Domaine :** Infrastructure / Sauvegarde
:::

---

## 1. Contexte

Cette procédure détaille la mise en place d'une sauvegarde externalisée des machines virtuelles et conteneurs Proxmox VE vers un espace de stockage **Infomaniak kDrive** (via le backend natif `kdrive` et une authentification OAuth2) à l'aide de **Rclone** et **Systemd**.

Afin de garantir l'intégrité des archives, la stabilité de l'hyperviseur et de conserver les alertes natives de Proxmox, le workflow sépare les responsabilités (sans recourir à un montage FUSE, sensible aux coupures réseau) :

```text title="Architecture du flux de sauvegarde"
+-------------------+   1. Backup Job (00h30)     +-----------------------------+
|    Proxmox VE     | --------------------------> |  Dossier tampon (LV dédié)  |
| (GUI / vzdump)    |                             | /var/lib/vz/dump-tmp/dump   |
+-------------------+                             +-----------------------------+
                                                                |
                                                                | 2. Timer Systemd (horaire)
                                                                |    rclone move (si terminé)
                                                                v
+-------------------+   3. Suppression locale     +-----------------------------+
|  Dossier tampon   | <-------------------------- |     Infomaniak kDrive       |
|   (vidé si OK)    |    uniquement si succès     |     (backup@loutik.fr)      |
+-------------------+                             +-----------------------------+
```

- **Proxmox VE** gère la planification quotidienne (00h30), les snapshots, les journaux de sauvegarde et les alertes mail en cas d'échec de `vzdump`.
- **Systemd + Rclone** vérifient toutes les heures si des archives terminées sont présentes dans le dossier tampon, les transfèrent vers kDrive, puis les suppriment localement uniquement après validation du transfert.

:::tip[Bonne pratique]
Pour les bases de données critiques, assurez-vous que `qemu-guest-agent` est installé et actif dans les VMs afin de garantir un gel cohérent du système de fichiers (`fs-freeze`) lors du snapshot.
:::

## 2. Préparation de l'environnement

### 2.1. Installation de Rclone

Installer la dernière version officielle de `rclone` sur chaque nœud Proxmox VE via le script officiel.

:::caution[Version des dépôts Debian]
Ne pas utiliser `apt install rclone` : la version fournie par les dépôts Debian est trop ancienne et ne prend pas en charge le backend de stockage natif **Infomaniak kDrive**.
:::

```bash title="Shell (PVE)"
curl https://rclone.org/install.sh | sudo bash
```

- `curl https://rclone.org/install.sh` : Télécharge le script d'installation officiel de Rclone.
- `| sudo bash` : Transmet directement le script téléchargé à l'interpréteur `bash` avec les privilèges administrateur pour installer la dernière version stable.

### 2.2. Création et montage du volume tampon dédié (LVM)

Afin d'isoler le dossier tampon de la partition système `/` (et éviter tout plantage de l'hyperviseur en cas de saturation), supprimer le thinpool `data` inutilisé sur chaque nœud pour créer un volume logique (LV) dédié dans le groupe de volumes `pve`.

:::caution[Vérification préalable]
Assurez-vous que le thinpool `/dev/pve/data` est bien vide (0 % utilisé) avant d'exécuter `lvremove`.
:::

```bash title="Shell (PVE)"
sudo lvremove /dev/pve/data
sudo lvcreate -l 100%FREE -n backup-tmp pve
sudo mkfs.ext4 /dev/pve/backup-tmp
sudo mkdir -p /var/lib/vz/dump-tmp /usr/local/sbin
echo '/dev/pve/backup-tmp /var/lib/vz/dump-tmp ext4 defaults,nofail 0 2' | sudo tee -a /etc/fstab
sudo mount -a
sudo chmod 700 /var/lib/vz/dump-tmp
```

- `lvremove /dev/pve/data` : Supprime le thinpool `data` inutilisé pour libérer l'espace dans le groupe de volumes `pve`.
- `lvcreate -l 100%FREE -n backup-tmp pve` : Crée un volume logique nommé `backup-tmp` occupant 100 % de l'espace libre du VG `pve`.
- `mkfs.ext4` : Formate le volume logique avec le système de fichiers `ext4`.
- `mkdir -p` : Crée le point de montage tampon ainsi que le répertoire des scripts d'administration.
- `tee -a /etc/fstab` : Ajoute le montage persistant au démarrage (`nofail` évite de bloquer le boot en cas d'erreur de montage ; `0 2` désactive `dump` et active la vérification `fsck` après `/`).
- `mount -a` : Monte immédiatement les volumes déclarés dans `/etc/fstab` et valide la syntaxe du fichier.
- `chmod 700` : Restreint les droits d'accès (lecture, écriture, exécution) exclusivement à `root` sur le volume monté.

### 2.3. Déclaration du stockage tampon dans Proxmox

Déclarer le répertoire local comme stockage de sauvegarde dans le cluster Proxmox (à exécuter sur **un seul nœud**). Proxmox créera automatiquement le sous-dossier `/var/lib/vz/dump-tmp/dump` sur chaque nœud.

```bash title="Shell (PVE - un seul nœud)"
sudo pvesm add dir local-backup \
  --path /var/lib/vz/dump-tmp \
  --content backup \
  --is_mountpoint yes
```

- `pvesm add dir local-backup` : Ajoute un stockage de type répertoire nommé `local-backup` dans `/etc/pve/storage.cfg`.
- `--path /var/lib/vz/dump-tmp` : Définit le chemin local utilisé sur chaque nœud du cluster.
- `--content backup` : Autorise uniquement le stockage d'archives de sauvegarde (`VZDump backup file`) afin qu'il apparaisse dans le menu de création de job.
- `--is_mountpoint yes` : Empêche Proxmox d'écrire dans ce dossier si le LV `backup-tmp` n'est pas monté (protège `/` contre la saturation).

## 3. Configuration de Rclone avec Infomaniak kDrive

:::note[Prérequis Infomaniak]
Infomaniak ne permet pas l'authentification par mot de passe pour le backend natif `kdrive`. L'accès repose sur un **jeton OAuth2** généré manuellement lors de la première configuration.

Vous aurez besoin :

- De l'**identifiant numérique (`drive_id`)** de votre kDrive (visible dans l'URL web de kDrive).
- D'un **poste de travail disposant d'une interface graphique** (navigateur web) et du client `rclone` installé pour réaliser l'authentification OAuth2.
- Des identifiants du compte `backup@loutik.fr` (disponibles dans le gestionnaire de mots de passe).
:::

![Récupération du Drive ID sur Infomaniak kDrive](./assets/sauvegarde-proxmox-infomaniak-kdrive-rclone/01-recuperation-drive-id-kdrive.png)
*Capture d'écran montrant l'identifiant numérique du kdrive.*

### 3.1. Création du remote via le CLI

Lancer l'assistant interactif de configuration Rclone sur le nœud Proxmox VE.

```bash title="Shell (PVE)"
sudo rclone config
```

- `rclone config` : Ouvre le menu interactif de gestion des remotes Rclone.

Renseigner les paramètres suivants lors de l'assistant :

| Étape / Paramètre | Valeur à saisir | Explication |
| :---------------- | :-------------- | :---------- |
| Nouvelle configuration | `n` | Crée un nouveau remote. |
| `name` | `kdrive` | Nom du remote utilisé dans les commandes et scripts. |
| `Storage` | `kdrive` | Sélectionne le backend natif Infomaniak kDrive. |
| `client_id` | *(Entrée — vide)* | **Point clé :** laisser vide pour utiliser l'ID OAuth par défaut de Rclone. |
| `drive_id` | `1234567` | Identifiant numérique de votre kDrive (à adapter selon votre espace). |
| `Edit advanced config?` | `n` | Conserve la configuration standard. |
| `Use web browser to automatically authenticate?` | `n` | Indispensable sur un serveur Proxmox sans interface graphique (*headless*). |

Rclone affiche alors une commande `rclone authorize` à exécuter sur votre poste de travail équipé d'un navigateur web :

```bash title="Poste de travail (avec interface graphique)"
rclone authorize "kdrive" "axJk..."
```

- `rclone authorize` : Lance un serveur web local temporaire sur le poste de travail afin de récupérer le jeton OAuth2 auprès d'Infomaniak.

Une page de connexion Infomaniak s'ouvre dans le navigateur. Connectez-vous avec le compte `backup@loutik.fr` et autorisez l'accès. Le terminal affiche alors le jeton OAuth2 généré :

```text title="Sortie sur le poste de travail"
2026/12/21 22:10:44 NOTICE: Config file "/home/louis/.config/rclone/rclone.conf" not found - using defaults
2026/12/21 22:10:44 NOTICE: If your browser doesn't open automatically go to the following link: http://127.0.0.1:53682/auth?state=7Ev...
2026/12/21 22:10:44 NOTICE: Log in and authorize rclone for access
2026/12/21 22:10:44 NOTICE: Waiting for code...
2026/12/21 22:10:46 NOTICE: Got code
Paste the following into your remote machine --->
aAbBcCdD...
<---End paste
```

Copier l'intégralité du bloc JSON affiché entre les balises `--->` et `<---End paste`, le coller dans le terminal du serveur Proxmox VE, puis valider la configuration (`y`) et quitter l'assistant (`q`).

### 3.2. Validation de la connexion

Créer le répertoire de destination sur kDrive et vérifier que l'authentification fonctionne correctement.

```bash title="Shell (PVE)"
sudo rclone mkdir kdrive:backups-pve
sudo rclone lsd kdrive:
```

- `rclone mkdir kdrive:backups-pve` : Crée le dossier parent qui accueillera les sauvegardes des nœuds Proxmox.
- `rclone lsd kdrive:` : Liste uniquement les répertoires (`lsd`) à la racine du remote `kdrive` pour confirmer l'authentification.

```text title="Exemple de sortie"
rclone mkdir kdrive:backups-pve
rclone lsd kdrive:
           0 2026-12-21 22:14:09        -1 backups-pve
```

## 4. Configuration de la sauvegarde dans Proxmox VE

### 4.1. Création du job de sauvegarde

Depuis l'interface web de Proxmox VE, naviguer dans **Datacenter > Backup** puis cliquer sur **Add**.

Renseigner les paramètres suivants dans l'onglet **General** :

| Paramètre | Valeur recommandée | Explication |
| :-------- | :----------------- | :---------- |
| `Node` | `-- All --` | Applique la tâche à l'ensemble des nœuds du cluster (chaque nœud sauvegarde ses propres VMs/LXCs). |
| `Storage` | `local-backup` | Stockage tampon local déclaré à l'étape 2.3. |
| `Schedule` | `00:30` | Saisir manuellement `00:30` dans le champ éditable pour une exécution quotidienne à 00h30. |
| `Selection mode` | `All` *(ou `Include selected VMs`)* | Sélectionne toutes les machines ou uniquement celles cochées dans la liste. |
| `Compression` | `ZSTD (fast and good)` | Algorithme Zstandard offrant le meilleur compromis vitesse/taux de compression. |
| `Mode` | `Snapshot` | Sauvegarde à chaud sans interruption de service. |
| `Enable` | Coché | Active la planification du job. |

![Configuration de la sauvegarde sur Proxmox](./assets/sauvegarde-proxmox-infomaniak-kdrive-rclone/02-configuration-sauvegarde-proxmox.png)
*Capture d'écran illustrant la configuration du job de sauvegarde sur Proxmox.*

Dans l'onglet **Retention** :

| Paramètre | Valeur recommandée | Explication |
| :-------- | :----------------- | :---------- |
| `Keep all backups` | Coché | Rclone supprimant les archives locales après chaque transfert réussi, aucune purge locale n'est nécessaire côté Proxmox. |

![Configuration de la retention sauvegarde proxmox](./assets/sauvegarde-proxmox-infomaniak-kdrive-rclone/03-configuration-retention-sauvegarde-proxmox.png)
*Capture d'écran illustrant la configuration de la retention des sauvegardes sur Proxmox.*

Cliquer sur **Create** pour valider la création du job.

## 5. Automatisation du transfert avec Systemd

### 5.1. Création du script de transfert

Créer le script chargé de déplacer uniquement les archives terminées vers kDrive.

```bash title="Création du script"
sudoedit /usr/local/sbin/pve-backup-kdrive.sh
```

```bash title="/usr/local/sbin/pve-backup-kdrive.sh"
#!/usr/bin/env bash
set -euo pipefail

DUMP_DIR="/var/lib/vz/dump-tmp/dump"
REMOTE_DEST="kdrive:backups-pve/$(hostname)"

# Transfert uniquement des archives terminées et inactives depuis au moins 5 minutes
rclone move "$DUMP_DIR/" "$REMOTE_DEST/" \
  --include "*.{vma,tar}.zst" \
  --include "*.log" \
  --include "*.notes" \
  --min-age 5m \
  --transfers 2 \
  --retries 3 \
  --log-level INFO

# Suppression des archives de plus de 7 jours sur kDrive
rclone delete "$REMOTE_DEST/" --min-age 7d --log-level INFO
```

- `set -euo pipefail` : Arrête immédiatement le script en cas d'erreur (`-e`), de variable non définie (`-u`) ou d'échec dans un pipe (`-o pipefail`).
- `DUMP_DIR` : Pointe vers le sous-dossier `dump` créé automatiquement par Proxmox dans le stockage `local-backup`.
- `rclone move` : Transfère les fichiers vers kDrive, vérifie l'intégrité du transfert, puis supprime les fichiers locaux **uniquement en cas de succès**.
- `--include "*.{vma,tar}.zst"` : Ne sélectionne que les archives finales de VMs (`.vma.zst`) et de conteneurs LXC (`.tar.zst`), ignorant les fichiers temporaires (`.dat`, `.tmp`) en cours d'écriture par Proxmox.
- `--include "*.log"` : Inclut les journaux générés par `vzdump`.
- `--min-age 5m` : Sécurité anti-*race condition* qui ignore tout fichier modifié il y a moins de 5 minutes.
- `--transfers 2` : Limite le nombre de transferts simultanés pour ne pas saturer la bande passante ni l'API kDrive.
- `--retries 3` : Réessaie jusqu'à 3 fois en cas d'erreur réseau transitoire.
- `rclone delete` : Supprime les fichiers correspondant aux critères dans le répertoire distant.
- `--min-age 7d` : Ne cible que les fichiers dont la date de modification est supérieure à 7 jours.
- `--log-level INFO` : Trace dans journalctl le nom exact de chaque archive supprimée.

Rendre le script exécutable uniquement par `root`.

```bash title="Shell (PVE)"
sudo chmod 700 /usr/local/sbin/pve-backup-kdrive.sh
```

- `chmod 700` : Donne les droits de lecture, écriture et exécution au propriétaire (`root`) uniquement.

### 5.2. Création du service Systemd

Créer l'unité de service Systemd qui exécutera le script uniquement si le dossier tampon contient des fichiers.

```bash title="Création du service pve-backup-kdrive"
sudoedit /etc/systemd/system/pve-backup-kdrive.service
```

```ini title="/etc/systemd/system/pve-backup-kdrive.service"
[Unit]
Description=Transfert des sauvegardes Proxmox VE vers Infomaniak kDrive
After=network-online.target
Wants=network-online.target
ConditionDirectoryNotEmpty=/var/lib/vz/dump-tmp/dump

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/pve-backup-kdrive.sh
Nice=10
IOSchedulingClass=idle
```

- `After` / `Wants=network-online.target` : Garantit que le réseau est opérationnel avant le lancement du service.
- `ConditionDirectoryNotEmpty=` : Annule silencieusement l'exécution si le dossier est vide (évite toute charge inutile et tout appel API à vide).
- `Type=oneshot` : Indique à Systemd que le service exécute une tâche ponctuelle puis se termine (empêche également le lancement de deux transferts simultanés).
- `Nice=10` : Réduit la priorité CPU du processus pour ne pas impacter les VMs en production.
- `IOSchedulingClass=idle` : Limite l'impact disque (I/O) en n'utilisant les accès disque que lorsque le système est disponible.

### 5.3. Création du timer Systemd

Créer le timer Systemd planifiant une vérification toutes les heures.

```bash title="Création du timer Systemd pour l'exécution du script"
sudoedit /etc/systemd/system/pve-backup-kdrive.timer
```

```ini title="/etc/systemd/system/pve-backup-kdrive.timer"
[Unit]
Description=Vérification horaire et transfert des sauvegardes PVE vers kDrive

[Timer]
OnCalendar=hourly
Persistent=true

[Install]
WantedBy=timers.target
```

- `OnCalendar=hourly` : Déclenche le service associé toutes les heures pile (`00:00`, `01:00`, `02:00`, etc.).
- `Persistent=true` : Rattrape immédiatement l'exécution au démarrage suivant si le serveur était éteint lors d'une échéance.

### 5.4. Activation et vérification

Recharger Systemd, activer le timer et vérifier sa planification.

```bash title="Shell (PVE)"
sudo systemctl daemon-reload
sudo systemctl enable --now pve-backup-kdrive.timer
systemctl list-timers --all | grep pve-backup-kdrive
```

- `systemctl daemon-reload` : Recharge la configuration de Systemd pour prendre en compte les nouvelles unités.
- `systemctl enable --now` : Active le timer au démarrage du serveur et le démarre immédiatement.
- `systemctl list-timers --all` : Affiche la liste des timers actifs ainsi que la date et l'heure exactes de la prochaine exécution.

:::tip[Validation manuelle]
Pour tester la chaîne complète avant la première exécution planifiée :

1. Lancez une sauvegarde manuelle depuis l'interface Proxmox (**Datacenter > Backup > Run now**).
2. Une fois la sauvegarde terminée (et après 5 minutes), déclenchez manuellement le transfert avec `sudo systemctl start pve-backup-kdrive.service`.
3. Suivez les journaux en temps réel via `journalctl -u pve-backup-kdrive.service -f`.
:::
