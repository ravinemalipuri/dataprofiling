# DataModel Profiler

When you're onboarding a new data source — especially during a migration — you spend a lot of time just figuring out what you're working with. What are the column types really? Which columns are actually unique? Where are the nulls? What should the schema look like in the target system?

This tool automates that discovery work. Point it at a file or a directory, and it gives you statistics, inferred types, primary key candidates, schema definitions in multiple formats, and a starting set of data quality constraints.

It's not meant to replace proper data modelling. It's meant to give you a solid starting point instead of a blank page.

---

## What it produces

Given a data file, the profiler outputs:

- **Row counts, null rates, min/max, percentiles** per column
- **Semantic type inference** — it goes beyond STRING/INT and detects emails, UUIDs, dates, currency values, phone numbers
- **Primary key candidates** — scored by uniqueness, nullability, and name patterns (ID, key, code)
- **Schema definitions** in JSON Schema, Avro, SQL DDL (Snowflake, PostgreSQL, ANSI), Pydantic models, or Python dataclasses
- **DQ constraint suggestions** based on what's actually in the data — type checks, range constraints, not-null rules, pattern matches

---

## Formats supported

CSV, Parquet, JSON, YAML, Excel (.xlsx), ORC. Format auto-detection is on by default. Files up to 5GB+ are handled via chunked streaming — it won't blow up your memory on large datasets.

---

## Quick start

```python
from datamodel_profiler import DataModelProfiler

profiler = DataModelProfiler("path/to/data.parquet")
report = profiler.profile()

# Get SQL DDL for Snowflake
print(report.schema.to_sql(dialect="snowflake"))

# Export as JSON Schema
report.schema.to_json_schema("output/schema.json")

# See suggested DQ constraints
for constraint in report.dq_constraints:
    print(constraint)
```

```bash
# CLI — profile a file and export all formats
datamodel-profiler profile data.csv --output ./output --formats sql,avro,json-schema

# Profile a whole directory
datamodel-profiler profile ./data/ --format parquet --output ./schemas
```

---

## Installation

```bash
pip install datamodel-profiler
# or from source:
pip install -e .
```

---

## How I use it

On a migration project with 200+ legacy tables and no existing documentation, running this across all source files gave us enough to start building the target schema and DQ rules within a day. Not perfect documentation — but a working first draft, which is what you actually need to start moving.

It also integrates with the [metadata-driven pipeline framework](../DataEngineering/README.md) — the schema output and DQ constraints feed directly into the metadata catalog that drives ingestion.

---

## What's in the repo

```
dataprofiling/
├── datamodel_profiler/
│   ├── core/                     # Profiling engine
│   ├── io/                       # Format readers
│   ├── adls_parquet_profiler/    # Azure Data Lake variant
│   └── utils/                    # Type inference, key detection
├── data_validator/               # Companion validation module
├── examples/
├── tests/
└── requirements.txt
```

---

[LinkedIn](https://linkedin.com/in/ravinemalipuri)
