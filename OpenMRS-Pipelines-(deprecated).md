This project originally started as a series of pipelines for OpenMRS. Although
the OpenMRS pipelines are no longer under active development, they continue to work.

These pipelines are tested with [OpenMRS](https://openmrs.org) instances as the
source using the [OpenMRS FHIR2
Module](https://addons.openmrs.org/show/org.openmrs.module.openmrs-fhir2-module).

There are three modes of transfer for OpenMRS:

-   [**Batch mode (FHIR)**](#batch-mode-using-fhir-search): This mode uses FHIR
  Search APIs to select resources to copy, retrieves them as FHIR resources, and
    transfers the data via FHIR APIs or Parquet files.
-   [**Batch mode (JDBC)**](#batch-mode-using-jdbc): This mode uses JDBC to read
    the IDs of entities in an OpenMRS MySQL database, retrieves those entities
    as FHIR resources, and transfers the data via FHIR APIs or Parquet files.
-   **[Streaming mode (Debezium)](#streaming-mode-debezium)**: This mode
    continuously listens for changes to the underlying OpenMRS MySQL database
    using
    [Debezium](https://debezium.io/documentation/reference/1.2/connectors/mysql.html).

There is also a query module built on top of the generated data warehouse.

## Setup

1.  [Clone](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository)
    the [FHIR Data Pipes](https://github.com/google/fhir-data-pipes) project to
    your machine.
1.  Set the `utils` directory to world-readable: `chmod -R 755 ./utils`.
1.  Build binaries by running `mvn clean install` from the root directory of the
    repository.

## Prerequisites

-   An [OpenMRS](https://openmrs.org) instance with the latest version of the
    [FHIR2
    Module](https://addons.openmrs.org/show/org.openmrs.module.openmrs-fhir2-module)
    installed, or a [HAPI](https://hapifhir.io/) instance.
    -   There is an [OpenMRS Reference Application](#run-openmrs-using-docker)
        image with these prerequisites and demo data you can use to try things
        out.
    -   There is a [HAPI FHIR source server and
        database](/docker/hapi-compose.yml) image you can use for testing.
-   A target output for the data. Supported options are Apache Parquet files or
    a FHIR server such as HAPI FHIR or [Google Cloud Platform FHIR
    stores](https://cloud.google.com/healthcare/docs/how-tos/fhir).
    -   You can use our [HAPI FHIR server](#run-hapi-fhir-server-using-docker)
        image for testing FHIR API targets.
    -   [Learn how to create a compatible GCP FHIR
        store](#create-a-google-cloud-fhir-store-and-bigquery-dataset), if you
        want to use this option.

### Installing the FHIR2 Module

**To install via web**: Log in to OpenMRS as an administrator, go to **System
Administration > Manage Modules > Search from Addons**, search for the `fhir2`
module, and install. Make sure to install the `fhir2` module, not `fhir`.

**To install via .omod file**: Go to [FHIR2 Module](https://addons.openmrs.org/show/org.openmrs.module.openmrs-fhir2-module)
and download the .omod file. Go to **Advanced Administration > Module
Properties** and find the modules folder. Move the .omod file to the modules
folder then restart OpenMRS.

[Learn more about OpenMRS
modules](https://guide.openmrs.org/en/Configuration/customizing-openmrs-with-plug-in-modules.html).

## Batch mode

Batch mode can use two different methods to query the source database. By
default it uses [FHIR Search](https://www.hl7.org/fhir/search.html) API calls to
find the resources to copy. Alternatively, it can use
[JDBC](https://en.wikipedia.org/wiki/Java_Database_Connectivity) to query the
FHIR database directly.

### Using Batch mode

First, complete the [Setup](#setup) instructions.

The next sections describe parameters specific to Batch mode. See [Common
Parameters](#common-parameters) for information about the other parameters.

### Batch mode using FHIR Search

To start Batch Mode using FHIR Search, run:

```shell
$ java -cp ./pipelines/batch/target/batch-bundled-0.1.0-SNAPSHOT.jar \
    org.openmrs.analytics.FhirEtl \
    --fhirServerUrl=http://localhost:8099/openmrs/ws/fhir2/R4 \
    --fhirServerUserName=admin --fhirServerPassword=Admin123 \
    --fhirSinkPath=http://localhost:8098/fhir \
    --sinkUserName=hapi --sinkPassword=hapi \
    --outputParquetPath=/tmp/TEST/ \
    --resourceList=Patient,Encounter,Observation --batchSize=20
```

Parameters:

*   `resourceList` - A comma-separated list of [FHIR
    resources](https://www.hl7.org/fhir/resourcelist.html) to be fetched from
    OpenMRS. Default: `Patient,Encounter,Observation`
*   `batchSize` - The number of resources to fetch in each API call. Default:
    `100`

### Batch mode using JDBC

To start Batch Mode using JDBC, run:

```shell
$ java -cp ./pipelines/batch/target/batch-bundled-0.1.0-SNAPSHOT.jar \
    org.openmrs.analytics.FhirEtl \
    --fhirServerUrl=http://localhost:8099/openmrs/ws/fhir2/R4 \
    --fhirServerUserName=admin --fhirServerPassword=Admin123 \
    --fhirSinkPath=http://localhost:8098/fhir \
    --sinkUserName=hapi --sinkPassword=hapi \
    --outputParquetPath=/tmp/TEST/ \
    --resourceList=Patient,Encounter,Observation --batchSize=20 \
    --jdbcModeEnabled=true --jdbcMaxPoolSize=50 \
    --jdbcDriverClass=com.mysql.cj.jdbc.Driver
```

Parameters:

*   `resourceList` - A comma-separated list of FHIR Resources to be fetched from
    OpenMRS. Default: `Patient,Encounter,Observation`
*   `batchSize` - The number of resources to fetch in each API call. Default:
    `100`
*   `jdbcModeEnabled` - If true, uses JDBC mode. Default: `false`
*   `jdbcMaxPoolSize` - The maximum number of database connections. Default:
    `50`
*   `jdbcDriverClass` - The fully qualified class name of the JDBC driver. This
  generally should not be changed. Default: `com.mysql.cj.jdbc.Driver`

## Streaming mode (Debezium)

The Debezium-based streaming mode provides real-time downstream consumption of
incremental updates, even for operations that were performed outside the OpenMRS
API, e.g., data cleaning, module operations, and data syncing/migration. It
captures incremental updates from the MySQL database binlog then streams both
FHIR and non-FHIR data for downstream consumption. It is not based on Hibernate
Interceptor or Event Module; therefore, all events are captured from day 0 and
can be used independently without the need for a batch pipeline. It also
tolerates failures like application restarts or crashes, as the pipeline will
resume from the last processed offset.

### Getting Started

1.  Edit `../utils/dbz_event_to_fhir_config.json`. Find the
    `debeziumConfigurations` section at the top of the file and edit the values
    to match your environment. See the documentation on [Debezium MySQL
    Connector
    properties](https://debezium.io/documentation/reference/connectors/mysql.html#mysql-property-name)
    for more information.
2.  Build binaries with `mvn clean install`.
3.  Run the pipeline to a FHIR server and Parquet files:

    ```shell
    $ java -cp ./pipelines/streaming/target/streaming-bundled-0.1.0-SNAPSHOT.jar \
      org.openmrs.analytics.Runner \
      --fhirServerUrl=http://localhost:8099/openmrs/ws/fhir2/R4 \
        --fhirServerUserName=admin --fhirServerPassword=Admin123 \
        --fhirSinkPath=http://localhost:8098/fhir \
        --sinkUserName=hapi --sinkPassword=hapi \
        --outputParquetPath=/tmp/TEST/ \
        --fhirDebeziumConfigPath=./utils/dbz_event_to_fhir_config.json
    ```

    Or to a GCP FHIR store:

    ```shell
    $ java -cp ./pipelines/streaming/target/streaming-bundled-0.1.0-SNAPSHOT.jar \
      org.openmrs.analytics.Runner \
      --fhirServerUrl=http://localhost:8099/openmrs/ws/fhir2/R4 \
        --fhirServerUserName=admin --fhirServerPassword=Admin123 \
        --fhirSinkPath=projects/PROJECT/locations/LOCATION/datasets/DATASET/fhirStores/FHIRSTORENAME \
        --fhirDebeziumConfigPath=../utils/dbz_event_to_fhir_config.json
    ```

The next sections describe parameters specific to Debezium Streaming mode. See
[Common Parameters](#common-parameters) for information about the other
parameters.

Parameters:

*   `fhirDebeziumConfigPath` - The path to the configuration file containing
    MySQL parameters and FHIR mappings. This generally should not be changed.
    Default: `../utils/dbz_event_to_fhir_config.json`

If `outputParquetPath` is set, there are additional parameters:

*   `secondsToFlushParquetFiles` - The number of seconds to wait before flushing
    all Parquet writers with non-empty content to files. Use `0` to disable.
    Default: `3600`.
*   `rowGroupSizeForParquetFiles` - The approximate size in bytes of the
    row-groups in Parquet files. When this size is reached, the content is
    flushed to disk. This is not used if there are less than 100 records. Use
    `0` to use the default Parquet row-group size. Default: `0`.

### Common questions

*   **Will this pipeline include historical data recorded before the `mysql
    binlog` was enabled?** Yes. By default, the pipeline takes a snapshot of the
    entire database and will include all historical data.

*   **How do I stop Debezium from taking a snapshot of the entire database?**
    Set `snapshotMode` in the config file to `schema_only` i.e., `"snapshotMode"
    : "initial"`. Other options include: `when_needed`, `schema_only`, `initial`
    (default), `never`, e.t.c. See the [`debezium
    documentation`](https://camel.apache.org/components/latest/debezium-mysql-component.html)
    for more details.
