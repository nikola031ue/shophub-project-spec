# ShopHub project

ShopHub is a platform where users create their own online shops on Kubernetes. Each shop
takes payment in a crypto token on a public testnet. This repository brings the project
together: each of the six repositories is a git submodule pinned to the commit described
here. Requirements come from [`shophub-specs/docs/ShopHub.md`](https://github.com/nikola031ue/shophub-specs/blob/e722f248eee5531b06429d338ed75d624c5f23cb/docs/ShopHub.md) (in Serbian).

```bash
git clone --recurse-submodules https://github.com/nikola031ue/shophub-project-spec.git
```

| Submodule | Repository | Pinned at | What it holds |
|---|---|---|---|
| `shophub` | [shophub-spec](https://github.com/nikola031ue/shophub-spec/tree/e9cfd1aa2c0177d0f4f7f18caab32c673b147bb7) | `v0.5.1` | ShopHub panel: Angular frontend, .NET API |
| `shop` | [shop-spec](https://github.com/nikola031ue/shop-spec/tree/22ac951b8fc825623c75e5dda2176a286a15aed9) | `v0.5.3` | Shop application: Angular frontend, .NET API |
| `shop-operator` | [shop-operator-spec](https://github.com/nikola031ue/shop-operator-spec/tree/680428a56986b6db7826860bcd7cabe81099fab0) | `v0.5.0` + 6 commits | Go/kubebuilder operator for the `Shop`, `Wallet` and `DiscordChannel` CRDs |
| `helm-charts` | [helm-charts-spec](https://github.com/nikola031ue/helm-charts-spec/tree/7ef356a48901204ec11eb3c042e04688e48a327a) | `main` | Helm charts the project writes (Requirement 5.3) |
| `kube-state` | [kube-state-spec](https://github.com/nikola031ue/kube-state-spec/tree/b9ddbfb1ec6e4dd0414d2385b2cf4b8cf109a162) | `main` | Desired cluster state and `bring-up.sh` (Requirement 5.3) |
| `shophub-specs` | [shophub-specs](https://github.com/nikola031ue/shophub-specs/tree/e722f248eee5531b06429d338ed75d624c5f23cb) | `main` | Requirements, constitution, specs 001–007 |

In this README, paths start with the submodule folder, for example `shop/src/Shop.Api/…`.

## Architecture

```text
 browser ──HTTPS──► Traefik (traefik)
                     ├─ shophub.localhost ─────► ShopHub (shophub) ── its own PostgreSQL (CNPG)
                     │                              │ creates Shop, Wallet and DiscordChannel through the Kubernetes API
                     │                              ▼
                     │                           shop-operator (shop-operator-system) ──► Discord API
                     │                              │ per shop: Deployment, Service, Ingress, NetworkPolicy,
                     │                              │ Secrets, database (CNPG Cluster or Redis), dashboard, alert route
                     │                              ▼                                   ──► Sepolia RPC
                     ├─ <shop>.shops.localhost ─► Shop app (shops), 2 or 3 replicas
                     └─ grafana.localhost ──────► Grafana (monitoring)
```

- **ShopHub** (`shophub`, namespace `shophub`). Owners register, sign in and manage their
  shops. Its API never runs a shop itself. It creates the operator's resources in the `shops`
  namespace, with a Role limited to that namespace, and keeps its own records in a CNPG
  PostgreSQL database. A reconciler (`shophub/src/ShopHub.Api/Shops/Reconciler.cs`) recreates
  resources that drift from those records.
- **Shop** (`shop`, namespace `shops`). One deployment per shop. It has an admin area
  (items, orders, payments) and a storefront (search, cart, checkout with MetaMask). The same
  image runs on PostgreSQL or Redis behind one store interface
  (`shop/src/Shop.Api/Storage/IShopStore.cs`).
- **shop-operator** (`shop-operator`, namespace `shop-operator-system`) runs three CRDs in
  group `shophub.io/v1alpha1`:
  - `Shop`: name, availability (`standard` = 2 replicas, `high` = 3), database
    (`standard` = PostgreSQL through CNPG, `light` = Redis through the OT redis-operator), and
    references to a `Wallet` and a `DiscordChannel`.
  - `Wallet`: a payout address. Either the user registers an existing Sepolia address, or the
    operator generates a key into a Secret. The operator also watches the chain for payments
    to the address.
  - `DiscordChannel`: creates a channel on the project's Discord server and stores its webhook
    in a Secret, which the shop's alert route uses.
- **Database operators.** CloudNativePG (`cnpg-system`) runs the PostgreSQL databases, for
  ShopHub and for `standard` shops. The OT redis-operator (`redis-operator`) runs Redis for
  `light` shops. Both are installed from their projects' published charts at pinned versions.
- **Observability** (namespace `monitoring`). kube-prometheus-stack provides Prometheus,
  Alertmanager, Grafana, kube-state-metrics and node-exporter. Loki stores logs, collected by
  Alloy, and Tempo stores traces. ShopHub and every shop send traces over OTLP. Traefik's
  access log feeds the traffic panels. The operator creates a dashboard and an
  `AlertmanagerConfig` for every shop. Platform and cluster alerts go to the maintainers'
  `platform-alerts` Discord channel (release `shophub-discord`).
- **Payments.** Orders are paid in mUSDT, a 6-decimal ERC-20 test token deployed for this
  project on Sepolia (chain 11155111). The token's source is `shop-operator/contracts/MockUSDT.sol`
  and its address is in `kube-state/clusters/local/shop-operator/values.yaml`. The buyer pays
  from MetaMask, and the storefront can mint test mUSDT. The operator reads `Transfer` events
  for every Wallet (`shop-operator/internal/chain/watcher.go`) and reports them to the shop,
  which marks the order paid. The RPC endpoint URL contains an API key, so it lives in a
  hand-made Secret.
- **Images and charts** are published to GHCR (`ghcr.io/nikola031ue/…` and
  `oci://ghcr.io/nikola031ue/charts/…`). The cluster is Docker Desktop Kubernetes, and
  `kube-state/bring-up.sh` installs everything with Helm. There is no GitOps controller.

## Requirements → where they are implemented

Status: **Met**; **Met, optional part not done**; **Deviation** (recorded in the constitution).

### ShopHub (1.x)

| Req. | What | Where | Status |
|---|---|---|---|
| 1.1 | Registration and sign-in before the panel | Pages: `shophub/src/ShopHub.Web/src/app/auth/` (`register.ts`, `signin.ts`, `guards.ts`). API: `shophub/src/ShopHub.Api/Accounts/AccountEndpoints.cs`, `Accounts.cs`. Sessions, lockout and rate limits: `shophub/src/ShopHub.Api/Auth/` | Met, optional part not done: Web3 wallet sign-in (optional) not implemented |
| 1.2 | Create a shop (name, availability `standard`/`high`, payout wallet, database `standard`/`light`) and deploy it with the operator's CRDs | Form: `shophub/src/ShopHub.Web/src/app/shops/shop-create.ts`. API: `shophub/src/ShopHub.Api/Shops/ShopEndpoints.cs`. Shop, Wallet and DiscordChannel written in `shophub/src/ShopHub.Api/Shops/KubeGateway.cs`. Drift recovery: `Reconciler.cs` | Met |
| 1.2 | Open the shop in a new tab, change its settings, delete it | `shophub/src/ShopHub.Web/src/app/shops/shop-list.ts`, `shop-edit.ts`, `shop-delete.ts`, `admin-password.ts` (shows the shop admin password) | Met |
| 1.2 | Databases through their operators | `shop-operator/internal/resources/resources.go`: a CNPG `Cluster` or an OT `Redis` per shop. Operators: `kube-state/clusters/local/cnpg/`, `kube-state/clusters/local/redis-operator/` | Met |

### Shop (2.x)

| Req. | What | Where | Status |
|---|---|---|---|
| 2.1 | Admin adds, edits and deletes items (name, quantity in stock, price) | Page: `shop/src/Shop.Web/src/app/admin/items.ts`. API: `shop/src/Shop.Api/Endpoints/Admin.cs`. Model: `shop/src/Shop.Api/Domain/Item.cs`, `Money.cs`. Admin sign-in: `shop/src/Shop.Api/Auth/AdminAuth.cs` | Met |
| 2.2 | Admin lists orders | `shop/src/Shop.Web/src/app/admin/orders/orders.ts`, `shop/src/Shop.Api/Endpoints/Admin.cs` (orders, payments) | Met |
| 2.3 | Customer searches items and adds them to the cart | `shop/src/Shop.Web/src/app/store/storefront.ts` (search, paging), `cart.ts`, `cart-page.ts`; `shop/src/Shop.Api/Endpoints/Public.cs` | Met |
| 2.4 | Pay for the cart in crypto on a testnet with a Web3 wallet | MetaMask: `shop/src/Shop.Web/src/app/store/wallet.ts`, `order-page.ts`, `shared/eip1193.ts`. Orders and payments: `shop/src/Shop.Api/Domain/Order.cs`, `Payments.cs`, `shop/src/Shop.Api/Payments/ExpiryJob.cs`, `shop/src/Shop.Api/Endpoints/Internal.cs` (chain events from the operator). Chain watcher: `shop-operator/internal/chain/`. Token: `shop-operator/contracts/` (mUSDT on Sepolia) | Met |

### Kubernetes (3.x)

| Req. | What | Where | Status |
|---|---|---|---|
| 3.1 | CRDs `Shop` (2 or 3 replicas), `DiscordChannel`, `Wallet` | Types: `shop-operator/api/v1alpha1/` (`shop_types.go`, `discordchannel_types.go`, `wallet_types.go`). Controllers: `shop-operator/internal/controller/`. Discord client: `shop-operator/internal/discord/`. Key generation for generated wallets: `shop-operator/internal/wallet/`. CRD manifests: `shop-operator/config/crd/bases/` | Met |
| 3.2 | Helm chart that deploys the operator and installs its CRDs | `helm-charts/charts/shop-operator/` (`templates/crds.yaml`, `deployment.yaml`, `rbac.yaml`, `admission-policy.yaml`) | Met |
| 3.3 | ShopHub Helm chart that uses the operator's CRDs and prometheus-stack | `helm-charts/charts/shophub/`: the app, its CNPG database, Ingress, and a Role on `shophub.io` resources in `shops`. Its `charts/monitoring/` subchart holds the dashboards, alert rules and ServiceMonitor for kube-prometheus-stack. Platform alert channel: `helm-charts/charts/shophub-discord/` | Met |

### Observability (4.1)

| What | Where | Status |
|---|---|---|
| Metrics, logs and traces for every shop, shown on Grafana | Stack: `kube-state/clusters/local/monitoring/`, `loki/`, `alloy/`, `tempo/`. Shop metrics and tracing: `shop/src/Shop.Api/Observability/`. PodMonitors: `helm-charts/charts/shop-operator/templates/monitoring.yaml` | Met |
| A dashboard per shop | Template: `helm-charts/charts/shop-operator/files/shop-dashboard.json`. The operator creates one per shop in `shop-operator/internal/resources/monitoring.go` | Met |
| CPU, memory, file system, network; requests, 2xx/3xx, 4xx/5xx and 404 by path over 24 h; unique visitors; traffic in GB | Panels in the per-shop dashboard template above. Request counts come from Traefik's access log in Loki | Met |
| Only maintainers can open Grafana | Anonymous access is off and the sign-in is a hand-made Secret (`kube-state/clusters/local/monitoring/values.yaml`). ShopHub has no link to Grafana | Met, optional part not done: per-owner Grafana access (optional) not implemented |
| Alerts to the shop's own Discord channel | The operator creates a per-shop `AlertmanagerConfig` that sends to the channel's webhook Secret (`shop-operator/internal/resources/monitoring.go`). Rules: `helm-charts/charts/shophub/charts/monitoring/templates/rules.yaml` (group `shops`) | Met |
| Cluster metrics and cluster alerts | node-exporter and kube-state-metrics from kube-prometheus-stack. Platform dashboard: `helm-charts/charts/shophub/charts/monitoring/dashboards/platform.json`. Rules in groups `cluster`, `platform` and `monitoring` of the same `rules.yaml`, sent to `platform-alerts` (`helm-charts/charts/shophub-discord/templates/alertmanagerconfig.yaml`) | Met |

### DevOps (5.1–5.3)

| Req. | What | Where | Status |
|---|---|---|---|
| 5.1 | Trunk-based development, linear history | Every repository works on `main` only, with squash merges. The five code repositories and `shophub-specs` protect `main`, require linear history and block force pushes. There is no `develop` branch under trunk-based development | Met |
| 5.1 | A PR needs a team member's approval | Solo project: 0 required approvals, with a self-review and required CI instead (`shophub-specs/.specify/memory/constitution.md`, deviation D-1) | Deviation D-1 |
| 5.1 | PR pipeline that builds and runs unit and integration tests, and blocks the merge if it fails | `.github/workflows/ci.yaml` in `shophub`, `shop` and `shop-operator`; `helm-charts/.github/workflows/charts.yaml`; `kube-state/.github/workflows/validate.yaml`. Their checks are required in branch protection (see each repository's README) | Met |
| 5.1 | Conventional Commits | `.github/workflows/pr-title.yaml` in every code repository calls the shared check in `helm-charts/.github/workflows/reusable-pr-title.yaml`. Squash merges land with the PR title | Met |
| 5.1 | One repository per microservice | `shophub`, `shop` and `shop-operator` each have their own repository | Met |
| 5.2 | CI builds and runs unit and integration tests with Testcontainers | `ci.yaml` jobs `lint`, `test` and `image`. Testcontainers (PostgreSQL, Redis, K3s): `shop/tests/Shop.Api.Tests/Integration/`, `shophub/tests/ShopHub.Api.Tests/Integration/`. The operator uses envtest and anvil: `shop-operator/internal/controller/`, `shop-operator/internal/chain/` | Met |
| 5.2 | Container image published with Semantic Versioning | `ci.yaml` job `release`: a `vX.Y.Z` tag on `main` publishes `ghcr.io/nikola031ue/<app>:X.Y.Z` and refuses to overwrite an existing version | Met |
| 5.3 | `helm-charts` layout | `helm-charts/charts/{shop,shop-operator,shophub,shophub-discord}/`, checked by `helm-charts/.github/scripts/check-layout.sh`. `charts/shop` is a placeholder, because the operator deploys shops, not Helm | Met |
| 5.3 | `kube-state` layout | `kube-state/clusters/local/cluster.yaml` and one folder per release with exactly `helm.yaml` and `values.yaml`, checked by `kube-state/.github/scripts/check-layout.sh`. The `helm.yaml` files are Flux objects, so Flux can adopt them later (the GitOps tool itself is optional and not used) | Met |

## Bringing the cluster up

The full reference is `kube-state/README.md`. In short:

1. **Prerequisites.** Docker Desktop with Kubernetes enabled (context `docker-desktop`),
   `helm` ≥ 3.8, `kubectl`, `yq` v4, `jq` and `mkcert`. On Windows, use Git Bash.
2. **Hand-made Secrets, once per cluster.** These are never in git. `bring-up.sh` checks that
   they exist, without reading them, and stops with exit code 7 and the steps to create any
   that are missing (`kube-state/clusters/local/cluster.yaml`, `requiredSecrets`):

   | Secret | Namespace | For |
   |---|---|---|
   | `shophub-tls` | `traefik` | mkcert certificate for `shophub.localhost`, `*.shops.localhost` and `grafana.localhost` |
   | `shop-operator-discord` | `shop-operator-system` | Discord bot token |
   | `shop-operator-rpc` | `shop-operator-system` | Sepolia RPC endpoint URL (contains an API key) |
   | `monitoring-grafana` | `monitoring` | Grafana sign-in |

3. **Run** from the submodule:

   ```bash
   kubectl config use-context docker-desktop
   cd kube-state
   ./bring-up.sh
   ```

   It installs the releases in `releaseOrder` with `helm upgrade --install --wait`, using the
   OCI charts at the versions pinned in each `helm.yaml`. It waits for each release's CRDs, and
   skips releases that are already up to date. It refuses any other kube context and never runs
   `kubectl apply/create/delete`. Running it again with no changes reports every release
   `unchanged`.
4. **Open** `https://shophub.localhost`, register and create a shop. It appears at
   `https://<shop>.shops.localhost`. Maintainers open Grafana at `https://grafana.localhost`.

Pinned in this snapshot: ShopHub image `0.5.1` (chart `shophub` 0.6.2), operator chart
`shop-operator` 0.6.3 (operator `0.5.0`, shop image `0.5.3`), `shophub-discord` 0.3.0. The
releases the project doesn't write are pinned in `kube-state/.github/upstream-charts.yaml`.

Shops, wallets and Discord channels are runtime state. They are created only through ShopHub
and never stored in `kube-state` (constitution Principle V). Delete a shop through ShopHub,
not with `kubectl delete`. The operator chart's admission policy refuses a Shop delete that
ShopHub didn't request.

## Demo video

[Demo video (MP4, 152 MB)](https://github.com/nikola031ue/shophub-project-spec/releases/download/demo-2026-12-04/Demo.mp4).
It's attached to the [`demo-2026-12-04` release](https://github.com/nikola031ue/shophub-project-spec/releases/tag/demo-2026-12-04)
because GitHub doesn't accept files over 100 MB in the repository.

![ShopHub panel with MetaMask on Sepolia](Shop%20hub%201.png)

## Known limitations

| ID | Limitation | Source |
|---|---|---|
| 004 D-4 | **Deleting a Shop deletes its data.** Found in spec 004: when a Shop was deleted by hand, ShopHub recreated it within seconds, but empty, because the operator had already removed its database volume and Secrets with it. Drift recovery restores the resource, not the data. Spec 005 added a guard: the `shop-operator-shop-delete-guard` admission policy refuses a Shop delete unless ShopHub marked the Shop for deletion. The guard doesn't cover Kubernetes' own cleanup (namespace deletion, garbage collection) or anyone allowed to set ShopHub's annotation, and a Shop deleted that way loses its data | `shophub-specs/specs/004-shophub-platform/plan.md`, `specs/005-crypto-payments/contracts/operator.md` |
| 006 R-2 | **No alert on OOM kills or pod restarts.** The per-shop dashboard shows restarts over 24 h, but no rule fires on them | `shophub-specs/specs/006-observability/plan.md` |
| 007 F-12 | **The operator can start new shop pods while the shop is being deleted.** During one deletion, the shop's Deployment got a new ReplicaSet whose pods failed on the admin Secret that had already been removed. Garbage collection cleaned everything up within seconds. A Shop has no finalizer, and the likely cause (unverified) is a reconcile that works on a cached Shop | `shophub-specs/specs/007-ci/plan.md` |
| 007 F-2 | **kube-state `e2e` is flaky.** It reads Prometheus through a port-forward after a fixed 2-second wait and treats an empty answer as "no data". It failed once and passed on the re-run | `shophub-specs/specs/007-ci/plan.md`, `spec.md` |
| D-1 | **Solo development, 0 approvals.** Requirement 5.1 asks for every PR to be approved by a team member. With one developer this isn't met. Each PR gets a self-review of the full diff and must pass the required CI checks before merge | `shophub-specs/.specify/memory/constitution.md` |

Each spec's `plan.md` and the README of each repository list further, smaller limitations.
