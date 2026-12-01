# Plan — dépôt infra

Périmètre et limites : [README.md](README.md). Jalons visés : **M3** (waves 0 et 1), **M4** (waves 2 à 6).
Migré depuis `platform/PLAN.md` du dépôt principal (ADR-0020). Jalons et contrats avec les autres domaines :
`PLAN.md` du dépôt principal.

## Terminé quand

- Un cluster neuf converge seul après le bootstrap Ansible, toutes les Applications `Synced` + `Healthy`.
- Chaque outil est exposé en HTTPS et accessible par SSO.
- Chaque composant porte les labels `app.kubernetes.io/*` et des requests/limits.
- Les livrables du contrat (`PLAN.md` du dépôt principal, §3) sont en place.
- `docs/gitops.md` et `docs/security.md` sont écrits.

---

## 1. Squelette (M3)

- [x] Créer l'arborescence décrite dans le [README](README.md#structure)
- [x] Application root dans `root/`, pattern app-of-apps (écrit, jamais synchronisé sur un cluster)
- [x] Convention kustomize : `base/` + `overlays/prod/` par composant
- [ ] Versions figées : `targetRevision` de chaque chart, tag de chaque image (charts des waves 0 figés ; reste les futurs composants)
- [ ] Application `argocd` : ArgoCD se gère lui-même depuis ce dossier, même version de chart que le bootstrap (ADR-0019)

## 2. Wave 0 — Fondations (M3)

