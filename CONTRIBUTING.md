# Contributing to NEXUS

Thanks for helping improve NEXUS, a CPU-first local compute and data observatory. Contributions should prioritize correctness, reproducibility, resource safety and clear documentation.

## Getting started

Use Linux and Python 3.11 or newer. Fork the repository, then clone your fork:

```bash
git clone https://github.com/YOUR-USERNAME/NEXUS.git
cd NEXUS
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[test]'
python -m pytest
```

Read [ARCHITECTURE.md](ARCHITECTURE.md) and [ROADMAP.md](ROADMAP.md) before making architectural changes. Open an issue to discuss substantial proposals before implementing them.

## Good first contributions

- Improve documentation or CLI examples.
- Add small numerical reference tests and missing-value cases.
- Reproduce collector bugs using mock Linux interfaces.
- Improve error messages and input validation.
- Document measured compatibility or performance limitations.

## Engineering expectations

- Keep CPU-only operation functional and avoid unnecessary dependencies.
- Do not require root, modify hardware settings or introduce unbounded workloads.
- Represent unavailable telemetry explicitly; do not fabricate zero readings.
- Use monotonic timing for durations and workload correlation.
- Preserve read-only dataset access and enforce resource limits.
- Use small, synthetic fixtures rather than private or large datasets.
- Validate numerical results against trusted reference cases.
- Do not claim speedups or low overhead without reproducible measurements.
- Update tests and documentation when behavior changes.

## Bug reports

Include the affected version or commit, Linux distribution, Python version,
minimal reproduction steps, expected behavior and actual behavior.
For profiling issues, use synthetic or anonymized input data. Review diagnostic
output for private paths, sample values or other sensitive information before sharing.

## Pull requests

1. Create a focused branch from the current default branch.
2. Make a small, reviewable change with relevant tests.
3. Run `python -m pytest` and relevant CLI smoke checks.
4. Describe the change, rationale, limitations and verification performed.
5. Link the relevant issue if one exists.

Do not commit credentials, virtual environments, private datasets or generated
large artifacts. Keep formatting and naming consistent with surrounding code.

Contributions are submitted under the repository's [MIT License](LICENSE).
