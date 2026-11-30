# Base de données de Keycloak : sauvegarde et restauration

PostgreSQL de Keycloak (`keycloak-db`, namespace `identity`, données sur EFS). Ticket : #82.

## Sauvegarde

- **CronJob** `keycloak-db-backup` : `pg_dump --format=custom` (même version majeure que le serveur,
  `postgres:16.15-alpine`), du lundi au vendredi à **20:00 heure de Paris**, dans la plage d'activité du
  cluster (17:15-00:00). Une sauvegarde par soirée.
- **Où** : `/keycloak-backup` du système de fichiers EFS, access point `fsap-0c1b6bb4532a449be` (UID/GID 999,
  permissions 700), volume statique `keycloak-db-backup` en `Retain`. Distinct de `/keycloak-db`, qui contient
  la base elle-même.
- **Fichiers** : `keycloak-AAAAMMJJ-HHMMSS.dump`. Le dump est écrit en `.tmp`, vérifié (`pg_restore --list`),
  puis renommé : une sauvegarde illisible n'entre jamais dans la rotation.
- **Rotation** : les 7 plus récentes sont gardées, après une sauvegarde réussie seulement.
- **Identifiants** : le `SealedSecret` `keycloak-db` existant, injecté en variables d'environnement. Le script
  n'active pas `set -x` : le mot de passe n'apparaît pas dans les logs.
- Si le cluster démarre après 20:00, le job part quand même s'il a manqué l'heure d'au plus 3 h.

Lancer une sauvegarde à la main, hors de l'heure prévue :

```
kubectl -n identity create job --from=cronjob/keycloak-db-backup keycloak-db-backup-manuel
kubectl -n identity logs job/keycloak-db-backup-manuel
kubectl -n identity delete job keycloak-db-backup-manuel
```

## Restauration

**Jamais sur la base en service.** On restaure dans un PostgreSQL jetable, on vérifie, puis on décide.

1. Lister les sauvegardes disponibles : monter le PVC `keycloak-db-backup` dans un pod temporaire et lancer
   `ls -lt /backup`.
2. Démarrer un PostgreSQL jetable (`postgres:16.15-alpine`, utilisateur 70, données dans un `emptyDir`,
   `listen_addresses=''`, socket dans `/tmp`), créer une base vide, puis :

   ```
   pg_restore -h /tmp -p 5433 -U postgres -d restore_test --no-owner /backup/keycloak-AAAAMMJJ-HHMMSS.dump
   ```

3. Comparer avec la base en service : nombre de tables (`information_schema.tables`) et lignes des tables
   `realm`, `user_entity`, `client`, `keycloak_group`, `credential`.
4. Supprimer le pod, le PVC et le PV temporaires. Ne supprimer aucun fichier de `/keycloak-backup`.

Remplacer la base en service (perte de la base) est une opération à part : arrêter Keycloak, restaurer dans
une base neuve du StatefulSet, redémarrer, avec la validation d'une seconde personne.

## Test de restauration

Fait le 2026-11-29 avec des ressources temporaires `backup-test` (supprimées ensuite) :

| Étape | Résultat |
|---|---|
| Sauvegarde (`pg_dump` vers EFS) | 7 s, 256 714 octets |
| Restauration dans un PostgreSQL jetable | 4 s |
| Tables du schéma `public` | 101 restaurées, 101 en service |
| `realm`, `user_entity`, `client`, `keycloak_group`, `credential` | 2, 3, 14, 2, 3 : identiques à la base en service |

La base en service n'a été que lue.
