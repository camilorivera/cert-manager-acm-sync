# cert-manager-acm-sync

A Kubernetes controller that automatically syncs TLS certificates issued by [cert-manager](https://cert-manager.io) into [AWS Certificate Manager (ACM)](https://aws.amazon.com/certificate-manager/), with support for automatic renewal without changing the certificate ARN.

## Why

AWS services like ALB, CloudFront, and API Gateway reference ACM certificates by ARN. cert-manager does not natively push certificates to ACM, and ACM-managed certificates cannot be renewed by cert-manager. This controller bridges the gap:

- cert-manager remains the **source of truth** for issuance and renewal
- ACM is the **destination** — consumed by AWS services
- Renewals are re-imported to the **same ARN**, so AWS services require no reconfiguration

## How it works

```
cert-manager ──► kubernetes.io/tls Secret ──► cert-manager-acm-sync ──► AWS ACM
                  (annotated for sync)          (controller)             (same ARN)
```

1. cert-manager issues a TLS certificate and stores it as a `kubernetes.io/tls` Secret.
2. You annotate the cert-manager `Certificate` resource directly with `acm.sync/enabled: "true"` (or propagate it via `secretTemplate.annotations` — both are supported).
3. The controller imports the certificate into ACM and writes the ARN back as `acm.sync/arn` on both the Secret and the owning `Certificate` resource.
4. When cert-manager renews the certificate, the controller detects the fingerprint change and **re-imports to the same ARN** — no downstream reconfiguration needed.
5. If the Secret is deleted and recreated by cert-manager, the controller recovers the ARN from the owning `Certificate` annotation and reimports to the **same ARN** instead of creating a new certificate.
6. On every reconcile (including skips), if the owning `Certificate` is missing the `acm.sync/arn` annotation, the controller backfills it — so existing certificates are covered automatically after a controller upgrade.
7. If the ACM certificate is deleted externally, the controller detects the stale ARN on the next reconcile and creates a new one.

## Annotation Reference

| Annotation | Set by | Required | Description |
|---|---|---|---|
| `acm.sync/enabled` | User | Yes | Set to `"true"` to opt this Secret into ACM sync |
| `acm.sync/region` | User | No | AWS region override. **Required for CloudFront** (`"us-east-1"`) |
| `acm.sync/arn` | Controller | — | ACM certificate ARN, written after first import |
| `acm.sync/fingerprint` | Controller | — | SHA-256 of the leaf cert's DER bytes, used for change detection |
| `acm.sync/last-sync` | Controller | — | RFC3339 timestamp of the last successful sync |
| `acm.sync/cloudfront-distribution-arn` | User | No | ARN of the CloudFront distribution to keep in sync. Requires `--enable-cloudfront-sync`. |
| `acm.sync/dns-enabled` | User | No | Set to `"true"` to sync DNS records for the certificate's SANs. Requires `--dns-provider` |
| `acm.sync/dns-target` | User | No | Record target. Overrides `--dns-default-target` and the CloudFront domain |
| `acm.sync/dns-record-type` | User | No | `CNAME` or `ALIAS`. Defaults to `--dns-default-record-type` |
| `acm.sync/dns-ttl` | User | No | Record TTL in seconds. Defaults to `--dns-default-ttl` |
| `acm.sync/dns-adopt` | User | No | Set to `"true"` to take ownership of an existing unowned record that already points at the target |
| `acm.sync/dns-records` | Controller | — | Comma-separated FQDNs whose records this resource owns |

> **CloudFront note:** CloudFront requires certificates in `us-east-1`. Set `acm.sync/region: "us-east-1"` on Secrets used by CloudFront distributions.

## CloudFront Integration

When `--enable-cloudfront-sync` is enabled and the `acm.sync/cloudfront-distribution-arn` annotation is set on a Secret or its owning Certificate, the controller automatically updates the CloudFront distribution after each ACM import:

1. Reads the distribution config via `GetDistributionConfig`
2. Sets the distribution's **Aliases** (alternative domain names) to the certificate's DNS SANs
3. Associates the new **ACM certificate ARN** with the distribution via `UpdateDistribution`

This keeps CloudFront aliases in sync with the domains in your cert automatically.

### Requirements

- The certificate must be in `us-east-1` (CloudFront's global certificate requirement). Add `acm.sync/region: "us-east-1"` to your annotation.
- Enable the feature at the controller level: `--enable-cloudfront-sync` flag or `controller.enableCloudfrontSync: true` in Helm values.
- Add two extra IAM permissions to the controller's IRSA role:

```json
{
  "Effect": "Allow",
  "Action": ["cloudfront:GetDistributionConfig", "cloudfront:UpdateDistribution"],
  "Resource": "*"
}
```

### Example

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: my-cloudfront-cert
  namespace: default
  annotations:
    acm.sync/enabled: "true"
    acm.sync/region: "us-east-1"
    acm.sync/cloudfront-distribution-arn: "arn:aws:cloudfront::123456789012:distribution/EDFDVBD6EXAMPLE"
spec:
  secretName: my-cloudfront-cert
  dnsNames:
    - example.com
    - www.example.com
  issuerRef:
    name: letsencrypt-prod
    kind: ClusterIssuer
```

CloudFront sync is **non-fatal**: a failure emits a `CloudFrontSyncFailed` warning event on the Secret and increments `cloudfront_sync_errors_total`, but the ACM import is still considered successful and the reconcile does not retry.

## DNS Records

The controller can also create the DNS records for a certificate's SANs, so a hostname starts resolving to its CloudFront distribution (or any other target) without a separate DNS step. It is **off by default** and supports one provider per deployment: `route53` or `dnsimple`.

It needs two opt-ins: the controller runs with `--dns-provider` (and `--dns-zones`), and each Secret or Certificate sets `acm.sync/dns-enabled: "true"` (Secret wins over Certificate). DNS sync runs after ACM and CloudFront, and is non-fatal: failures emit a `DNSSyncFailed` event and increment `dns_sync_errors_total`. Any DNS error is retried after 5 minutes. While the owning Certificate is being issued, is not Ready, or its `spec.dnsNames` differ from the Secret's certificate SANs, DNS sync is deferred (`DNSSyncDeferred` event, retried after 1 minute) so a certificate that is about to be replaced never creates records for names being removed. With `--dns-delete-policy=retain`, a tracked name that is no longer requested is dropped from `acm.sync/dns-records` and a `DNSRecordReleased` warning reports that its record and owner TXT were left in DNS. The owning Certificate used for deferral is found through the Secret's ownerReference or its `cert-manager.io/certificate-name` annotation.

### Target

Per record, the first of these that is set:

1. `acm.sync/dns-target`
2. `--dns-default-target`
3. The domain name of the CloudFront distribution in `acm.sync/cloudfront-distribution-arn` (requires `--enable-cloudfront-sync` and `cloudfront:GetDistribution`)

With none, the record is skipped with a `DNSRecordSkipped` event.

### Ownership

For every record the controller writes a TXT record at `_acm-sync.<fqdn>` (`_acm-sync.<zone>` for the apex, `_acm-sync._wildcard.<parent>` for wildcards) with the value `heritage=cert-manager-acm-sync,owner=<owner-id>,resource=secret/<namespace>/<name>`. The controller only updates or deletes records whose TXT names its own owner ID and resource. `--dns-owner-id` is required whenever `--dns-provider` is set. It must be unique per controller deployment, must not be `default`, and must not contain `,` or `=`; two deployments sharing an ID can claim each other's records.

| Existing state at the name | Result |
|---|---|
| Nothing | Owner TXT and record created |
| Record and TXT are ours | Updated if type, target or TTL differ, otherwise unchanged |
| Unowned CNAME/ALIAS already pointing at the target | Left alone (`unmanaged_ok`), or adopted when `acm.sync/dns-adopt: "true"` (owner TXT written, record untouched). Adoption needs the existing record's type and TTL to match the requested ones, otherwise it is a conflict |
| Unowned record pointing elsewhere, any other record type at the name (A, MX, NS, URL, SRV, ...), a TXT at a name that needs a CNAME, or a TXT owned by someone else | `DNSRecordConflict` warning, never modified. At a zone apex, MX/NS/TXT/CAA/SRV records do not conflict with the ALIAS |

A CNAME and an ALIAS pointing at the same target are treated as equal. A record is only updated when its name is in `acm.sync/dns-records` (the controller created or adopted it); a name that has our owner TXT but is not tracked, and whose record differs from the requested one, is a conflict and is left untouched. A SAN equal to the record target is skipped. The names the controller owns are recorded in `acm.sync/dns-records` on the Secret and the Certificate.

### Apex, wildcards and deletion

- **Apex**: a SAN equal to a managed zone always becomes an `ALIAS`. DNSimple uses its native ALIAS record. Route53 writes an alias `A` + `AAAA` pair, which supports CloudFront targets and targets inside the same zone only.
- **Wildcards**: skipped by default. `--dns-wildcard-policy=create` manages them.
- **Delete policy**: `--dns-delete-policy=retain` (default) never removes records. With `delete`, names dropped from the certificate are pruned, and deleting the Certificate (or the Secret when no Certificate owns it) removes its records and owner TXTs before it goes away. The controller adds the `acm.sync/dns-cleanup` finalizer for this, only on opted-in resources and only while the policy is `delete`; it removes it again if the policy goes back to `retain`. Records are only deleted where the owner TXT matches and the name holds exactly one CNAME/ALIAS (pointing at the requested target when pruning); otherwise only the owner TXT is removed and a conflict is reported. When the Secret holds the finalizer but a live (non-terminating) Certificate still has it as `spec.secretName`, deleting the Secret only releases the finalizer and keeps the records, so forcing a re-issue does not delete live DNS. While the holder is being deleted no DNS sync runs.

### Limitations and operations

- The `acm.sync/dns-cleanup` finalizer blocks deleting the Certificate while cleanup keeps failing non-retryably (for example a bad DNSimple token), and also if the controller is uninstalled. Release it manually with `kubectl -n <namespace> patch certificate <name> --type=merge -p '{"metadata":{"finalizers":null}}'` (or `patch secret <name>` when the Secret holds it), or remove just `acm.sync/dns-cleanup` from the list if other finalizers are present.
- With `--dns-delete-policy=retain`, names dropped from the certificate are forgotten from `acm.sync/dns-records`, so switching to `delete` later will not prune them (a `DNSRecordReleased` warning names each one).
- Route53 owner TXT values longer than 255 characters are not chunked (a very long namespace plus Secret name).
- DNSimple apex lookups list the whole zone, which can hit rate limits on large zones.
- The finalizer is not added to a Certificate that is already terminating.

### Provider setup

**DNSimple**: create an API token and store it in a Secret you manage, then reference it from the chart (`dns.dnsimple.existingSecret`). The controller reads it from the `DNSIMPLE_TOKEN` environment variable; the chart never creates the Secret.

```bash
kubectl -n cert-manager-acm-sync create secret generic dnsimple-token --from-literal=token=<api-token>
```

**Route53**: uses the controller's IRSA role. Zones need their hosted zone ID (`--dns-zones=example.com=Z123EXAMPLE`). Add, scoped to the hosted zone, with the record-type condition as its own statement:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["route53:ChangeResourceRecordSets", "route53:ListResourceRecordSets"],
      "Resource": "arn:aws:route53:::hostedzone/Z123EXAMPLE"
    },
    {
      "Effect": "Allow",
      "Action": "route53:ChangeResourceRecordSets",
      "Resource": "arn:aws:route53:::hostedzone/Z123EXAMPLE",
      "Condition": {
        "ForAllValues:StringEquals": {
          "route53:ChangeResourceRecordSetsRecordTypes": ["A", "AAAA", "CNAME", "TXT"]
        }
      }
    }
  ]
}
```

To derive the target from a CloudFront distribution, also allow `cloudfront:GetDistribution` on that distribution.

### Example

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: my-cloudfront-cert
  annotations:
    acm.sync/enabled: "true"
    acm.sync/region: "us-east-1"
    acm.sync/cloudfront-distribution-arn: "arn:aws:cloudfront::123456789012:distribution/EDFDVBD6EXAMPLE"
    acm.sync/dns-enabled: "true"
spec:
  secretName: my-cloudfront-cert
  dnsNames:
    - www.example.com
  issuerRef:
    name: letsencrypt-prod
    kind: ClusterIssuer
```

## Quick Start

### 1. Install cert-manager

cert-manager must be running in the cluster before installing this controller. If you haven't installed it yet, follow the [official cert-manager installation guide](https://cert-manager.io/docs/installation/).

```bash
# Helm (recommended)
helm repo add jetstack https://charts.jetstack.io --force-update
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --set installCRDs=true
```

### 2. Install the controller

```bash
helm install cert-manager-acm-sync oci://ghcr.io/camilorivera/charts/cert-manager-acm-sync \
  --version <version> \
  --namespace cert-manager-acm-sync \
  --create-namespace \
  --set serviceAccount.annotations."eks\.amazonaws\.com/role-arn"=arn:aws:iam::ACCOUNT_ID:role/cert-manager-acm-sync \
  --set controller.defaultRegion=us-east-1
```

See [releases](https://github.com/camilorivera/cert-manager-acm-sync/releases) for the latest version.

### 2. Define your certificates

**Option A — annotate the cert-manager Certificate (recommended):**

Add `acm.sync/enabled: "true"` directly to the `Certificate` resource. This is the preferred approach — the annotation lives on the resource that represents your intent, not on the Secret (which is just a data store):

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: my-service-tls
  namespace: default
  annotations:
    acm.sync/enabled: "true"
    # acm.sync/region: "us-east-1"  # uncomment for CloudFront
spec:
  secretName: my-service-tls
  dnsNames:
    - my-service.example.com
  issuerRef:
    name: letsencrypt-prod
    kind: ClusterIssuer
```

**Option B — via Helm values:**

Declare `Certificate` resources in your `values.yaml`. The Helm chart creates them alongside the controller:

```yaml
certificates:
  - name: my-service-tls
    spec:
      secretName: my-service-tls
      dnsNames:
        - my-service.example.com
      issuerRef:
        name: letsencrypt-prod
        kind: ClusterIssuer
```

> To enable ACM sync, add `acm.sync/enabled: "true"` to `metadata.annotations` in the certificate entry.

**Option C — annotate an existing TLS Secret directly (no cert-manager required):**

```bash
kubectl annotate secret my-tls acm.sync/enabled=true
```

### 3. Verify

```bash
# Check the controller is running
kubectl -n cert-manager-acm-sync get pods

# Watch the annotation appear on the Secret
kubectl get secret my-service-tls -o jsonpath='{.metadata.annotations}' | jq
# Expected output includes:
# "acm.sync/arn": "arn:aws:acm:us-east-1:123456789012:certificate/..."
# "acm.sync/fingerprint": "..."
# "acm.sync/last-sync": "..."
```

## AWS Setup (EKS + IRSA)

### IAM policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["acm:ImportCertificate"],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": ["acm:DescribeCertificate", "acm:ListCertificates"],
      "Resource": "*"
    }
  ]
}
```

> `acm:DeleteCertificate` is intentionally omitted. The controller **never deletes** ACM certificates. Deletion is always manual, preventing accidental outages on ALBs or CloudFront distributions.

### IRSA trust policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::ACCOUNT_ID:oidc-provider/oidc.eks.REGION.amazonaws.com/id/OIDC_ID"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "oidc.eks.REGION.amazonaws.com/id/OIDC_ID:sub": "system:serviceaccount:cert-manager-acm-sync:cert-manager-acm-sync",
          "oidc.eks.REGION.amazonaws.com/id/OIDC_ID:aud": "sts.amazonaws.com"
        }
      }
    }
  ]
}
```

