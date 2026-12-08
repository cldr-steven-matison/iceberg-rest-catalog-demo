# NiFi to Impala Data Hub Iceberg write

This is the write and round-trip leg of the CDP Public Cloud 7.3.2 Iceberg demo. NiFi generates its own rows and INSERTs them into an Iceberg table over a Cloudera Impala DBCP pool (JDBC over Knox/LDAP). Impala performs the S3 write and the HMS commit server-side with its own IDBroker mapping. No S3 credentials ever sit in NiFi, and the table is the authoritative HMS-registered Iceberg table that Impala, Hive and Flink all read.

It sits apart from the REST-catalog read demo (`IcebergNativeCatalogDemo`, `RESTCatalogService`, GetIceberg/QueryIceberg) and does not touch it. It does not use PutIceberg either. The write here is `PutDatabaseRecord`.

```
NiFi PG "IcebergImpalaDbcpDemo":
  GenerateFlowFile (3 rows we own) --success--> PutDatabaseRecord (INSERT) --> ImpalaConnectionPool
                                                                 \--failure--> LogAttribute

Impala API (impala.py):  create table (STORED BY ICEBERG)  +  verify count(*)
```

## Why DBCP to Impala and not a catalog service

The REST datashare only vends read-only S3 creds, and a `HadoopCatalogService` would write by S3 directory convention into a table Impala can't see (catalog mismatch). Routing the write through Impala's JDBC endpoint avoids both, because Impala is the authoritative HMS Iceberg writer.

## Files

| File | Purpose |
|---|---|
| `env.sh` | All coordinates (Impala host, httpPath, table, NiFi pod). No secrets. |
| `ddl.sql` | `CREATE TABLE IF NOT EXISTS poc_uc2.nifi_dbcp_sink (...) STORED BY ICEBERG` |
| `impala.py` | Impala-API `create` (apply ddl) and `verify` (row count). Reuses `seed-impala.py`'s connection. |
| `build-dbcp-write.sh` | Idempotent build of the NiFi PG, built STOPPED. Secrets go to the parameter context only. |
| `teardown-dbcp-write.sh` | Removes only this PG and its parameter context. |

## Run it against a fresh 7.3.2 env

I need the `iceberg-lab` minikube profile up, `mynifi-0` Running, a current `../../.workload.creds` (workload password, one line) and `pip install impyla thrift_sasl` wherever I run `impala.py`. The scripts read these from my shell, so export them first and never commit them:

```sh
export CDP_DOMAIN=<env-short>.<tenant-id>.cloudera.site   # tenant DNS suffix
export NIFI_USER=<nifi single-user name>
export NIFI_PASSWORD=<nifi single-user password>
```

Edit `env.sh` if the CDP env coordinates changed. Then:

```sh
python impala.py create          # 1. create the Iceberg table via Impala
bash   build-dbcp-write.sh       # 2. build the NiFi PG (STOPPED); check the controller service report says VALID
# 3. Start the PG in the NiFi UI (or `nifi start` the two processors); GenRows fires once an hour
python impala.py verify          # 4. count(*) climbs by 3 per GenRows run
```

After that I re-export the PG JSON and commit it, since a canvas that is not in version control is one restart from gone. `bash teardown-dbcp-write.sh` cleans up.

## Notes

- `PutDatabaseRecord` emits `INSERT INTO … VALUES (?)` batches and Impala accepts them (many small files, which is fine for a demo). If the driver balks at batching, drop `put-db-record-max-batch-size` to `1`.
- The pool uses the JVM public-CA truststore (`/usr/lib/jvm/jre/lib/security/cacerts`) to validate the Knox `*.cloudera.site` cert, so no custom truststore is needed.
- The PG is built STOPPED so I can start it myself once the table exists.
