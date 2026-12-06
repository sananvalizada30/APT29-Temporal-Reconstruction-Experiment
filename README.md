# APT29-Temporal-Reconstruction-Experiment
This repository contains the Python implementation modules, the experiment notebooks,
the run-level and aggregate outputs, and the manifests used for the two selected
APT29 benchmark graphs reported in the associated study.
Scope
Day-1: selected SCRANTON process subgraph.
Day-2: selected UTICA process subgraph.
Seeds: 30–59.
Scenarios: S0–S5.
Intensities: I1–I3.
Models: B0, M1, M2, M3, P.
Prototype P: OLS clock calibration, SciPy HiGHS LP/L1 optimisation, and greedy
anchor relaxation.
The two graph extracts are selected subgraphs, not independent host samples.
Seeds are synthetic perturbation replicates, not independent hosts. S3 has fixed
offset/drift per intensity and is reported separately from seed-block inference.
The LTS workflow controller, provenance guards, and four-valued legal-status
interface are conceptual components and are not evaluated by these experiments.
Repository layout
```text
src/                 Shared Python modules embedded in the experiment notebooks
notebooks/           Day-1 and Day-2 execution notebooks
results/
  day1_scranton/     Run-level CSVs, summaries, figures, audit and checksums
  day2_utica/        Run-level CSVs, summaries, figures, audit and checksums
manifests/           Experiment manifests copied from the result archives
configs/             Consolidated benchmark provenance and configuration
requirements.txt     Versions recorded by the experiment manifests
```
Dataset acquisition
The raw OTRF archives are not redistributed here. Download them from the original
OTRF Security-Datasets repository using the source URLs in each manifest:
Day-1 SCRANTON:
`https://raw.githubusercontent.com/OTRF/Security-Datasets/master/datasets/compound/apt29/day1/apt29_evals_day1_manual.zip`
Day-2 UTICA:
`https://raw.githubusercontent.com/OTRF/Security-Datasets/master/datasets/compound/apt29/day2/apt29_evals_day2_manual.zip`
Verify the downloaded archive and extracted JSON against `archive_sha256` and
`json_sha256` in the relevant manifest before running an experiment. The manifests
also record the expected archive/member names and byte sizes.
Environment
The recorded environment is listed in `requirements.txt` and each manifest.
The notebooks were prepared for Google Colab and include dataset download,
validation, graph-audit, pilot, full-run, and result-packaging cells. Review the
notebook's explicit graph/root configuration and pilot checks before running the
full benchmark. The complete benchmark is computationally expensive.
Reproduction workflow
Create a clean Python environment and install `requirements.txt`.
Download the relevant OTRF archive from the URL in its manifest.
Verify the archive SHA-256, extract the expected JSON member, then verify its
SHA-256.
Open the corresponding notebook in `notebooks/`.
Execute the cells in order. Confirm the host, root ProcessGuid, graph summary,
same-link matching audit, and pilot output before running the full benchmark.
Compare the generated run-level and aggregate outputs with `results/`.
Preserve the manifest and update checksums if outputs are regenerated.
The notebooks are the authoritative execution procedures for the reported Day-1
and Day-2 experiments. The shared modules in `src/` are the exact module source
embedded in both notebooks; do not treat the modules alone as a complete
reproduction recipe because host/root configuration and audit/pilot steps are
performed by notebook cells.
Results
Each result directory contains:
`runs.csv`, `loc_runs.csv`
`seed_block_means.csv`, `stats_seed_block_f1.csv`
`summary_bootstrap_ci.csv`
`table6_detection.csv`, `table7_summary.csv`
`gap_recall_summary.csv`, `S3_deterministic_stress_by_intensity.csv`
`stp_node_audit.csv`
figures, statistical design note, experiment manifest, and `SHA256SUMS.json`
The `SHA256SUMS.json` file records integrity hashes for the archived result
artifacts. The source data and result CSVs are distinct: results are derived
outputs, not substitutes for the raw OTRF telemetry.
Important limitations
The benchmark uses selected Day-1 and Day-2 subgraphs, not a multi-host sample.
Synthetic perturbations do not establish real-world anti-forensic intent or
operational false-positive rates.
The selected Day-2 process root is documented as a provisional audit candidate
in the notebook; it must not be described as a confirmed root of all Day-2 activity.
The LTS, provenance, and legal-status layers are not implemented/evaluated in
this benchmark.
Baseline comparisons are full-pipeline comparisons; they do not isolate the
independent causal contribution of each component of P.
Citation and versioning
For publication, create a GitHub release for the exact artifact version and connect
the repository to Zenodo. Archive that release in Zenodo and cite the resulting
version-specific DOI in the manuscript. Do not cite a concept DOI if a version DOI
is available and the article's results correspond to a particular release.
