---
title: "Choix - Ansible & Semaphore UI"
description: "Explication et justification du choix technique de la stack Ansible et Semaphore UI au sein de LoutikCLOUD."
sidebar:
  order: 2
---

## A. Contexte

Au fil de son évolution, l'infrastructure **LoutikCLOUD** s'est enrichie de nombreux services : hyperviseurs Proxmox VE, machines virtuelles Debian, cluster Kubernetes, base de données PostgreSQL, pare-feu OPNsense et services socles (DNS, PKI, IPAM). Jusqu'ici, l'automatisation reposait sur des exécutions manuelles d'Ansible depuis un poste d'administration, appuyées sur un inventaire statique maintenu à la main.

Cette approche artisanale a rapidement montré ses limites au quotidien :
- **Manque de visibilité :** impossible de savoir facilement quel *playbook*[^1] a été exécuté, par qui, et s'il s'est terminé sans erreur.
- **Tâches récurrentes fragiles :** la planification des sauvegardes applicatives (dumps PostgreSQL, exports de configuration OPNsense) ou des vérifications de dérive de configuration (*drift*[^2]) nécessitait de multiplier les tâches système locales.
- **Gestion des accès SSH :** l'utilisation d'une clé SSH statique pour administrer le parc ne s'aligne plus avec la démarche *Zero Trust*[^3] engagée autour du bastion **Teleport**.

L'objectif est donc de mettre en place une véritable brique d'automatisation centralisée, légère en ressources, dotée d'une interface web lisible, supervisable dans **Grafana** et capable de s'appuyer nativement sur **Teleport** et **NetBox**.

## B. Cahiers des charges

| ID | Type | Exigence | Description |
| :--- | :--- | :--- | :--- |
| **[REQ-F01]** | Fonctionnel | Interface graphique | Disposer d'une interface web claire permettant de lancer des tâches, de suivre les journaux en temps réel et de consulter l'historique des exécutions. |
| **[REQ-F02]** | Fonctionnel | Planification des tâches | Permettre l'ordonnancement automatique de tâches récurrentes (sauvegardes, audits de configuration) via une syntaxe de type *cron*[^4]. |
| **[REQ-F03]** | Fonctionnel | Coffre-fort et RBAC | Stocker de manière sécurisée les secrets (clés, tokens, mots de passe Ansible Vault) et gérer les permissions par rôle (*RBAC*[^5]). |
| **[REQ-T01]** | Technique | Sobriété matérielle | Consommer un minimum de RAM et de CPU sur le serveur d'orchestration, et idéalement zéro ressource au repos sur les machines virtuelles cibles. |
| **[REQ-T02]** | Technique | Supervision Grafana | Exposer des métriques exploitables par **Prometheus**[^6] (ou des alertes/webhooks) afin de suivre l'état des exécutions et des sauvegardes dans Grafana. |
| **[REQ-T03]** | Technique | Compatibilité Teleport | S'intégrer proprement avec le bastion **Teleport** afin d'administrer les serveurs à l'aide de certificats éphémères plutôt que de clés SSH statiques. |
| **[REQ-T04]** | Technique | Inventaire dynamique | Être capable de consommer **NetBox** comme *Source of Truth*[^7] afin d'éviter la maintenance manuelle des listes de serveurs. |

## C. Les solutions du marché

### C.1. Présentations des solutions

#### C.1.1. Ansible + Semaphore UI
- **Présentation générale :** Duo 100 % open-source associant **Ansible** et **Semaphore UI**, une interface web d'orchestration moderne et légère développée en Go.
- **Fonctionnement :** Modèle *Push*[^8] sans agent (*agentless*). À chaque déclenchement (manuel, planifié ou via webhook), Semaphore UI récupère les *playbooks* depuis un dépôt Git distant, injecte les secrets depuis son coffre-fort interne (*Key Store*) et exécute Ansible en SSH vers les serveurs cibles. Il expose également des métriques au format Prometheus pour le suivi dans Grafana.
- **Profil :** Équipes SRE, DevSecOps, PME et infrastructures cloud recherchant une alternative légère, simple à maintenir et pérenne face à des usines à gaz comme AWX ou Red Hat Ansible Automation Platform (AAP).

