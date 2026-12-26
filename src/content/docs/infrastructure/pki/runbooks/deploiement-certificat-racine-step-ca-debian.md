---
title: "Déploiement du certificat racine step-ca sur Debian"
description: "Procédure d'installation et de validation du certificat racine de la PKI interne step-ca sur Debian."
---

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

:::note[Informations]
- **Auteur :** Louis MEDO
- **Date :** 26/12/2026
- **Domaine :** StepCA
:::

---

## 1. Contexte

Cette procédure détaille le déploiement du certificat racine de la PKI interne `step-ca` (`ca.infra.loutik.fr`) sur les machines Debian. L'intégration de cette autorité au magasin de certificats système permet aux services, navigateurs et utilitaires locaux de valider automatiquement les certificats TLS émis en interne.

## 2. Récupération du certificat racine

### 2.1. Téléchargement du certificat

Récupération de la clé publique de l'autorité depuis son point de terminaison web, sauvegardée temporairement dans `/tmp` pour vérification.

```bash title="Terminal"
curl -k "https://ca.infra.loutik.fr/roots.pem" -o /tmp/root_ca_loutik.crt
```

- `-k` : Autorise la connexion TLS sans validation préalable du certificat, la machine ne faisant pas encore confiance à l'autorité émettrice.
- `-o` : Spécifie le chemin de destination. L'extension `.crt` est obligatoire pour l'importation sous Debian.

## 3. Vérification de l'empreinte cryptographique

:::danger[Intégrité]
L'installation d'une autorité racine donne un contrôle total sur la validation des flux chiffrés (risque d'interception MITM). Il est impératif de valider que le fichier téléchargé correspond cryptographiquement à la PKI légitime avant son importation.

**Empreinte SHA256 attendue :** `FF1989B1787BECFE615EE38CC7DD9D0336BB953D70402A960C434C319791E305`
:::

### 3.1. Calcul de l'empreinte SHA256

Calcul et affichage du condensat SHA256 du fichier téléchargé afin de le comparer avec l'empreinte de référence.

```bash title="Terminal"
sha256sum /tmp/root_ca_loutik.crt
```

- `sha256sum` : Calcule et affiche l'empreinte cryptographique SHA256 du fichier spécifié.

## 4. Importation dans le magasin de certificats Debian

### 4.1. Mise en place du certificat

Déplacement du certificat validé vers le répertoire standard de Debian réservé aux autorités locales certifiées par l'administrateur. Cette action requiert les privilèges `root`.

```bash title="Terminal"
sudo cp /tmp/root_ca_loutik.crt /usr/local/share/ca-certificates/root_ca_loutik.crt
sudo chmod 644 /usr/local/share/ca-certificates/root_ca_loutik.crt
```

- `/usr/local/share/ca-certificates/` : Répertoire officiel sous Debian/Ubuntu pour les certificats tiers ou internes (ne pas copier directement dans `/etc/ssl/certs/`).
- `chmod 644` : Assure que le fichier est lisible par tous les utilisateurs et processus du système, tout en restreignant l'écriture à `root`.

### 4.2. Mise à jour du magasin système

Exécution de l'utilitaire de mise à jour pour recompiler la base de données des certificats approuvés (`ca-certificates.crt`).

```bash title="Terminal"
sudo update-ca-certificates
```

- `update-ca-certificates` : Parcourt `/usr/local/share/ca-certificates/`, crée les liens symboliques nécessaires et met à jour le bundle global dans `/etc/ssl/certs/ca-certificates.crt`. La sortie doit confirmer `1 added`.
