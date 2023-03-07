The [pipelines](https://github.com/google/fhir-data-pipes/blob/master/pipelines/)
directory contains code to transform data from a FHIR server
to either [Apache Parquet files](https://parquet.apache.org) for analysis or
another FHIR store for data integration.

[See this page if you are using OpenMRS](https://github.com/google/fhir-data-pipes/wiki/OpenMRS-Pipelines-(deprecated)).

There are two options for reading the source FHIR server:

*   Batch mode (FHIR-Search): This mode uses FHIR Search APIs to select resources to
    copy, retrieves them as FHIR resources, and transfers the data via FHIR APIs
    or Parquet files. This mode is generic and should work with any FHIR server.
*   Batch mode (JDBC): This mode uses the [Java Database Connectivity (JDBC)
    API](https://docs.oracle.com/javase/8/docs/technotes/guides/jdbc/) to read
    FHIR resources directly from the PostgreSQL database of a HAPI FHIR server,
    and transforms the data. JDBC support beyond HAPI (and OpenMRS) is not currently
    planned. Our long-term approach for a generic high-throughput alternative is to use
    the [FHIR Bulk Export API](https://build.fhir.org/ig/HL7/bulk-data/export.html).

There are two options for transforming the data to:

*   Parquet: Outputs the FHIR resources as Parquet files, using the
    [SQL-on-FHIR schema](https://github.com/FHIR/sql-on-fhir/blob/master/sql-on-fhir.md).
*   FHIR: Copies the FHIR resources to another FHIR server using FHIR APIs.

## Setup

1.  [Clone](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository)
    the [FHIR Data Pipes](https://github.com/google/fhir-data-pipes) project to
    your machine.
1.  Set the `utils` directory to world-readable: `chmod -R 755 ./utils`.
1.  Build binaries by running `mvn clean install` from the root directory of the
    repository.

## Run the pipeline

One way to run a pipeline directly is with the `java` command:

```
java -cp ./pipelines/batch/target/batch-bundled-0.1.0-SNAPSHOT.jar \
    org.openmrs.analytics.FhirEtl \
    --[see extra flags see below]
```

Add the necessary parameters depending on your use case, as seen below. The
options used for reading the source FHIR server and transforming the data depend
on the parameters used.  You can output to Parquet files and a FHIR server at the
same time by including the parameters for both.

These examples are set up to work with [local test servers](https://github.com/google/fhir-data-pipes/wiki/Try-the-pipelines-using-local-test-servers).

### Example: FHIR Search to Parquet files

The pipeline will use FHIR Search to fetch data as long as `jdbcModeEnabled` is
unset or false. Parquet files are output since `outputParquetPath` is set.

Example run:

```shell
java -cp ./pipelines/batch/target/batch-bundled-0.1.0-SNAPSHOT.jar \
    org.openmrs.analytics.FhirEtl \
    --fhirServerUrl=http://localhost:8091/fhir \
    --outputParquetPath=/tmp/TEST/ \
    --resourceList=Patient,Encounter,Observation
```

### Example: HAPI FHIR JDBC to a FHIR server

To use JDBC, create a copy of
[hapi-postgres-config.json](https://github.com/google/fhir-data-pipes/utils/hapi-postgres-config.json)
and edit the values to match your database server.

Include the following parameters:
*   `jdbcModeEnabled=true`
*   `fhirDatabaseConfigPath`, set to to your DB config file

To use JDBC with a HAPI FHIR server using Postgres, also include:
*   `jdbcModeHapi=true`
*   `jdbcDriverClass=org.postgresql.Driver`

Resources will be pushed to the FHIR server specified in `fhirSinkPath`
since that field is present.

Example run:

```shell
java -cp ./pipelines/batch/target/batch-bundled-0.1.0-SNAPSHOT.jar \
    org.openmrs.analytics.FhirEtl \
    --fhirServerUrl=http://localhost:8091/fhir \
    --resourceList=Patient,Encounter,Observation \
    --fhirDatabaseConfigPath=./utils/hapi-postgres-config.json \
    --jdbcModeEnabled=true --jdbcModeHapi=true \
    --jdbcMaxPoolSize=50 --jdbcFetchSize=1000 \
    --jdbcDriverClass=org.postgresql.Driver \
    --fhirSinkPath=http://localhost:8099/fhir \
    --sinkUserName=hapi --sinkPassword=hapi
```

## Parameters

This section documents the parameters used by the various pipelines. For more
information on parameters, see
[`FhirEtlOptions`](https://github.com/google/fhir-data-pipes/blob/master/pipelines/batch/src/main/java/org/openmrs/analytics/FhirEtlOptions.java).

### Common parameters

These parameters are used regardless of the type of pipeline run.

*   `fhirServerUrl` - The base URL of the source FHIR server instance. Required.
*   `fhirServerUserName` - The HTTP Basic Auth username to access the fhir
        server APIs. Default: `admin`
*   `fhirServerPassword` - The HTTP Basic Auth password to access the fhir
    server APIs. Default: `Admin123`
*   `resourceList` - A comma-separated list of [FHIR
    resources](https://www.hl7.org/fhir/resourcelist.html) to include in the
    pipeline. Default: `Patient,Encounter,Observation`
*   `runner` - [The Apache Beam
    Runner](https://beam.apache.org/documentation/runners/capability-matrix/)
    to use. Pipelines supports DirectRunner and FlinkRunner by default; other
    runners can be enabled by Maven profiles, e.g., [DataflowRunner](https://github.com/google/fhir-data-pipes/blob/6a3c99cc47bb1331e8e5a0884a9d1e3d069b950c/pipelines/batch/pom.xml#L260).

### FHIR-Search input parameters

*   `batchSize` - The number of resources to fetch in each API call. Default:
    `100`

### JDBC input parameters

*   `fhirDatabaseConfigPath` - Path to the FHIR database config for JDBC mode.
    Default: `../utils/hapi-postgres-config.json`
*   `jdbcModeEnabled` - If true, uses JDBC mode. Default: `false`
*   `jdbcModeHapi` - If true (with `jdbcModeEnabled`), uses JDBC mode for a HAPI
    source server. Default: `false`
*   `jdbcFetchSize` - The fetch size of each JDBC database query. Default:
    `10000`
*   `jdbcMaxPoolSize` - The maximum number of database connections. Default:
    `50`
*   `jdbcDriverClass` - The JDBC driver to use. Should be set to
    `org.postgresql.Driver` for HAPI FHIR Postgres access. Default:
    `com.mysql.cj.jdbc.Driver`

### Parquet output parameters

*   `outputParquetPath` - The file path to write Parquet files to, e.g.,
    `./tmp/parquet/`. Default: empty string, which does not output Parquet files.

### FHIR sink parameters

*   `fhirSinkPath` - A base URL to a target FHIR server, or the relative path of
    a GCP FHIR store, e.g. `http://localhost:8091/fhir` for a FHIR server or
    `projects/PROJECT/locations/LOCATION/datasets/DATASET/fhirStores/FHIR-STORE-NAME`
    for a GCP FHIR store. If you don't need to push to a sink FHIR server, you
    can leave this flag empty which is the default. If using a GCP FHIR store,
    [see here for setup information](https://github.com/google/fhir-data-pipes/wiki/Create-a-Google-Cloud-FHIR-Store-and-BigQuery-Dataset).
*   `sinkUserName` - The HTTP Basic Auth username to access the FHIR sink. Not
    used for GCP FHIR stores.
*   `sinkPassword` - The HTTP Basic Auth password to access the FHIR sink. Not
    used for GCP FHIR stores.

### A note about Beam runners

If the pipeline is run on a single machine (i.e., not on a distributed cluster),
for large datasets consider using a production grade runner like Flink. This can
be done by adding `--runner=FlinkRunner` to the above command lines (use
`--maxParallelism` and `--parallelism` to control parallelism). For our
particular case, this should not give a significant run time improvement but may
avoid some of the memory issues of `DirectRunner`.

### Common questions

-   **Do I need to have a local HAPI server to load to?** No, this is only
    needed if you want to test sending data to a local HAPI FHIR server and is
    not needed if you are only generating Parquet files.

## How to query the data warehouse

See [`dwh` directory](https://github.com/google/fhir-data-pipes/blob/master/dwh).