## Helm Chart Values

| Key | Default | Description |
|---|---|---|
| `replicaCount` | `2` | Replicas (leader election keeps only one active) |
| `image.repository` | `ghcr.io/camilorivera/cert-manager-acm-sync` | Container image |
| `image.tag` | `""` | Defaults to the chart's `appVersion` |
| `controller.defaultRegion` | `us-east-1` | Default AWS region |
| `controller.leaderElect` | `true` | Enable leader election |
| `controller.enableCloudfrontSync` | `false` | Enable CloudFront distribution alias sync after ACM imports |
| `dns.provider` | `""` | DNS provider: `route53` or `dnsimple`. Empty disables DNS sync |
| `dns.zones` | `[]` | Managed zones as `{name, id}`. `id` is required for route53 |
| `dns.ownerId` | `""` | Owner ID written into ownership TXT records. Required when `dns.provider` is set; unique per deployment, not `default` |
| `dns.defaultTarget` | `""` | Record target when `acm.sync/dns-target` is not set |
| `dns.defaultTTL` | `300` | Default record TTL in seconds |
| `dns.defaultRecordType` | `CNAME` | `CNAME` or `ALIAS` |
| `dns.wildcardPolicy` | `skip` | `skip` or `create` |
| `dns.deletePolicy` | `retain` | `retain` or `delete` (prune and cleanup on deletion, adds a finalizer) |
| `dns.dnsimple.accountId` | `""` | DNSimple account ID. Required for dnsimple |
| `dns.dnsimple.baseUrl` | `""` | DNSimple API base URL. Empty uses `https://api.dnsimple.com` |
| `dns.dnsimple.existingSecret.name` | `""` | Existing Secret holding the DNSimple token. Required for dnsimple |
| `dns.dnsimple.existingSecret.key` | `token` | Key in that Secret |
| `serviceAccount.annotations` | `{}` | Use to set the IRSA role ARN |
| `rbac.create` | `true` | Create RBAC resources |
| `rbac.clusterScoped` | `true` | `true` = ClusterRole (all namespaces), `false` = Role (release namespace only) |
| `podDisruptionBudget.enabled` | `true` | Create a PodDisruptionBudget |
| `nodeSelector` | `{}` | Pod node selector |
| `tolerations` | `[]` | Pod tolerations |
| `affinity` | `{}` | Pod affinity rules |
| `certificates` | `[]` | cert-manager `Certificate` resources to create alongside the controller |

