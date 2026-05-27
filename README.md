# Bioinformatics

Metadata-only analysis scaffold for the project question:

> What impacts metabolic capabilities in bacteria?

The first implemented analysis tests whether public bacterial genome size differs
across environments using JGI Dremio Lakehouse metadata. Genome size is treated
as a broad proxy for encoded metabolic potential.

## Contents

- `pixi.toml` - pinned notebook environment and tasks
- `notebooks/metabolic_capabilities_analysis.ipynb` - step-by-step analysis
- `reports/metabolic_capabilities_analysis.html` - styled companion HTML report
- `METHODS.md` - query strategy, parameters, filters, and software versions

## Run

In the intended JGI environment:

```bash
export DREMIO_PAT=$(cat ~/.secrets/dremio_pat)
export DREMIO_HOST="https://<dremio-host>"
# Optional, if automatic schema discovery needs help:
export JGI_GENOME_METADATA_TABLE='"catalog"."schema"."table"'

pixi run notebook
pixi run export-html
```

The notebook only queries metadata and does not download genome FASTA files.