#### C.1.2. Rudder
- **Présentation générale :** Solution open-source d'origine française (proposant aussi une édition entreprise) spécialisée dans la gestion de configuration et la conformité continue.
- **Fonctionnement :** Modèle *Pull*[^9] basé sur un agent très léger (moteur CFEngine écrit en C) installé sur chaque machine cible. Cet agent interroge le serveur central toutes les 5 minutes en HTTPS pour vérifier l'état du système et corriger automatiquement toute dérive. Le serveur central repose sur une pile JVM (Java/Scala) et PostgreSQL.
- **Profil :** Grandes organisations, banques, OIV et secteur public ayant des exigences réglementaires strictes (ISO 27001, référentiels ANSSI / CIS).

#### C.1.3. Puppet (Puppet Core / OpenVox)
- **Présentation générale :** Outil historique de gestion de configuration déclarative reposant sur son propre langage de description (*DSL*[^10]). Suite au durcissement récent de la licence de Puppet Core, un fork communautaire nommé OpenVox a vu le jour.
- **Fonctionnement :** Modèle *Pull* avec un agent résident écrit en Ruby déployé sur chaque serveur. L'agent récupère périodiquement un catalogue compilé par un *Puppet Server* (JVM) et applique l'état désiré. L'interface graphique complète est réservée à la version payante (Puppet Enterprise) ou requiert l'ajout d'une brique tierce comme Foreman.
- **Profil :** Grands comptes historiques disposant d'équipes dédiées et d'un parc déjà fortement investi dans l'écosystème Puppet.

### C.2. Comparatifs des solutions

| Exigence | Ansible + Semaphore UI | Rudder | Puppet (Core / OpenVox) |
| :--- | :--- | :--- | :--- |
| **[REQ-F01 (IHM)]** | **Validé** — Interface web moderne, rapide et lisible (logs temps réel, historique). | **Validé** — Interface complète orientée tableaux de bord de conformité. | **Non validé** — Pas d'IHM native gratuite (nécessite Puppet Enterprise ou Foreman). |
| **[REQ-F02 (Planification)]** | **Validé** — Planification *cron* native (*Schedules*) par tâche et par environnement. | **Partiel** — Exécution cyclique continue (toutes les 5 min), peu adapté aux tâches ponctuelles (backups). | **Partiel** — Exécution cyclique par l'agent, peu souple pour l'ordonnancement de workflows. |
| **[REQ-F03 (Secrets & RBAC)]** | **Validé** — *Key Store* intégré, compatibilité Ansible Vault, RBAC et SSO OIDC. | **Validé** — Gestion des droits complète, gestion des secrets plus rigide. | **Partiel** — Chiffrement via Hiera/eyaml, RBAC web réservé à l'édition payante. |
| **[REQ-T01 (Sobriété)]** | **Validé** — Zéro agent sur les VMs cibles ; serveur Semaphore très léger (binaire Go). | **Partiel** — Agent léger sur les VMs (~90 Mo en exécution), mais serveur central gourmand (JVM). | **Non validé** — Agent Ruby gourmand en RAM (~150 à 300 Mo) et serveur central lourd (JVM). |
| **[REQ-T02 (Supervision Grafana)]** | **Validé** — Endpoint de métriques Prometheus natif + webhooks d'alerte. | **Validé** — Métriques et API exploitables pour suivre la conformité dans Grafana. | **Partiel** — Nécessite des *exporters* tiers (PuppetDB / Prometheus exporter). |
| **[REQ-T03 (Compatibilité Teleport)]** | **Validé** — Intégration directe via *Machine ID* (`tbot`) pour un SSH sans clé statique. | **Partiel** — Compatible (flux HTTPS indépendant), mais ne passe pas par le bastion Teleport. | **Partiel** — Flux HTTPS indépendant, aucune synergie avec l'audit SSH de Teleport. |
| **[REQ-T04 (Inventaire NetBox)]** | **Validé** — Plugin officiel `netbox.netbox.nb_inventory` prêt à l'emploi. | **Partiel** — Possède son propre inventaire natif, synchronisation NetBox à développer. | **Partiel** — Nécessite un script ENC (*External Node Classifier*) dédié. |

## D. Solution proposée

La solution proposée pour l'infrastructure est **Ansible couplé à Semaphore UI**.

Ce tandem répond avec pragmatisme et sobriété (principe *KISS*[^11]) à l'ensemble du cahier des charges de LoutikCLOUD tout en capitalisant sur les rôles Ansible déjà existants :