### certificates

Each entry in the `certificates` list renders a full cert-manager `Certificate` resource. The `namespace` field is optional and defaults to the release namespace. Both `metadata` and `spec` are passed through as-is, so all cert-manager Certificate fields are supported.

Put `acm.sync/enabled` in `metadata.annotations` (not `secretTemplate`) — that is the preferred pattern:

```yaml
certificates:
  - name: my-service-tls
    namespace: default       # optional, defaults to release namespace
    annotations:
      acm.sync/enabled: "true"
      # acm.sync/region: "us-east-1"  # required for CloudFront
    spec:
      secretName: my-service-tls
      dnsNames:
        - my-service.example.com
      issuerRef:
        name: letsencrypt-prod
        kind: ClusterIssuer
      # Any other cert-manager Certificate spec fields are supported:
      # duration: 2160h
      # renewBefore: 360h
      # privateKey:
      #   algorithm: RSA
      #   size: 2048
```

> cert-manager must be installed before using this feature. See step 1 of the Quick Start above.

## Development

No local Go installation required. Everything runs inside Docker containers via Docker Compose. You only need **Docker Desktop** (or Docker Engine) installed.

### Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (or Docker Engine + Compose plugin)
- `make`

### How it works

Two Compose files define the dev environment:

| File | Purpose |
|---|---|
| `docker-compose.yml` | `dev` service for build/lint/mod commands; `lint` service for golangci-lint |
| `docker-compose.test.yml` | `test` service that runs the full test suite including controller integration tests |

