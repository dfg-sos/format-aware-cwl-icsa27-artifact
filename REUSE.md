# Reuse

How to use the runner and the artifact's scripts beyond the paper's experiments. Setup: [`INSTALL.md`](INSTALL.md);
how the components work together: [`ARCHITECTURE.md`](ARCHITECTURE.md).

**Check your own workflow.** Give each File port a `format` from an ontology, list the ontology in `$schemas`, and,
for vector and raster files, optionally state the CRS and geometry type the file must have:
```yaml
$namespaces:
  eo: "https://dfg-sos.github.io/ontologies/eo-formats#"
  sos: "https://dfg-sos.github.io/ontologies/cwl#"
$schemas: [https://dfg-sos.github.io/ontologies/releases/eo-formats/1.0.0/eo-formats.owl]
inputs:
  roads: {type: File, format: eo:Vector}            # any vector format: Shapefile, GeoPackage, ...
outputs:
  raster: {type: File, format: eo:GeoTIFF, sos:expectedCRS: "EPSG:4326", outputBinding: {glob: out.tif}}
```
Then run `uv run cwl-format-lint workflow.cwl` before the run, and `uv run cwl-format-aware-runner` instead of
`cwltool`. `--format-validation warn` only logs failed checks, `--format-validation-mode` chooses how deep the service
validates, `--format-check pre|post|both` which side of a step it checks; `--help` lists all options. EDAM formats
work the same way (`$schemas: [http://edamontology.org/EDAM.owl]`); the service validates the formats its mappings
and plug-ins cover, and reports `UNCERTAIN` for others.

**Add a fault scenario (RQ1).** Put the workflow, tools, job and data under `scenarios/fixtures/`, and add an entry to
[`scenarios/scenarios.yml`](scenarios/scenarios.yml) with the expected exit code per variant (its header explains the
keys). `uv run python scenarios/run.py --only <domain>-<id>` runs it and fails if an exit code differs;
`scenarios/tables.py` adds it to the tables.

**Add a format or a domain.** Three parts, none of them in the runner, the service or the validator core:
1. validators in a Python package that registers them under the entry point `format_validator.validators`,
2. a mapping file in `mappings/` from the ontology's classes to the validator's formats (`ontology_uri` and
   `mappings`, see [`mappings/edam-formats.json`](mappings/edam-formats.json)),
3. a service image with the package installed, built from the published image (one `Dockerfile`).

[`plugins/format-validator-bio`](plugins/format-validator-bio/README.md) is a complete example (FASTA and FASTQ, about
50 lines of validators), and the validator's README explains
[writing a plug-in](https://github.com/dfg-sos/file-format-validator/tree/v0.5.0#writing-a-plugin).

**Measure the overhead on another workflow.** `bench/run.py <workflow> <job>` runs a workflow in every variant
(`--modes`, `--transfers`, `--repeat`, `--warmup`), verifies the runs and writes `runs.csv` and `timing.jsonl`;
`bench/load_results.py` reads result directories laid out as `bench/results/<group>/<name>/` for the plots and tables. On a Slurm cluster, [`bench/hpc/bench.sh`](bench/hpc/bench.sh) runs
whole sets on one node, as described in [`bench/hpc/README.md`](bench/hpc/README.md).
