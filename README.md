# Iceberg REST Catalog on Cloudera: reading shared Iceberg tables from any engine

I wanted to show that external engines can read Apache Iceberg tables straight out of the Cloudera DataLake Hive Metastore through its embedded Iceberg REST Catalog, with no CDW and no copied credentials. One catalog, many consumers: OSS Spark, AWS EMR Spark, Athena for Spark, Apache Flink / SSB and Apache NiFi all query the same shared tables over a Knox-fronted OAuth2 endpoint.

This repo holds the scripts and artifacts behind that build. It stands up the environment, seeds Iceberg tables through Impala, enables the REST Catalog and runs each consumer against it.

## How the catalog is served

The Iceberg REST service runs inside the HMS JVM (embedded Jetty) and sits behind Knox. Auth is OAuth2 `client_credentials` that returns a JWT, and Apache Ranger handles authorization. External clients hit this URL:

```
https://<DL_GATEWAY_HOST>/<DL_NAME>/cdp-datashare-access/iceberg-rest/v1/…
```

Because the catalog lives in HMS, it serves exactly what HMS knows about. These constraints are fixed:

| Constraint | Why | What I do |
| :-- | :-- | :-- |
| Runtime 7.3.2 GA | REST Catalog / Data Sharing is a 7.3.2 GA feature | Pin the DataLake to `7.3.2` |
| Single IDBroker | IDBroker HA breaks credential vending | `LIGHT_DUTY` DataLake (never `ENTERPRISE`/HA) |
| `CDP_DATA_SHARE_ADMIN` entitlement | Gates the data-share feature | Enable it tenant-wide before deploy, plus the `DataShareAdmin` role per env |
| `client.region` when the bucket is not in `us-west-2` | Clients otherwise get an HTTP 301 | Set `client.region` in the HMS safety valve and on every client |
| Base SDX has no query engine | The DataLake HMS can't run `CREATE`/`INSERT` | Add an Impala Data Hub to seed the Iceberg tables |
| The data share vends read-only S3 creds | By design | Reads work anywhere; writes go through Impala (see below) |

## Architecture

```
                        ┌──────────────── CDP Public Cloud (Runtime 7.3.2) ───────────────┐
                        │                                                                  │
  Impala Data Hub  ─────┼──► DataLake HMS  ──►  Iceberg REST Catalog (embedded in HMS JVM) │
  (seeds + writes)      │      (tables live here)         │  fronted by Knox (OAuth2/JWT)  │
                        └─────────────────────────────────┼──────────────────────────────┘
                                                           │  https://…/iceberg-rest/v1/
        ┌──────────────────────┬───────────────────┬──────┴───────┬────────────────────┐
        ▼                      ▼                   ▼               ▼                    ▼
   OSS Spark (k8s)       EMR Spark            Athena-for-Spark   Flink / SSB          NiFi
   k8s/                  (same conf)          athena/            flink/               nifi/
                                                                             (InvokeHTTP · GetIceberg · QueryIceberg)
```

Reads use IDBroker-vended S3 STS credentials, unlocked by the `X-Iceberg-Access-Delegation: vended-credentials` header on `loadTable`. Writes never touch the read datashare. They route through Impala, the authoritative HMS Iceberg writer (`nifi/write-dbcp-impala/`).

## Repo layout