Both mount the project root as `/workspace` and share persistent volume caches for the Go build cache and module cache, so repeated runs are fast.

### First-time setup

Clone the repo and resolve modules. This generates `go.sum` — **commit it** so subsequent builds are reproducible and fast.

```bash
make setup        # runs go mod tidy inside the dev container
git add go.sum
git commit -m "chore: add go.sum"
```

### Day-to-day commands

```bash
make build        # compile manager binary → bin/manager
make test-unit    # unit tests only (fast, no external deps)
make test         # full test suite including envtest integration tests
make lint         # golangci-lint
make mod-tidy     # update go.mod and go.sum
make docker-build # build the production Docker image (tag: dev)
```

All commands above run entirely inside containers — no Go, no linter, nothing installed locally.

### Running an arbitrary Go command

```bash
# Usage: make go CMD="<go subcommand and flags>"
make go CMD="vet ./..."
make go CMD="build -v ./cmd/manager"

# Or directly with Docker Compose:
docker compose run --rm dev go vet ./...
docker compose run --rm dev go build -v ./cmd/manager
```

### Volumes and caching

The Compose setup uses two named Docker volumes:

| Volume | Purpose |
|---|---|
| `go-build-cache` | Go build cache (`GOCACHE`) — speeds up incremental builds |
| `go-mod-cache` | Module download cache (`GOPATH/pkg/mod`) — avoids re-downloading |

