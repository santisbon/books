# Books

Helm chart for [BookOrbit](https://bookorbit.app), a self-hosted e-book management application. Great for a homelab running [MicroK8s](https://canonical.com/microk8s) + [MicroCeph](https://canonical.com/microk8s/docs/how-to-ceph) cluster.

By default it targets a Kubernetes cluster with the Ceph RBD storage class and Gateway API HTTPRoute ingress. It supports optional access from the internet via a [Cloudflare Tunnel](CLOUDFLARE.md).

## Table of Contents

- [Architecture](#architecture)
- [TL;DR](#tldr)
- [Prerequisites](#prerequisites)
- [Install](#install)
  - [First-time setup](#first-time-setup)
  - [Key config values:](#key-config-values)
  - [Upstream variables not exposed](#upstream-variables-not-exposed)
  - [Low-powered nodes](#low-powered-nodes)
  - [Optional features](#optional-features)
  - [HPA](#hpa)
- [Publishing the chart](#publishing-the-chart)
  - [OCI registry (recommended)](#oci-registry-recommended)
    - [MicroK8s built-in registry](#microk8s-built-in-registry)
    - [GitHub Container Registry (GHCR)](#github-container-registry-ghcr)
  - [Classic HTTP chart repository (e.g. GitHub Pages)](#classic-http-chart-repository-eg-github-pages)
  - [Versioning](#versioning)
- [Data and backups](#data-and-backups)
  - [Backup](#backup)
  - [Restore](#restore)
- [Upgrading](#upgrading)
  - [Routine upgrade](#routine-upgrade)
  - [Before upgrading, check the upstream release](#before-upgrading-check-the-upstream-release)
  - [PostgreSQL major version upgrade](#postgresql-major-version-upgrade)
- [Uninstall](#uninstall)
  - [Switching install source (e.g. local → MicroK8s registry → GHCR)](#switching-install-source-eg-local--microk8s-registry--ghcr)
  - [Cloudflare Tunnel cleanup](#cloudflare-tunnel-cleanup)
- [Health monitoring](#health-monitoring)
- [Rotating secrets](#rotating-secrets)
  - [Feature encryption keys](#feature-encryption-keys)
- [Glossary](#glossary)

## Architecture

![Arch diagram](books-architecture.drawio.svg)

## TL;DR

You can install the chart from source, publish to your own registry and install from there, or install from my registry:
```bash
bash scripts/gen-secrets.sh

VERSION= # choose a version to deploy

helm upgrade --install bookorbit oci://ghcr.io/santisbon/charts/bookorbit \
  --version $VERSION \
  --namespace bookorbit --create-namespace \
  --set config.appUrl="https://books.internal" \
  --set 'httpRoute.hostnames[0]=books.internal' \
  --set persistence.books.storageClass=ceph-rbd \
  --set persistence.data.storageClass=ceph-rbd \
  --set postgres.persistence.storageClass=ceph-rbd \
  -f my-secrets.yaml
```

For access from the internet you can use a Cloudflare Tunnel and your own domain:
```sh
helm upgrade --install bookorbit oci://ghcr.io/santisbon/charts/bookorbit \
  --version $VERSION \
  --namespace bookorbit --create-namespace \
  --set config.appUrl=https://$APP_DOMAIN \
  --set 'httpRoute.hostnames[0]=books.internal' \
  --set persistence.books.storageClass=ceph-rbd \
  --set persistence.data.storageClass=ceph-rbd \
  --set postgres.persistence.storageClass=ceph-rbd \
  -f my-secrets.yaml
  --set cloudflare.enabled=true \
  --set cloudflare.tunnelId=$TUNNEL_ID \
  --set cloudflare.hostname=$APP_DOMAIN \
```

You can edit your `/etc/hosts` to point `books.internal` to a k8s node LAN IP for access within your local network. For access from the internet see `CLOUDFLARE.md`.

To create a backup:

```bash
cp backup-config.yaml.example backup-config.yaml
# fill in your S3 profile, bucket, and namespace, then:
bash scripts/backup.sh
```

## Prerequisites

- Helm
- A Kubernetes cluster with `gateway.networking.k8s.io` CRDs and a provisioned Gateway (the MicroK8s `ingress` addon satisfies both, providing a `traefik-gateway` Gateway in the `ingress` namespace)
- A StorageClass for the data PVCs (defaults to `ceph-rbd`; set `persistence.books.storageClass`, `persistence.data.storageClass`, and `postgres.persistence.storageClass` to use a different one)
- A kubeconfig pointing at the cluster. If you're running Helm from a machine that is not a cluster node, copy the kubeconfig from any node and replace the loopback address with the node's LAN IP or host name. Set `NODE` to that node and `NODE_USER` to the login user on it (`ubuntu` on a stock MicroK8s install):

  ```bash
  NODE=       # host name or LAN IP of any cluster node
  NODE_USER=ubuntu

  ssh $NODE_USER@$NODE "microk8s config" \
    | sed "s/127.0.0.1/$NODE/" \
    > ~/.kube/microk8s.yaml
  export KUBECONFIG=~/.kube/microk8s.yaml
  ```

  To avoid setting `KUBECONFIG` in every shell session, add the export to your `~/.bashrc` or `~/.zshrc`, or merge it into your existing `~/.kube/config`. Don't redirect the merged output directly back into `~/.kube/config`. The shell truncates that file to set up the redirect before `kubectl` runs, so `kubectl` ends up reading an already-empty file for that half of the merge and silently drops everything that was in it. Write to a temp file first, then move it into place once the merge is done:

  ```bash
  KUBECONFIG=~/.kube/config:~/.kube/microk8s.yaml \
    kubectl config view --flatten > /tmp/kubeconfig-merged.yaml \
    && mv /tmp/kubeconfig-merged.yaml ~/.kube/config
  ```

  If instead you reach the cluster through a wrapper that runs `kubectl` and `helm` on a node over SSH (so there is no workstation kubeconfig at all), substitute that wrapper for `kubectl` and `helm` in every command below. `scripts/backup.sh` has a `KUBECTL` environment variable for this. Two consequences worth knowing: files referenced by `-f` must be readable *on the node running the command*, not on your workstation, so install from an OCI reference with `--reset-then-reuse-values` rather than a local chart directory and a local `-f my-secrets.yaml`; and any command piping local data in (`gunzip -c ... | kubectl exec -i`) only works if the wrapper passes stdin through.

## Install

Run the script to generate `my-secrets.yaml` with random credentials as shown in the TL;DR section.

**Install directly from this repository** when you have the source checked out locally and are deploying to a single cluster you manage yourself. This is the simplest path: no packaging or publishing step required, and changes to the chart take effect on the next Helm installation command.

Credentials must be provided at install time. Use a values file (keep it out of source control) rather than `--set` flags so they don't appear in your shell history.

This creates `my-secrets.yaml` (gitignored) with random values for `postgresPassword`, `jwtSecret`, and `setupBootstrapToken`. Re-running the script is a no-op if the file already exists, so existing credentials are never accidentally rotated.

Then install, setting `config.appUrl` and the HTTPRoute hostname via `--set`:

```bash
helm upgrade --install bookorbit ./charts/bookorbit \
  --namespace bookorbit --create-namespace \
  --set config.appUrl="http://books.internal" \
  --set 'httpRoute.hostnames[0]=books.internal' \
  -f my-secrets.yaml
```

**Publish the chart to a registry or repository** (see [Publishing the chart](#publishing-the-chart)) when you need to share it across multiple clusters, teams, or CI/CD pipelines, or when you want to pin deployments to a specific released version rather than whatever is currently on disk.

**Local network access by hostname:** Set a hostname and add a corresponding entry to `/etc/hosts` on any machine that needs to reach it. This allows running multiple apps on the same cluster. Each app gets its own hostname pointing to the same IP, and Traefik reads the `Host` header to route each request to the correct service. Any node's IP works since Traefik runs as a DaemonSet on every node.

```
# /etc/hosts
192.168.1.100  books.internal
```

**Exposing to the internet without port forwarding:** Use [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/) (`cloudflared`), which opens an outbound-only connection from your network to Cloudflare's edge. No open inbound ports or router configuration needed. It's free, works with a custom domain you manage in Cloudflare, and handles HTTPS automatically. Run `cloudflared` as a service on the MicroK8s node pointing at the node's LAN IP and port, and set `httpRoute.hostnames` to your Cloudflare-managed domain. As an alternative, [ngrok](https://ngrok.com) is simpler to set up but the free tier assigns a random URL that changes every time the agent restarts.

### First-time setup

On first access BookOrbit will prompt for your `SETUP_BOOTSTRAP_TOKEN` to create an admin account. After setup is complete the token is no longer used.

### Key config values:

| Value | Default | Description |
|---|---|---|
| `image.tag` | `"3.11.0"` | BookOrbit image tag |
| `replicaCount` | `1` | App replicas. Only `0` or `1` are meaningful; set `0` to hold the app down across a `helm upgrade` |
| `config.appUrl` | `""` | Required: full URL BookOrbit is served from |
| `config.clientUrl` | `""` | CORS origin when the frontend is served from a different domain; empty falls back to `appUrl` |
| `config.timezone` | `"UTC"` | IANA timezone. Reading streaks, daily statistics, and calendar dates are bucketed by this |
| `config.nodeMaxOldSpaceSize` | `2048` | Node.js heap limit in MB; keep below the container memory limit. Override to `512` on memory-constrained nodes, see [Low-powered nodes](#low-powered-nodes) |
| `config.libraryBrowseRoot` | `""` | Top of the folder picker when creating a library; empty resolves to `/`. Set `/books` to show only the library volume |
| `config.bookDockPath` | `""` | Staging folder for manual imports and fulfilled requests; empty resolves to `/data/book-dock`, see [Optional features](#optional-features) |
| `config.disableLocalAuth` | `false` | Require OIDC and disable password sign-in, see [Optional features](#optional-features) |
| `config.oidcAllowLocalIssuers` | `false` | Allow OIDC issuer URLs that resolve to private addresses |
| `config.extraCaCerts.configMap` | `""` | ConfigMap holding a PEM CA bundle to trust for outbound TLS, see [Optional features](#optional-features) |
| `config.extraCaCerts.key` | `ca-bundle.pem` | Key in that ConfigMap; becomes the file name `NODE_EXTRA_CA_CERTS` points at |
| `config.cspAllowCloudflareInsights` | `false` | Allow the Cloudflare Web Analytics beacon in the CSP |
| `config.fixPermissions` | `true` | Let the entrypoint chown the data volume to `puid`/`pgid` on start |
| `process.puid` | `1000` | UID the BookOrbit process runs as |
| `process.pgid` | `1000` | GID the BookOrbit process runs as (also sets `fsGroup`) |
| `resources.limits.memory` | `3Gi` | Container memory limit; prevents a node-wide OOM. Override to `768Mi` on memory-constrained nodes, see [Low-powered nodes](#low-powered-nodes) |
| `resources.requests.cpu` | `250m` | CPU request |
| `resources.requests.memory` | `1Gi` | Memory request. Override to `512Mi` on memory-constrained nodes, see [Low-powered nodes](#low-powered-nodes) |
| `httpRoute.enabled` | `true` | Create the Gateway API HTTPRoute for local network access |
| `httpRoute.parentRefs` | `traefik-gateway / ingress` | Gateway the HTTPRoute attaches to |
| `httpRoute.hostnames` | `[]` | Hostnames to match (empty = all) |
| `credentials.postgresPassword` | `""` | Required: PostgreSQL password |
| `credentials.jwtSecret` | `""` | Required: JWT signing secret |
| `credentials.setupBootstrapToken` | `""` | Required: one-time setup token |
| `credentials.bookRequestEncryptionKey` | `""` | 64 hex characters. Required before a download client or indexer will save, see [Optional features](#optional-features) |
| `credentials.emailEncryptionKey` | `""` | Encrypts stored SMTP credentials |
| `credentials.migrationEncryptionKey` | `""` | Encrypts stored migration source credentials |
| `credentials.aiEncryptionKey` | `""` | 64 hex characters. Required before an AI provider's API key will save, see [Optional features](#optional-features) |
| `credentials.readAloudWorkerToken` | `""` | At least 16 characters. Required when `readAloud.enabled` is `true` |
| `credentials.existingSecret` | `""` | Use a pre-existing Secret instead |
| `postgres.enabled` | `true` | Deploy bundled PostgreSQL |
| `postgres.image.tag` | `pg18` | pgvector image tag. Changing the major version requires a dump and restore, see [Upgrading](#postgresql-major-version-upgrade) |
| `postgres.host` | `""` | External DB host (when `postgres.enabled=false`) |
| `persistence.books.storageClass` | `ceph-rbd` | StorageClass for the books PVC |
| `persistence.books.size` | `10Gi` | Books PVC size |
| `persistence.data.storageClass` | `ceph-rbd` | StorageClass for the data PVC |
| `persistence.data.size` | `1Gi` | Data PVC size |
| `persistence.downloads.enabled` | `false` | Mount a download directory shared with a download client, see [Optional features](#optional-features) |
| `persistence.downloads.mountPath` | `/downloads` | Where the downloads volume is mounted in the pod |
| `persistence.downloads.storageClass` | `cephfs` | StorageClass for the downloads PVC; must support `ReadWriteMany` |
| `persistence.downloads.accessMode` | `ReadWriteMany` | Access mode for the downloads PVC |
| `persistence.downloads.size` | `20Gi` | Downloads PVC size |
| `persistence.downloads.existingClaim` | `""` | Reuse a claim instead of provisioning one; pair with `subPath` to share the books claim |
| `persistence.migrationImport.enabled` | `false` | Mount a read-only volume of migration backups and set `MIGRATION_IMPORT_ROOT` |
| `persistence.migrationImport.mountPath` | `/imports` | Where the migration backups are mounted, and the value of `MIGRATION_IMPORT_ROOT` |
| `postgres.persistence.storageClass` | `ceph-rbd` | StorageClass for the PostgreSQL PVC |
| `postgres.persistence.size` | `5Gi` | PostgreSQL PVC size |
| `readAloud.enabled` | `false` | Add upstream's read-aloud worker as a second container in the BookOrbit pod, see [Optional features](#optional-features) |
| `readAloud.image.tag` | `""` | Worker image tag; empty uses `image.tag` |
| `readAloud.resources` | `{}` | Worker container requests and limits |
| `cloudflare.enabled` | `false` | Deploy the cloudflared Deployment for internet access |
| `cloudflare.tunnelId` | `""` | Required when enabled: tunnel ID from `cloudflared tunnel create` |
| `cloudflare.hostname` | `""` | Required when enabled: public hostname, e.g. `books.yourdomain.com` |
| `cloudflare.credentialsSecret` | `"cloudflared-credentials"` | Secret containing `credentials.json` for the tunnel |
| `cloudflare.image.tag` | `"2026.6.1"` | cloudflared image tag |

### Upstream variables not exposed

Upstream documents its environment variables in `.env.example`, `server/.env.example`, and `docker-compose.yml`, and validates them in `server/src/config/env.validation.ts`. Every variable in that set that the chart does not surface as a value is listed here with the reason, checked against v3.11.0. When a release adds a variable it should end up either in `values.yaml` or in one of these tables, not in neither.

**Compose plumbing, not application variables.** These exist to wire up Docker Compose and have a Kubernetes-native equivalent in the chart.

| Variable | Chart equivalent |
|---|---|
| `APP_IMAGE` | `image.repository` and `image.tag` |
| `APP_PORT` | Publishes a host port; the Service and HTTPRoute do this |
| `BOOKS_HOST_PATH` | Bind mount; the `persistence.books` PVC |
| `PGDATA` | Set on the bundled Postgres in `deployment-postgres.yaml` |
| `KOKORO_IMAGE` | None. Image for upstream's opt-in Kokoro text-to-speech service (compose profile `tts`). The chart does not deploy a speech engine; one is connected in the UI under Settings |
| `COMPOSE_PROFILES` | Turns on upstream's opt-in compose services. `readAloud.enabled` adds the `read-aloud` profile's worker; the `tts` profile's Kokoro has no equivalent |
| `READ_ALOUD_WORKER_IMAGE` | `readAloud.image.repository` and `readAloud.image.tag` |
| `READ_ALOUD_WORKER_URL`, `READ_ALOUD_WORKER_HOST`, `READ_ALOUD_LIBRARY_ROOTS`, `READ_ALOUD_WORK_ROOT` | Set by the chart when `readAloud.enabled` is `true`, to `http://127.0.0.1:8787`, `127.0.0.1`, `/books`, and `/data/read-aloud/jobs`. They follow from how the chart lays out the pod: the app and the worker share the pod's network namespace, and the worker mounts only the books PVC and the data PVC's `read-aloud/` folder |
| `POSTGRES_PASSWORD_FILE`, `JWT_SECRET_FILE`, `SETUP_BOOTSTRAP_TOKEN_FILE`, `DATABASE_URL_FILE`, `EMAIL_ENCRYPTION_KEY_FILE`, `MIGRATION_ENCRYPTION_KEY_FILE`, `BOOK_REQUEST_ENCRYPTION_KEY_FILE`, `AI_ENCRYPTION_KEY_FILE`, `READ_ALOUD_WORKER_TOKEN_FILE`, `GITHUB_RELEASES_TOKEN_FILE` | Each one tells upstream's entrypoint to read the matching variable from a mounted file, for Docker secrets. The chart already injects those variables from its Secret with `secretKeyRef` |

**Baked into the image.** Set with `ENV` in upstream's Dockerfile. The image is built around these values, so the chart leaves them alone.

| Variable | Image value | Why not exposed |
|---|---|---|
| `NODE_ENV` | `production` | Any other value turns on development behavior |
| `PORT` | `3000` | The chart's `containerPort`, Service, and probes are wired to 3000. Changing it means changing all of them together for nothing, since port mapping in Kubernetes happens at the Service |
| `KOREADER_PLUGIN_PATH` | `/app/koreader-plugin/bookorbit.koplugin` | Points at files inside the image |
| `KOBO_CLOUDSCRAPER_PYTHON` | `/opt/bookorbit-python/bin/python` | Same |
| `APP_VERSION` | Build argument | What the app reports as its version; overriding it would misreport |

**Left at upstream defaults.** Optional tuning the chart does not surface. Each is a choice: the default is right for this deployment and a value nobody sets is a value that can be set wrong. If one becomes necessary, add it as a `config.*` value the way the existing ones are done. Defaults are taken from `server/src/config/config.ts`, which in two OIDC cases differs from the comments in upstream's `.env.example`.

| Variable | Upstream default | Why the default holds here |
|---|---|---|
| `HOST` | `0.0.0.0` | The Service and the probes reach the container on its pod IP. Binding to loopback makes the pod unreachable and fails readiness, and no other value gains anything |
| `TRUST_PROXY` | `loopback,linklocal,uniquelocal` | Decides which upstream proxies' `X-Forwarded-*` headers are believed. `uniquelocal` is `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, and `fc00::/7` (from `proxy-addr`, which Fastify uses). The cluster's pod and service ranges are inside it, so the in-cluster cloudflared and Gateway pods are trusted without configuration and the app sees the real client address. It would need setting on a cluster whose pod CIDR falls outside those ranges |
| `DATABASE_URL` | Assembled by the entrypoint from `POSTGRES_*` | The chart sets the parts rather than the URL so the password stays a `secretKeyRef` and is never embedded in a single string. The rejected alternative, a URL in the Secret, would put the host and database name inside the Secret too. An external database is `postgres.enabled=false` plus `postgres.host` |
| `APP_DATA_PATH` | `/data` | The data PVC is mounted there |
| `JWT_EXPIRES_IN`, `JWT_REFRESH_EXPIRES_IN`, `AUTH_REFRESH_ROTATION_GRACE_MS` | `15m`, `7d`, `30000` | Session lifetimes. Nothing about this deployment calls for different ones |
| `FILE_WRITE_DEBOUNCE_MS`, `FILE_WRITE_MAX_CONCURRENT_WRITES` | `3000`, `2` | Metadata write scheduler. Untuned; nothing observed that calls for it |
| `OIDC_STATE_TTL_SECS`, `OIDC_DISCOVERY_CACHE_TTL_SECS`, `OIDC_JWKS_CACHE_TTL_SECS`, `OIDC_CLOCK_TOLERANCE_SECS`, `OIDC_TOKEN_EXCHANGE_TIMEOUT_MS` | `300`, `3600`, `21600`, `30`, `10000` | OIDC protocol timing. The provider itself is configured in the UI, not in values, and these only matter once one exists |
| `SWAGGER_ENABLED` | `false` | Serves the API docs at `/api/docs` on the same hostname as the app. Off upstream, left off |
| `GITHUB_RELEASES_REPO`, `GITHUB_RELEASES_TOKEN` | `bookorbit/bookorbit`, unset | Where the in-app release notes are fetched from. A token only raises GitHub's unauthenticated API rate limit |
| `FFMPEG_PATH`, `FFPROBE_PATH` | `ffmpeg`, `ffprobe` | Both are on `PATH` inside the image |
| `COVER_SLOTS_BACKFILL_MODE` | `background` | How the v3.2.0 split into separate ebook and audiobook covers fills existing books: in the background after startup, synchronously before it (`sync`), or not at all (`skip`). The other two exist for upstream's migration checks and tests |
| `AUDIOLESS_EPUB_MAX_CONCURRENT_BUILDS`, `AUDIOLESS_EPUB_MAX_SOURCE_ENTRIES`, `AUDIOLESS_EPUB_MAX_METADATA_BYTES`, `AUDIOLESS_EPUB_MAX_OUTPUT_BYTES` | `2`, `50000`, `16777216` (16 MiB), `2147483648` (2 GiB) | Limits for rebuilding a read-along EPUB without its narration audio, which happens when KOReader downloads one. Untuned; nothing observed that calls for it |
| `BULK_RUNS_MAX_CONCURRENT` | `3` | How many bulk actions and book moves run at once across the server; each account runs one at a time. A household-sized server never queues enough for it to matter |
| `DJVU_MAX_CONCURRENT`, `DJVU_TIMEOUT_MS`, `DJVU_MAX_SOURCE_BYTES`, `DJVU_CACHE_BYTES` | `2`, `30000`, `268435456` (256 MiB), `67108864` (64 MiB) | Limits for the DjVu reader's `ddjvu` and `djvused` processes. Untuned; nothing observed that calls for it |
| `AUDIO_SCAN_READER` | `builtin` | How library scans read an audio file's length and chapters. `ffprobe` runs ffprobe on every file, which upstream's `server/.env.example` calls several times slower, and ffprobe already reads any file the built-in reader cannot |
| `METADATA_PROVIDER_DIRECTORY_URL` | `https://raw.githubusercontent.com/bookorbit/bookorbit-metadata-providers/main/directory.json` | The list of ready-made metadata providers under Settings > Metadata > Providers > External. BookOrbit fetches it at most once a day, and only when an admin opens that tab. `off` stops the fetch and shows the list that shipped with the release |
| `READ_ALOUD_MAX_OUTPUT_BYTES`, `READ_ALOUD_WORKER_REQUEST_TIMEOUT_MS` | `21474836480` (20 GiB), `30000` | Largest read-aloud EPUB the app accepts from the worker, and how long the app waits for the worker to answer a request (not for a job to finish) |
| `READ_ALOUD_CTC_DEVICE`, `READ_ALOUD_CTC_DTYPE`, `READ_ALOUD_CTC_BATCH_SIZE` | `auto`, `auto`, unset | Read by the worker, not the app. The worker image runs on the CPU only; per upstream's `.env.example`, `cuda` is only for a worker run natively on Linux with CUDA 12 and cuDNN 9 |

Also read by upstream code but not by a running server: `BENCH_*`, `E2E_DATABASE_URL`, and `BOOKORBIT_TEST_SECRET` belong to upstream's benchmarks and test suite.

### Low-powered nodes

The memory defaults assume a node with several GiB to spare. On memory-constrained nodes such as a 4 GiB Raspberry Pi, override them:

```yaml
config:
  nodeMaxOldSpaceSize: 512
resources:
  limits:
    memory: 768Mi
  requests:
    memory: 512Mi
```

Two things make the smaller node different. Large PDF and metadata saves push Node.js's RSS up, and the ffmpeg/ffprobe child processes that metadata embedding spawns share the same cgroup. At the same time, if the node also runs Ceph mon/mgr/osd daemons outside Kubernetes, that memory is not reserved for in kubelet's allocatable accounting, so real free memory is well below what the node reports as available.

The goal of the tighter pairing is to make this container's own cgroup limit the thing that trips on a memory spike, producing a clean `OOMKilled` and pod restart, rather than a node-wide OOM that can take out the Ceph OSD sharing the box. `1024`/`1536Mi` was tried and is not enough: the process reached only ~622 MB RSS before the global OOM hit first.

### Optional features

Everything in this section is off by default. None of it is needed to run a library, and each part is independent of the others.

#### Book requests

BookOrbit can fulfill book requests automatically: a request is approved, a **source** (a Torznab endpoint such as Prowlarr or Jackett for torrents, a Newznab endpoint for Usenet, or an indexer plugin) is searched for a release, and a **download client** (qBittorrent, Transmission, or Deluge for torrents; NZBGet for NZBs) fetches it. Both are third-party software you run yourself. This chart does not deploy them, and neither does upstream's `docker-compose.yml`, which ships only the app and the database. That is not a limitation of the chart: the feature works here once they exist, and you point BookOrbit at them in the UI rather than in values. Upstream's [`docs/BOOK_REQUESTS.md`](https://github.com/bookorbit/bookorbit/blob/main/docs/BOOK_REQUESTS.md) covers the setup.

Two chart values exist for it. Both are unused until you run a download client:

- `credentials.bookRequestEncryptionKey`, 64 hex characters from `openssl rand -hex 32`. Without it the settings form refuses to save a tracker API key or a client password, because BookOrbit rejects the credential rather than storing it in the clear. The chart fails the render if the value is set but malformed.
- `persistence.downloads.enabled`, which mounts a `ReadWriteMany` PVC on `cephfs` at `/downloads` for the directory BookOrbit and the client share. `ceph-rbd` cannot back it, being `ReadWriteOnce` and bound to one node. Filing a book hardlinks it into the library, and hardlinks cannot cross filesystems, so put books and downloads on one claim with `persistence.downloads.subPath` to keep torrents seeding without storing every book twice.

#### Book Dock

The Book Dock is the staging folder for manual uploads and for fulfilled requests. It defaults to `/data/book-dock`, which is already on the data PVC, so it needs no configuration. `config.bookDockPath` only matters if you want it somewhere else, such as on the downloads volume. Whatever path you set must be backed by a mount, otherwise the dock writes to the pod's ephemeral filesystem and its contents disappear on restart. If you move it, size `persistence.data` accordingly: the 1Gi default assumes the dock stays roughly empty.

#### SSO-only sign-in

`config.disableLocalAuth: true` turns off username and password sign-in and requires OIDC. BookOrbit refuses to apply it until at least one enabled administrator has linked an OIDC provider, so it cannot lock everyone out on its own. Note where the recovery lever lives: if the identity provider goes down, you get back in by setting the value to `false` and re-running `helm upgrade`, which is a slower path than editing a config file on a Docker host. Set `config.oidcAllowLocalIssuers: true` if the provider is on the LAN, since private issuer addresses are otherwise refused.

#### Private certificate authorities

If BookOrbit has to make outbound TLS connections to something signed by a CA it does not know, such as an OIDC provider or a download client on the LAN with a certificate from your own CA, it fails with an untrusted-certificate error. Put the PEM bundle in a ConfigMap and name it:

```bash
kubectl create configmap -n bookorbit private-ca --from-file=ca-bundle.pem=/path/to/private-ca-bundle.pem
```

```yaml
config:
  extraCaCerts:
    configMap: private-ca
```

The chart mounts the ConfigMap read-only at `/etc/bookorbit/ca` and sets `NODE_EXTRA_CA_CERTS` to the file, which is the mechanism upstream documents for this. CA certificates are public, so a ConfigMap rather than a Secret. Node reads the bundle once when the process starts, so after changing the ConfigMap restart the pod for it to take effect. This trusts the CA in addition to the system bundle, not instead of it.

#### Migrating from Audiobookshelf or Calibre-Web Automated

A live-connection migration needs nothing from the chart. To migrate from a backup file instead, mount it read-only:

```yaml
persistence:
  migrationImport:
    enabled: true
```

That mounts a volume at `/imports` and sets `MIGRATION_IMPORT_ROOT` to the same path, which is what authorizes BookOrbit to read backups from there. Set `credentials.migrationEncryptionKey` (also `openssl rand -hex 32`) if the migration stores source credentials. This is normally a one-off: disable it again once the migration is done.

#### Email

Set `credentials.emailEncryptionKey` before saving SMTP provider credentials, so they are encrypted at rest. Same generation command, and the same warning about rotating a key already in use.

#### AI providers

Set `credentials.aiEncryptionKey`, 64 hex characters from `openssl rand -hex 32`, before saving an AI provider's API key or header value under Settings > AI. Without the key BookOrbit refuses to store the provider's API key in the clear, so the form will not save; a connection that needs no key, such as a local Ollama or LM Studio, saves without it. The chart fails the render if the value is set but malformed. The same warning about rotating a key already in use applies.

#### Read-aloud EPUBs

BookOrbit can combine an EPUB with its audiobook into an EPUB 3 Media Overlays edition, which highlights the text as the narration plays. The speech alignment does not run in the app's own process: upstream ships it as a separate worker image, `ghcr.io/bookorbit/bookorbit-read-aloud-worker`, released with the same version number as the app. Upstream's [`docs/READ_ALOUD.md`](https://github.com/bookorbit/bookorbit/blob/main/docs/READ_ALOUD.md) describes the worker.

```yaml
readAloud:
  enabled: true
credentials:
  readAloudWorkerToken: "..."  # openssl rand -hex 32; already in a my-secrets.yaml from scripts/gen-secrets.sh
persistence:
  data:
    size: 5Gi
```

The chart runs the worker as a second container (a [sidecar](#glossary)) in the BookOrbit pod rather than as its own Deployment, because the worker reads the books PVC and writes to the data PVC, and both are `ReadWriteOnce`: a separate pod on another node could not attach them. The worker mounts the books PVC read-only at `/books` and only the data PVC's `read-aloud/` folder, at `/data/read-aloud`, the same split upstream's compose file makes. An [initContainer](#glossary) creates that folder owned by `process.puid` before either container starts. The app reaches the worker at `http://127.0.0.1:8787`, and the worker listens only on the pod's loopback address, so nothing outside the pod can reach it.

Plan for these before enabling it:

- **Disk.** `/data/read-aloud` holds the job folders, finished EPUBs before they are published, and the speech model cache. The first job in each language downloads its model, about 190 MB for English, from Storyteller's model registry, so the worker also needs outbound HTTPS that first time. The data PVC's `1Gi` default does not leave room; grow `persistence.data.size` first. The backup script archives all of `/data`, so the models end up in every backup.
- **Memory and CPU.** The worker runs speech-model inference on the CPU. No measurement of its memory use exists for this deployment, and `readAloud.resources` is empty by default, so the worker's memory counts against the node rather than against a limit of its own. On a node that also runs Ceph daemons, read [Low-powered nodes](#low-powered-nodes) and set a limit from observed usage.
- **No health probe.** Upstream's compose healthcheck is not carried over. A failing readiness probe on the worker would take the whole pod, app included, out of the Service.

### HPA

HPA is not recommended for this setup, and with the chart's default storage it cannot work at all.

The blocker is the volumes. The `books` and `data` PVCs are ReadWriteOnce, which binds each volume to a single node. A second app replica scheduled onto another node stays `Pending` on `FailedAttachVolume` forever. This is also why the Deployment uses the `Recreate` strategy: even a rolling update would deadlock, with the new pod waiting for a volume the old pod has not released yet. Pod anti-affinity makes this worse rather than better, since it forces the second replica onto a different node, guaranteeing the failure. Genuine multi-replica operation would need ReadWriteMany volumes (CephFS rather than Ceph RBD) *and* an application that tolerates concurrent instances sharing a library directory, which BookOrbit does not claim to.

The workload does not call for it either. It is low and predictable (personal book tracker), so there are no traffic spikes to react to, and PostgreSQL is the real bottleneck anyway, so adding app replicas would not help when the single DB instance is under load. On memory-constrained nodes (e.g. a 4 GiB Raspberry Pi) an unexpected scale-out would add another pod sized by `resources.limits.memory` and could destabilize the node it lands on.

For crash resilience, rely on the Deployment controller: if a node fails, the single replica is rescheduled and the RWO volume reattaches on the new node. That is a restart rather than a failover, so expect brief downtime instead of continuous availability. Use `replicaCount` as a `0`/`1` switch for maintenance, not as a scaling knob.

## Publishing the chart

Helm supports two publishing models: **OCI registries** (the modern path) and **classic HTTP chart repositories**. Both are shown below.

All install commands below follow the same pattern as the local install: run the script to generate `my-secrets.yaml` with random credentials first, then supply credentials and `appUrl` at install time.

### OCI registry (recommended)

OCI lets you push charts to any container registry, including the MicroK8s built-in registry.

```bash
helm package charts/bookorbit
```

#### MicroK8s built-in registry

The MicroK8s registry addon exposes an unauthenticated registry on port 32000 on every node. Set `NODE` to any cluster node's host name or LAN IP to reach it from your laptop:

```bash
NODE=  # e.g. the host name of any node in your cluster
```

```bash
# Push (Helm 3.8+)
helm push bookorbit-*.tgz oci://$NODE:32000/charts --plain-http
```

View published charts:

```bash
# List all repositories in the registry
curl -s http://$NODE:32000/v2/_catalog | jq

# List available versions of the chart
curl -s http://$NODE:32000/v2/charts/bookorbit/tags/list | jq

# Inspect chart metadata for a specific version
helm show chart oci://$NODE:32000/charts/bookorbit --version $VERSION --plain-http
```

Install directly from it:

*To make BookOrbit available from the internet, see `CLOUDFLARE.md`.*
```bash
helm upgrade --install bookorbit oci://$NODE:32000/charts/bookorbit \
  --version $VERSION --plain-http \
  --namespace bookorbit --create-namespace \
  --set config.appUrl="http://books.internal" \
  --set 'httpRoute.hostnames[0]=books.internal' \
  -f my-secrets.yaml
```

#### GitHub Container Registry (GHCR)

**Using the `gh` CLI** (recommended; uses credentials from `gh auth login`, no token management needed):

`gh auth login` does not request `write:packages` by default. Add it once before pushing:

```bash
gh auth refresh -s write:packages
```

```bash
gh auth token | helm registry login ghcr.io --username <github-user> --password-stdin

helm push bookorbit-*.tgz oci://ghcr.io/<github-user>/charts
```

GHCR defaults new packages to private. `helm push` uses the OCI protocol which has no visibility concept, so there is no way to set it at push time. Make the package public once after the first push. It stays public for all subsequent pushes to the same package. Go to **github.com → your profile → Packages → charts/bookorbit → Package settings → Change visibility → Public**.

View published charts:

```bash
gh api /user/packages/container/charts%2Fbookorbit/versions --jq '.[].metadata.container.tags'
```

**Using a personal access token (PAT):** Create one at **GitHub → Settings → Developer settings → Personal access tokens** with `write:packages` to push and `read:packages` to query, then set it in your shell:

```bash
export GITHUB_TOKEN=ghp_...
```

```bash
echo $GITHUB_TOKEN | helm registry login ghcr.io --username <github-user> --password-stdin

helm push bookorbit-*.tgz oci://ghcr.io/<github-user>/charts
```

View published charts:

```bash
curl -s -H "Authorization: Bearer $GITHUB_TOKEN" \
  "https://api.github.com/user/packages/container/charts%2Fbookorbit/versions" \
  | jq '.[].metadata.container.tags'
```

Inspect chart metadata for a specific version (works with either auth method):

```bash
helm show chart oci://ghcr.io/<github-user>/charts/bookorbit --version $VERSION
```

Install:

*To make BookOrbit available from the internet, see `CLOUDFLARE.md`.*
```bash
helm upgrade --install bookorbit oci://ghcr.io/<github-user>/charts/bookorbit \
  --version $VERSION \
  --namespace bookorbit --create-namespace \
  --set config.appUrl="http://books.internal" \
  --set 'httpRoute.hostnames[0]=books.internal' \
  -f my-secrets.yaml
```

### Classic HTTP chart repository (e.g. GitHub Pages)

A classic repo is a static directory containing packaged `.tgz` files and an `index.yaml` manifest, served over HTTP.

1. **Package the chart:**

   ```bash
   helm package charts/bookorbit --destination .deploy/
   ```

2. **Generate or update the index:**

   ```bash
   # First publish: build the index from scratch
   helm repo index .deploy/ --url https://<github-user>.github.io/<repo>

   # Subsequent publishes: merge into an existing hosted index
   helm repo index .deploy/ --url https://<github-user>.github.io/<repo> \
     --merge <(curl -s https://<github-user>.github.io/<repo>/index.yaml)
   ```

3. **Publish** the contents of `.deploy/` to the `gh-pages` branch (or whichever branch GitHub Pages serves from).

4. **Add the repo and install:**

   ```bash
   helm repo add books https://<github-user>.github.io/<repo>
   helm repo update
   helm upgrade --install bookorbit books/bookorbit \
     --namespace bookorbit --create-namespace \
     --set config.appUrl="http://books.internal" \
     --set 'httpRoute.hostnames[0]=books.internal' \
     -f my-secrets.yaml
   ```

5. **View published charts:**

   ```bash
   helm search repo books
   ```

   Or inspect the raw index directly:

   ```bash
   curl -s https://<github-user>.github.io/<repo>/index.yaml
   ```

### Versioning

Bump `version` in `charts/bookorbit/Chart.yaml` before every publish. `appVersion` tracks the upstream BookOrbit release and is independent of the chart version.

## Data and backups

The chart provisions three PersistentVolumeClaims:

| PVC | Mount | Contents |
|---|---|---|
| `books` | `/books` | Book files managed by the library |
| `data` | `/data` | Book covers, author images, book-dock inbox |
| `postgres` | `/var/lib/postgresql/data` | PostgreSQL cluster (all structured data) |

**`/books`** holds the actual book files. BookOrbit organises uploads into `Author/Title` subdirectories here.

**`/data`** holds derived assets written by the app:
- `covers/<bookId>/` — cover images extracted from books (`cover_extracted.*`) or manually uploaded by the user (`cover_custom.*`), plus a `thumbnail.jpg`
- `authors/<authorId>/` — author photos fetched from the internet, plus a `thumbnail.jpg`
- `book-dock/` — drop folder for books to be auto-imported (override with `BOOK_DOCK_PATH`)
- `read-aloud/` — read-aloud worker job folders and speech model cache, only when `readAloud.enabled` is `true`

**`/var/lib/postgresql/data`** holds the entire PostgreSQL cluster: books, libraries, reading history, series, users, auth tokens, email config, and all other structured data.

### Backup

```sh
cp backup-config.yaml.example backup-config.yaml
```
and fill in your profile, bucket, and namespace.

Then run the backup script to stream all three to an S3-compatible RGW bucket. Credentials and endpoint are read from the named profile in `~/.aws/config` and `~/.aws/credentials`.
```bash
bash scripts/backup.sh
```

Backups are written to `s3://<bucket>/bookorbit/<timestamp>/` as three gzip-compressed archives: `postgres.sql.gz`, `books.tar.gz`, and `data.tar.gz`.

**CPU/IO priority:** the `/books` and `/data` archives are captured by `tar`/`gzip` running *inside* the BookOrbit container via `kubectl exec`, sharing its CPU and memory limits. On constrained nodes, compressing a large library at full priority can starve the app of CPU long enough to fail its health checks and get restarted mid-backup. If the underlying storage is Ceph RBD (as in this chart), the node also runs the kernel RBD client for that volume, which must periodically renew a heartbeat ("watch") with the Ceph OSDs to keep its session alive. The same CPU starvation can delay that renewal, causing Ceph to blocklist the client and produce spurious I/O errors on the mount until it's reset. To avoid this, the script runs those `tar` invocations under `nice -n 19` (lowest CPU priority) and, if available in the container image, `ionice -c3` (best-effort/idle IO class). This way the backup only uses resources the app isn't currently using, at the cost of taking longer under load.

To list all backups or inspect a specific one:

```bash
# List all backup runs
aws s3 ls s3://bookorbit-backups/bookorbit/ --profile <profile>

# List the contents of a specific backup
aws s3 ls s3://bookorbit-backups/bookorbit/20260616T175400Z/ --profile <profile>
```

**Consistency note:** The three archives are captured at different points in time. `pg_dump` is safe while the database is running (it takes a consistent snapshot via MVCC), but `tar` is not snapshot-aware. Files being written mid-backup may be captured in a partially-written state. More critically, if BookOrbit writes a new book to `/books` and its database record between the `pg_dump` and the `/books` tar, a restore would have the file but no record (or vice versa). For a home setup this is an acceptable trade-off; a library re-scan after restore will reconcile any mismatches. For a fully consistent backup, scale the deployment to zero first, back up, then scale back up (at the cost of downtime):

```bash
kubectl scale deploy/bookorbit -n bookorbit --replicas=0
bash scripts/backup.sh
kubectl scale deploy/bookorbit -n bookorbit --replicas=1
```

Anatomy of `bash scripts/backup.sh`: it runs `pg_dump` through `kubectl exec` into the PostgreSQL pod, then tars `/books` and `/data` through `kubectl exec` into a pod that has those volumes mounted — normally the running app pod. When the app is scaled to zero there is no app pod to exec into, so the script detects this and starts a short-lived `backup-helper` pod that mounts the two PVCs read-only, tars from there, and deletes it when done (the same pattern as `restore-helper.yaml` in [Restore](#restore); the RWO volumes are free because nothing else holds them).

Two constraints follow. Scale only the app Deployment, not `--all`: PostgreSQL must stay up for `pg_dump` to have a pod to exec into. And if a `helm upgrade` might land while the app is held down, use `--set replicaCount=0` instead of `kubectl scale`, since an upgrade resets a plain scale.

**Restore priority:** PostgreSQL is the only irreplaceable store; restore it first. `/books` can be restored from originals if you have them. Most of `/data` (extracted covers, author photos) can be regenerated by re-scanning the library; the only non-recoverable part is `cover_custom.*` files (covers manually uploaded through the UI).

### Restore

Restore reverses the backup: load `postgres.sql.gz` back into PostgreSQL, then extract `books.tar.gz` and `data.tar.gz` back into the `/books` and `/data` volumes. It assumes the chart is already installed, so the PVCs and the PostgreSQL pod exist. For disaster recovery on a fresh cluster, install the chart first (`scripts/gen-secrets.sh` then `helm upgrade --install`, see [Install](#install)); that creates empty PVCs and an initialized empty database to restore into. The dump does not carry the PostgreSQL role password, so the database keeps the password `initdb` set from your `my-secrets.yaml` and the app connects without a mismatch. No secret rotation is needed.

**Migrating to new cluster hardware:** restoring into a completely different cluster is the same procedure with one addition up front. Install the chart on the new cluster, then run the numbered steps below against the new cluster's kubeconfig (see [Prerequisites](#prerequisites) for pointing `kubectl`/`helm` at it). The backup lives in S3 independently of any cluster, so step 1 works unchanged from the new machine. Because you still have the old cluster's `my-secrets.yaml`, carry it over instead of generating fresh secrets:

- **Reuse `my-secrets.yaml`.** Copy it from the old cluster and install with `-f my-secrets.yaml`. Keeping the same `credentials.jwtSecret` preserves existing login sessions; a new one invalidates every token and forces all users to sign in again. Keeping the same `credentials.postgresPassword` is optional but tidy, since `initdb` sets the new database to whatever is in the file and the dump carries no role password, so the app and database stay in sync either way. `credentials.setupBootstrapToken` no longer matters once the admin account exists in the restored database.
- **Set environment-specific values for the new cluster.** Provide `config.appUrl`, the HTTPRoute hostname, and the three `storageClass` values as needed. If the public URL and domain are unchanged, `appUrl` stays the same.
- **Re-create out-of-band resources.** If you expose BookOrbit through a Cloudflare Tunnel, re-create the `cloudflared-credentials` Secret on the new cluster (it lives outside Helm, see `CLOUDFLARE.md`) and repoint `cloudflared` at a new node's LAN IP; the tunnel ID can be reused. If you reach it by hostname on your LAN, update the `/etc/hosts` entry to a new node IP.

Once the restore is verified on the new cluster, decommission the old one.

Restore priority follows the [backup note](#backup): PostgreSQL is the only irreplaceable store, so restore it first.

1. **Download the backup.** The helper script pulls the most recent run into a local directory named after its timestamp:

   ```bash
   bash scripts/download-backup.sh
   TS=<timestamp>   # the directory the script just created
   ```

   To restore an older run instead, list the runs and copy one down by hand:

   ```bash
   aws s3 ls s3://bookorbit-backups/bookorbit/ --profile <profile>
   aws s3 cp s3://bookorbit-backups/bookorbit/<timestamp>/ "<timestamp>/" \
     --recursive --profile <profile>
   ```

2. **Restore PostgreSQL.** Scale the app to zero first so nothing writes to the database while it is being replaced. The PostgreSQL pod is a separate Deployment and stays up:

   ```bash
   kubectl scale deploy/bookorbit -n bookorbit --replicas=0
   kubectl wait --for=delete pod -l app.kubernetes.io/name=bookorbit -n bookorbit --timeout=60s
   ```

   The dump is a plain SQL dump of the `bookorbit` database with no `DROP`/`CREATE DATABASE`, so load it into an empty schema. Drop and recreate `public` to clear anything the app's migrations created on a fresh install, then stream the dump in. `psql` connects over the local socket, which `pg_hba.conf` trusts, so no password is needed:

   ```bash
   kubectl exec -i -n bookorbit deploy/bookorbit-postgres -- \
     psql -U bookorbit -d bookorbit -c 'DROP SCHEMA public CASCADE; CREATE SCHEMA public;'

   gunzip -c "$TS/postgres.sql.gz" \
     | kubectl exec -i -n bookorbit deploy/bookorbit-postgres -- \
         psql -U bookorbit -d bookorbit -v ON_ERROR_STOP=1
   ```

   `ON_ERROR_STOP=1` makes the restore fail on the first error instead of leaving a half-loaded database. The dump recreates the `vector` extension it needs; the bundled `pgvector` image already ships it.

3. **Bring the app back up:**

   ```bash
   kubectl scale deploy/bookorbit -n bookorbit --replicas=1
   kubectl rollout status deploy/bookorbit -n bookorbit
   ```

4. **Restore the files.** The archives store paths relative to `/` (`books/…` and `data/…`), so extract each at `/` from inside the running app pod, mirroring how the backup captured them:

   ```bash
   kubectl exec -i -n bookorbit deploy/bookorbit -- tar xzf - -C / < "$TS/books.tar.gz"
   kubectl exec -i -n bookorbit deploy/bookorbit -- tar xzf - -C / < "$TS/data.tar.gz"
   ```

5. **Re-scan the library** from the BookOrbit UI to reconcile any file/record mismatch left by the archives being captured at slightly different times (see the [consistency note](#backup)).

**Replace vs. merge:** extraction overwrites matching paths but leaves unrelated existing files in place, so restoring onto a non-empty library merges the two. For an exact replacement, clear the directories first (leave `lost+found`):

```bash
kubectl exec -n bookorbit deploy/bookorbit -- sh -c 'rm -rf /books/* /data/*'
```

**Ownership:** `kubectl exec` runs as the image's default user. When that is root, `tar` restores each file's original owner from the archive, which matches the container's `process.puid`/`process.pgid` (1000 by default). If files land with the wrong owner, fix them from inside the pod with `chown -R 1000:1000 /books /data`.

**Fully quiescent file restore (optional):** restoring files into the running app pod mirrors the backup and is fine for a home setup. To keep the volumes completely idle instead, leave the app scaled to zero and extract into a short-lived pod that mounts the two PVCs, then delete it and scale the app back up:

```yaml
# restore-helper.yaml
apiVersion: v1
kind: Pod
metadata:
  name: restore-helper
  namespace: bookorbit
spec:
  restartPolicy: Never
  securityContext:
    fsGroup: 1000
  containers:
    - name: helper
      image: busybox
      command: ["sleep", "3600"]
      volumeMounts:
        - { name: books, mountPath: /books }
        - { name: data, mountPath: /data }
  volumes:
    - name: books
      persistentVolumeClaim:
        claimName: bookorbit-books
    - name: data
      persistentVolumeClaim:
        claimName: bookorbit-data
```

```bash
kubectl apply -f restore-helper.yaml
kubectl wait --for=condition=Ready pod/restore-helper -n bookorbit --timeout=60s
kubectl exec -i -n bookorbit restore-helper -- tar xzf - -C / < "$TS/books.tar.gz"
kubectl exec -i -n bookorbit restore-helper -- tar xzf - -C / < "$TS/data.tar.gz"
kubectl delete pod restore-helper -n bookorbit
kubectl scale deploy/bookorbit -n bookorbit --replicas=1
```

This works because the app is at zero replicas, so the ReadWriteOnce `books` and `data` PVCs are free for the helper pod to attach.

## Upgrading

### Routine upgrade

Most upgrades are a new BookOrbit release, which reaches you as a bumped `image.tag` default in a new chart version. Use `--reset-then-reuse-values` (Helm ≥ 3.14): it resets to the new chart's defaults, re-applies the values you supplied at install time (including `my-secrets.yaml`), and merges any `--set` overrides on top:

```bash
VERSION=  # the new chart version

helm upgrade bookorbit oci://ghcr.io/santisbon/charts/bookorbit \
  --version $VERSION \
  --namespace bookorbit \
  --reset-then-reuse-values
```

Dry-run first with `--dry-run --debug` to see what changes. `helm rollback bookorbit -n bookorbit` reverts a bad upgrade.

Do **not** use `--reuse-values` for chart version upgrades. Despite the name, it re-renders using the *old* chart's coalesced values, old defaults included, so the new chart's bumped defaults (`image.tag`, `postgres.image.tag`) are silently discarded: you get the new chart version with the old images. Per `helm upgrade --help`, `--reuse-values` "reuse[s] the last release's values", while `--reset-then-reuse-values` "reset[s] the values to the ones built into the chart, appl[ies] the last release's values and merge[s] in any overrides". `--reuse-values` is only appropriate when re-running the *same* chart version to tweak one `--set` flag.

One caveat applies to both flags: anything you pinned explicitly stays pinned. If you installed with `--set image.tag=...`, that value survives the upgrade and masks the chart's new default. Check with `helm get values bookorbit -n bookorbit` (careful, that prints your secret values to the terminal).

### Before upgrading, check the upstream release

The chart's `appVersion` tracks the BookOrbit release in `image.tag`. Before bumping it, read the [release notes](https://github.com/bookorbit/bookorbit/releases) for anything that needs action on your side, and diff the upstream [compose file](https://github.com/bookorbit/bookorbit/blob/main/docker-compose.yml) against this chart's `values.yaml`. The compose file is where upstream declares the PostgreSQL image it develops against, and a change there is easy to miss because it usually lands as a routine `build(docker)` commit rather than a headline in the release notes.

BookOrbit does not require the exact PostgreSQL major version upstream ships, so a mismatch is not urgent. Tracking it keeps you on the version that actually gets tested.

### PostgreSQL major version upgrade

Changing `postgres.image.tag` across a major version (`pg16` → `pg18`) is not a drop-in edit. PostgreSQL cannot read a data directory written by a different major version, so the new image will refuse to start on the existing PVC and the pod will crash-loop complaining that the database files are incompatible. The data has to leave through `pg_dump` and come back through `psql`, which is the same path the [Restore](#restore) section already describes.

Your books and covers are not involved. Only the PostgreSQL PVC is replaced; `bookorbit-books` and `bookorbit-data` are untouched throughout.

Do this in one sitting, with the app down from start to finish. Step 2 is the point of no return for the old volume.

1. **Back up, and keep the dump local** so the restore does not depend on a download:

   ```bash
   bash scripts/backup.sh
   bash scripts/download-backup.sh
   TS=<timestamp>   # the directory the script just created
   gunzip -t "$TS/postgres.sql.gz" && echo "dump readable"
   ```

2. **Stop everything, then discard the old volume.** Helm recreates the PVC empty on the next upgrade:

   ```bash
   kubectl scale deploy -n bookorbit --replicas=0 --all
   kubectl wait --for=delete pod --all -n bookorbit --timeout=120s
   kubectl delete pvc bookorbit-postgres -n bookorbit
   ```

   Here `--all` is correct and deliberate, unlike in the backup note above: nothing needs to exec into PostgreSQL at this point, and the volume cannot be deleted while a pod holds it.

3. **Upgrade to the chart version carrying the new tag,** keeping the app down through the upgrade. PostgreSQL comes up on a fresh volume, which `initdb` initializes with the password from your `my-secrets.yaml`:

   ```bash
   helm upgrade bookorbit oci://ghcr.io/santisbon/charts/bookorbit \
     --version $VERSION \
     --namespace bookorbit --reset-then-reuse-values \
     --set replicaCount=0
   kubectl rollout status deploy/bookorbit-postgres -n bookorbit
   ```

   `replicaCount=0` matters. Left at 1, the app starts against the empty database and runs its migrations before you restore. Step 4 would still overwrite that, but there is no reason to let the app touch a database you are about to replace.

4. **Restore the dump.** The dump is a plain SQL dump with no `DROP`/`CREATE DATABASE`, so clear the schema `initdb` left behind and stream it in. `psql` connects over the local socket, which `pg_hba.conf` trusts, so no password is needed:

   ```bash
   kubectl exec -i -n bookorbit deploy/bookorbit-postgres -- \
     psql -U bookorbit -d bookorbit -c 'DROP SCHEMA public CASCADE; CREATE SCHEMA public;'

   gunzip -c "$TS/postgres.sql.gz" \
     | kubectl exec -i -n bookorbit deploy/bookorbit-postgres -- \
         psql -U bookorbit -d bookorbit -v ON_ERROR_STOP=1
   ```

   The dump recreates the `vector` extension it needs, and the `pgvector` image ships the same extension series across PostgreSQL majors, so it restores without a version pin.

5. **Bring the app back up and verify:**

   ```bash
   helm upgrade bookorbit oci://ghcr.io/santisbon/charts/bookorbit \
     --version $VERSION --namespace bookorbit --reset-then-reuse-values \
     --set replicaCount=1
   kubectl exec -n bookorbit deploy/bookorbit-postgres -- \
     psql -U bookorbit -d bookorbit -c 'select version();'
   ```

   Then check the UI: book count, covers, and that your session survived.

**Rollback** is to set `postgres.image.tag` back to the old major, delete the PVC again, and restore the same dump. That is why step 1 keeps a local copy.

## Uninstall

```bash
helm uninstall bookorbit --namespace bookorbit
```

This removes all Kubernetes resources created by the chart, **including the three PVCs**. Your books, covers, and PostgreSQL data will be deleted. Back up first if you need to keep that data.

### Switching install source (e.g. local → MicroK8s registry → GHCR)

You do not need to uninstall to switch where the chart is installed from. `helm upgrade --install` with a new source updates the release in-place. PVCs and data are untouched.

### Cloudflare Tunnel cleanup

The credentials Secret is created outside Helm and must be deleted manually:

```bash
kubectl delete secret cloudflared-credentials --namespace bookorbit
```

Then delete the tunnel and its DNS route from Cloudflare. Run these after the Helm release is uninstalled (no active connections):

```bash
cloudflared tunnel delete bookorbit
```

This removes the tunnel and its associated DNS CNAME. If the delete fails because the route is still registered, remove it first from the [Cloudflare dashboard](https://dash.cloudflare.com) under **DNS → Records**, then retry.

## Health monitoring

The BookOrbit health endpoint is `/api/v1/health` so if you've deployed it to `https://books.yourdomain.com` you should point your monitoring solution to `https://books.yourdomain.com/api/v1/health`.

If you don't already have a health monitoring solution in place I recommend Uptime Kuma which you can easily deploy with https://github.com/santisbon/uptime.


If you're using the Cloudflare Tunnel with *Bot Fight Mode* enabled it will interfere with monitoring products like Uptime Kuma. If both BookOrbit and Uptime Kuma are in the same k8s cluster you can monitor the service directly, bypassing Cloudflare.

In that case use the fully-qualified cluster DNS name `http://bookorbit.bookorbit.svc.cluster.local:3000/api/v1/health`

Breakdown:
- `bookorbit` - service name
- `bookorbit` - namespace
- `svc.cluster.local` - standard K8s DNS suffix
- `3000` - port from the ClusterIP service
- `/api/v1/health` - path from the Helm chart liveness/readiness probes

## Rotating secrets

`my-secrets.yaml` (generated by `scripts/gen-secrets.sh`) is the source of truth for `credentials.postgresPassword`, which flows into the `bookorbit` k8s Secret's `postgres-password` key. Both the `bookorbit` app pod and the `bookorbit-postgres` pod read that same secret key.

Regenerating `my-secrets.yaml` and redeploying updates the k8s Secret and the app's env var, but **it does not change the password actually stored inside Postgres**. The `POSTGRES_PASSWORD` env var on the Postgres container only takes effect the first time its data directory is initialized (i.e. `initdb`, on a fresh PVC). Once the PVC has data, changing that env var does nothing. Postgres keeps using whatever password it was initialized with.

So after rotating the Postgres password, the app pod will crash-loop with:
```
error: password authentication failed for user "bookorbit"
...
code: '28P01', routine: 'auth_failed'
```

**Do not trust a `psql -h localhost` test from inside the Postgres pod as proof the password is correct**. `pg_hba.conf` sets `trust` for loopback connections, so local connections succeed regardless of password. Test over the real network path instead:
```bash
kubectl exec -n bookorbit deploy/bookorbit-postgres -- env PGPASSWORD='<password-from-secret>' \
  psql -U bookorbit -d bookorbit -h bookorbit-postgres -p 5432 -c '\conninfo'
```
A failure here (not a `localhost` test) confirms the mismatch.

**Fix — sync Postgres's actual role password to the new secret value:**
```bash
kubectl exec -n bookorbit deploy/bookorbit-postgres -- \
  psql -U bookorbit -d bookorbit -h localhost -c "ALTER USER bookorbit WITH PASSWORD '<password-from-secret>';"
```
Then force the app pod to retry immediately instead of waiting out its CrashLoopBackOff timer. The pod is managed by a Deployment/ReplicaSet, so deleting it doesn't remove the workload. The controller immediately creates a fresh replacement pod that picks up the corrected credentials:
```bash
kubectl delete pod -n bookorbit -l app.kubernetes.io/name=bookorbit
```

### Feature encryption keys

`credentials.bookRequestEncryptionKey`, `credentials.emailEncryptionKey`, `credentials.migrationEncryptionKey`, and `credentials.aiEncryptionKey` do not behave like the credentials above. They encrypt stored credentials at rest, so rotating one does not re-encrypt anything: everything saved under the old key becomes unreadable. BookOrbit reports the affected source, client, SMTP profile, or AI provider as unusable rather than dropping it, so recovery means re-entering each credential by hand. Treat these as set-once values.

`scripts/gen-secrets.sh` generates all four for a new install, plus `credentials.readAloudWorkerToken`, which encrypts nothing and is safe to rotate. It refuses to overwrite an existing `my-secrets.yaml`, so an install that predates them has the keys unset, which is harmless until you use the feature that needs one. To add them to an existing file without disturbing what is already there:

```bash
cat >> my-secrets.yaml <<EOF
  bookRequestEncryptionKey: "$(openssl rand -hex 32)"
  emailEncryptionKey: "$(openssl rand -hex 32)"
  migrationEncryptionKey: "$(openssl rand -hex 32)"
  aiEncryptionKey: "$(openssl rand -hex 32)"
  readAloudWorkerToken: "$(openssl rand -hex 32)"
EOF
```

Leave out any line whose key `my-secrets.yaml` already has: a YAML file with the same key twice keeps only the last one, which would replace a key already in use.

Then re-run the `helm upgrade` with `-f my-secrets.yaml`. Adding a key that was never set is safe; nothing has been encrypted under it yet.

## Glossary

- **Bot Fight Mode** — A Cloudflare security feature that blocks automated traffic; can interfere with external uptime monitors like Uptime Kuma.
- **Ceph RBD** — RADOS Block Device, a Ceph storage backend that provides block-level Kubernetes PersistentVolumes (the default StorageClass here).
- **CRD** — Custom Resource Definition, extends the Kubernetes API with new resource types (here, the Gateway API's `HTTPRoute`).
- **DaemonSet** — A Kubernetes workload type that runs exactly one pod on every (matching) node. Traefik runs this way, which is why any node's IP works for routing.
- **fsGroup** — A Kubernetes pod security setting that sets the group ownership of mounted volumes; set via `process.pgid`.
- **Gateway API** — The Kubernetes API for configuring traffic routing (`Gateway`, `HTTPRoute`), the modern successor to Ingress.
- **`gh` (CLI)** — GitHub's official command-line tool, used here to authenticate and publish to GHCR.
- **GHCR** — GitHub Container Registry, one option for hosting the packaged Helm chart as an OCI artifact.
- **GID** — Group ID, the numeric Linux group identifier a process runs as.
- **HPA** — Horizontal Pod Autoscaler, a Kubernetes controller that scales replica count based on load. Not recommended for this chart.
- **HTTPRoute** — A Gateway API resource that defines HTTP routing rules from a Gateway to a Service.
- **initContainer** — A container in a pod that runs to completion before the pod's regular containers start. The chart uses one to create the read-aloud worker's folder on the data PVC.
- **Ingress** — The general term (and older Kubernetes API) for routing external traffic into a cluster; here, the MicroK8s `ingress` addon provisions the Gateway.
- **`jq`** — A command-line JSON processor, used here to parse `cloudflared` and GitHub API output.
- **JWT** — JSON Web Token, used here to sign BookOrbit's authentication tokens (`credentials.jwtSecret`).
- **K8s** — Shorthand for Kubernetes.
- **kubeconfig / `KUBECONFIG`** — The file (and environment variable pointing to it) containing credentials and connection info for a Kubernetes cluster.
- **`kubectl`** — The Kubernetes command-line tool.
- **LAN** — Local Area Network.
- **MicroCeph** — Canonical's lightweight Ceph distribution, providing the cluster's storage backend.
- **MicroK8s** — Canonical's lightweight Kubernetes distribution.
- **MVCC** — Multiversion Concurrency Control, PostgreSQL's mechanism for taking a consistent snapshot (`pg_dump`) without locking out concurrent writers.
- **ngrok** — A third-party tunneling service, mentioned as a simpler but less stable alternative to Cloudflare Tunnel.
- **OCI (registry)** — Open Container Initiative image format/protocol; Helm charts can be pushed to and pulled from an OCI-compliant registry.
- **OOM** — Out Of Memory. When a container exceeds its memory limit, Kubernetes kills it.
- **PAT** — Personal Access Token, used to authenticate to GHCR as an alternative to the `gh` CLI.
- **`pg_dump`** — PostgreSQL's built-in logical backup utility, used by the backup script.
- **PVC** — PersistentVolumeClaim, a Kubernetes request for storage bound to a StorageClass. This chart provisions three by default, plus two more if the optional downloads and migration import volumes are enabled.
- **RGW** — RADOS Gateway, Ceph's S3-compatible object storage interface, used as the backup destination.
- **RSS** — Resident Set Size, the portion of a process's memory actually held in physical RAM. It is what the container's memory limit is enforced against and what the OOM killer counts, and it is larger than the V8 heap capped by `config.nodeMaxOldSpaceSize`, since it also covers the Node binary, native buffers, and any child processes in the same cgroup.
- **S3** — Amazon's Simple Storage Service API, and by extension any S3-compatible object store (like Ceph RGW).
- **Sidecar** — A second container in the same pod as the main one, sharing its network namespace and volumes. The read-aloud worker runs this way.
- **StorageClass** — A Kubernetes resource that defines how PersistentVolumes are dynamically provisioned (e.g. `ceph-rbd`).
- **TLS / HTTPS** — Transport Layer Security, the encryption protocol behind HTTPS. Cloudflare provides this automatically for the tunnel path.
- **UID** — User ID, the numeric Linux user identifier a process runs as (`process.puid`).
- **Uptime Kuma** — An open-source, self-hosted uptime monitoring tool, suggested here for health checks.
