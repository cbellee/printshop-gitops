# Printshop GitOps

Flux deployment configuration for the isolated
[Printshop API](https://github.com/cbellee/printshop-api) and
[Printshop SPA](https://github.com/cbellee/printshop-spa) example.

## Repository ownership

- **This repository:** Printshop namespace, encrypted credentials, pinned chart
  source, HelmRelease, environment-specific Gateway/BGP/DNS configuration.
- **[talos-k8s-cluster](https://github.com/cbellee/talos-k8s-cluster):** cluster
  infrastructure and the Flux registration that discovers this repository.
- **printshop-api:** the reusable Helm chart and backend images.
- **printshop-spa:** the independently built frontend image.

The cluster entry point is
`gitops/clusters/talos-k8s-cluster/printshop.yaml` in `talos-k8s-cluster`.
It creates `flux-system/printshop` GitRepository and Kustomization objects.
The Kustomization reads
[`clusters/talos-k8s-cluster/printshop`](clusters/talos-k8s-cluster/printshop),
uses the existing Flux SOPS key, and waits for platform, TLS and Gateway API.
It is a sibling of the existing `apps` layer, not a dependency of the photo app.

## Deployment

| Setting | Value |
| --- | --- |
| Namespace | `printshop` |
| URL | <https://printshop.talos.internal.bellee.net> |
| Gateway address | `172.16.0.7` |
| Certificate issuer | `internal-ca` |
| Database | Own PostgreSQL instance; separate databases/logins per role |
| Messaging | Own persistent RabbitMQ instance |
| Storage | Own 5Gi PostgreSQL and 2Gi RabbitMQ PVCs, using `local-path` |

The chart's Gateway receives the BGP label used by the existing Cilium platform.
The annotated HTTPRoute lets the existing DNS controller manage the new record.
HTTP redirects to HTTPS. Clients must trust the cluster's internal CA and have
network access to the internal load-balancer subnet.

No photo workloads, storage, broker, DNS records or application settings are
shared or changed. Cluster infrastructure such as Flux, Cilium and cert-manager
is reused.

## Make a release

1. Verify the backend/frontend CI builds passed and published their images.
2. Update the image tags in
   [`release.yaml`](clusters/talos-k8s-cluster/printshop/release.yaml).
3. If the chart changed, also update the exact backend Git commit in
   [`api-source.yaml`](clusters/talos-k8s-cluster/printshop/api-source.yaml).
4. Validate, commit and push to `main`. Flux applies the change.

```sh
kubectl kustomize clusters/talos-k8s-cluster/printshop >/dev/null
flux reconcile kustomization printshop -n flux-system --with-source
flux get kustomizations -n flux-system
flux get helmreleases -n printshop
kubectl -n printshop get pods,pvc,gateway,httproute,certificate
```

`KUBECONFIG` must point to the existing Talos cluster's configuration. No workflow
in this repository has credentials or network access to the cluster.
Rollback is a Git revert of the release configuration, not an imperative Helm
upgrade. Database changes may require their own migration/restore procedure.

## Secrets and data safety

[`secret.yaml`](clusters/talos-k8s-cluster/printshop/secret.yaml) contains
**SOPS-encrypted** random Printshop-only credentials. `.sops.yaml` contains only
the public age recipient; the private key stays outside Git. Flux decrypts using
the already-provisioned `flux-system/sops-age` Secret.

To edit, use `sops clusters/talos-k8s-cluster/printshop/secret.yaml` with the
matching age identity. Never commit decrypted output or re-run credential
generation on an existing database. Updating the Secret alone does not rotate
database/broker users.

The namespace and application credential Secret are excluded from Flux pruning
to help preserve access to retained data if registration is removed. Review
Helm uninstall and PVC lifecycle before removing the release. Never delete
PVCs, the namespace or credentials as a restart/recovery mechanism.

This is a **single-instance learning lab**, not an HA deployment. `local-path`
volumes are node-local; persistence across pod restarts is not a backup or
node-failure recovery. Arrange database/broker backups before retaining useful
data. The internal UI has no authentication and uses simulated payments.
