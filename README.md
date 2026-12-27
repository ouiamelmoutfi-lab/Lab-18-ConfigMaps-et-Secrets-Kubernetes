# Lab 18 — Configuration Kubernetes avec ConfigMaps et Secrets

Réalisation complète et réelle du Lab 18 sur le cluster **Kubernetes `docker-desktop` (`kind`, `v1.36.1`)** : création de `ConfigMaps` (`--from-literal`, `--from-file`, YAML `configmap-app.yaml`), création d'un `Secret` impératif (`db-credentials-yaml` — **jamais commité dans Git**), déploiement de `spring-boot-demo` avec `envFrom`, `secretKeyRef` et montage de volume `/config`, vérification à l'intérieur du Pod (`kubectl exec`), mise à jour du `ConfigMap` + `rollout restart`, et nettoyage.

> **Sécurité :** Conformément aux bonnes pratiques du Lab 18, aucun Secret réel n'est stocké dans le dépôt (`secret-db.yaml` est exclu par `.gitignore` ; seul `secret-db.yaml.example` est versionné).

## Captures réelles Kubernetes

**Figure 01 — Création et vérification des ConfigMaps (`app-config`, `app-properties`, `app-config-file`).**

![ConfigMaps](captures/01-configmaps.png)

**Figure 02 — Création du Secret `db-credentials-yaml` (valeur masquée) et `kubectl describe secret`.**

![Secrets](captures/02-secrets.png)

**Figure 03 — Déploiement de `spring-boot-demo` (`kubectl apply -f deployment.yaml`).**

![Deployment](captures/03-deployment.png)

**Figure 04 — Vérification des variables injectées et du volume monté `/config` à l'intérieur du Pod.**

![Verify inside pod](captures/04-verify-inside-pod.png)

**Figure 05 — Mise à jour du ConfigMap (`kubectl patch`) + `rollout restart` et vérification de `APP_MESSAGE`.**

![Update and rollout](captures/05-update-rollout.png)

**Figure 06 — Nettoyage des ressources Kubernetes du Lab 18.**

![Cleanup](captures/06-cleanup.png)

## Capture GitHub réelle

**Figure 07 — Page principale du dépôt GitHub.**

![Dépôt GitHub Lab 18](captures/07-github-repo.png)

**Figure 08 — Application `spring-boot-demo` (configurée via ConfigMaps et Secret) dans le navigateur (`http://localhost:8093/hello`).**

![Navigateur Lab 18 K8s](captures/08-browser-app.png)
