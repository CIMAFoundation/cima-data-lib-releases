# CIMA Data Library

Python client library and CLI for reading and writing CIMA geospatial data lake datasets on S3.

The library supports:
- forecast datacubes under `s3://<bucket>/forecasts/<model>/<variable>.zarr`
- observation datacubes under `s3://<bucket>/observations/<sensor>/<variable>.zarr`

## Install

Requirements:
- Python `>=3.10`
- S3 credentials for the target data lake

Create a clean environment:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

Install a released wheel from this repository. Replace `X.Y.Z` with the release version:

```bash
python -m pip install "https://github.com/CIMAFoundation/cima-data-lib-releases/releases/download/vX.Y.Z/cima_data_lib-X.Y.Z-py3-none-any.whl"
```

Verify the install:

```bash
python -c "import cima_data; print(cima_data.__version__)"
cima-data --help
```

## S3 Credentials

Use one of the standard AWS credential methods.

With an AWS profile:

```bash
export AWS_PROFILE=<profile-name>
export AWS_REGION=<region>
```

With explicit keys:

```bash
export AWS_ACCESS_KEY_ID=<access-key>
export AWS_SECRET_ACCESS_KEY=<secret-key>
export AWS_REGION=<region>
```

For MinIO or another S3-compatible endpoint, pass `storage_options` in Python:

```python
storage_options = {
    "key": "<access-key>",
    "secret": "<secret-key>",
    "client_kwargs": {"endpoint_url": "http://localhost:9000"},
}
```

## Forecast Reader

```python
from cima_data.forecasts import ForecastsReader

reader = ForecastsReader(
    root="s3://cima-datalake/forecasts",
    model="WRF",
)

runs = reader.list_runs(variable="T2")
t2 = reader.get_variable("T2", run_date=runs[-1])
print(t2)
```

With custom storage options:

```python
from cima_data.forecasts import ForecastsReader

reader = ForecastsReader(
    root="s3://cima-datalake/forecasts",
    model="WRF",
    storage_options=storage_options,
)
```

## Observation Reader

```python
from cima_data.observations import ObservationsReader

reader = ObservationsReader(
    root="s3://cima-datalake/observations",
    sensor="meteosat",
)

refs = reader.list_refs(variable="brightness")
brightness = reader.get_variable("brightness", ref_date=refs[-1])
print(brightness)
```

## CLI

The installed command is:

```bash
cima-data --help
```

Top-level command groups:
- `cima-data explore`: inspect existing forecast and observation stores
- `cima-data upload`: analyze, upload, replay, and migrate datasets
- `cima-data spool`: copy files through a local or remote spooler folder

### Shared dataset options

These options are available on forecast and observation `explore`, `upload create`, `upload push`, and `upload migrate` commands:

- `--bucket <uri>`: base bucket or folder URI. Default: `s3://cima-dds-data`
- `--aws-profile <name>`: AWS profile to use; also read from `AWS_PROFILE`
- `--storage-options <json-or-yaml>`: fsspec storage options, for example MinIO endpoint options
- `--zarr-format <2|3>`: Zarr format version. Default: `2`
- `--verbose / --no-verbose`: enable debug logging
- `--quiet / --no-quiet`: suppress non-error output
- `--config <path>`: env-style config file. Defaults to `./.cima-data.env`, then `./.env`

Supported env/config keys:
- `CIMA_DATA_BUCKET`
- `AWS_PROFILE`
- `CIMA_DATA_STORAGE_OPTIONS`
- `CIMA_DATA_ZARR_FORMAT`
- `CIMA_DATA_VERBOSE`
- `CIMA_DATA_QUIET`

Example `.cima-data.env`:

```dotenv
CIMA_DATA_BUCKET=s3://cima-datalake
AWS_PROFILE=default
CIMA_DATA_ZARR_FORMAT=2
CIMA_DATA_VERBOSE=false
CIMA_DATA_QUIET=false
```

### Explore Forecasts

Base command:

```bash
cima-data explore forecasts --bucket s3://cima-datalake --model WRF <command>
```

Forecast selector:
- `--model <name>`: forecast model/store name. Required.

Commands:

- `list-runs`: list recent runs.
  - `--limit <n>`: maximum number of runs to show. Default: `10`
  - `--refresh / --no-refresh`: refresh store discovery. Default: refresh
  - `--include-oldest / --no-include-oldest`: append the oldest run after the limited recent list
  - `--var <name>`: list only runs that contain one variable

- `show-run`: show metadata for one run.
  - `--run-date <iso>`: run date to inspect. Defaults to latest.

- `describe-run`: list each variable in a run with available levels and times.
  - `--run-date <iso>`: run date to inspect. Defaults to latest.

- `preview`: print shape, dtype, and sample values for a variable.
  - `--run-date <iso>`: run date to preview. Defaults to latest.
  - `--var <name>`: variable to preview. Required.
  - `--time-index <n>`: time index to preview. Default: `0`
  - `--limit <n>`: number of flattened sample values. Default: `5`

