This guide shows how to bring up servers with Docker images to test the FHIR Data
Pipes pipelines.

**Note**: All commands are run from the root directory of the repository.

1.  Create an external Docker network named `cloudbuild`:

    ```
    docker network create cloudbuild
    ```

2.  Bring up FHIR source server. This can be either:

    *   [HAPI source server with
        Postgres](https://github.com/google/fhir-data-pipes/blob/master/docker/hapi-compose.yml):

        ```shell
        docker-compose  -f ./docker/hapi-compose.yml up  --force-recreate -d
        ```

        The base FHIR URL for this server is `http://localhost:8091/fhir`. 

    *   [OpenMRS Reference Application with
        MySQL](https://github.com/google/fhir-data-pipes/blob/master/docker/openmrs-compose.yaml):

        ```shell
        docker-compose -f ./docker/openmrs-compose.yml up --force-recreate -d
        ```

        The base FHIR URL for this server is
        `http://localhost:8099/openmrs/ws/fhir2/R4`

3.  Upload the synthetic data stored in
    [sample_data](https://github.com/google/fhir-data-pipes/blob/master/synthea-hiv/sample_data)
    to the FHIR server that you brought up using the [Synthea data
    uploader](https://github.com/google/fhir-data-pipes/blob/master/synthea-hiv/README.md#Uploader).
    To upload to the HAPI FHIR server brought up in the previous step, run:

    ```shell
    python3 ./synthea-hiv/uploader/main.py HAPI http://localhost:8091/fhir \
    --input_dir ./synthea-hiv/sample_data
    ```

    Depending on your machine, using too many cores may slow down your machine
    or cause JDBC connection pool errors with the HAPI FHIR server. Reducing the
    number of cores using e.g. `--cores 8` should help at the cost of increasing
    the time to upload the data.

    The uploader requires the `google-auth` Python library, which you can install using


    ```shell
    pip install --upgrade google-auth
    ```

4.  Set up the target output. There's no additional setup to output Apache
    Parquet files. To set up a target [HAPI FHIR
    server](https://github.com/google/fhir-data-pipes/blob/master/docker/sink-compose.yml),
    run:

    ```shell
    docker-compose  -f ./docker/sink-compose.yml up  --force-recreate -d
    ```

    The base URL for this server is `http://localhost:8098/fhir`.

5.  Build the pipelines:

    ```shell
    mvn clean package
    ```

6.  Run the pipelines.

To start Batch Mode using JDBC, extracting from a HAPI FHIR server and loading
to a different FHIR server and to Parquet files, first update the value of the
`databaseHostName` to `"localhost"` in
[hapi-postgres-config.json](https://github.com/google/fhir-data-pipes/blob/master/utils/hapi-postgres-config.json)

## Additional notes for OpenMRS

Once running you can access OpenMRS at <http://localhost:8099/openmrs/> using
username "admin" and password "Admin123". The Docker image includes the required
FHIR2 module and demo data. Edit `docker/openmrs-compose.yaml` to change the
default port.

**Note:** If `docker-compose` fails, you may need to adjust file permissions. In
particular if the permissions on `mysqld.cnf` is not right, the `datadir` set in
this file will not be read by MySQL and it will cause OpenMRS to require its
`initialsetup` (which is not needed since the MySQL image already has all the
data and tables needed):

```shell
$ docker-compose -f docker/openmrs-compose.yaml down -v
$ chmod a+r docker/mysql-build/mysqld.cnf
$ chmod -R a+r ./utils
$ docker-compose -f docker/openmrs-compose.yaml up
```

In order to see the demo data in OpenMRS you must rebuild the search index. In
OpenMRS go to **Home > System Administration > Advanced Administration**. Under
**Maintenance** go to **Search Index** then **Rebuild Search Index**.