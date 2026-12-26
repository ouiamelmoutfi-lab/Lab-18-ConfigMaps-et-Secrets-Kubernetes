# Lab 18 — Configuration Kubernetes avec ConfigMaps et Secrets

Manifestes Kubernetes conformes aux consignes originales : `configmap-app.yaml`, `app-properties.properties`, `deployment.yaml` (utilisant `envFrom`, `valueFrom` / `secretKeyRef` et montage de volume `/config`), et modèle `secret-db.yaml.example` (`secret-db.yaml` est exclu via `.gitignore` par sécurité).

## Exécution

```bash
kubectl create configmap app-config --from-literal=app.message="Bonjour depuis ConfigMap!" --from-literal=app.environment="dev"
kubectl create configmap app-properties --from-file=application.properties=app-properties.properties
kubectl apply -f configmap-app.yaml
kubectl create secret generic db-credentials --from-literal=username=dbuser --from-literal=password=<MOT_DE_PASSE>
kubectl apply -f deployment.yaml
kubectl rollout restart deployment spring-boot-demo
```

## Captures

**Figure 01 — Manifestes ConfigMaps/Secrets créés et validés.**

![Manifestes ConfigMaps et Secrets](captures/01-manifestes-configmaps-secrets.png)

> **Remarque :** Conformément aux bonnes pratiques de sécurité du Lab 18, aucun Secret réel n'est commité dans Git (`secret-db.yaml` est dans `.gitignore`). Les commandes `kubectl` nécessitent un cluster Kubernetes actif.

**Figure 02 — Audit structurel complet des manifestes Kubernetes (PyYAML).**

![Audit manifestes K8s](captures/02-audit-manifestes.png)

## Captures GitHub réelles

**Page principale du dépôt GitHub.**

![Dépôt GitHub](captures/03-github-repo.png)
