# Import Climate Data

This repository contains data ingestion workflows for importing climate variables into DHIS2. It is structured around a set of configurable notebooks, environment files, and container definitions to make the process reproducible.

---

## Repository Layout

```
cronfile                          # cron job definitions

docker-compose.yml                # orchestrates the services and sets up environment files
Dockerfile                        # builds the import image (Python 3.11)
requirements.txt                  # python dependencies for notebooks and scripts

workflows/                        # individual ingestion workflows organized per source
  import-chirps-data-daily.ipynb  # top-level CHIRPS precipitation notebook
  temparature/                    # ERA5 temperature workflow
    import-era5-daily.ipynb       # notebook implementing daily import
    .env                          # environment variables for temperature workflow
    .env.example                  # example/placeholder values
  precipitation/                  # CHIRPS precipitation workflow
    .env                          # environment variables for precipitation
    .env.example                  # example/placeholder values
```

## Getting Started

### Prerequisites

- Docker and Docker Compose
- Python 3.11 (used in the image)

### Configuration

1. Copy the appropriate `.env.example` to `.env` within the workflow folder you intend to run and fill in the real values:

   ```sh
   cp workflows/temparature/.env.example workflows/temparature/.env
   cp workflows/precipitation/.env.example workflows/precipitation/.env
   ```

   The notebooks now rely solely on these environment variables; the previous `configs/` YAML files have been deprecated and removed.

The key environment variables used by the notebooks are:

| Variable                                        | Description                                  |
| ----------------------------------------------- | -------------------------------------------- |
| `DHIS2_DATA_ELEMENT_ID`                         | Target DHIS2 data element ID                 |
| `DHIS2_TIMEZONE_OFFSET`                         | Timezone offset for value conversion         |
| `DHIS2_DRY_RUN`                                 | Set to `True` to skip API writes             |
| `IMPORT_VARIABLE`                               | Name of the climate variable being imported  |
| `IMPORT_START_DATE`                             | Earliest date to import (YYYY-MM-DD)         |
| `DOWNLOAD_FOLDER`                               | Local directory for temporary files          |
| `DOWNLOAD_PREFIX`                               | Prefix for downloaded datasets               |
| `SPATIAL_AGGREGATION` or `TEMPORAL_AGGREGATION` | Aggregation method used when collecting data |

Additional prefixes (`CHIRPS_`, `ERA5_`, etc.) are used to distinguish multiple workflows in the same environment file.

### Running the Workflows

The container image defined in the `Dockerfile` is built to provide a consistent Python environment with all dependencies installed.

#### Build the image

```sh
docker build -t import-climate-data .
```

#### Execute a notebook

You can either start an interactive Jupyter session or run the notebooks via `papermill` inside the container. For example:

```sh
docker run --rm -v "$PWD":/app -w /app import-climate-data \
  papermill workflows/temparature/import-era5-daily.ipynb \
           workflows/temparature/output.ipynb
```

or use the included `docker-compose.yml` which mounts the project and sets the appropriate environment file:

```sh
docker-compose run --rm import python workflows/precipitation/import-chirps-data-daily.ipynb
```

_(adjust the command to target the desired workflow and environment)_

### Scheduling

The `cronfile` contains sample crontab entries that call the Docker Compose service on a schedule. Load it with `crontab cronfile` after adjusting paths.

### Data Flow

1. Notebook reads configuration from environment variables defined in each workflow's `.env` file.
2. Data is downloaded to `DOWNLOAD_FOLDER` using the `DOWNLOAD_PREFIX`.
3. Data is processed/aggregated (spatially for CHIRPS, temporally for ERA5, etc.).
4. Values are posted to DHIS2 unless `DRY_RUN` is `True`.

---

## Development Notes

- Python dependencies are managed in `requirements.txt`.
- New workflows should follow the naming convention and add an example `.env` file.
- CI can be added later to build the image and validate notebooks with `nbconvert`.