- [x] CRDs (cert-manager : `crds.enabled`)
- [x] cert-manager v1.21.2 (écrit, jamais synchronisé)
- [x] Sealed Secrets, chart 2.20.0 (écrit ; le contrôleur doit reprendre la clé restaurée par Ansible, rôle `sealed_secrets_key` pas encore écrit)
- [ ] EFS CSI driver : chart 4.5.2 écrit ; StorageClass ou PV statiques, `persistentVolumeReclaimPolicy: Retain`, à faire (ID du système de fichiers et instance profile IAM, ADR-0014 « À trancher ») (PV statiques retenus après l'essai `efs-ap`, refusé par l'IAM ; StorageClass `efs-static` écrite, #49)
- [ ] Essai PostgreSQL sur un access point EFS (permissions UID/GID, démarrage, redémarrage du pod) — valide ADR-0014 et ADR-0018 avant Keycloak

## 3. Wave 1 — Exposition (M3)

- [x] ClusterIssuers `letsencrypt-staging` et `letsencrypt-prod` (écrits, sans adresse e-mail ACME)
- [ ] `HelmChartConfig` Traefik
- [ ] Ingress HTTPS d'ArgoCD : `argocd.<ip>.sslip.io`
- [ ] Issuer staging par défaut ; prod pour Keycloak et dex (convention dans le `README.md`, section « TLS des outils ») ; `argocd`, `grafana` et `headlamp` en prod pour la soutenance
- [ ] ValidatingAdmissionPolicies déployées en mode audit (`validationActions: [Warn, Audit]`) (écrites, à déployer)
- [ ] Mesurer la mémoire consommée à ce stade et la comparer au budget

## 4. Wave 2 — Fournisseur d'identité (M4)

- [ ] PostgreSQL de Keycloak sur EFS (écrit sur PV statique, à déployer)
  - [ ] Sauvegarde planifiée (#82) : CronJob `pg_dump` vers l'access point EFS `/keycloak-backup`, du lundi au vendredi à 20:00, rotation à 7 — écrite ; restauration testée le 2026-11-29 dans une base jetable (`components/keycloak-db/README.md`) ; premier passage du CronJob à constater
- [x] Keycloak : realm, clients, groupes `k8s-admins` / `k8s-viewers` (connexion des deux utilisateurs de démo vérifiée le 2026-11-27)
- [x] Ingress HTTPS : `keycloak.<ip>.sslip.io`

## 5. Wave 3 — Fédération OIDC (M4)

- [x] dex : connecteur OIDC Keycloak
- [x] Clients statiques ArgoCD, Grafana, Headlamp, kubectl (secrets lus par `secretEnv`)
- [x] Ingress HTTPS `dex.<ip>.sslip.io` avec **certificat prod**
- [ ] Vérifier que l'issuer et le client-id correspondent aux flags k3s posés par Ansible

## 6. Wave 4 — Outils (M4)

- [ ] Collecte des composants de la plateforme (#84) : Loki, Alloy, dex, Sealed Secrets et ArgoCD (server, repo-server, applicationset) écrits, cibles `up` à vérifier ; Keycloak (`KC_METRICS_ENABLED`) et PostgreSQL (sidecar postgres-exporter 0.21.1) écrits, à vérifier
- [x] SSO ArgoCD via dex + RBAC ArgoCD par groupe (vérifié le 2026-11-27)
- [ ] Alertes vers Discord par sévérité, plage d'activité seulement, webhook scellé (#75, ADR-0027) — écrit, alerte de test à recevoir
- [ ] Alertes utiles (#81) : règles par défaut du chart désactivées (157 alertes), 8 alertes écrites avec une action chacune — critiques : sonde HTTPS ou SSO en échec 5 min, nœud NotReady 5 min, application non Healthy 15 min ; avertissements : disque, mémoire, certificat < 14 jours, cible down 10 min — écrit, tests des alertes critiques à faire dans une fenêtre annoncée
- [x] VictoriaMetrics k8s stack + Grafana (OIDC) + règles d'alerte, `grafana.<ip>.sslip.io` (SSO et datasources vérifiés le 2026-11-27)
  - [ ] Collecte Traefik (port 9100) et cert-manager (port 9402) par `VMPodScrape` (#76) — écrit, cibles `up` à vérifier
- [x] Loki monolithique (EFS) + Alloy
- [ ] Sondes HTTPS et SSO : blackbox exporter 0.29.1 (chart 11.26.2) sur kube-master, `VMProbe` vers whoami, ArgoCD, Grafana, Keycloak et les discovery OIDC de dex et Keycloak (#77) — écrit, `probe_success` à vérifier
- [x] Headlamp (OIDC), `headlamp.<ip>.sslip.io` (chart 0.46.0 ; appels API à vérifier après les flags OIDC de k3s)
- [ ] Dashboards : Traefik et ArgoCD (métriques Traefik non collectées)
  - [ ] Dashboards par défaut retirés : seuls `node-exporter-full` et `k8s-views-pods` restent, figés sur un commit (#74, ADR-0026) — écrit, à vérifier dans Grafana
  - [ ] Jeu cible de l'ADR-0026 : Santé et SLO (#78), Parcours utilisateur (#79), Cluster et capacité (#80), Livraison et données (#85), Observabilité (#86)
    - [ ] Application `grafana-dashboards` (wave 5, `components/grafana-dashboards`) et dashboard Cluster et capacité (#80) — écrits, à vérifier dans Grafana
    - [ ] Dashboard Observabilité (#86) — écrit, à vérifier dans Grafana après la collecte de #84
    - [ ] Règles d'enregistrement des SLI (`kube-slo`, plage lundi-vendredi 17:15-00:00) et dashboard Santé et SLO en page d'accueil (#78) — écrits, à vérifier
    - [ ] Dashboard Parcours utilisateur (#79) — écrit, à vérifier après la collecte de #76 et les sondes de #77

## 7. Wave 5 — Sécurité (M4)

- [ ] Passer les ValidatingAdmissionPolicies en refus (`Deny`), bindings `namespaceSelector policy.kube/enforced=true` (écrit, à déployer — #59)
  - `require-resources` et `require-labels` : Deny sur `enforced=true`, Warn sur `audit=true` ; `failurePolicy: Fail`
  - `allowed-registries` : Warn jusqu'à M5 (Q4) — owner GHCR et registry BDD à trancher (#43)
  - Namespaces en scope : `whoami` (enforced), `identity` (audit — à passer en enforced après zéro warning), `headlamp` (audit)
  - `monitoring`, `logging`, `argocd`, `kube-system` hors périmètre
- [x] ClusterRoleBindings sur les groupes OIDC (`components/rbac` : `cluster-admin` et `view`)
- [ ] Vérifier `kubectl` via kubelogin pour un admin et un viewer

## 8. Wave 6 — Raccordement de l'application

- [ ] Application de test `whoami` en TLS staging (écrite, à déployer ; en place jusqu'au dépôt app, M5)
- [ ] Application ArgoCD `sitestock` pointant sur le chart du dépôt app (`stock_app/sample-app-master/helm/sitestock`, valeurs `deploy/overlays/prod/values.yaml`) : écrite, dry-run serveur validé, à déployer après la fusion de la PR du dépôt app et le passage du dépôt en public
- [ ] Namespace applicatif `sitestock` labellisé `policy.kube/enforced=true`, volumes EFS de la base et SealedSecret `sitestock-secrets` : écrits dans `components/sitestock/` (Application `sitestock-config`), à déployer
- [ ] MySQL par le chart Bitnami (Application `sitestock-db`, volume `sitestock-db`) et sauvegarde quotidienne (Application `sitestock-backup`, volume `sitestock-db-backup`) : écrits, à déployer (ADR-0018)

## 9. Documentation

- `docs/gitops.md` : tâche suivie dans le dépôt principal (ticket #42), pas ici
- [ ] `docs/security.md` : OIDC, RBAC, admission policies, gestion des secrets
- [ ] `docs/operations.md` (partie plateforme) : troubleshooting, renouvellement des certificats

## Bonus

- [ ] kube-rbac-proxy devant VictoriaMetrics et Loki (multi-tenancy)
- [ ] NetworkPolicies (deny-all par défaut + ouvertures explicites)
- [ ] Scan de sécurité des manifests (Checkov)
