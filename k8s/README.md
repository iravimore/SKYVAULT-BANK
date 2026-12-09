# Kubernetes deployment prerequisites

These manifests are a production-oriented starting point, not a claim that the sample SQLite application is banking-production ready.

Before deploying:

1. Replace `REPLACE_DOCKERHUB_USERNAME` in both Deployment manifests with your Docker Hub namespace (or use a private registry approved by your organization).
2. For private Docker Hub images, install External Secrets Operator and
   configure Vault Kubernetes auth. The CD workflow applies the Vault
   ServiceAccount, SecretStore and ExternalSecret and waits for ESO to create
   `skyvault-registry-credentials`. See
   `docs/VAULT_DOCKERHUB_INTEGRATION.md`.
3. Provision the `backend-secrets` Secret through HashiCorp Vault + External Secrets Operator (preferred), Vault Agent, or an approved secret-management process. It must contain `JWT_SECRET` and `JWT_REFRESH_SECRET`. Do not commit the Secret manifest or values.
4. Set `FRONTEND_URL` in `configmap.yaml` to the actual HTTPS frontend origin.
5. Configure a default StorageClass or set `storageClassName` in `backend-pvc.yaml`.
6. Configure an Ingress or external load balancer for the `frontend` Service. TLS must terminate at an approved ingress/load-balancer layer.
7. Verify that the GitHub Actions runner can reach the Kubernetes API. For a private cluster, use a secured self-hosted runner or an approved private connectivity solution.

The backend is intentionally set to one replica and uses a `Recreate` strategy because SQLite is a single-file database and the PVC is ReadWriteOnce. A rolling update with two SQLite writers can corrupt or split application state. Move to PostgreSQL with backups, migrations and restore testing before horizontally scaling the backend or claiming high availability.

The current backend `/health` endpoint is a process-level health check, not a database readiness check. Add a database connectivity/readiness check before treating this as a hardened production deployment.
