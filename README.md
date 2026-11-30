# Mboa Market

[![CI](https://github.com/kamoustaph/mboa-market/actions/workflows/ci.yml/badge.svg)](https://github.com/kamoustaph/mboa-market/actions/workflows/ci.yml)

J’ai construit une boutique de démonstration pour Mboa Market avec six
services Docker Compose, une API protégée par jeton, un cache Redis et des
sauvegardes PostgreSQL dont j’ai testé la restauration.

Projet 2 de la formation « Devenir ingénieur DevOps ».

Boutique en ligne — https://boutique.moustapha.formationdevops.xyz

## Architecture

| Service | Image | Rôle | Réseaux | Ports publiés |
|---|---|---|---|---|
| traefik | traefik:v3.7 | HTTPS et routage vers le site et l’API | front | 80 et 443 publics, tableau de bord sur 127.0.0.1:8084 |
| frontend | mboa-frontend:1.0 | Page de la boutique servie par nginx | front | aucun |
| backend | mboa-api:3.0 | Produits, cache et compteur de visites | front et back | aucun |
| db | postgres:18-alpine | Produits dans le volume pgdata | back | aucun |
| redis | redis:8.10-alpine | Cache de 30 secondes et compteur | back | aucun |
| sauvegarde | mboa-sauvegarde:1.0 | Sauvegarde PostgreSQL chaque minute | back | aucun |

Traefik transmet `/` au frontend et `/api` au backend en retirant ce préfixe.
Le backend communique avec PostgreSQL et Redis sur le réseau interne `back`.
Les images du backend, du frontend et de la sauvegarde sont construites par Compose.

## Première installation

Prévoir Docker Engine, le plugin Docker Compose, un nom DNS pointant vers
le serveur et les ports 80 et 443 disponibles pour Traefik.

```bash
git clone https://github.com/kamoustaph/mboa-market.git
cd mboa-market
(umask 077; cp .env.exemple .env)
chmod 600 .env
```

Générer les trois secrets lors de cette première installation.

```bash
for variable in POSTGRES_PASSWORD REDIS_PASSWORD MBOA_JETON; do
    secret=$(openssl rand -hex 16)
    if grep -q "^${variable}=" .env; then
        sed -i "s/^${variable}=.*/${variable}=${secret}/" .env
    else
        printf '%s=%s\n' "$variable" "$secret" >> .env
    fi
done
unset secret variable
nano .env
```

Dans `.env`, renseigner les paramètres de la base et le domaine.
Mon installation utilise `DOMAINE=boutique.moustapha.formationdevops.xyz`.
Conserver les secrets existants lors des démarrages suivants.

```bash
sudo install -d -m 700 /var/backups/mboa-market
sudo install -d -m 700 /var/lib/mboa-market/letsencrypt
sudo docker compose config --quiet &&
    sudo docker compose up -d --build --wait --wait-timeout 180
sudo docker compose ps
```

Traefik obtient et renouvelle le certificat Let's Encrypt. HTTP redirige vers HTTPS.
Les six services doivent devenir `healthy`.

## Vérifier la boutique

```bash
curl -I http://boutique.moustapha.formationdevops.xyz/
curl -sS https://boutique.moustapha.formationdevops.xyz/api/sante
curl -sI https://boutique.moustapha.formationdevops.xyz/api/produits
```

La santé indique `"etat":"ok"`, `"base":"ok"` et `"cache":"ok"`.
Deux lectures rapprochées des produits donnent `X-Cache: MISS`, puis `HIT`
lorsque le cache était initialement vide.

La lecture des produits est publique. Leur ajout exige le jeton de `.env`.
Cette commande transmet le jeton par l’entrée standard de curl.

```bash
sed -n 's/^MBOA_JETON=/Authorization: Bearer /p' .env |
  curl -sS -H @- -X POST \
    -H 'Content-Type: application/json' \
    -d '{"nom":"Savon noir","prix":600}' \
    https://boutique.moustapha.formationdevops.xyz/api/produits
```

## Tableau de bord

Le tableau de bord Traefik reste sur `127.0.0.1:8084`.
Depuis mon ordinateur, je peux ouvrir un tunnel SSH.

```bash
ssh -N -L 8084:127.0.0.1:8084 moustapha@boutique.moustapha.formationdevops.xyz
```

Ouvrir ensuite http://localhost:8084/dashboard/.

## Sauvegardes et restauration

Le service `sauvegarde` lance `pg_dump` chaque minute.
Chaque archive est compressée, vérifiée avec `gzip -t`, puis renommée en `.sql.gz`.
Les fichiers incomplets portent temporairement l’extension `.part`.

Les archives vivent dans `/var/backups/mboa-market`, hors du dépôt.
Le dossier est en mode 700 et les archives en mode 600, accessibles à root.
Le dossier peut être réglé avec `DOSSIER_SAUVEGARDES` dans `.env`.
La rotation conserve environ une heure de sauvegardes.

```bash
sudo docker compose logs --tail 20 sauvegarde
sudo ./restaurer.sh
sudo ./restaurer.sh boutique-AAAAMMJJ-HHMM.sql.gz
```

Remplacer le nom d’archive par celui sélectionné dans la liste.
Choisir une sauvegarde antérieure à l’incident.
La restauration remplace les données et vide le cache des produits.

## Exercice de restauration réalisé

J’ai ajouté « Savon noir », vérifié sa présence dans une sauvegarde, puis
supprimé les volumes du projet avec `docker compose down -v`.
Après recréation, la base contenait uniquement les six produits initiaux.
La restauration a fait revenir « Savon noir » et les dates des produits sauvegardés.

Le certificat a été conservé dans `/var/lib/mboa-market/letsencrypt`,
un dossier de la VM situé hors des volumes supprimés.

## Sécurité

- Traefik constitue la porte publique sur les ports 80 et 443.
- PostgreSQL, Redis, le backend, le frontend et la sauvegarde ne publient aucun port.
- Le réseau `back` est interne.
- Les trois secrets restent dans `.env`, en mode 600 et ignoré par Git.
- Le backend s’exécute avec l’UID 10001 et vérifie le jeton pour ajouter un produit.
- Redis exige un mot de passe.
- Le tableau de bord Traefik reste sur l’adresse locale.
- Traefik monte le socket Docker avec `:ro`. Ce montage donne accès à l’API Docker,
  qui demeure un accès privilégié au serveur.
- Les sauvegardes restent hors du dépôt et sont réservées à root.

Valider Compose avec `sudo docker compose config --quiet` pour préserver
la confidentialité des valeurs interpolées.

## Ce que j’ai appris

- Séparer les services avec des réseaux Compose et attendre leur état de santé.
- Publier une boutique en HTTPS et vérifier le fonctionnement du cache Redis.
- Restaurer PostgreSQL après suppression de son volume et retrouver les produits.

## Auteur

Moustapha Ka — https://github.com/kamoustaph

Licence MIT — voir `LICENSE`.

## Intégration et livraison continues

[![CI](https://github.com/kamoustaph/mboa-market/actions/workflows/ci.yml/badge.svg)](https://github.com/kamoustaph/mboa-market/actions/workflows/ci.yml)
[![Livraison continue](https://github.com/kamoustaph/mboa-market/actions/workflows/cd.yml/badge.svg)](https://github.com/kamoustaph/mboa-market/actions/workflows/cd.yml)

La version `v1.1.0` a été livrée avec succès après approbation manuelle.
La boutique est accessible sur https://boutique.moustapha.formationdevops.xyz.

### CI : vérifier chaque changement

À chaque push sur `main` ou pull request, GitHub Actions :

1. Vérifie les noms des fichiers suivis pour détecter certains fichiers sensibles.
2. Génère un environnement de test avec des secrets temporaires.
3. Valide la configuration Docker Compose.
4. Construit et démarre les six services sur un runner neuf.
5. Vérifie le site et la santé de l’API avec l’action composite `attendre-reponse`.
6. Affiche les journaux et supprime les ressources de test.

Les tests utilisent HTTPS sur localhost avec un certificat de test.
La vérification du certificat est désactivée uniquement pour ces tests locaux.

### CD : livrer une version

Le push d’un tag de version, par exemple `v1.1.0`, déclenche :

| Job | Rôle |
|---|---|
| Tests | Réutilise la CI et vérifie les six services |
| Images | Construit et publie les trois images applicatives sur GHCR |
| Release | Crée la release GitHub et ses notes |
| Production | Attend une approbation, déploie sur la VM et vérifie la santé de l’API |

Les images portent toutes le même numéro de version :

- `ghcr.io/kamoustaph/mboa-api:v1.1.0`
- `ghcr.io/kamoustaph/mboa-frontend:v1.1.0`
- `ghcr.io/kamoustaph/mboa-sauvegarde:v1.1.0`

Pour publier une nouvelle version, choisir un tag encore inutilisé :

```bash
git tag -a v1.1.1 -m "Mboa Market 1.1.1"
git push origin v1.1.1
```

Puis ouvrir Actions → livraison continue et approuver le déploiement
dans l’environnement `production`.

### Configuration de production

L’environnement GitHub `production` contient :

| Type | Nom | Usage |
|---|---|---|
| Secret | `CLE_DEPLOIEMENT` | Clé privée SSH dédiée à la livraison |
| Secret | `HOTE_CONNU` | Identification vérifiée de la VM SSH |
| Variable | `SERVEUR` | Adresse de la VM |

La clé publique est autorisée pour le compte `deploy`, avec une commande
forcée vers `/usr/local/sbin/mboa-deployer`. Son autorisation sudo est limitée
à ce programme et à un numéro de version.

Le script récupère `compose.prod.yml` et `db/init.sql` depuis le tag,
télécharge les images publiées et met à jour les services sans construction
sur la VM. Il conserve le projet Compose `mboa-market` et ses volumes.

Les secrets applicatifs restent dans `/home/moustapha/mboa-market/.env`.
Les images GHCR sont publiques pour permettre leur téléchargement sans
identifiant sur la VM.

### Revenir à une version précédente

Dans Actions → livraison continue → Run workflow :

1. Sélectionner la branche `main`.
2. Indiquer une version déjà publiée.
3. Lancer le workflow.
4. Approuver le déploiement dans `production`.

Ce lancement manuel redéploie les images et la configuration de la version
choisie. Il ne reconstruit pas les images et ne restaure pas PostgreSQL.
Une restauration des données utilise une sauvegarde et la procédure dédiée.

La livraison `v1.1.0` a été vérifiée. Le retour à une version précédente
reste à tester.
