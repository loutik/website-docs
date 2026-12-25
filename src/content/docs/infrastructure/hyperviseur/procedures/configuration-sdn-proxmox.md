---
title: "Configuration du SDN sur Proxmox"
description: "Procédure de déploiement et de segmentation réseau par service via l'interface graphique Proxmox SDN."
---

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

:::note[Informations]
- **Auteur :** Louis MEDO
- **Date :** 25/12/2026
- **Domaine :** Proxmox
:::

---

## 1. Contexte

Le **Software-Defined Networking (SDN)** de Proxmox VE permet de centraliser et d'automatiser la segmentation réseau à l'échelle du Datacenter depuis l'interface Web. L'objectif est d'isoler chaque service applicatif dans une **Zone** dédiée, associée à un réseau virtuel (**VNet**) et un sous-réseau (**Subnet**), afin de cloisonner les flux réseau.

| Concept SDN | Rôle |
| :--- | :--- |
| **Zone** | Domaine d'isolation réseau (Simple, VLAN, VXLAN, EVPN). |
| **VNet** | Commutateur virtuel (bridge) rattaché à une Zone, assignable aux VMs/CTs. |
| **Subnet** | Plage d'adressage IP (CIDR) et passerelle associées à un VNet. |

## 2. Prérequis

### 2.1. Vérification de l'inclusion SDN sur les nœuds

Depuis Proxmox VE 8.1+, le SDN est intégré nativement. Vérifiez simplement via **Nœud → Shell** que le fichier `/etc/network/interfaces` inclut bien le répertoire SDN.

```bash title="/etc/network/interfaces" {2}
# ... configuration existante ...
source /etc/network/interfaces.d/*
```

- `source /etc/network/interfaces.d/*` : Charge automatiquement les interfaces virtuelles générées par le SDN (`/etc/network/interfaces.d/sdn`).

## 3. Création des Zones par service

### 3.1. Déclaration d'une Zone

Créez une zone distincte pour chaque service (ex. : `z-web` pour le web, `z-bdd` pour les bases de données).

1. Dans le menu de gauche, sélectionnez **Datacenter → SDN → Zones**.

![Chemin d'accès pour le SDN sur Proxmox](./assets/configuration-sdn-proxmox/01-acces-sdn-proxmox.png)

2. Cliquez sur **Add** puis choisissez le type de zone souhaité (ex. : **VLAN** pour s'appuyer sur vos VLANs physiques, ou **Simple** pour un réseau isolé local au nœud).

![Choix du type de la zone](./assets/configuration-sdn-proxmox/02-choix-type-zone.png)

3. Renseignez les paramètres suivants puis cliquez sur **Add** :

| Champ | Valeur d'exemple | Description |
| :--- | :--- | :--- |
| **ID** | `infra` | Identifiant unique de la zone (8 caractères max, alphanumérique). |
| **Bridge** | `vmbr0` | Bridge Linux physique sous-jacent (requis pour le type **VLAN**). |

![Exemple de configuration](./assets/configuration-sdn-proxmox/03-exemple-configuration.png)

:::tip[Bonne pratique]
Pour un cluster multi-nœuds sans configuration de VLAN sur les commutateurs physiques, choisissez le type **VXLAN** et renseignez les adresses IP des nœuds dans le champ **Peers Address List**.
:::

## 4. Création des VNets et des Subnets associés

### 4.1. Création d'un VNet

Le VNet correspond au réseau virtuel qui sera exposé aux machines virtuelles et conteneurs.

1. Accédez à **Datacenter → SDN → VNets**. Puis cliquez sur **Create**.

![Accès SDN Vnets sur Proxmox](./assets/configuration-sdn-proxmox/04-acces-snd-vnets-proxmox.png)

3. Complétez les champs suivants puis validez avec **Create** :

| Champ | Valeur d'exemple | Description |
| :--- | :--- | :--- |
| **Name** | `vlan10` | Nom du VNet (8 caractères max). |
| **Zone** | `serv` | Zone SDN parente créée à l'étape précédente. |
| **Tag** | `10` | Identifiant VLAN 802.1Q (uniquement pour une zone de type **VLAN**). |
| **Alias** | `mlt1_vlan_dmz_10` | Description libre affichée dans l'interface (optionnel). |

![Exemple de configuration](./assets/configuration-sdn-proxmox/05-exemple-configuration.png)

### 4.2. Association d'un Subnet au VNet

Définissez la plage d'adressage IP et la passerelle associées au VNet.

1. Dans **Datacenter → SDN → VNets**, cliquez sur le VNet `vlan10` dans la liste de gauche.

![Sélection vnets sur Proxmox](./assets/configuration-sdn-proxmox/06-selection-vnet.png)

2. Dans le panneau **Subnets** à droite, cliquez sur **Create**.

![Création du subnet sur Proxmox](./assets/configuration-sdn-proxmox/07-creation-subnet.png)

3. Renseignez les informations suivantes puis cliquez sur **Create** :

| Champ | Valeur d'exemple | Description |
| --- | --- | --- |
| **Subnet** | `10.10.10.0/24` | Plage d'adresses IP au format CIDR. |
| **Gateway** | `10.10.10.254` | Adresse IP de la passerelle par défaut du sous-réseau. |
| **SNAT** | Décoché (ou coché) | À cocher uniquement en zone **Simple** pour autoriser l'accès sortant via l'IP de l'hôte. |

![Exemple configuration subnet](./assets/configuration-sdn-proxmox/08-exemple-configuration-subnet.png)

## 5. Application et affectation aux VMs

### 5.1. Application de la configuration SDN

Les modifications créées dans l'interface restent à l'état *pending* tant qu'elles ne sont pas appliquées.

1. Rendez-vous dans **Datacenter → SDN**.
2. Cliquez sur le bouton **Apply** en haut de la page.
3. Vérifiez dans le tableau central que la colonne **Status** passe à **ok** pour l'ensemble des nœuds et des zones.

:::caution[Propagation]
Si un nœud affiche un statut **error**, vérifiez la présence de la ligne `source /etc/network/interfaces.d/*` dans `/etc/network/interfaces` sur le nœud concerné.
:::

### 5.2. Rattachement d'une VM au VNet

1. Sélectionnez la VM concernée, puis allez dans **Hardware**.
2. Sélectionnez **Network Device (net0)** et cliquez sur **Edit** (ou **Add → Network Device**).
3. Dans le champ **Bridge**, sélectionnez `vn-web` dans la liste déroulante.
4. Cliquez sur **OK**.

:::danger[Impact en production]
La suppression ou la modification du tag VLAN d'un VNet actif entraîne une coupure réseau immédiate pour toutes les VMs et conteneurs qui y sont rattachés.
:::
