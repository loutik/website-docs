---
title: "Restauration de VMs Proxmox VE depuis LVM-Thin avec Cloud-Init"
description: "Procédure de récupération de VMs Proxmox VE depuis des disques LVM-Thin existants et réactivation de Cloud-Init."
---

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

:::note[Informations]
- **Auteur :** Louis MEDO
- **Date :** 22/12/2026
- **Domaine :** Infrastructure / PRA (Virtualisation)
:::

---

## 1. Contexte

Ce runbook décrit la procédure de restauration à chaud des machines virtuelles Proxmox VE après la réinstallation d'un hyperviseur ou la perte des fichiers de configuration `/etc/pve/qemu-server/*.conf`, lorsque les disques virtuels sont stockés sur un pool **LVM-Thin** dédié (`thin-vm`).

Les volumes blocs LVM-Thin n'étant pas affectés par la perte de la configuration du cluster, il est possible de recréer une VM « coquille vide », de rattacher son disque d'origine, puis de régénérer son lecteur **Cloud-Init** sans perte de données.

:::danger[Action critique lors de la réinstallation]
L'installeur Proxmox VE formate l'intégralité du disque cible sélectionné. Assurez-vous de sélectionner **uniquement le disque système** lors de la réinstallation et de ne jamais toucher au disque physique hébergeant le pool LVM-Thin `thin-vm`.
:::

## 2. Vérification et rattachement du stockage LVM-Thin

### 2.1. Vérification des volumes LVM existants

Se connecter en SSH sur le nœud Proxmox fraîchement réinstallé et vérifier que le groupe de volumes (*Volume Group*) et les disques virtuels sont bien détectés par le noyau.

```bash title="Shell (PVE)"
vgs
lvs
```

