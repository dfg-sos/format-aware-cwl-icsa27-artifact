[![DOI](https://zenodo.org/badge/1434816838.svg)](https://doi.org/10.5281/zenodo.23958542)

# Artifact: Enforcing File Property Constraints in Scientific Workflows: An Ontology-Driven Architecture (ICSA 2027)

This artifact references the involved software components of our architecture and further provides the scripts, data, and instructions to reproduce our figures and results.

## Architectural Components

| Component | Repository | Version | Role |
|---|---|---|---|
| Format-Aware CWL Runner | [dfg-sos/sos-cwl-runner@v0.2.0](https://github.com/dfg-sos/sos-cwl-runner/tree/v0.2.0) | v0.2.0 | Design-time linter (`cwl-format-lint`) and runtime extension of cwltool (`cwl-format-aware-runner`) |
| File Format Service | [dfg-sos/file-format-service@v0.4.0](https://github.com/dfg-sos/file-format-service/tree/v0.4.0) | v0.4.0 | Service the runner and linter call to check format compatibility and validate files |
| File Format Validator (Base) | [dfg-sos/file-format-validator@v0.5.0](https://github.com/dfg-sos/file-format-validator/tree/v0.5.0) | v0.5.0 | Validator core; defines no formats, loads validator plug-ins |
| EO Validator Plugin | [dfg-sos/file-format-validator@v0.5.0, `plugins/eo`](https://github.com/dfg-sos/file-format-validator/tree/v0.5.0/plugins/eo) | 0.1.0 | EO format validators as a plug-in |
| Bioinformatics Validator Plugin | [`plugins/format-validator-bio`](plugins/format-validator-bio/README.md) (this artifact) | 0.4.0 | FASTA/FASTQ validators as a plug-in |
| EO Format & Metadata Ontology | [dfg-sos/ontologies@v1.0.0](https://github.com/dfg-sos/ontologies/tree/v1.0.0); releases [eo-formats 1.0.0](https://dfg-sos.github.io/ontologies/releases/eo-formats/1.0.0/), [cwl 1.0.0](https://dfg-sos.github.io/ontologies/releases/cwl/1.0.0/cwl.owl) | 1.0.0 | Format classes and their hierarchy for EO (`eo:`); the port fields `sos:expectedCRS` and `sos:expectedGeometryType` (`cwl` vocabulary, namespace `https://dfg-sos.github.io/ontologies/cwl#`) |
| EDAM Ontology | [edamontology/edamontology@1.25](https://github.com/edamontology/edamontology/tree/1.25) | 1.25 | Format classes for bioinformatics |
| Sympolis Workflow | [dfg-sos/sympolis@v1.2.0](https://github.com/dfg-sos/sympolis/tree/v1.2.0) | v1.2.0 | EO workflow used in RQ2(a) |

## Documentation

| File | Content |
|---|---|
| [`INSTALL.md`](INSTALL.md) | installation, first examples with expected output, tables and figures from the committed results |
| [`ARCHITECTURE.md`](ARCHITECTURE.md) | how the components work together, overview of their source code |
| [`REUSE.md`](REUSE.md) | checking your own workflow, adding scenarios, formats and domains, measuring other workflows |
| [`scenarios/README.md`](scenarios/README.md) | RQ1: the fault-injection scenarios, their results and how to rerun them |
| [`bench/README.md`](bench/README.md) | RQ2 and RQ3: workloads, procedure, environment; on Slurm: [`bench/hpc/README.md`](bench/hpc/README.md) |

# Evaluation
The evaluation follows the research questions presented in the paper.

## Research Questions
| | Question | Workload | Measured runs per variant | Paper section | Setup and results |
|---|---|---|---|---|---|
| RQ1 | Effectiveness: does the file format service integration detect injected format and file property faults, and at which point in the workflow? | 33 fault-injection scenarios (linter and runner): 20 with EO formats, 12 of them repeated in bioinformatics (EDAM, runtime checks via a validator plug-in), and 1 without any format | 3 (deterministic; repeated to confirm) | Fault Detection | [`scenarios/`](scenarios/README.md) |
| RQ2 | Overhead: what is the overhead of the validation modes in relation to the file size of the input and relative to a workflow's time to result? | (a) Sympolis on Kahama.gpkg; (b) three-step copy chain, concrete formats; (c) the (b) chains with abstract formats | 10 (plus 1 discarded warm-up) | Validation Time by Validation Mode and File Size; Overhead on an EO Workflow | [`bench/`](bench/README.md) |
| RQ3 | Access path: how does the overhead of validating an uploaded file compare with validating a local file on the same host? | no separate runs: the `upload` and `local` variants of `metadata` and `content` in RQ2(a) and RQ2(b) | as RQ2 | Validation Time by Validation Mode and File Size; Overhead on an EO Workflow | [`bench/`](bench/README.md) |

```
scenarios/    RQ1, fault injection: scenarios, fixtures, results (see its README)
bench/        RQ2 and RQ3, overhead: input generation, Slurm script, results (see its README)
mappings/     the format mappings the service needs (EO formats, EDAM), for both
plugins/      format-validator-bio: FASTA/FASTQ validators as a plug-in, and the Dockerfile
              of the service image with the plug-in
```

## Variants

The paper calls these configurations (Table "Injected faults"). Each run is a fresh `cwl-format-aware-runner` process
(cwltool with the format-validation extension), except `lint`:

| Variant | Description |
|---|---|
| `off` | Baseline: plain cwltool, no service calls |
| `lint` | Design-time compatibility check of the workflow definition (`cwl-format-lint`), no run; RQ1 only |
| `basic` | The service checks file names only (extensions, multi-file components); no file content is sent |
| `metadata` | `basic`, plus the service checks that the files exist, opens each file as the declared format and reads its header: CRS and declared geometry type (EO), the first record (FASTA, FASTQ) |
| `content` | `metadata`, plus the service reads every pixel, feature or record of each file and checks that every feature has the expected geometry type |

`metadata` and `content` each run with two file transfers:
- `upload`: the file bytes are sent over HTTP.
- `local`: only the path is sent, and the service reads the file from a directory it shares with cwltool.

Validation runs on the inputs and outputs of every step (`--format-check both`).

## Requirements

- [uv](https://docs.astral.sh/uv/) and Python 3.12 or 3.13; `uv sync` installs the runner from its tag `v0.2.0`
- Docker (RQ1) or Apptainer and Slurm (RQ2), for the service image
- Node.js for cwltool's JavaScript (Sympolis only; `bench.sh prepare` installs it)

## Reproduce

Setup: [`INSTALL.md`](INSTALL.md).

- **Tables and figures from the committed results** (under a minute, no Docker): [`INSTALL.md`](INSTALL.md#basic-usage)
- **RQ1** (about 15 minutes, any Linux machine with Docker): [`scenarios/README.md`](scenarios/README.md#reproduce)
- **RQ2 and RQ3** (2–4 hours on one exclusive HPC node): [`bench/hpc/README.md`](bench/hpc/README.md); a quick local
  check of one copy chain: [`bench/README.md`](bench/README.md#local-check)

RQ2 and RQ3 cannot be repeated on a laptop: their timings come from an exclusive HPC node and depend on the machine.
They can be checked from the committed raw results (every run, with its console and timing logs and the environment
in `env.txt`), from which the commands below regenerate every table, figure and number of the paper, and on a
smaller scale with the local check of one copy chain.

### Paper tables, figures and numbers

Numbering as in the accepted paper. Each command reads the committed results and takes seconds; the output appears in
the directory given with `--out` (default: the committed file), or on the console. To rerun the experiments
themselves, use the setups linked above.

| Paper | Content | Command | Output | Raw data |
|---|---|---|---|---|
| Table I, Fig. 1 | constraint classification, architecture | none (conceptual); see [`ARCHITECTURE.md`](ARCHITECTURE.md) | | |
| Table II (Sec. V-C) | injected faults per mode, RQ1 | `uv run python scenarios/tables.py --results scenarios/results --out /tmp/stats` | `scenarios/stats/scenarios.tex` | `scenarios/results/` |
| Sec. V-C, text | 33 scenarios: 20 EO, 12 Bio, 1 N/A | as Table II; one row per scenario in `scenarios/results/summary.csv` | [`scenarios/README.md`](scenarios/README.md#results) | `scenarios/scenarios.yml` |
| Fig. 2 (Sec. V-D) | validation latency by mode and file size, RQ2(b), RQ3 | `uv run --group plots python bench/plot.py --out /tmp/figures` | `bench/figures/validation_latency_by_size.pdf` | `bench/results/copy-chain-*MB/rq2-*` |
| Sec. V-D, text | abstract formats add less than 1 %, RQ2(c) | `uv run python bench/abstract_label_overhead.py --out /tmp/stats` | `bench/stats/abstract_label_overhead.csv` | `bench/results/copy-chain-*MB/rq3-*` |
| Fig. 3 (Sec. V-E) | Sympolis: cumulative task and validation time, RQ2(a) | as Fig. 2 | `bench/figures/validation_latency_sympolis.pdf` | `bench/results/sympolis/` |
| Table III (Sec. V-E) | Sympolis time to result per mode, RQ2(a), RQ3 | `uv run python bench/sympolis_overhead.py --out /tmp/stats` | `bench/stats/sympolis_overhead.tex` | `bench/results/sympolis/` |
| Sec. V-E, text | 899 checks, 264 unchecked Files, 3,957 MB per run | columns `checks`, `skips` and `bytes_checked`, the same in every validated run | `bench/results/sympolis/rq1-sympolis/runs.csv` | as Table III |
| Sec. V-E, text | CRS scenario: 2,863 instead of 1,106 clusters | recorded during the run by `bench/crs_scenario.py count` on the outputs of the first repetition; the outputs themselves are not in the artifact | `bench/results/crs/crs-clusters.txt` | `bench/results/crs/` |
| Sec. V-E, text | CRS scenario: stopped after about 2.7 s (19 ms `local`, 170 ms `upload`) instead of 120 s | `uv run python bench/crs_scenario.py summary` | console | `bench/results/crs/crs-utm/runs.csv` |
| Abstract, Sec. VII | 2.5 % for `metadata-local`; 0.3 %, 84–91 % | as Table III | | |

## Versions

| Software | Version |
|---|---|
| format-aware-cwl-runner | v0.2.0 (commit `8d2113f`), pinned in `pyproject.toml` and `uv.lock` |
| cwltool / schema-salad / cwl-utils | 3.3.20260925135507 / 8.10.20260825112551 / 0.45 |
| file-format-service | 0.4.0 |
| format-validator / format-validator-eo / format-validator-bio | 0.5.0 / 0.1.0 / 0.4.0 |
| Biopython (in format-validator-bio) | 1.88 |

All experiments run the service from the image `ghcr.io/dfg-sos/file-format-service-eo-bio:0.4.0`
(`sha256:b52a7190…`). We built it from the published service image with the EO validators,
`ghcr.io/dfg-sos/file-format-service-eo:0.4.0`, by adding the bio plug-in
([`Dockerfile`](plugins/format-validator-bio/Dockerfile)).

`env.txt` in each result directory records the runner commit the run used, the service image, the ontology and the
container checksums. The workflows load the EO vocabulary from its release
`https://dfg-sos.github.io/ontologies/releases/eo-formats/1.0.0/eo-formats.owl`, the version all runs used, so later
versions of the vocabulary do not change the results. (The RQ1 runs loaded the latest `eo-formats.owl`, which was
1.0.0 at the time.) Further versions per environment: [`scenarios/README.md`](scenarios/README.md#environment),
[`bench/README.md`](bench/README.md#environment).

**Names:** the paper's `format-aware cwl runner` is the package `format-aware-cwl-runner` (v0.2.0) in the repository
[`sos-cwl-runner`](https://github.com/dfg-sos/sos-cwl-runner/tree/v0.2.0); its commands are `cwl-format-lint` (linter)
and `cwl-format-aware-runner` (runner). The repository was renamed twice: `env.txt` records its first name,
`format-aware-cwl-runner`, then it was `file-format-aware-cwl-runner`. Old URLs redirect to `sos-cwl-runner`. Since
v0.3.0, the runner also contains other extensions and is published as the package `sos-cwl-runner` (commands
`sos-cwl-runner` and `sos-cwl-lint`); the artifact pins v0.2.0, with the names above.

## License

MIT, see [LICENSE](LICENSE).
