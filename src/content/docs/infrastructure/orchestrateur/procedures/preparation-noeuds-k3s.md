---
title: "Préparation système des nœuds K3s"
description: "Préparation système, réseau et noyau des nœuds Debian avant le déploiement d'un cluster K3s haute disponibilité."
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

Cette procédure détaille les prérequis système et réseau à appliquer sur l'ensemble des nœuds Debian (Control Planes et Workers) avant l'installation d'un cluster K3s en haute disponibilité. Elle assure l'adressage fixe sur le **VLAN 30**, la résolution DNS vers l'adresse IP virtuelle (VIP) de l'API Kubernetes, la désactivation du swap exigée par `kubelet` ainsi que l'activation des fonctions noyau nécessaires au routage et au réseau des conteneurs (CNI).

---

## 2. Configuration réseau et DNS

### 2.1. Configurer l'adresse IP statique (VLAN 30)

Attribuer une adresse IP statique dans le sous-réseau du **VLAN 30** (`192.168.30.0/24`) afin de garantir la stabilité des communications inter-nœuds et de l'élection du quorum.

```bash title="Modification de la configuration réseau"
sudoedit /etc/network/interfaces
```

```ini title="/etc/network/interfaces" {4-8}
auto ens18
iface ens18 inet static
    address 192.168.30.11/24
    gateway 192.168.30.1
    dns-nameservers 192.168.30.1
```

- `auto ens18` : active automatiquement l'interface réseau `ens18` (à adapter selon `ip link`) au démarrage du système.
- `iface ens18 inet static` : configure l'interface en IPv4 avec un adressage statique.
- `address` : définit l'adresse IPv4 du nœud et son masque CIDR dans le VLAN 30.
- `gateway` : spécifie la passerelle par défaut du VLAN 30.
- `dns-nameservers` : déclare le serveur DNS interne utilisé pour la résolution de noms.

Appliquer ensuite la nouvelle configuration réseau :

```bash title="Redémarrage du service réseau"
sudo systemctl restart networking
```

- `systemctl restart networking` : recharge immédiatement le démon réseau Debian pour appliquer les modifications de `/etc/network/interfaces`.

