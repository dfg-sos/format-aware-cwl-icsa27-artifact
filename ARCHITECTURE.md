# Architecture

How the components of the artifact work together; installation: [`INSTALL.md`](INSTALL.md), reuse:
[`REUSE.md`](REUSE.md).

```
         CWL workflow and job: format (ontology class), sos:expectedCRS, sos:expectedGeometryType
                  │                                              │
      design time ▼                                     run time ▼
           cwl-format-lint                           cwl-format-aware-runner
         every connection                    cwltool, checks before and after each job
                  │                                              │
         POST /compatibility                       POST /validate/<mode>[/local]
                  ▼                                              ▼
 ┌────────────────────────────────── File Format Service ──────────────────────────────────┐
 │ ontology from $schemas:                     mappings/:                                  │
 │ subclass or equivalent class = compatible   format IRI -> validator format              │
 └─────────────────────────────────────────────────────────────┬───────────────────────────┘
                                                               ▼
                                            format-validator and its plug-ins (eo, bio)
```

- **Formats are ontology classes.** CWL's `format` field names a class of an ontology (EO formats ontology, EDAM).
  cwltool compares a File's format label with the port's when it creates a job (a subclass is accepted), but it does
  not check the wiring of a workflow, and it never opens the file. The linter checks every connection before the run:
  it asks the service whether the source format is a subclass of the sink format in the ontologies of `$schemas`, so
  a Shapefile output may feed a `Vector` input but not a `GeoTIFF` input.
- **Runtime checks validate the files behind the labels.** Before a job runs, the runner sends every input File that
  has a `format` to the service, and after it ran, every output File. The validation mode sets how much of the file
  the service reads (see [Variants](README.md#variants)). The service answers `SUCCESS`, `FAILURE` (the file is not of the
  format, or lacks the expected CRS or geometry type), `UNCERTAIN` (no validator for the format) or `ERROR` (the
  request is invalid, e.g. a geometry type for a raster format). The policy turns this into a log line (`warn`) or a
  failed step (`fail`); a failed input check stops the step before its command runs.
- **The service is ontology-neutral, the validators are domain plug-ins.** The service maps a format IRI to a
  validator format with the mapping files in `mappings/` (one per ontology namespace) and has no format knowledge of
  its own. Validators are Python packages registered under the entry point `format_validator.validators`; a new
  domain needs a plug-in and a mapping, and no change to the runner, the service or the validator core
  ([`plugins/format-validator-bio`](plugins/format-validator-bio/README.md) shows this for FASTA and FASTQ).
- **Two ways to reach the file:** `upload` sends the bytes over HTTP; `local` sends the path, and the service reads
  the file from a directory it shares with cwltool (`SOS_FFS_SHARED_DIRS`).

## Source code

The runner v0.2.0, package [`format_aware_cwl`](https://github.com/dfg-sos/sos-cwl-runner/tree/v0.2.0/src/format_aware_cwl):

| Module | Role |
|---|---|
| `lint.py` | `cwl-format-lint`: collects every connection of a workflow and checks it with `/compatibility` |
| `runner.py` | `cwl-format-aware-runner`: cwltool's command line plus the `--format-*` options |
| `tool.py` | the cwltool integration: a CommandLineTool whose jobs validate their inputs before and outputs after running |
| `files.py` | finds the Files with a `format` (and their secondary files) in job inputs and outputs |
| `client.py` | HTTP client of the service: `/compatibility`, `/validate/...`, upload or by path |
| `policy.py` | turns a result into a log line or a step failure (`--format-validation`, `--format-uncertain`, `--format-service-error`) |
| `extensions.py` | reads the port fields `sos:expectedCRS` and `sos:expectedGeometryType` |
| `timing.py` | the JSONL timing log of the evaluation (`--format-timing-log`) |

The service v0.4.0: the endpoints in [`src/api/routers/`](https://github.com/dfg-sos/file-format-service/tree/v0.4.0/src/api/routers),
the ontology queries in [`src/core/ontology.py`](https://github.com/dfg-sos/file-format-service/blob/v0.4.0/src/core/ontology.py);
its API is described in its [README](https://github.com/dfg-sos/file-format-service/tree/v0.4.0#api). The validator
v0.5.0: the core in [`format_validator/`](https://github.com/dfg-sos/file-format-validator/tree/v0.5.0/format_validator)
(plug-in discovery in `registry.py`, IRI mapping in `translator.py`),
the EO plug-in in [`plugins/eo/`](https://github.com/dfg-sos/file-format-validator/tree/v0.5.0/plugins/eo), and how
to write a plug-in in its [README](https://github.com/dfg-sos/file-format-validator/tree/v0.5.0#writing-a-plugin).
The scripts of this artifact are listed in [`scenarios/README.md`](scenarios/README.md) (RQ1) and
[`bench/README.md`](bench/README.md) (RQ2, RQ3).
