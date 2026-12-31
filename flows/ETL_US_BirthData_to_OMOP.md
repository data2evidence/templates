# US Birth Data to OMOP ETL Template

This runbook explains how to import and run
[`ETL_US_BirthData_to_OMOP.json`](./ETL_US_BirthData_to_OMOP.json).

## Data source

The input is the 2022 US birth public-use data from the CDC/NCHS
[Vital Statistics Online Data Portal](https://www.cdc.gov/nchs/data_access/vitalstatsonline.htm).

The template currently retains `nat2022` in several variable names and staging-file names. These are implementation names; when loading 2022 data, verify that the fixed-width positions used by the parser match the 2022 User Guide before running the complete dataset.

This guide uses:

```text
Unziped_2022_US_birth_data.txt
```

The mapping input is:

```text
Merged_US_Birth_Data.csv # necessary to be uploaded locally
```

## Prerequisites

- A running D2E environment.
- A PostgreSQL source database. The template connects to it directly and loads with `COPY`.
- An OMOP CDM 5.4 dataset created before running the ETL.
- The dataset ID copied from the Datasets page.
- The destination database code and schema name.
- The fixed-width birth-data file available on the host.
- The `Merged_US_Birth_Data.csv` mapping file.

## Step 1: Create the dataset and set `dataset_id`

Create the destination OMOP CDM 5.4 dataset before running the flow. Creating it through the Dataset page, copy the dataset ID which will be used in later step 4.


## Step 2: Mount the source-data file

Mount the fixed-width source file into the flow container under `/app/data_load/`. Only this one file is shared with the container. This changes the server's Docker setup, so it needs access to the server; it cannot be done from the portal.

Set the full path of the file, and check that it exists (Docker creates an empty folder for a path that does not):

```sh
export BIRTH_DATA_FILE="/absolute/path/to/birth_data.txt"
ls -l "$BIRTH_DATA_FILE"
```

Point to the `docker-compose.yml` that D2E uses. With a source checkout, run this in the d2e directory:

```sh
export D2E_COMPOSE="$PWD/docker-compose.yml"
```

If you installed only the `d2e` command, the file is inside the installed package:

```sh
export D2E_COMPOSE="$(dirname "$(dirname "$(dirname "$(realpath "$(which d2e)")")")")/docker-compose.yml"
```

Add the mount. This replaces any earlier `/app/data_load` mount, so it is safe to run again. Upgrading `d2e` replaces the installed file, so run it again after an upgrade.

```sh
yq -i '.services.alp-dataflow-gen-worker.volumes = (((.services.alp-dataflow-gen-worker.volumes // []) | map(select(test(":/app/data_load(/|$)") | not))) + [strenv(BIRTH_DATA_FILE) + ":/app/data_load/" + (strenv(BIRTH_DATA_FILE) | sub(".*/", ""))])' "$D2E_COMPOSE"
```

Restart D2E, using the same options you normally start it with, to apply the updated container mount:

```sh
d2e stop
d2e start
```

After the restart, verify that the worker lists your file. If your deployment uses a different `PROJECT_NAME`, replace `d2e` in the container name.

```sh
docker exec d2e-dataflow-gen-worker ls -l /app/data_load/
```

## Step 3: Import and save the template

1. Import `ETL_US_BirthData_to_OMOP.json` in the ETL page within admin portal.
2. Save the imported flow immediately.

## Step 4: Configure the source filename and destination
1. Open variables setting drawer
<img src="image-1.png" alt="alt text" width="100" />

2. Then set individual variables as showen below:
<img src="image-4.png" alt="alt text" width="400"/>

- Set dataset_id from step 1
- Set "nat2022_filename" to the filename inside `/app/data_load`:
- Set the correct destination database and schema in the flow configuration:
```text
dataset_id=<dataset_id>
nat2022_filename=<filename of Unziped 2022 US birth data.txt>
destination_database_code=<database code>
destination_schema_name=<OMOP schema name>
```

1. Save the configuration of flow immediately.

## Step 5: Upload local mapping table via CSV node

- In CSV node, upload the mapping table using exact name of `Merged_US_Birth_Data.csv`.
- Ensure that the CSV node name is `csv_node_0`

*The Python transform expects its mapping DataFrame from `csv_node_0`. A differently named or disconnected node will cause the flow to fail.

## Step 6: Run the flow

The ETL writes to the destination schema in the **source database** (PostgreSQL), not to the dataset cache. It replaces the contents of the following tables:

- `person`
- `visit_occurrence`
- `observation`
- `measurement`
- `condition_occurrence`
- `procedure_occurrence`
- `payer_plan_period`
- `provider`
- `observation_period`
- `fact_relationship` (child to mother and child to father, in both directions)

A father whose age is unknown (for example `FAGECOMB` = 99) is loaded with `year_of_birth` = 0, because the column cannot be empty. Exclude these persons from age calculations. In the same way, a person without a mapped gender, race or ethnicity gets concept ID 0.

The source data does not say how long insurance coverage lasted, so each `payer_plan_period` starts and ends on the birth date. Do not use it to check for continuous coverage.

When the run has finished, go to the **Datasets** page of the Admin portal and update the cache of the dataset, so that the new data is visible in the application.

## Step 7: Run the DQD and DC
### Trigger DQD from Dataset window
<img src="image.png" alt="alt text" width="300" />

### Trigger DC from Job flow window
- set `data charaterization` parameter
```
{
  "options": {
    "cacheId": "{replace "-" to "_" in datasetID}",
    "comment": "",
    "datasetId": "{copy_from_dataset_page}",
    "releaseId": "",
    "schemaName": "{copy_from_dataset_page}",
    "releaseDate": "{current_date}",
    "databaseCode": "{copy_from_dataset_page}",
    "resultsSchema": "{schemaName}_results",
    "vocabSchemaName": "{schemaName}",
    "cdmVersionNumber": "5.4",
    "excludeAnalysisIds": "",
    "useSourceConnection": false,
    "executeConceptRecordCount": true
  }
}
```
- set `flow run name` = `DC_alpdev_pg.{schemaName}`

## Step 8: Verify the cache tables

### Get the cache catalog ID

Run below command to query catalog_id using the dataset UUID configured in the ETL:

```sh
export DATASET_ID = <dataset_id>
SCHEMA_NAME = <schema_name>
CACHE_ID="$(
  docker exec d2e-minerva-postgres-1 \
    psql -U postgres -d alp -tA \
    -c "SELECT cache_id FROM portal.dataset WHERE id = '${DATASET_ID}'::uuid;"
)"
```

If the deployment uses a different `PROJECT_NAME`, replace `d2e-minerva-postgres-1` and `d2e-trex` with the actual Minerva PostgreSQL container name shown by:

```sh
docker ps --filter 'name=minerva-postgres' --format '{{.Names}}'
docker ps --filter 'name=trex' --format '{{.Names}}'
```

### 1. First list the destination tables
Run below command to get the list of all tables in target schema

```sql
TREX_SQL_PASSWORD="$(
  docker exec d2e-trex printenv TREX__SQL__PASSWORD
)"

docker exec -i \
  -e PGPASSWORD="$TREX_SQL_PASSWORD" \
  d2e-minerva-postgres-1 \
  psql \
    -h d2e-trex \
    -p 5433 \
    -U postgres \
    -d "$CACHE_ID" \
    -v table_catalog="$CACHE_ID" \
    -v table_schema="$SCHEMA_NAME" \
    -tA <<'SQL'
SELECT
    table_catalog,
    table_schema,
    table_name
FROM information_schema.tables
WHERE table_catalog = :'table_catalog'
  AND table_schema = :'table_schema'
  AND table_type = 'BASE TABLE'
ORDER BY table_name;
SQL
```

### 2. List the row counts of each table in target schema
- Generate exact `COUNT(*)` queries for all tables in the destination schema

```sh
COUNT_QUERY="$(
docker exec -i \
  -e PGPASSWORD="$TREX_SQL_PASSWORD" \
  d2e-minerva-postgres-1 \
  psql \
    -h d2e-trex \
    -p 5433 \
    -U postgres \
    -d "$CACHE_ID" \
    -v table_catalog="$CACHE_ID" \
    -v table_schema="$SCHEMA_NAME" \
    -tA <<'SQL'
SELECT string_agg(
    'SELECT '''
    || replace(table_name, '''', '''''')
    || ''' AS table_name, COUNT(*) AS row_count FROM "'
    || replace(table_catalog, '"', '""')
    || '"."'
    || replace(table_schema, '"', '""')
    || '"."'
    || replace(table_name, '"', '""')
    || '"',
    ' UNION ALL '
) || ' ORDER BY row_count DESC'
FROM information_schema.tables
WHERE table_catalog = :'table_catalog'
  AND table_schema = :'table_schema'
  AND table_type = 'BASE TABLE';
SQL
)"
```

- Display the row counts of each table in target schema

```sh
docker exec \
  -e PGPASSWORD="$TREX_SQL_PASSWORD" \
  d2e-minerva-postgres-1 \
  psql \
    -h d2e-trex \
    -p 5433 \
    -U postgres \
    -d "$CACHE_ID" \
    -c "$COUNT_QUERY"
```
A sample dataset with 10 rows will result in 30 rows in person table:
<img src="image-2.png" alt="alt text" width="300"/>

## Common failures

- **Import libraries disappear:** Save the flow immediately after importing the JSON.
- **Source file is not found:** Confirm the host-directory mount and `nat2022_filename` value.
- **Data is not visible in the application:** Update the dataset cache after the ETL run (see Step 6).
- **Wrong destination:** Confirm both `destination_database_code` and `destination_schema_name`.