:::caution[Risque de perte d'accès SSH]
Si l'adresse IP du nœud change lors du redémarrage du service `networking`, la session SSH active sera interrompue. Privilégiez un accès console (Proxmox/IPMI) ou reconnectez-vous immédiatement sur la nouvelle IP.
:::

### 2.2. Configurer l'enregistrement DNS (`k3s.prd.vip.infra.loutik.fr` → VIP)

Créer un enregistrement de type `A` dans la zone DNS interne afin de faire pointer le FQDN du cluster (`k3s.prd.vip.infra.loutik.fr`) vers l'adresse IP virtuelle (VIP) portée par le cluster sur le VLAN 30.

| Type | Nom (FQDN)   | Valeur (VIP VLAN 30) | TTL  |
| :--- | :----------- | :------------------- | :--- |
| `A`  | `k3s.prd.vip.infra.loutik.fr` | `192.168.30.4`      | `300` |

Vérifier la bonne résolution DNS depuis chaque nœud :

```bash title="Vérification de la résolution DNS"
dig +short k3s.prd.vip.infra.loutik.fr
```

- `dig` : utilitaire d'interrogation des serveurs DNS.
- `+short` : affiche uniquement l'adresse IP résolue (la VIP attendue), sans les métadonnées de la requête.

---

## 3. Désactivation du swap

:::note[Exigence Kubernetes]
Par défaut, `kubelet` refuse de démarrer si le swap est actif afin de garantir un ordonnancement mémoire prédictible et un comportement cohérent de l'OOM Killer.
:::

### 3.1. Désactiver le swap à chaud (runtime)

Libérer immédiatement les partitions ou fichiers de swap actifs en mémoire :

```bash title="Désactivation immédiate du swap"
sudo swapoff -a
```

- `swapoff` : désactive les périphériques et fichiers utilisés pour la pagination mémoire (swap).
- `-a` : applique la désactivation à l'ensemble des entrées swap actuellement actives dans le système.

### 3.2. Rendre la désactivation persistante (`/etc/fstab`)

Commenter automatiquement toute entrée de type `swap` dans `/etc/fstab` afin d'empêcher sa réactivation au prochain redémarrage :

```bash title="Désactivation persistante dans /etc/fstab"
sudo sed -i.bak '/\sswap\s/s/^/#/' /etc/fstab
```

- `sed` : éditeur de flux permettant de modifier un fichier en ligne de commande.
- `-i.bak` : modifie le fichier sur place (*in-place*) tout en créant une copie de sauvegarde `/etc/fstab.bak`.
- `/\sswap\s/` : sélectionne uniquement les lignes contenant le mot `swap` entouré d'espaces ou de tabulations (`\s`).
- `s/^/#/` : insère le caractère `#` en début de ligne (`^`) pour la commenter.

---

## 4. Configuration du noyau (Modules et Sysctl)

### 4.1. Activer les modules `overlay` et `br_netfilter`

Déclarer les modules noyau requis pour le système de fichiers en couches des conteneurs et le filtrage du trafic réseau ponté, afin qu'ils soient chargés automatiquement au démarrage :

```bash title="Configuration persistante des modules noyau"
cat <<EOF | sudo tee /etc/modules-load.d/k3s.conf
overlay
br_netfilter
EOF
```

- `cat <<EOF` : redirige le bloc de texte multi-lignes jusqu'au délimiteur `EOF` vers la sortie standard.
- `sudo tee /etc/modules-load.d/k3s.conf` : écrit la configuration dans un fichier dédié lu par `systemd-modules-load` au démarrage.
- `overlay` : module OverlayFS utilisé par containerd pour gérer les couches d'images de conteneurs.
- `br_netfilter` : permet aux règles `iptables`/`nftables` d'inspecter le trafic traversant les ponts réseau Linux (indispensable pour les CNI Kubernetes).

Charger les deux modules immédiatement sans redémarrer :

```bash title="Chargement à chaud des modules"
sudo modprobe overlay
sudo modprobe br_netfilter
```

- `modprobe` : charge dynamiquement un module dans le noyau Linux en cours d'exécution ainsi que ses dépendances.

### 4.2. Activer le routage IP et le filtrage ponté (`sysctl`)

Configurer les paramètres noyau pour autoriser le transfert de paquets IPv4/IPv6 (routage inter-pods) et le passage du trafic ponté dans Netfilter :

```bash title="Configuration des paramètres sysctl"
cat <<EOF | sudo tee /etc/sysctl.d/99-k3s.conf
net.ipv4.ip_forward = 1
net.ipv6.conf.all.forwarding = 1
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
EOF
```

- `/etc/sysctl.d/99-k3s.conf` : fichier de surcharge sysctl chargé tardivement (préfixe `99-`) pour garantir la priorité des paramètres.
- `net.ipv4.ip_forward = 1` : active le routage des paquets IPv4 entre les interfaces réseau (dont les interfaces virtuelles des pods).
- `net.ipv6.conf.all.forwarding = 1` : active le routage des paquets IPv6 sur l'ensemble des interfaces.
- `net.bridge.bridge-nf-call-iptables = 1` : force le trafic IPv4 traversant un pont Linux à passer par les règles `iptables`.
- `net.bridge.bridge-nf-call-ip6tables = 1` : force le trafic IPv6 traversant un pont Linux à passer par les règles `ip6tables`.

Appliquer immédiatement l'ensemble des paramètres `sysctl` :

```bash title="Rechargement des paramètres noyau"
sudo sysctl --system
```

- `sysctl --system` : recharge tous les fichiers de configuration depuis les répertoires système (`/etc/sysctl.d/`, `/usr/lib/sysctl.d/`, `/etc/sysctl.conf`).

---

## 5. Validation de la préparation

Exécuter les contrôles suivants sur chaque nœud avant de lancer le déploiement de K3s :

```bash title="Commandes de vérification"
ip -4 addr show ens18
sudo swapon --show
lsmod | grep -E 'overlay|br_netfilter'
sudo sysctl net.ipv4.ip_forward net.ipv6.conf.all.forwarding net.bridge.bridge-nf-call-iptables net.bridge.bridge-nf-call-ip6tables
```

- `ip -4 addr show ens18` : confirme que l'adresse IPv4 statique du VLAN 30 est bien affectée à l'interface.
- `swapon --show` : ne doit retourner **aucune sortie**, confirmant l'absence totale de swap actif.
- `lsmod | grep -E 'overlay|br_netfilter'` : vérifie que les deux modules sont bien chargés dans le noyau (`-E` active les expressions régulières étendues).
- `sysctl ...` : affiche la valeur courante de chaque paramètre noyau (tous doivent retourner `= 1`).

:::tip[Validation par redémarrage]
Avant d'initialiser le cluster K3s, effectuez un `sudo reboot` sur au moins un nœud puis relancez les commandes de validation ci-dessus pour confirmer la persistance de l'ensemble des réglages.
:::