- `vgs` : Liste les groupes de volumes LVM présents sur les disques physiques (permet d'identifier le nom du VG contenant le pool).
- `lvs` : Liste l'ensemble des volumes logiques, dont le *Thin Pool* (`thin-vm`) et les disques des VMs (`vm-<VMID>-disk-0`).

### 2.2. Déclaration du stockage dans Proxmox VE

Déclarer le pool LVM-Thin existant dans la configuration du cluster Proxmox (à exécuter sur **un seul nœud** si la configuration est identique sur le cluster, ou via **Datacenter > Storage > Add > LVM-Thin**).

```bash title="Shell (PVE)"
pvesm add lvmthin thin-vm \
  --vgname <NOM_VG> \
  --thinpool <NOM_THINPOOL> \
  --content images,rootdir
```

- `pvesm add lvmthin thin-vm` : Ajoute un stockage de type LVM-Thin nommé `thin-vm` dans `/etc/pve/storage.cfg`.
- `--vgname <NOM_VG>` : Nom du *Volume Group* identifié à l'étape précédente.
- `--thinpool <NOM_THINPOOL>` : Nom du *Thin Pool* LVM existant.
- `--content images,rootdir` : Autorise le stockage des disques de machines virtuelles (`images`) et de conteneurs LXC (`rootdir`).

## 3. Reconstruction de la VM et rattachement du disque

### 3.1. Création de la VM sans disque

Recréer une machine virtuelle avec son **VMID d'origine** (exemple : `101`) et ses caractéristiques matérielles (CPU, RAM, réseau), sans créer de nouveau disque dur.

```bash title="Shell (PVE)"
qm create 101 \
  --name mlt1-db-vm-prd-01 \
  --memory 4096 \
  --cores 2 \
  --cpu host \
  --scsihw virtio-scsi-single \
  --net0 virtio,bridge=vmbr0,tag=13 \
  --agent enabled=1
```

- `qm create 101` : Crée une nouvelle VM avec l'identifiant `101` (doit correspondre au numéro présent dans le nom du volume `vm-101-disk-0`).
- `--name` : Définit le nom de la VM dans l'interface Proxmox.
- `--memory` / `--cores` : Alloue la mémoire vive (en Mo) et le nombre de cœurs CPU.
- `--cpu host` : Expose les instructions CPU réelles de l'hôte pour de meilleures performances.
- `--scsihw virtio-scsi-single` : Utilise le contrôleur SCSI performant compatible avec l'option `discard`.
- `--net0` : Configure l'interface réseau virtuelle (`bridge` et identifiant de `tag` VLAN à adapter).
- `--agent enabled=1` : Active la communication avec `qemu-guest-agent` (indispensable pour les snapshots cohérents).

### 3.2. Détection des disques orphelins

Scanner les stockages Proxmox afin de détecter automatiquement les volumes LVM-Thin correspondant au VMID et les associer à la configuration de la VM.

```bash title="Shell (PVE)"
qm rescan --vmid 101
```

- `qm rescan` : Parcourt tous les stockages déclarés pour repérer les disques non référencés dans le fichier `.conf`.
- `--vmid 101` : Limite le scan à la VM `101` (le disque est ajouté en tant que `unused0`).

### 3.3. Attachement du disque et ordre de démarrage

Attacher le volume détecté sur le contrôleur SCSI principal et définir l'ordre de démarrage.

```bash title="Shell (PVE)"
qm set 101 \
  --scsi0 thin-vm:vm-101-disk-0,discard=on \
  --boot order=scsi0
```

- `qm set 101` : Modifie la configuration matérielle de la VM `101`.
- `--scsi0 thin-vm:vm-101-disk-0,discard=on` : Attache le disque existant comme premier disque SCSI et active le *Discard* (libération d'espace dans LVM-Thin via `fstrim`).
- `--boot order=scsi0` : Configure la VM pour démarrer en priorité sur le disque `scsi0`.

:::caution[Machines en UEFI]
Si la VM d'origine utilisait un firmware UEFI (présence d'une partition `/boot/efi` ou d'un disque `efidisk0`), ajoutez `--bios ovmf` et rattachez l'ancien disque EFI (ou créez-en un neuf avec `--efidisk0 thin-vm:1,efitype=4m,pre-enrolled-keys=1`) avant de démarrer.
:::

## 4. Réactivation et configuration de Cloud-Init

:::note[Fonctionnement de Cloud-Init sur Proxmox]
Le lecteur Cloud-Init est une image ISO éphémère générée à la volée à partir du fichier `.conf` de la VM. Il n'est donc pas conservé après une perte de `/etc/pve`. Bien que l'OS invité conserve sa configuration réseau et ses utilisateurs sur son disque principal, recréer le lecteur Cloud-Init permet de reprendre la gestion centralisée depuis Proxmox.
:::

### 4.1. Ajout du lecteur Cloud-Init et des paramètres

Attacher un nouveau lecteur Cloud-Init à la VM et renseigner les paramètres système (utilisateur, clé SSH, réseau et DNS).

```bash title="Shell (PVE)"
qm set 101 \
  --ide2 thin-vm:cloudinit \
  --ciuser svc-ansible \
  --sshkeys /root/.ssh/authorized_keys \
  --ipconfig0 ip=10.0.13.1/24,gw=10.0.13.254 \
  --nameserver 10.0.12.252 \
  --searchdomain infra.loutik.fr
```

- `--ide2 thin-vm:cloudinit` : Crée et attache le lecteur virtuel ISO Cloud-Init sur le bus `ide2` du stockage `thin-vm`.
- `--ciuser` : Définit le nom de l'utilisateur administrateur géré par Cloud-Init.
- `--sshkeys` : Injecte les clés publiques SSH depuis le fichier spécifié sur l'hôte Proxmox.
- `--ipconfig0` : Configure l'adresse IP statique (notation CIDR) et la passerelle par défaut de l'interface `net0`.
- `--nameserver` / `--searchdomain` : Définit le résolveur DNS et le domaine de recherche interne.

### 4.2. Génération de l'image et démarrage de la VM

Générer l'image ISO Cloud-Init puis démarrer la machine virtuelle.

```bash title="Shell (PVE)"
qm cloudinit update 101
qm start 101
```

- `qm cloudinit update 101` : Regénère l'image ISO contenant les métadonnées (`user-data`, `meta-data`, `network-config`).
- `qm start 101` : Démarre la machine virtuelle.

## 5. Validation post-restauration

### 5.1. Vérification du statut Cloud-Init

Une fois connecté en SSH sur la VM restaurée, vérifier que le service `cloud-init` a bien monté la source de données Proxmox et appliqué la configuration sans erreur bloquante.

```bash title="Shell (VM invitée)"
cloud-init status --long
```

- `cloud-init status` : Affiche l'état d'avancement du service Cloud-Init.
- `--long` : Affiche la source de données détectée (`DataSourceNoCloud [seed=/dev/sr0]`) ainsi que le détail des erreurs éventuelles.

:::tip[Statut « degraded done » sur Proxmox]
Si `cloud-init status --long` retourne `extended_status: degraded done` avec `errors: []` et un avertissement `DEPRECATED: 'user' of type string is deprecated`, le fonctionnement est **normal**. Proxmox génère encore l'ancienne clé `user:` dans son ISO Cloud-Init ; cet avertissement est sans impact.
:::

### 5.2. Contrôle des journaux et du réseau

Vérifier l'absence d'erreurs critiques dans les journaux Cloud-Init et dans le journal de démarrage Systemd, puis confirmer la configuration réseau.

```bash title="Shell (VM invitée)"
grep -iE "warn|err" /var/log/cloud-init.log
journalctl -b -p err
ip -br a
```

- `grep -iE "warn|err"` : Filtre les avertissements et erreurs dans le journal Cloud-Init sans tenir compte de la casse (`-i`) avec expressions régulières étendues (`-E`).
- `journalctl -b -p err` : Affiche uniquement les messages de niveau erreur (`-p err`) générés lors du démarrage actuel (`-b`).
- `ip -br a` : Affiche de manière synthétique (`-br` pour *brief*) l'état et les adresses IP attribuées aux interfaces réseau.
