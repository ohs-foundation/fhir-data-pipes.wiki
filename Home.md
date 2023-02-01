_FHIR Data Pipes_ provides a series of pipelines to transform data from a FHIR server to either [Apache Parquet files](https://parquet.apache.org/) for analysis or another FHIR store for data integration. It also provides some minimal support to integrate other tools for querying Parquet files.

Good places to start are:

* [Learn about the pipelines](https://github.com/google/fhir-data-pipes/wiki/Get-Started-with-FHIR-Data-Pipes-Pipelines).
* [Try the pipelines using local test servers](https://github.com/google/fhir-data-pipes/wiki/Try-the-pipelines-using-local-test-servers).
* [Use the FHIR Pipelines Controller](https://github.com/google/fhir-data-pipes/wiki/Try-out-the-FHIR-Pipelines-Controller) to manage and schedule data exports from a HAPI FHIR server to Parquet files. This also uses the incremental-update pipelines to update the data-warehouse on a periodic basis.

See the right navigation bar for all the documentation.