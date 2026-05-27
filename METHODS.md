# Methods

## Research question

What impacts metabolic capabilities in bacteria?

This repository implements the requested metadata-only starting analysis by testing
whether bacterial genome size differs across environments. Genome size is used as
a broad proxy for encoded metabolic potential, not as a direct measurement of
metabolic capability.

## Data source

The intended data source is JGI's Dremio Lakehouse queried through the
`jgi-lakehouse` skill:

```bash
export DREMIO_PAT=$(cat ~/.secrets/dremio_pat)
```

Skill reference expected by the project instructions:

```text
~/omics-skills/skills/jgi-lakehouse/
```

The current cloud environment did not contain that skill directory, a
`~/.secrets/dremio_pat` credential file, or `pixi`, so the live Lakehouse query
was not executed here. The notebook records and prints the exact SQL it runs so
this file can be updated with the selected table and final row counts after
execution in the JGI environment.

## Query strategy

The notebook first discovers candidate metadata tables with:

```sql
SELECT table_schema, table_name, column_name
FROM INFORMATION_SCHEMA.COLUMNS
WHERE LOWER(column_name) LIKE '%genome%'
   OR LOWER(column_name) LIKE '%assembly%'
   OR LOWER(column_name) LIKE '%tax%'
   OR LOWER(column_name) LIKE '%domain%'
   OR LOWER(column_name) LIKE '%ecosystem%'
   OR LOWER(column_name) LIKE '%environment%'
   OR LOWER(column_name) LIKE '%habitat%'
   OR LOWER(column_name) LIKE '%public%'
   OR LOWER(column_name) LIKE '%complete%'
   OR LOWER(column_name) LIKE '%contamin%'
ORDER BY table_schema, table_name, column_name
```

If automatic discovery does not identify the intended table, set:

```bash
export JGI_GENOME_METADATA_TABLE='"catalog"."schema"."table"'
```

The metadata query is generated from the selected table using the available
column names. It selects aliases for these roles when present:

- `genome_id`
- `organism_name`
- `domain`
- `taxonomy`
- `environment`
- `genome_size_bp`
- `is_public`
- `completeness`
- `contamination`

Filters applied in SQL when the required columns exist:

- genome size is not null
- domain or taxonomy indicates Bacteria
- public/released status indicates a public genome
- completeness is at least 90%
- contamination is at most 5%

No genome FASTA files are downloaded.

## Cleaning and filtering

The notebook applies these in-memory metadata cleaning steps:

1. Standardize column names.
2. Convert genome size to numeric base pairs and megabases.
3. Remove rows missing environment or genome size.
4. Remove empty and `unknown` environments.
5. Keep genome sizes between 100,000 bp and 20,000,000 bp.
6. Deduplicate by `genome_id` when available; otherwise by
   `organism_name`, `environment`, and `genome_size_bp`.
7. Keep environments represented by at least 30 genomes.

## Statistical analysis

Primary omnibus test:

- Kruskal-Wallis test of genome size in megabases across environments.

Sensitivity analysis:

- One-way ANOVA on log10-transformed genome size.

Pairwise comparisons:

- Mann-Whitney U tests for all environment pairs.
- Holm correction for multiple testing.

## Visualizations

The notebook creates:

- violin plus box plots of genome size distributions by environment
- median genome size with interquartile range by environment

## Software environment

Dependencies are pinned in `pixi.toml`:

- python 3.12.3
- pandas 2.2.2
- numpy 1.26.4
- scipy 1.13.1
- matplotlib 3.8.4
- seaborn 0.13.2
- jupyterlab 4.2.2
- ipykernel 6.29.4
- nbconvert 7.16.4
- nbformat 5.10.4
- pyarrow 16.1.0
- requests 2.32.3

Run commands:

```bash
pixi run notebook
pixi run export-html
```

## Execution status

This repository contains the reproducible analysis scaffold and static HTML
companion report. The live Lakehouse execution should be performed in the JGI
environment with the Dremio PAT and `jgi-lakehouse` skill available.