- `list-levels`: list available level coordinate values for a variable.
  - `--run-date <iso>`: run date to inspect. Defaults to latest.
  - `--var <name>`: variable name. Required.

- `list-times`: list available time coordinate values for a variable.
  - `--run-date <iso>`: run date to inspect. Defaults to latest.
  - `--var <name>`: variable name. Required.

- `export-geotiff`: export one resolved 2D grid slice as GeoTIFF.
  - `--run-date <iso>`: run date to export. Defaults to latest.
  - `--var <name>`: variable name. Required.
  - `--time <value>`: exact time coordinate to export
  - `--time-index <n>`: time index to export; use either `--time` or `--time-index`
  - `--level <value>`: exact level coordinate to export
  - `--output <path>`: output GeoTIFF path. Required.

Examples:

```bash
cima-data explore forecasts --bucket s3://cima-datalake --model WRF list-runs --var T2
cima-data explore forecasts --bucket s3://cima-datalake --model WRF describe-run --run-date 2026-04-19T00:00:00
cima-data explore forecasts --bucket s3://cima-datalake --model WRF export-geotiff --var T2 --time-index 0 --output ./t2.tif
```

### Explore Observations

Base command:

```bash
cima-data explore observations --bucket s3://cima-datalake --sensor meteosat <command>
```

Observation selector:
- `--sensor <name>`: observation sensor/store name. Required.

Commands:

- `list-refs`: list recent reference dates.
  - `--limit <n>`: maximum number of refs to show. Default: `10`
  - `--refresh / --no-refresh`: refresh store discovery. Default: refresh
  - `--var <name>`: list only refs that contain one variable

- `show-ref`: show metadata for one reference date.
  - `--ref-date <iso>`: reference date to inspect. Defaults to latest.

- `preview`: print shape, dtype, and sample values for a variable.
  - `--ref-date <iso>`: reference date to preview. Defaults to latest.
  - `--var <name>`: variable to preview. Required.
  - `--limit <n>`: number of flattened sample values. Default: `5`

- `export-geotiff`: export one observation grid as GeoTIFF.
  - `--ref-date <iso>`: reference date to export. Defaults to latest.
  - `--var <name>`: variable name. Required.
  - `--output <path>`: output GeoTIFF path. Required.

Examples:

```bash
cima-data explore observations --bucket s3://cima-datalake --sensor meteosat list-refs
cima-data explore observations --bucket s3://cima-datalake --sensor meteosat preview --var brightness
cima-data explore observations --bucket s3://cima-datalake --sensor meteosat export-geotiff --var brightness --output ./brightness.tif
```

### Upload Analyze

Inspect a local source before uploading:

```bash
cima-data upload analyze --file ./forecast.nc
cima-data upload analyze --file ./observation.tif
cima-data upload analyze --folder ./forecast-run-files
```

Options:
- `--file <path>`: NetCDF or GeoTIFF source file
- `--folder <path>`: folder of top-level NetCDF files; forecast uploads only

Use exactly one of `--file` or `--folder`.

### Upload Create

Validate a logical target. This does not create an empty Zarr store; the first upload creates the store.

```bash
cima-data upload create forecasts --bucket s3://cima-datalake --model WRF
cima-data upload create observations --bucket s3://cima-datalake --sensor meteosat
```

Options:
- `forecasts --model <name>`: forecast model/store name. Required.
- `observations --sensor <name>`: observation sensor/store name. Required.
- shared dataset options are supported.

### Upload Forecasts

Upload a NetCDF file or folder into `forecasts/<model>/<variable>.zarr` stores:

```bash
cima-data upload push forecasts \
  --bucket s3://cima-datalake \
  --model WRF \
  --file ./forecast.nc \
  --run-date 2026-04-19T00:00:00 \
  --all-vars
```

Options:
- `--model <name>`: forecast model/store name. Required.
- `--file <path>`: NetCDF source file
- `--folder <path>`: folder of top-level NetCDF files to combine by coordinates
- `--run-date <iso>`: forecast run date. If omitted, the CLI tries to infer it from metadata, coordinates, or file path.
- `--var <name>`: variable to upload. May be repeated.
- `--all-vars`: upload every grid variable found in the source
- `--upload-granularity variable|time`: write whole variables or one time slice at a time. Default: `variable`
- `--save-job-config <path>`: write the resolved upload settings to YAML
- `--dry-run`: analyze, confirm, and optionally save config without uploading
- `--yes`: skip confirmation prompts
- shared dataset options are supported

Notes:
- Use exactly one of `--file` or `--folder`.
- When `--yes` is used with a multi-variable source, pass `--all-vars` or one or more `--var` options.
- `--upload-granularity time` supports resumable uploads for time-indexed variables.

### Upload Observations

Upload a NetCDF or GeoTIFF file into `observations/<sensor>/<variable>.zarr` stores:

```bash
cima-data upload push observations \
  --bucket s3://cima-datalake \
  --sensor meteosat \
  --file ./observation.nc \
  --ref-date 2026-04-19T12:00:00 \
  --all-vars
```

Options:
- `--sensor <name>`: observation sensor/store name. Required.
- `--file <path>`: NetCDF or GeoTIFF source file. Required.
- `--ref-date <iso>`: observation reference date. If omitted, the CLI tries to infer it from source metadata.
- `--var <name>`: variable to upload. May be repeated.
- `--all-vars`: upload every grid variable found in the source
- `--save-job-config <path>`: write the resolved upload settings to YAML
- `--dry-run`: analyze, confirm, and optionally save config without uploading
- `--yes`: skip confirmation prompts
- shared dataset options are supported

### Upload Saved Jobs

Replay a saved upload job non-interactively:

```bash
cima-data upload run --job-config ./forecast-job.yml
```

Options:
- `--job-config <path>`: saved upload job YAML. Required.
- `--file <path>`: override source file
- `--folder <path>`: override source folder
- `--bucket <uri>`: override base bucket
- `--aws-profile <name>`: override AWS profile
- `--storage-options <json-or-yaml>`: override fsspec storage options
- `--zarr-format <2|3>`: override Zarr format
- `--verbose / --no-verbose`: override verbose logging
- `--quiet / --no-quiet`: override quiet output
- `--model <name>`: override forecast model
- `--sensor <name>`: override observation sensor
- `--run-date <iso>`: override forecast run date
- `--ref-date <iso>`: override observation reference date
- `--var <name>`: override variables to upload. May be repeated.
- `--all-vars / --no-all-vars`: override all-vars behavior
- `--upload-granularity variable|time`: override forecast upload granularity

### Upload Migration

Migrate legacy single-store layouts to per-variable stores:

```bash
cima-data upload migrate forecasts --bucket s3://cima-datalake --model WRF
cima-data upload migrate observations --bucket s3://cima-datalake --sensor meteosat
```

Options:
- `forecasts --model <name>`: forecast model/store name. Required.
- `observations --sensor <name>`: observation sensor/store name. Required.
- `--force`: overwrite existing per-variable stores
- `--no-validate`: skip post-migration validation
- shared dataset options are supported

### Spool Sync

Copy new or changed local files into a spooler folder while preserving relative paths:

```bash
cima-data spool sync --source ./incoming --spooler s3://cima-datalake/spool/incoming
```

Options:
- `--source <folder>`: local source folder to scan recursively
- `--spooler <uri>`: destination folder URI; can be local or any writable fsspec URI
- `--state-file <path>`: checkpoint path. Defaults to `SOURCE/.cima-spool-state.json`.
- `--initial-window <duration>`: first-run modified-time window, for example `30m`, `1h`, `2d`. Default: `1h`
- `--dry-run / --no-dry-run`: report planned copies without writing
- `--config <path>`: env-style config or YAML spool config
- `--aws-profile <name>`: AWS profile
- `--storage-options <json-or-yaml>`: fsspec storage options
- `--verbose / --no-verbose`: enable debug logging
- `--quiet / --no-quiet`: suppress non-error output

YAML config keys may include `source`, `spooler`, `state_file`, `initial_window`, `dry_run`, `storage_options`, `verbose`, and `quiet`.

### Spool Consume

Download files from a spooler and run a command for each file:

```bash
cima-data spool consume \
  --spooler s3://cima-datalake/spool/incoming \
  --work-dir /tmp/cima-spool \
  --command "cima-data upload push forecasts --model WRF --file {file} --all-vars --yes"
```

Options:
- `--spooler <uri>`: source spooler folder URI
- `--work-dir <folder>`: local folder used for downloaded files
- `--command <template>`: command template to run for each file
- `--max-files <n>`: maximum files to consume in one run. Defaults to all files.
- `--delete-after-success / --no-delete-after-success`: delete each spooler file after its command succeeds. Default: delete.
- `--dry-run / --no-dry-run`: report planned consumption without downloads, command execution, or deletes
- `--config <path>`: env-style config or YAML spool config
- `--aws-profile <name>`: AWS profile
- `--storage-options <json-or-yaml>`: fsspec storage options
- `--verbose / --no-verbose`: enable debug logging
- `--quiet / --no-quiet`: suppress non-error output

Command placeholders:
- `{file}`: downloaded local file path
- `{relative_path}`: path relative to the spooler root
- `{spooler_uri}`: original remote URI

YAML config keys may include `spooler`, `work_dir`, `command_template`, `max_files`, `delete_after_success`, `dry_run`, `storage_options`, `verbose`, and `quiet`.

## Main Python Classes

- `cima_data.forecasts.ForecastsReader`
- `cima_data.forecasts.ForecastsWriter`
- `cima_data.observations.ObservationsReader`
- `cima_data.observations.ObservationsWriter`