To reset the caches (e.g. after a Go version upgrade):

```bash
docker volume rm cert-manager-acm-sync_go-build-cache cert-manager-acm-sync_go-mod-cache
```

### Integration tests (envtest)

The `make test` target first downloads the Kubernetes API server and etcd binaries needed by envtest, then runs all tests. On first run this takes ~30 seconds to download; subsequent runs use the cached binaries from `.envtest/bin/`.

```bash
make setup-envtest   # download envtest binaries only
make test            # download (if needed) + run all tests
```

### Running the controller against a real cluster

The dev container mounts the project source but not your kubeconfig or AWS credentials. The easiest way to run the controller locally against a real cluster is to pass them explicitly:

```bash
docker compose run --rm \
  -v "$HOME/.kube:/root/.kube:ro" \
  -v "$HOME/.aws:/root/.aws:ro" \
  -e AWS_PROFILE=my-profile \
  --entrypoint="" \
  dev go run ./cmd/manager \
    --default-region=us-east-1 \
    --leader-elect=false
```

Or if you prefer, export static credentials as env vars:

```bash
docker compose run --rm \
  -e AWS_ACCESS_KEY_ID \
  -e AWS_SECRET_ACCESS_KEY \
  -e AWS_SESSION_TOKEN \
  -v "$HOME/.kube:/root/.kube:ro" \
  --entrypoint="" \
  dev go run ./cmd/manager \
    --default-region=us-east-1 \
    --leader-elect=false
```

