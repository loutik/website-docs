---
title: "Convention de nommage des ACL OPNsense"
description: "Référentiel de nommage des catégories, alias, règles et commentaires sur le pare-feu OPNsense."
---

![Bannière](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

:::note[Informations]
- **Auteur :** Louis MEDO
- **Dernière mise à jour :** 27/12/2026
- **Domaine :** Réseau / Sécurité
- **Statut :** En vigueur
:::

---

## 1. Périmètre

Ce référentiel normalise l'organisation et le nommage des objets de filtrage sur le pare-feu **OPNsense** ainsi que dans la matrice de flux associée. Il s'applique aux **catégories**, aux **alias**, à l'ordonnancement des **ACL** et aux **commentaires** (descriptions) de l'ensemble des interfaces et VLANs de l'infrastructure.

## 2. Structure de la convention

### 2.1. Catégories de règles

Les catégories classent les flux par **fonction** (alignement ANSSI), jamais par équipement, produit ou VLAN. Une règle porte **une seule catégorie principale**, éventuellement complétée par le tag transverse `temp`.

| Catégorie | Couleur | Rôle | Exemples de flux |
| :--- | :--- | :--- | :--- |
| `security` | Rouge | Blocages explicites et durcissement | Deny All explicite (loggé), blocage DNS/DoT sortant, anti-inter-VLAN |
| `socle` | Bleu | Services d'infrastructure communs | DNS (Unbound/PowerDNS), NTP, PKI (step-ca/ACME), IPAM (Netbox) |
| `admin` | Orange | Flux d'administration privilégiés | Tailscale vers Teleport/MGT, accès WebGUI Proxmox/OPNsense |
| `ops` | Violet | Supervision et sauvegardes | Scraping Prometheus/Grafana, Proxmox vers PBS (`8007/TCP`), Rclone |
| `apps` | Vert | Flux applicatifs et métier | Reverse Proxy vers Ingress K3s, K3s vers PostgreSQL/S3 |
| `egress` | Gris | Sorties Internet autorisées | Dépôts Debian/Proxmox, navigation Web (LAN/DEV/VPS), SMTP externe |
| `temp` | Jaune | Règles transitoires ou de diagnostic | Migration réseau, debug ponctuel *(avec date d'expiration obligatoire)* |

### 2.2. Alias (Objets réseau et ports)

```text title="Format standard des alias"
<TYPE>_<NOM>
```

| Segment | Description | Valeurs autorisées / Format | Obligatoire |
| :--- | :--- | :--- | :---: |
| `<TYPE>` | Nature de l'objet | `HOST` (hôte / groupe d'hôtes / FQDN), `NET` (sous-réseau / CIDR), `PORT` (port / groupe de ports) | Oui |
| `<NOM>` | Identifiant explicite | Majuscules, chiffres et `_` (ex. `PVE`, `DNS_RESOLVER`, `WEB_HTTPS`) | Oui |

:::caution[Règles strictes — Alias]
- Tout en **MAJUSCULES**, sans accents ni espaces.
- Séparateur unique : underscore `_` (OPNsense interdit les tirets `-` dans les noms d'alias).
- Longueur maximale : **32 caractères** (limite technique OPNsense).
- Ne jamais saisir d'IP ou de port en dur dans une ACL dès lors que l'objet est réutilisé ou regroupe plusieurs cibles.
:::

### 2.3. Ordonnancement des ACL

Chaque onglet d'interface suit une politique **Deny All par défaut** et respecte un ordre de lecture strict, de haut en bas :

1. `temp` — Règles temporaires (visibilité immédiate en haut de liste).
2. `security` — Blocages prioritaires (ex. interdiction de contournement DNS).
3. `admin` et `ops` — Flux d'administration, supervision et sauvegarde.
4. `socle` — Services communs (DNS, NTP, PKI).
5. `apps` — Flux applicatifs autorisés.
6. `egress` — Sorties Internet filtrées (souvent avec destination `!NET_RFC1918`).
7. `security` — Règle finale `Deny All` explicite avec journalisation activée pour audit.

### 2.4. Commentaires

Chaque règle doit être documentée de manière uniforme afin de permettre une recherche instantanée par équipement ou service dans l'interface OPNsense et dans la matrice de flux.

```text title="Format standard des commentaires"
[<SOURCE> -> <DESTINATION>] <Finalité concise fonctionnelle>.
```

| Segment | Description | Valeurs autorisées / Format | Obligatoire |
| :--- | :--- | :--- | :---: |
| `<SOURCE>` | Émetteur du flux | Nom d'alias sans `_` ou zone (ex. `HOST PVE`, `NET MGT`) | Oui |
| `<DESTINATION>` | Cible du flux | Nom d'alias sans `_`, FQDN ou `Internet` (ex. `HOST PKI`, `debian.org`) | Oui |
| `<Finalité>` | Raison d'être de la règle | Phrase courte commençant par une majuscule et terminée par un point | Oui |

:::tip[Traçabilité des règles temporaires]
Pour toute règle taguée `temp`, ajouter la date d'expiration en fin de commentaire : `[EXP: JJ/MM/AAAA]`.
:::

## 3. Exemples d'application

| Objet | Nom / Valeur conforme | Explication |
| :--- | :--- | :--- |
| Alias hôtes Proxmox | `HOST_PVE` | Regroupe les IP des nœuds du cluster Proxmox (`10.10.20.250-252`) |
| Alias DNS internes | `HOST_DNS_RESOLVER` | Regroupe les résolveurs DNS internes (`10.10.21.252-253`) |
| Alias réseau privé | `NET_RFC1918` | Regroupe `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` |
| Alias ports Web | `PORT_WEB` | Regroupe les ports `80` et `443` |
| Commentaire (`socle`) | `[NET MGT -> HOST PKI] Accès à la PKI interne pour le renouvellement des certificats.` | Flux d'infrastructure identifié et traçable |
| Commentaire (`ops`) | `[HOST PVE -> HOST INFOMANIAK WEBDAV] Sauvegarde via rclone des VM Proxmox.` | Flux de sauvegarde externalisée |
| Commentaire (`egress`) | `[HOST PVE -> debian.org] Accès aux dépôts Debian pour les mises à jour.` | Sortie Internet ciblée |
| Commentaire (`temp`) | `[NET PRD -> NET DATA] Migration base PostgreSQL. [EXP: 15/01/2027]` | Ouverture temporaire planifiée pour purge |

:::danger[Anti-patterns à éviter]
- Catégorie `proxmox` ou `netbox` *(ne jamais créer de catégorie par produit ou équipement)*
- Alias `pve-nodes` ou `Serveur Mail` *(minuscules, tirets et espaces interdits dans les alias)*
- Commentaire `Allow port 443` ou `Test` *(absence de contexte source/destination et de finalité métier)*
- Règle `Any -> Any` sans blocage préalable `!NET_RFC1918` *(expose les autres VLANs internes)*
:::

## 4. Exceptions

- **Objets système OPNsense :** Les alias et interfaces générés nativement par le pare-feu (ex. `WAN`, `LAN`, `mlt1_vlan_mgt_20`, `Self`) conservent leur syntaxe native.
- **Alias de destination générique :** L'alias historique `RFC1918` est toléré en équivalence de `NET_RFC1918` tant que la migration complète des alias n'est pas finalisée.