- **Architecture légère et intégrée :** Semaphore UI est déployé en conteneur (Docker Compose) au sein du **VLAN OPS**, adossé à une base de données **PostgreSQL** et sécurisé par un certificat TLS issu de la PKI interne (**step-ca**). L'authentification est déléguée en OIDC à **Authentik**.
- **Zéro empreinte sur le parc :** grâce au fonctionnement sans agent d'Ansible, aucune machine virtuelle ne consomme de ressources au repos pour l'automatisation.
- **Intégration Zero Trust avec Teleport :** un conteneur *sidecar*[^12] **Teleport Machine ID (`tbot`)** tourne aux côtés de Semaphore pour renouveler en continu des certificats SSH éphémères. Ansible utilise ce tunnel pour joindre les serveurs à travers le bastion Teleport, supprimant à terme tout besoin de clé SSH statique et garantissant la traçabilité complète des actions automatisées.
- **Source de vérité et Git :** Semaphore synchronise automatiquement les *playbooks* depuis un dépôt Git dédié à chaque lancement et s'appuie sur le plugin d'inventaire dynamique **NetBox** pour découvrir les machines, leurs adresses IP et leurs rôles.
- **Planification et observabilité :** les sauvegardes applicatives (PostgreSQL, OPNsense) ainsi qu'une détection hebdomadaire de dérive (`--check --diff`) sont ordonnancées via les *Schedules* de Semaphore. L'exposition native des métriques **Prometheus** permet à **Grafana** de suivre les taux de succès/échec et de déclencher des alertes en cas d'anomalie.

**Justification du rejet des solutions alternatives :**
- **Rudder :** bien qu'excellent pour la conformité continue en entreprise, son serveur central basé sur une JVM est trop gourmand pour notre contrainte de sobriété. De plus, son modèle en *Pull* avec agent résident est moins adapté à l'orchestration de tâches ponctuelles (comme des sauvegardes applicatives) et contourne le bastion Teleport.
- **Puppet :** écarté en raison de la consommation mémoire de son agent Ruby sur chaque VM, de l'absence d'interface web native dans son édition gratuite, de la lourdeur de son langage propriétaire (DSL) et des incertitudes récentes autour de sa gouvernance et de ses licences.

[^1]: **Playbook :** fichier texte (au format YAML) qui décrit étape par étape la configuration à appliquer ou les actions à exécuter sur un groupe de serveurs avec Ansible.
[^2]: **Drift (dérive de configuration) :** écart qui se crée au fil du temps entre la configuration réelle d'un serveur (suite à une modification manuelle, par exemple) et la configuration officielle attendue dans le code.
[^3]: **Zero Trust :** approche de sécurité qui part du principe qu'aucun utilisateur ni aucune machine n'est fiable par défaut, même à l'intérieur du réseau privé : chaque connexion doit être authentifiée, autorisée et chiffrée.
[^4]: **Cron :** système standard sous Linux permettant de planifier l'exécution automatique d'une tâche à une date, une heure ou un intervalle précis (ex. tous les jours à 2h00).
[^5]: **RBAC (*Role-Based Access Control*) :** méthode de gestion des droits qui consiste à attribuer des permissions à des rôles (ex. administrateur, opérateur, auditeur) plutôt qu'individuellement à chaque utilisateur.
[^6]: **Prometheus :** outil open-source de supervision qui collecte et stocke des indicateurs chiffrés (métriques) à intervalles réguliers afin qu'ils puissent être visualisés dans Grafana et déclencher des alertes.
[^7]: **Source of Truth (source de vérité unique) :** référentiel central (ici NetBox) faisant foi pour toute l'infrastructure, évitant d'avoir plusieurs listes de serveurs contradictoires à maintenir à jour.
[^8]: **Architecture Push :** mode de fonctionnement où le serveur central prend l'initiative de se connecter aux machines cibles (par exemple en SSH) pour leur envoyer et appliquer des instructions.
[^9]: **Architecture Pull :** mode de fonctionnement inverse où chaque machine cible possède un petit logiciel (un agent) qui vient régulièrement demander au serveur central s'il y a des configurations à appliquer.
[^10]: **DSL (*Domain-Specific Language*) :** langage informatique conçu spécifiquement pour un outil ou un domaine précis, qui demande donc un apprentissage dédié contrairement à des formats universels comme YAML.
[^11]: **KISS (*Keep It Simple, Stupid*) :** principe d'ingénierie qui privilégie les architectures les plus simples, lisibles et faciles à maintenir plutôt que les solutions inutilement complexes.
[^12]: **Sidecar :** conteneur compagnon déployé juste à côté d'une application principale pour lui fournir un service technique (ici, la gestion automatique des certificats SSH Teleport) sans modifier l'application elle-même.
