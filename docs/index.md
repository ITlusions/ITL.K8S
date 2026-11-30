# ITL.K8s documentation index

Documents are grouped into numbered folders. Each file is named `x.y-title.md`, where `x` is the folder number. Start with **1. Cluster**.

## 1. Cluster

The live design: Talos, Cilium (with Hubble), Tetragon, MetalLB with BGP, Traefik (with a standalone WAF), cert-manager (plus `ITL.CertManager.CA`'s own two-tier internal CA on top of it), external-dns, Longhorn, CloudNativePG, SPIRE (HA, 2 replicas on Postgres as of 2026-10-31), Keycloak, Kyverno (live since 2026-10-29, confirmed 2026-11-29 - `v1.19.2`, 2 `ClusterPolicy` resources deployed), and the ITL website. Argo CD and Prefect are not currently deployed.

- [1.1 Architecture](1-cluster/1.1-architecture.md): the node roles, the network, the component versions, and the main diagram.
- [1.2 Deployment](1-cluster/1.2-deployment.md): build the cluster from scratch, with the checklist, the unattended script, and phase two.
- [1.3 Capabilities](1-cluster/1.3-capabilities.md): per-node CPU/memory, GPU driver vs. schedulable status, and software versions, confirmed live. Supersedes 0.1.
- [1.4 Ingress](1-cluster/1.4-ingress.md): the public and internal Traefik instances, the standalone WAF, the names they serve, and the request flow.
- [1.5 Load balancing and BGP](1-cluster/1.5-loadbalancing-bgp.md): MetalLB pools, BGP sessions, the planned peers, and failure cases.
- [1.6 DNS hierarchy](1-cluster/1.6-dns.md): the external and internal zones, who writes which records, and the certificates.

## Wrapper charts (separate repos)

Cilium, Tetragon, Longhorn, Traefik, and metrics-server are each deployed from their own thin wrapper chart repo rather than the raw upstream chart, so cluster-specific (mostly Talos-specific) overrides are version-controlled and documented alongside the chart.

- [`ITL.Cilium`](https://github.com/ITlusions/ITL.Cilium): CNI, Hubble observability, Talos capability overrides.
- [`ITL.Tetragon`](https://github.com/ITlusions/ITL.Tetragon): eBPF runtime security observability.
- [`ITL.Longhorn`](https://github.com/ITlusions/ITL.Longhorn): storage, storage classes, UI Ingress - see its own `docs/` for details.
- [`ITL.Traefik`](https://github.com/ITlusions/ITL.Traefik): ingress, ACLs, the standalone WAF.
- [`ITL.K8s.MetricsServer`](https://github.com/ITlusions/ITL.K8s.MetricsServer): `kubectl top` / HPA support.
- [`ITL.Keycloak.Tenants`](https://github.com/ITlusions/ITL.Keycloak.Tenants): the Keycloak server itself (via the Keycloak Operator), realm/group/client-scope bootstrap automation - now also the declarative home for the `spire-trust` identity provider (validates SPIFFE JWT-SVID signatures against `ITL.Identity.Spire`'s JWKS; see that repo's own token-exchange doc). Per-app OIDC clients (e.g. `ITL.Headscale`, `ITL.Headscale.UI`) are each owned by their own chart instead - see [3.4 Personas and roles](3-authentication/3.4-personas-and-roles.md).
- [`ITL.Identity.Spire`](https://github.com/ITlusions/ITL.Identity.Spire): cryptographic workload identity (X.509-SVID/JWT-SVID), issued per-pod, independent of Keycloak. `itl-spire` namespace, HA (2 `spire-server` replicas on CNPG Postgres), plus Tornjak (admin UI) and a public OIDC discovery endpoint (`trust.itlusions.com`) for JWT-SVID signature verification. Real consumers: `ITL.Openproject.fork`'s mTLS-to-Postgres, and two example charts in that repo's own `examples/` showing the JWT-SVID path (one with real signature verification, one with an explored-but-disabled Keycloak exchange) - see that repo's own `docs/index.md` for all of it. Two empty leftover namespaces from earlier install attempts, `spire-server` and `spire-system`, are cleanup candidates, not part of the live deployment.
- `ITL.CertManager.CA` (private repo): a two-tier internal CA (root + intermediate, multiple intermediates for separate trust boundaries) issued via cert-manager - the classic CN-matching X.509 path for things SPIFFE SVIDs can't satisfy directly (e.g. CNPG's `clientcert=verify-full`). Live, deployed. See that repo's own `docs/` for the architecture and the CNPG-compatibility bugs found building it.
- [`ITL.Kyverno`](https://github.com/ITlusions/ITL.Kyverno): Kubernetes-native policy engine (mutate/validate/generate admission control), introduced as reusable cluster infrastructure rather than one-off per-app fixes. **Live since 2026-10-29** - `kyverno` namespace, `v1.19.2`, two `ClusterPolicy` resources deployed (`spiffe-helper-inject`, `spiffe-helper-nonroot`) covering the cluster-wide non-root `securityContext` mutation for any `spiffe-helper` sidecar container (the `ITL.Identity.Spire` workload-identity pattern), instead of patching every consuming app chart individually. Both still use the `kyverno.io/v1 ClusterPolicy` kind, which the installed version now prints a deprecation warning for on every read (migrate to `policies.kyverno.io`'s CEL-based kinds eventually, not urgent). A third policy restricting `kubectl exec` into the Forgejo reconcilers' pod was built and live-tested as a working alternative, but the deployed default uses a dependency-free HTTP-proxy strategy instead ("shim") - see [7.1.2.3](7-applications/7.1-forgejo/7.1.2-reference/7.1.2.3-security-hardening.md).

**`local-registry`** namespace: a self-hosted container registry (`registry` Deployment), running live, not yet tracked by any `ITL.*` repo or doc - gap found 2026-10-29, not yet investigated (which images it serves, whether it's load-bearing or a leftover from cluster bootstrapping).

`ITL.AuthGateway` is different from the above: it's a Helm *library* chart other charts depend on, not a wrapper around an upstream chart.

- [`ITL.AuthGateway`](https://github.com/ITlusions/ITL.AuthGateway): reusable Keycloak OIDC forward-auth (`oauth2-proxy` + Traefik `forwardAuth` Middleware + optional `KeycloakOIDCClient`), for wrapping a service into other charts' templates. Unreleased, built for the [Hubble UI OIDC plan](3-authentication/3.3-hubble-ui-oidc-plan.md).

## Applications (separate repos)

Live on the cluster, each with its own chart repo. None of these have manifests or docs in `ITL.K8s` itself - see the linked repo for config, values, and any app-specific docs.

- [`ITL.Forgejo`](https://github.com/ITlusions/ITL.Forgejo): self-hosted git server, `forgejo` namespace. Documented in this repo, see [7. Applications](#7-applications) below - OIDC/SSO setup, CI integrations, and the Actions runner pool.
- [`ITL.Headscale`](https://github.com/ITlusions/ITL.Headscale): self-hosted Tailscale-compatible coordination server, `itl-headscale` namespace.
- [`ITL.Headscale.UI`](https://github.com/ITlusions/ITL.Headscale.UI): Headplane admin UI for Headscale, `itl-headscale-ui` namespace. **Known gap, found 2026-10-31**: Headplane authenticates to Headscale's API with a static key that never rotates (`headplane-headscale-api-key` Secret) - Headscale has no SPIFFE/OIDC support for its own API, so the real fix is scheduled rotation (`headscale apikeys create --expiration ...`), not a workload-identity change. Not yet built.
- [`ITL.Wireguard`](https://github.com/ITlusions/ITL.Wireguard): standalone WireGuard VPN, `itl-wireguard` namespace.
- [`ITL.Matrix.Synapse`](https://github.com/ITlusions/ITL.Matrix.Synapse): Matrix homeserver (Synapse), Element Web, Sydent, landing/well-known pages, `matrix` namespace.
- [`ITL.MatrixAuthService`](https://github.com/ITlusions/ITL.MatrixAuthService): MAS (Matrix Authentication Service), OIDC login for the Matrix stack via Keycloak, `matrix-auth` namespace.
- [`ITL.Nextcloud`](https://github.com/ITlusions/ITL.Nextcloud): self-hosted Nextcloud, `nextcloud` namespace.
- [`ITL.Openproject.fork`](https://github.com/ITlusions/ITL.Openproject.fork): self-hosted OpenProject (ITL fork, custom licence module, private repo), `openproject-lab` namespace (lab release; the plain `openproject` namespace is an empty leftover from an earlier naming attempt - cleanup candidate). First real consumer of SPIRE-issued mTLS to its own database - see that repo's docs. Its `admin-sync` CronJob's last two scheduled runs failed (noticed 2026-10-31, not yet investigated).

**`ITL.CNPG.Cluster`** (https://github.com/ITlusions/ITL.CNPG.Cluster): CloudNativePG operator, `cnpg-system` namespace. Six managed `Cluster` CRs as of 2026-10-31, all healthy: `forgejo-db` (`forgejo`), `mas-db` (`matrix-auth`), `matrix-synapse-db` (`matrix`), `nextcloud-db` (`nextcloud`), `openproject-db` (`openproject-lab`), and `spire-postgres` (`itl-spire` - SPIRE server's own HA datastore, added 2026-10-31). `itl-keycloak`'s own Postgres still runs as a plain StatefulSet, not through CNPG.

## 2. Network

- [2.2 VPN MTU optimization](2-network/2.2-vpn-mtu-optimization.md): MTU and MSS tuning for the ISP VPN.

## 3. Authentication

- [3.1 GitHub authentication](3-authentication/3.1-github-authentication.md): GitHub login through Keycloak.
- [3.2 Emergency access](3-authentication/3.2-emergency-access.md): break-glass procedures.
- [3.3 Hubble UI OIDC plan](3-authentication/3.3-hubble-ui-oidc-plan.md): internal exposure and Keycloak login for Hubble UI. Planned, not yet implemented.
- [3.4 Personas and roles](3-authentication/3.4-personas-and-roles.md): who gets what, mapped to Keycloak groups and each app's role model. Draft, no real people assigned yet.
- [3.5 Keycloak governance model](3-authentication/3.5-keycloak-governance-model.md): the authoritative, cluster-wide groups/roles/naming convention - groups as cohort, roles as grant, clients as credential. Applied concretely to Forgejo in `ITL.Forgejo`'s own `docs/4-org-rbac/4.2-keycloak-governance.md`, which cross-links back here rather than duplicating it.

## 4. Storage

- [4.1 Storage classes](4-storage/4.1-storage-classes.md): the storage classes and how to choose one. The eight currently-deployed classes ship from [`ITL.Longhorn`](https://github.com/ITlusions/ITL.Longhorn)'s `templates/storageclasses/`, not this repo's `manifests/storageclasses/`.

## 5. GPU

- [5.1 GPU overview](5-gpu/5.1-gpu-overview.md): what the GPU setup covers.
- [5.2 AMD installation](5-gpu/5.2-amd-installation.md): installing the ROCm drivers and the device plugin.
- [5.3 AMD troubleshooting](5-gpu/5.3-amd-troubleshooting.md): the common issues, numbered 1 to 6.
- [5.4 GPU detection quick fix](5-gpu/5.4-gpu-detection-quick-fix.md): a short fix when GPUs aren't detected.

## 6. Operations

- [6.1 Backup strategy](6-operations/6.1-backup-strategy.md): what to back up, and the etcd snapshot procedure.
- [6.2 Keycloak restore plan](6-operations/6.2-keycloak-restore.md): the database dump and realm exports, what they restore, and the steps.

## 7. Applications

Docs for an application that's substantial enough to need more than the one-line bullet under "Applications (separate repos)" above. Most apps don't have a numbered section; the absence of one isn't a gap.

- [7.1 Forgejo](7-applications/7.1-forgejo/7.1-forgejo.md): entry point - links to the [user](7-applications/7.1-forgejo/7.1.1-guides/7.1.1.1-user-guide.md), [developer](7-applications/7.1-forgejo/7.1.1-guides/7.1.1.2-developer-guide.md) and [platform admin](7-applications/7.1-forgejo/7.1.1-guides/7.1.1.3-platform-admin-guide.md) guides, plus the deeper technical reference below.
- [7.1.2.1 CI integrations](7-applications/7.1-forgejo/7.1.2-reference/7.1.2.1-ci-integrations.md): the `CIIntegration` CRD, what it automates, and which repos currently use it.
- [7.1.2.2 Org RBAC](7-applications/7.1-forgejo/7.1.2-reference/7.1.2.2-group-role-mapping-plan.md): the `OrgRbac` CRD - **built and live**, Keycloak groups to Forgejo org/team membership, for both `ITlusions` and `SPOTinfo`.
- [7.1.3 How-to's](7-applications/7.1-forgejo/7.1.3-how-tos/): short, task-only recipes (login, grant access, onboard CI, create an org, trigger a reconciler, pip install) - no background, just the steps.

## 0. Historical

Records of the pre-rebuild Ubuntu cluster. They're kept for reference and aren't current.

- [0.1 Cluster capabilities (Ubuntu)](0-historical/0.1-cluster-capabilities-ubuntu.md)
- [0.2 MetalLB analysis (Ubuntu)](0-historical/0.2-metallb-analysis-ubuntu.md)

## Manifests and scripts

These aren't documents, but the docs refer to them.

- `manifests/metallb/`: the VLAN 99 IP pool, the BGP peer, and the advertisement.
- `manifests/external-dns/values-internal.yaml`: external-dns for the internal zone.
- `manifests/storageclasses/`: the storage class manifests.
- `scripts/cluster/deploy_talos.py`: the unattended Talos deployment, with `deploy.env.example` as its settings.
- `scripts/pxe/build_ipxe.py`: builds the iPXE USB image, with the boot menu and the banner embedded.
- `scripts/pxe/make_node_configs.py`: makes the per-node machine configs for the PXE config server.
- `scripts/pxe/`: the iPXE boot menu and the node config helper.

Git-ignored: `backups/` (exports and database dumps), `scripts/cluster/generated/` (cluster secrets and the kubeconfig), and `scripts/cluster/deploy.env`.