| Path | What it is |
| :-- | :-- |
| `test-rest-catalog.sh` | Start here. Read-only validation: JWT exchange, list namespaces, list tables, load a table (shows the vended-cred keys). Never modifies CDP. |
| `monday-redeploy.sh` | The weekly rebuild in one command. Bumps `enddate`, runs `teardown.sh`, `preflight.sh`, `redeploy.sh`, then the Trino VW playbook from [`trino-demo`](https://github.com/cldr-steven-matison/trino-demo), verifies both and logs to `monday-redeploy-<date>-<HHMM>.log`. Linux or macOS deploy host. |
| `teardown.sh` | Full, idempotent wipe of everything named `srm-iceberg`: CDW, Data Hubs, the CDP env (cascading), the terraform-owned AWS shell, then an orphan sweep by name/tag. Exits 1 if anything remains. |
| `preflight.sh` | Read-only gate before `terraform apply`: tooling, auth, tfvars, empty terraform state, and zero `srm-iceberg` leftovers in CDP or AWS. |
| `redeploy.sh` | Rebuild on an empty account: env, DataLake and Impala Data Hub, seed tables, enable the REST Catalog, create external users, share tables, validate (about 1h40m). |
| `common.sh` | Names, paths and lookups shared by the scripts above. |
| `seed-impala.py` | Seed an Iceberg table into HMS via Impala over Knox (LDAP workload auth). |
| `sql/` | Table DDL and seed data: `airlines` (3 rows), `flights` (120k rows, 12 monthly partitions for manifest-pruning demos), `nifi_sink`. |
| `k8s/` | OSS Spark reading the REST Catalog as a Kubernetes `Job` (`apache/spark:3.5.3`). |
| `athena/` | Athena-for-Spark calculation (`.py` and notebook) using the same catalog config block as OSS/EMR Spark. |
| `flink/` | Flink / SSB (CSA). A Dockerfile that layers the Iceberg and hadoop runtime jars (fetched separately, gitignored) onto the Cloudera Flink image. |
| `nifi/` | NiFi read paths (`InvokeHTTP` with no extra dependencies, plus native `GetIceberg` and `QueryIceberg` with predicate and projection pushdown), the build and run scripts, the `jackson-fix/` NAR recipe and the `write-dbcp-impala/` write leg. |
| `bastion/` | An EC2 bastion and SSH SOCKS proxy for reaching private-subnet Trino and Hue. See [`bastion/README.md`](bastion/README.md). |

## Prerequisites

I run this against a CDP Public Cloud environment on Runtime 7.3.2 with a `LIGHT_DUTY` DataLake, an Impala Data Hub, the REST Catalog enabled and a data share activated for an external user. `redeploy.sh` builds all of that from a `cdp-tf-quickstarts` Terraform base.

CLI tools:

- `curl`, `jq` and `python3` with `impyla` (for `seed-impala.py`)
- `terraform` 1.16 or later, plus the `aws` and `cdp` CLIs for `redeploy.sh` and `teardown.sh`
- the `~/.venvs/clouderacloud` venv from the `trino-demo` README, for the Trino leg of `monday-redeploy.sh`

Credentials you supply locally (all gitignored, never committed):

- `credentials.json` holds the external user's REST-catalog OAuth client: `{ "clientId", "secret", "username" }`.
- `.workload.creds` is a one-line CDP workload password for Impala LDAP. You can set `$WORKLOAD_PASSWORD` instead.
- `config.env` holds the environment and DataLake CRNs. `redeploy.sh` writes it.

Environment variables you export in your shell, or write as `export` lines into `local.env` in the repo root (gitignored, `chmod 600`), which `common.sh` and `test-rest-catalog.sh` source when it exists:

| Variable | Used by | What it is |
| :-- | :-- | :-- |
| `CDP_DOMAIN` | `common.sh` and everything that sources it, `test-rest-catalog.sh`, `seed-impala.py`, `nifi/build-get-flow.sh`, `nifi/write-dbcp-impala/`, `nifi/write-native/` | Your tenant DNS suffix, `<env-short>.<tenant-id>.cloudera.site`. It is the part of the DataLake gateway host after `srm-iceberg-aw-dl-gateway.`. |
| `CDP_GATEWAY_HOST` | `athena/query-athena.py` and the notebook | The full DataLake gateway host, `srm-iceberg-aw-dl-gateway.<CDP_DOMAIN>`. |
| `NIFI_USER`, `NIFI_PASSWORD` | every `nifi/*.sh` script that requests a NiFi token | The NiFi single-user login. |
| `WORKLOAD_PASSWORD` | `seed-impala.py`, `nifi/write-dbcp-impala/impala.py` | Optional. Replaces `.workload.creds`. |

The NiFi scripts that run inside the `nifi-client` pod need the login passed in with the command, which is what `redeploy.sh` does for step 8:

```bash
kubectl -n cfm-streaming exec -i nifi-client -- env NIFI_USER="$NIFI_USER" NIFI_PASSWORD="$NIFI_PASSWORD" sh /tmp/refresh-oauth.sh
```

The k8s job reads the gateway host from the `GW` env value in `k8s/spark-iceberg-job.yaml`. Replace `<datalake-gateway-host>` there before you apply it. The DataLake name, S3 warehouse and NiFi object IDs are set at the top of each script. They belong to one deployment, so I update them on every rebuild.

## Quickstart

```bash
# 1. Verify the REST Catalog is live and readable (read-only, safe to run anytime)
export CDP_DOMAIN=<env-short>.<tenant-id>.cloudera.site
bash test-rest-catalog.sh poc_uc2 airlines

# 2. (Re)seed tables via Impala if needed
WORKLOAD_PASSWORD=… python seed-impala.py sql/seed-airlines.sql

# 3. Run a consumer, here OSS Spark on Kubernetes
kubectl create secret generic cdp-jwt --from-literal=token="$FRESH_KNOX_JWT" -n iceberg-demo
kubectl apply -f k8s/spark-iceberg-job.yaml
```

Each consumer directory (`athena/`, `flink/`, `nifi/`) stands on its own. The NiFi write leg has its own [`nifi/write-dbcp-impala/README.md`](nifi/write-dbcp-impala/README.md).

## Secret hygiene

Knox JWTs are short-lived, so I fetch them fresh at submit time and never commit a populated token. Credential files, PEM/CRT/KEY material, `config.env`, logs and the large Flink dependency jars are all gitignored. Nothing in version control contains a secret.

## Built on

- [cdp-tf-quickstarts](https://github.com/cloudera-labs/cdp-tf-quickstarts), the Terraform base `redeploy.sh` builds from.
- [trino-demo](https://github.com/cldr-steven-matison/trino-demo), the Trino VW leg of `monday-redeploy.sh`.
- [cloudera.cloud](https://github.com/cloudera-labs/cloudera.cloud), the Ansible collection that playbook uses.

## License

Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