## Observability

### Prometheus metrics

Scraped from `:8080/metrics`:

| Metric | Type | Labels | Description |
|---|---|---|---|
| `acm_sync_total` | Counter | `region`, `action` | Sync operations (`import` / `reimport` / `skipped`) |
| `acm_sync_errors_total` | Counter | `region`, `action` | Failed sync operations |
| `acm_sync_last_sync_timestamp` | Gauge | `region`, `secret` | Unix timestamp of last successful sync |
| `cloudfront_sync_total` | Counter | `action` | CloudFront sync operations (`synced`) |
| `cloudfront_sync_errors_total` | Counter | `error_type` | Failed CloudFront sync operations (`get_config` / `update` / `extract_id` / `extract_sans`) |
| `dns_sync_total` | Counter | `provider`, `action` | DNS outcomes per name, except `deferred`, which counts once per reconcile (`created` / `updated` / `unchanged` / `adopted` / `unmanaged_ok` / `conflict` / `skipped_wildcard` / `skipped_target` / `no_zone` / `deleted` / `released` / `deferred` / `error`) |
| `dns_sync_errors_total` | Counter | `provider`, `error_type` | Failed DNS operations (`sync` / `retryable` / `target` / `extract_sans`) |

### Kubernetes Events

The controller emits events on each managed Secret:

| Reason | Type | Description |
|---|---|---|
| `Synced` | Normal | Certificate successfully imported or re-imported |
| `SyncFailed` | Warning | AWS API error during import |
| `CertificateNotFound` | Warning | Stored ARN no longer exists in ACM; creating a new certificate |
| `MissingData` | Warning | `tls.crt` or `tls.key` absent from Secret |
| `CloudFrontSynced` | Normal | CloudFront distribution updated with new ACM cert ARN and aliases |
| `CloudFrontSyncFailed` | Warning | CloudFront update failed (ACM import still succeeded) |
| `DNSRecordCreated` / `DNSRecordUpdated` / `DNSRecordDeleted` / `DNSRecordAdopted` | Normal | DNS record created, updated, removed or adopted |
| `DNSRecordSkipped` | Normal | Name not managed: wildcard skipped, name equal to the target, no matching zone, no target, or an unowned record already points at the target |
| `DNSRecordConflict` | Warning | Existing record or owner TXT not ours; left untouched |
| `DNSRecordReleased` | Warning | Retain policy: a tracked name is no longer requested; its record and owner TXT were left in DNS |
| `DNSSyncDeferred` | Normal | DNS sync postponed while the Certificate is being issued, not Ready, or its `spec.dnsNames` differ from the Secret's SANs |
| `DNSSyncFailed` | Warning | DNS provider error (ACM import still succeeded) |

### Suggested alerts

```yaml
# Prometheus alerting rules
- alert: ACMSyncErrors
  expr: rate(acm_sync_errors_total[5m]) > 0
  for: 5m
  annotations:
    summary: "ACM sync failures detected"

- alert: ACMSyncStale
  expr: time() - acm_sync_last_sync_timestamp > 86400
  annotations:
    summary: "ACM sync has not run in over 24h for {{ $labels.secret }}"

- alert: DNSSyncErrors
  expr: rate(dns_sync_errors_total[5m]) > 0
  for: 15m
  annotations:
    summary: "DNS record sync failing for provider {{ $labels.provider }}"
```

## Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│  EKS Cluster                                                     │
│                                                                  │
│  ┌─────────────┐   TLS Secret    ┌──────────────────────────┐   │
│  │ cert-manager│────────────────►│  kubernetes.io/tls       │   │
│  │             │                 │  acm.sync/enabled: "true" │   │
│  └─────────────┘                 └────────────┬─────────────┘   │
│                                               │ Watch            │
│  ┌────────────────────────────────────────────▼─────────────┐   │
│  │  SecretReconciler                                        │   │
│  │  1. Predicate: type=tls + annotation filter              │   │
│  │  2. Fingerprint: SHA-256 of leaf cert DER                │   │
│  │  3. Recover ARN from Certificate owner if Secret lost it │   │
│  │  4. DescribeCertificate → detect stale ARNs              │   │
│  │  5. ImportCertificate (import / re-import / skip)        │   │
│  │  6. Patch acm.sync/* annotations onto Secret + Certificate│   │
│  │  7. Optional: sync CloudFront aliases + cert ARN          │   │
│  │  8. Optional: sync DNS records (Route53 / DNSimple)       │   │
│  │  9. Emit Events + Prometheus metrics                      │   │
│  └──────────────────────┬───────────────────────────────────┘   │
│          ServiceAccount │ IRSA                                   │
└─────────────────────────┼──────────────────────────────────────--┘
                          │
               ┌──────────┴──────────┐
               ▼                     ▼
  ┌─────────────────────────┐   ┌─────────────────────────┐
  │  AWS ACM                │   │  AWS CloudFront          │
  │  (same ARN on renewal)  │   │  (optional, non-fatal)   │
  └─────────────────────────┘   └─────────────────────────┘
```

## Security

- **Private keys are never logged.** The controller extracts cert fields by name and never passes `corev1.Secret` objects to log statements.
- **Patch-only access.** RBAC grants `get`, `list`, `watch`, `patch` on Secrets and `get`, `patch` on cert-manager `Certificate` resources — no `create`, `update`, or `delete`.
- **No ACM deletion.** The controller cannot delete certificates from ACM by design.
- **IRSA scoped to this ServiceAccount.** The IAM trust policy restricts `AssumeRoleWithWebIdentity` to the exact `system:serviceaccount:cert-manager-acm-sync:cert-manager-acm-sync` principal.

## License

Apache 2.0 — see [LICENSE](LICENSE).
