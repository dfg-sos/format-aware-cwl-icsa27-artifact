# Installation

About 5 minutes on a Linux machine with a broadband connection, most of it the download of the service image
(1.2 GB). What the artifact contains and how to reproduce each result: [`README.md`](README.md).

## Requirements

- Linux on x86_64 (tested on Ubuntu 26.04 with Linux 7.0). The service runs in Docker, the runner in a Python environment
  that `uv` sets up.
- [Docker](https://docs.docker.com/engine/install/), usable by your user (`docker run hello-world` works).
- [uv](https://docs.astral.sh/uv/getting-started/installation/) (tested with 0.11 and 0.12) and `git`. uv installs
  Python 3.12 or 3.13 if neither is present.
- Internet access: `uv sync` fetches the runner from GitHub, Docker pulls the service image from `ghcr.io`, and the
  workflows load their ontologies from `dfg-sos.github.io` and `edamontology.org` at run time.
- About 2 GB of disk: the service image (1.2 GB) and the Python environment (320 MB).

RQ2 and RQ3 were measured on an HPC node with Slurm and Apptainer; their setup is in
[`bench/hpc/README.md`](bench/hpc/README.md) and is not needed for the steps below.

## Steps

1. Get the artifact, from Zenodo ([DOI 10.5281/zenodo.23958542](https://doi.org/10.5281/zenodo.23958542)) or with git:
   ```sh
   git clone https://github.com/dfg-sos/format-aware-cwl-icsa27-artifact.git
   cd format-aware-cwl-icsa27-artifact
   ```
2. Install the runner and the evaluation scripts (about 20 s): `uv sync` creates `.venv/` with the runner
   `format-aware-cwl-runner` v0.2.0 (commit `8d2113f`), cwltool and the versions pinned in `uv.lock`.
   ```sh
   uv sync
   uv run cwl-format-aware-runner --version   # .../cwl-format-aware-runner 3.3.20260925135507 (the cwltool version)
   ```
3. Start the File Format Service with the format mappings of this artifact (EO formats, EDAM). This is the image of
   all experiments (digest in [`README.md`](README.md#versions)):
   ```sh
   docker run -d --name sos-ffs -p 8000:8000 -v "$PWD/mappings:/app/mappings:ro" \
     ghcr.io/dfg-sos/file-format-service-eo-bio:0.4.0
   curl -s localhost:8000/health   # {"status":"ok"}, a few seconds after the start
   ```
   Port 8000 must be free. With another port, pass `--format-service-url http://localhost:<port>` to the commands below.

## Basic usage

**Design time: the linter.** A workflow wires a Shapefile input to a step that expects a GeoTIFF (fault F1.1):
```sh
uv run cwl-format-lint scenarios/fixtures/workflows/wire_shapefile_to_geotiff.cwl
```
Expected output, exit code 1:
```
INCOMPATIBLE   roads -> consume/data  Shapefile is not GeoTIFF or a subclass of it
UNANNOTATED    consume/size -> size  sink declares no format (accepts anything)
0 compatible, 1 incompatible, 0 unknown-format, 1 unannotated, 0 expression, 0 error
```

**Run time: the runner.** The job passes a GeoJSON file named `roads_as.tif` and labelled GeoTIFF (fault F2.2).
`basic` mode checks only the name and lets the step run; `metadata` mode opens the file and stops the step before it
runs:
```sh
uv run cwl-format-aware-runner --format-validation-mode basic --outdir /tmp/out \
  scenarios/fixtures/workflows/consume_input.cwl scenarios/fixtures/jobs/raster_geojson_named_tif.yml
# ... INFO Final process status is success                                           (exit code 0)

uv run cwl-format-aware-runner --format-validation-mode metadata --outdir /tmp/out \
  scenarios/fixtures/workflows/consume_input.cwl scenarios/fixtures/jobs/raster_geojson_named_tif.yml
# ... ERROR [step consume] input 'data' file 'roads_as.tif' is not valid
#     https://dfg-sos.github.io/ontologies/eo-formats#GeoTIFF: FAILURE: Failed to open file ...
# ... WARNING Final process status is permanentFail                                  (exit code 1)
```

**Test: one RQ1 scenario in all variants** (about 10 s). `run.py` compares every exit code with the expected one in
[`scenarios/scenarios.yml`](scenarios/scenarios.yml) and exits 1 on any difference:
```sh
uv run python scenarios/run.py --only EO-F2.2 --repeat 1 --out /tmp/smoke
```
Expected output, exit code 0:
```
EO-F2.2      off                      exit 0 (expected 0)
EO-F2.2      basic                    exit 0 (expected 0)
EO-F2.2      metadata                 exit 1 (expected 1)
EO-F2.2      content                  exit 1 (expected 1)
EO-F2.2      lint                     exit 0 (expected 0)
```

**Without Docker: the paper's tables and figures from the committed results** (under a minute):
```sh
uv run python scenarios/tables.py --results scenarios/results --out /tmp/stats      # RQ1 table
uv run python bench/sympolis_overhead.py --out /tmp/stats                           # RQ2(a) table
uv run python bench/abstract_label_overhead.py --out /tmp/stats                     # RQ2(c)
uv run --group plots python bench/plot.py --out /tmp/figures                        # RQ2 figures
```
The CSV and LaTeX files are identical to those in `scenarios/stats/` and `bench/stats/`; the figures show the same
values as `bench/figures/`, with small differences in rendering where fonts differ.

Next: reproduce RQ1 (about 15 minutes) as in [`scenarios/README.md`](scenarios/README.md#reproduce). Stop the
service afterwards with `docker rm -f sos-ffs`.
