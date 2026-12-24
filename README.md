# OCF Scheduler BOSH Release

A [BOSH](https://bosh.io) release for deploying the [OCF Scheduler](https://github.com/cloudfoundry-community/ocf-scheduler), which provides cron-style job and HTTP call scheduling for Cloud Foundry applications.

## Jobs

### `scheduler`

The long-running OCF Scheduler process, managed by monit. Runs the pre-built scheduler binary from `/var/vcap/packages/scheduler/bin/scheduler`. On startup, the control script also invokes `tzlist` to initialize timezone data before launching the main process.

### `smoke-tests`

An errand that authenticates to Cloud Foundry, creates a temporary space, installs the OCF Scheduler CF CLI plugin, runs Go acceptance tests, and tears down the space on exit.

## Architecture

```mermaid
graph TD
    BOSH["BOSH Director"] -->|deploys| VM["Scheduler VM"]
    VM -->|runs| Scheduler["scheduler job"]
    Scheduler -->|connects| PG["PostgreSQL"]
    Scheduler -->|connects| CF["CF API"]
    Scheduler -->|authenticates via| UAA["UAA"]
    BOSH -->|runs errand| ST["smoke-tests"]
    ST -->|exercises scheduler via| CF
```

## Deployment

### Prerequisites

- A BOSH Director

- A Cloud Foundry deployment with UAA

- A PostgreSQL database (external or co-located)

- A UAA client configured with appropriate scopes for the scheduler

### Upload the Release

```shell
bosh upload-release https://github.com/cloudfoundry-community/ocf-scheduler-boshrelease/releases/download/v1.0.0/ocf-scheduler-1.0.0.tgz
```

### Properties Reference

#### `scheduler` job

| Property | Required | Default | Description |
|---|---|---|---|
| `scheduler.uaa.client_id` | Yes | | UAA client ID |
| `scheduler.uaa.client_secret` | Yes | | UAA client secret |
| `scheduler.uaa.endpoint` | Yes | | UAA endpoint URL |
| `scheduler.cf.api` | Yes | | Cloud Foundry API endpoint |
| `scheduler.ca_certs` | No | | PEM certificates of extra CAs to trust. See [Certificates](#certificates) |
| `scheduler.skip_ssl_validation` | No | `false` | Do not verify the certificates of the CF API and UAA |
| `scheduler.tls.certificate` | No | | PEM certificate to serve the API with. See [Serving over TLS](#serving-over-tls) |
| `scheduler.tls.private_key` | With the certificate | | PEM private key of that certificate |
| `scheduler.postgres.uri` | Yes | | PostgreSQL connection URI (`postgres://user:pass@host:port/db`) |
| `scheduler.workers` | No | `20` | Number of scheduling workers |
| `scheduler.broker.enabled` | No | `false` | Serve the Open Service Broker API under `/v2` |
| `scheduler.broker.username` | No | `scheduler-broker` | Basic auth user that Cloud Controller sends to the broker |
| `scheduler.broker.password` | When the broker is enabled | | Basic auth password that Cloud Controller sends to the broker |
| `scheduler.broker.api_url` | When the broker is enabled | | Absolute URL of the scheduler API that binding credentials carry |
| `scheduler.broker.require_binding` | No | `false` | Refuse job and call creation for apps with no scheduler binding. Needs the broker enabled |

#### `smoke-tests` errand

| Property | Required | Description |
|---|---|---|
| `cf.api` | Yes | Cloud Foundry API endpoint |
| `cf.username` | Yes | CF admin username |
| `cf.password` | Yes | CF admin password |
| `cf.organization` | Yes | CF organization for test space |
| `cf.space` | Yes | CF space (a temporary sub-space is created) |
| `cf.ca_certs` | No | PEM certificates of extra CAs to trust, as one text or a list |
| `cf.skip_ssl_validation` | No | Do not verify the certificates of the CF API and UAA. Defaults to `false` |

#### Certificates

This section needs release 2.4.0 or later of this BOSH release. Earlier ones do not verify certificates.

The scheduler verifies the certificates of the CF API, of UAA, and of the servers that scheduled HTTP calls go to. It trusts the CAs that the VM trusts. If a private CA signed any of these certificates, put that CA in `scheduler.ca_certs` before you deploy:

```yaml
scheduler:
  ca_certs: |
    -----BEGIN CERTIFICATE-----
    ...
    -----END CERTIFICATE-----
```

Without it, the scheduler stops at startup when it cannot verify the CF API, answers requests with 401 when it cannot verify UAA, and fails the scheduled calls it cannot verify.

**Before you upgrade:** earlier releases did not verify any of these certificates. Scheduled calls to a server with a private, expired, or wrong-name certificate worked, and now fail. `scheduler.ca_certs` helps with a private CA only; the other certificates have to be replaced. A call that is redirected from `https` to `http` on another host or port also fails now, because its `Authorization` header would be sent without encryption. If you escaped `$`, a quote, a backquote, or a backslash in a property for the shell, remove the escaping: properties of both jobs now reach the programs as you write them.

The scheduler trusts these CAs for every host it connects to, and also for the database when `scheduler.postgres.uri` asks for a verified certificate. Whoever holds the key of such a CA can impersonate any of those servers, so add only CAs that you trust that far.

`scheduler.skip_ssl_validation: true` turns verification off for the CF API and UAA. Scheduled calls are still verified. Use it for testing only: someone on the network between the scheduler and those servers can then read the users' tokens and the client secret, which can give admin access to all of Cloud Foundry. They can also pose as UAA to get in as an admin.

The `smoke-tests` errand has the same two settings, `cf.ca_certs` and `cf.skip_ssl_validation`. Its skip setting covers every connection that the tests make with the cf CLI. It logs in as a CF admin, so skipping verification puts that password at risk.

#### Serving over TLS

This section needs release 2.4.0 or later of this BOSH release.

By default the scheduler serves plain HTTP on port 8000, so the router sends users' tokens and the broker password to it unencrypted. To encrypt that connection, give the scheduler a certificate and its key, and register its route with `tls_port`:

```yaml
# scheduler job
scheduler:
  tls:
    certificate: ((scheduler_tls.certificate))
    private_key: ((scheduler_tls.private_key))

# route_registrar job
route_registrar:
  routes:
  - name: scheduler
    tls_port: 8000
    server_cert_domain_san: scheduler.system.example.com
    registration_interval: 10s
    uris:
    - scheduler.system.example.com
```

The certificate must carry the name in `server_cert_domain_san`, and the router must trust the CA that signed it, through `router.ca_certs` or its VM. Otherwise the router answers 526. Change both jobs in the same deploy: with a certificate the scheduler refuses plain HTTP, so a route that still uses `port` stops working.

### Running Smoke Tests

```shell
bosh run-errand smoke-tests
```

### Installing the CF CLI Plugin

People create and schedule jobs and calls with the [OCF Scheduler plugin](https://github.com/cloudfoundry-community/ocf-scheduler-cf-plugin) for the cf CLI. Deploying this release does not install it on anyone's machine. Each person installs it on their own, as the plugin's README describes under [How to install](https://github.com/cloudfoundry-community/ocf-scheduler-cf-plugin#how-to-install).

The release carries a copy of the plugin for the `smoke-tests` errand, which installs it on its own VM. The notes of each release name the version of that copy.

## Packages

| Package | Contents |
|---|---|
| `scheduler` | Pre-built scheduler and tzlist, linux amd64 and arm64 |
| `scheduler-cf-plugin` | CF CLI plugin: the native binary, plus every published platform under `dist/` |
| `scheduler-crossbuilds` | Darwin scheduler builds. Referenced by no job, so carried in the release but never compiled |
| `golang-1.22-linux` | Go toolchain (used by smoke-tests at runtime) |
| `cf-cli-8-linux` | CF CLI v8 (used by smoke-tests) |
| `smoke-tests` | Go acceptance test source and vendored dependencies |

The architecture is selected at compile time from `uname -m`, so one
release deploys to both amd64 and arm64 stemcells.

## Development

### Creating a Dev Release

```shell
bosh create-release --force
bosh upload-release
```

### Updating Blobs

`make blobs` pins the upstream artifacts. The same targets are used by
hand, by Concourse, and by GitHub Actions — run `make help` for the
full list.

```shell
make blobs                                  # every source, latest release
make blobs-ocf-scheduler REF=v2.0.1         # one source, a specific tag
make blobs-ocf-scheduler FROM=./downloaded  # assets already on disk
```

Both upstream tag schemes resolve: `v2.0.1`, `v-2.0.1`, and a bare
`2.0.1` all find the same release. A missing linux asset is fatal; a
missing darwin or windows asset warns and continues.

Each bump removes that source's stale blobs, adds the new ones, uploads
them, and commits the change.

### Blobstore Credentials

S3 credentials reach `bosh` only through `config/private.yml`, which is
gitignored. Two ways to supply them:

- **Keep your own `config/private.yml`.** It is used as-is and never
  modified or removed.
- **Set `AWS_ACCESS_KEY` and `AWS_SECRET_KEY`.** A temporary
  `config/private.yml` is generated and deleted when the run finishes.

```yaml
---
blobstore:
  provider: s3
  options:
    access_key_id: YOUR_ACCESS_KEY
    secret_access_key: YOUR_SECRET_KEY
```

## Contributing

Issues and pull requests are welcome on [GitHub](https://github.com/cloudfoundry-community/ocf-scheduler-boshrelease). Please target the `develop` branch for pull requests.

