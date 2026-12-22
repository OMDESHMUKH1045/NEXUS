# NEXUS

[![License: MIT](https://img.shields.io/badge/License-MIT-238636)](LICENSE) ![Linux](https://img.shields.io/badge/Linux-245997) ![Python 3.11+](https://img.shields.io/badge/Python%203.11%2B-563d86) ![CLI](https://img.shields.io/badge/CLI-116466) [![CI](https://github.com/OMDESHMUKH1045/NEXUS/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/OMDESHMUKH1045/NEXUS/actions/workflows/ci.yml)

[Quick start](#quick-start) · [Capabilities](#capabilities) · [Development and contributions](#development-and-contributions)

Profile a CSV, JSONL file or SQLite table and see what the work costs your Linux machine. Run `nexus doctor` to check the environment, then try the [sample dataset](#quick-start) to inspect the profile and resource measurements together.

> **Development status:** Early-stage Python project (0.1.0). The CLI, observatory and dataset profiler are implemented, as are foundational analysis operations exposed through Python. Scheduling, persistence, the dashboard and accelerator integration are planned, not available features.

## Capabilities

| Component | Current implementation |
| --- | --- |
| Diagnostics | Read-only system, runtime and capability inspection |
| Linux observatory | CPU, memory, swap, load, PSI, disk counters, thermal sensors and bounded process snapshots |
| Dataset engine | Streaming CSV, JSONL and read-only SQLite profiling; fingerprints and bounded metadata |
| Workload telemetry | Correlation of profiling and observed telemetry using monotonic time |
| Python analysis API | Descriptive statistics, exact quantiles, Pearson/Spearman correlations, IQR and Z-score outlier methods, bounded single-key grouped aggregation |
| Scheduler, storage, web UI, OpenCL | Planned; see the [roadmap](ROADMAP.md) |

## Quick start

Requirements: Linux, Python 3.11 or later, Git and a Python virtual environment. No GPU or root privileges are required. The current Python package declares no third-party runtime dependencies.

```bash
git clone https://github.com/OMDESHMUKH1045/NEXUS.git
cd NEXUS
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
nexus --help
nexus doctor
nexus observe --interval 1 --samples 5
```

Profile a small example dataset:

```bash
printf 'group,value\nA,10\nA,20\nB,30\n' > /tmp/nexus-example.csv
nexus profile /tmp/nexus-example.csv --json
```

Other supported sources:

```bash
nexus profile data.jsonl --json
nexus profile data.sqlite --table records --json
nexus profile data.csv --max-rows 100 --json
```

The JSON profile can contain sampled dataset values and source paths. Review output before sharing it.

## Architecture at a glance

```mermaid
flowchart LR
    CLI[CLI] --> D[Diagnostics]
    CLI --> O[Linux observatory]
    CLI --> P[Dataset profiler]
    L[Linux proc and sys] --> O
    S[CSV / JSONL / SQLite] --> P
    S --> A[Typed source adapter]
    A --> N[Bounded Python analysis operations]
    O --> T[Workload telemetry summary]
    P --> T
    P --> J[Profile output]
    T --> J
```

The analysis API is currently separate from the CLI profiling command. See [ARCHITECTURE.md](ARCHITECTURE.md) for current boundaries and the planned system design.

## Design commitments

- CPU-first and local execution.
- No privileged hardware changes; read-only telemetry and SQLite inputs.
- Explicit limits on sampling history, profiling metadata and analysis materialization.
- Missing measurements are represented as unavailable, never fabricated as zero.
- Measure performance before making speed or overhead claims.

## Development and contributions

```bash
python -m pip install -e '.[test]'
python -m pytest
```

Start with the [contributing guide](CONTRIBUTING.md), [architecture](ARCHITECTURE.md) and [roadmap](ROADMAP.md). Reproducible bug reports, small test fixtures, numerical correctness checks and documentation are welcome.

## Implementation details

### Phase 2 observability

The read-only observatory samples Linux `/proc` and `/sys` interfaces. It
collects CPU counter deltas, load, memory and swap, Linux PSI, thermal
sensors from thermal zones and hwmon `temp*_input` files,
`/proc/diskstats` counters, and bounded process snapshots. Missing interfaces
are represented as `None` or empty collections; they do not fabricate zero
values or stop other collectors.

Thermal and hwmon temperature inputs follow the Linux ABI millidegree-Celsius
unit. For hwmon channels, a valid `temp*_fault=1` or `temp*_enable=0` status
causes the channel to be omitted as unavailable. Missing status files do not
invalidate nonzero channels. A zero-degree hwmon reading is reported only
when the kernel explicitly establishes the channel as valid
(`temp*_fault=0` and `temp*_enable=1`); otherwise it is treated as an
ambiguous unavailable sentinel. This avoids reporting drivers that expose
unsupported channels as `0` without globally rejecting genuine zero readings.
Thermal-zone and hwmon records are kept separate because the available
interfaces do not provide a universally reliable cross-tree identity for
deduplication.

`nexus doctor` reports relatively stable runtime and capability diagnostics.
`nexus observe` runs a finite session:

```bash
PYTHONPATH=src python -m nexus observe --interval 1 --samples 5
```

Sampling intervals are bounded to 0.25--5 seconds, and in-memory history is
bounded by configuration. The sampler uses monotonic scheduling and does not
catch up by firing a backlog after a slow collection. NEXUS does not require
root and does not modify governors, clocks, fans, thermal settings, or kernel
configuration.

Phase 2 does not persist telemetry or perform workload execution. Linux
systems without PSI, thermal zones, cpufreq files, or readable process status
continue with those measurements unavailable.

Phase 2 was manually verified with the project test suite, `nexus doctor`, and
a five-sample observation session. Collector-overhead measurement is not yet
implemented; NEXUS makes no claim about observer overhead.

### Phase 3 dataset profiling

NEXUS can run one finite, synchronous CPU workload against a local CSV,
JSONL, or SQLite table:

```bash
nexus profile data.csv --json
nexus profile data.csv --max-rows 100 --json
nexus profile data.sqlite --table records --json
```

The profiler validates the source, computes a chunked SHA-256 fingerprint,
streams rows without materializing the dataset, and returns bounded schema,
null, numeric, sample, and distinct-value metadata with wall/monotonic timing.
Mixed-type columns use deterministic lexical min/max values and report a null
mean rather than an ambiguous numeric-subset mean. Primary workload timing
covers source validation, fingerprinting, resource estimation, and profile
scanning. The workload can collect a bounded Phase 2 telemetry window; only
samples inside that workload's monotonic interval are summarized, and
short workloads report insufficient coverage rather than fabricating
utilization. SQLite sources are opened read-only and no application database
or persistent telemetry is created.

## License

NEXUS is distributed under the [MIT License](LICENSE).
