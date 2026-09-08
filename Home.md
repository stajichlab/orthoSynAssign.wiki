[![CI/build and test](https://github.com/stajichlab/orthoSynAssign/actions/workflows/build_and_test.yml/badge.svg?branch=main)](https://github.com/stajichlab/orthoSynAssign/actions/workflows/build_and_test.yml)
[![codecov](https://codecov.io/gh/stajichlab/orthoSynAssign/graph/badge.svg?token=mNxGMxekfv)](https://codecov.io/gh/stajichlab/orthoSynAssign)
[![Conda](https://anaconda.org/bioconda/orthosynassign/badges/version.svg)](https://anaconda.org/bioconda/orthosynassign)
[![License](https://img.shields.io/github/license/stajichlab/orthoSynAssign?label=license)](https://github.com/stajichlab/orthoSynAssign/blob/main/LICENSE)
[![DOI](https://zenodo.org/badge/1140709253.svg)](https://doi.org/10.5281/zenodo.18762979)

**orthoSynAssign** (Ortholog Synteny Assignment Tool) is a Python tool to refine orthologous groups using synteny information
inferred from genome annotation files (BED converted from GFF3/GTF). It is a Python re-implementation of
[OrthoRefine](https://github.com/jl02142/OrthoRefine), addressing sample-matching and memory-usage issues in the original C++
tool, and is designed to be more efficient, easier to use, and more flexible for custom analyses.

Described in the preprint: [orthoSynAssign: refine orthogroups using synteny information (bioRxiv, 2026)](https://www.biorxiv.org/content/10.64898/2026.08.10.744007v1).

---

## Key Features

- **Synteny-based Refinement**: Splits complex, many-to-many OrthoFinder orthogroups into high-granularity, single-copy syntenic
  orthogroups (SOGs) by comparing gene-neighborhood context across genomes.
- **Hybrid Python/Rust Architecture**: An intuitive Python command-line interface wraps a core synteny-comparison engine written
  in [Rust], giving straightforward installation, seamless data parsing, and exceptional computational efficiency.
- **Isoform-aware Parsing**: Use semicolon-delimited multi-isoform protein IDs in BED annotation files to resolve isoform-related
  mapping issues automatically.
- **Multithreaded & Scalable**: Benchmarked across 193 Eurotiomycetes genomes with strong multithreading scalability, drastically
  reduced runtime, and a strictly bounded, thread-independent memory footprint.
- **Configurable Synteny Window**: Tunable window size and synteny-support ratio threshold let users control the stringency of
  synteny-based orthogroup splitting.
- **Companion Visualization Tool**: `orthosynassign-vis` uses [pyGenomeViz] to plot refined orthogroups and their syntenic context
  for manual verification of results.

---

## Pipeline Flowchart

<p align="center">
  <img src="flow_chart.svg" alt="orthoSynAssign flowchart" width="800">
</p>

---

## Pipeline Overview

1. Convert genome annotation files (GFF3/GTF) to BED format with `misc/gff2bed.py`, collapsing isoforms into semicolon-delimited protein ID lists.
2. Run `orthosynassign` on an OrthoFinder `Orthogroups.tsv` (or `N0.tsv`) file plus the BED annotation files to produce refined, syntenic orthogroups (SOGs).
3. Optionally verify individual refined orthogroups with `orthosynassign-vis`, which renders a synteny plot for a chosen SOG using [pyGenomeViz].

---

## Wiki Navigation

- **[Installation](Installation)** — Installing orthoSynAssign from Bioconda or from source, including the development setup.
- **[Preparing Input Files](Preparing-Input-Files)** — OrthoFinder orthogroup files, converting GFF3/GTF to BED with `gff2bed.py`,
  and the isoform delimiter convention.
- **[Quick Start](Quick-Start)** — Walkthrough using the bundled `example` dataset.
- **Command Reference**:
  - **[orthosynassign](orthosynassign)** — Main refinement command: options, window/ratio thresholds, output format.
  - **[orthosynassign-vis](orthosynassign-vis)** — Visualization command for verifying refined orthogroups.
- **[Pipeline Architecture & Benchmarks](Pipeline-Architecture)** — Algorithm overview, YGOB precision-recall evaluation, and
  multithreading scalability benchmarks from the preprint.
- **[Citation and References](Citation-and-References)** — Publication metadata and citations for underlying dependencies.

[Rust]: https://rust-lang.org/
[pyGenomeViz]: https://github.com/moshi4/pyGenomeViz
