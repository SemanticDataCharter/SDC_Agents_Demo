# SDC Agents Demo

> **Retired.** This repository is archived and receives no further updates or fixes. It shows an early way of working:
> it fills records from schemas prepared in advance, and builds no model of its own.
>
> - **To model data you already have,** use [SDC Agents](https://github.com/SemanticDataCharter/SDC_Agents) (`pip install sdc-agents`). It reads your
>   databases and files, finds published components that match, and builds the model with you.
> - **To see complete applications built on published models,** run [CordovaOS](https://github.com/SemanticDataCharter/CordovaOS), the [FAIR Data Demo](https://github.com/SemanticDataCharter/FAIR_Data_Demo)
>   or the [Halvorsen Demo](https://github.com/SemanticDataCharter/HalvorsenDemo).
>
> The demo still runs with the versions pinned in `requirements.txt`, sdc-agents 4.11.0 and sdcvalidator 4.7.1.

**From raw data to a validated, reasoned knowledge graph in 5 minutes.**

This demo walks you through the [SDC Agents](https://pypi.org/project/sdc-agents/) and [sdcvalidator](https://pypi.org/project/sdcvalidator/) pipeline: introspect a data source (CSV or SQL), map columns to SDC4 schema components, generate XML instances, validate them, and load RDF triples into GraphDB with OWL 2 RL reasoning.

## What You'll Get

- SDC4 schema artifacts (XSD, HTML, JSON-LD, SHACL, GQL, RDF)
- Validated XML instances generated from your data
- A knowledge graph with OWL 2 RL inference in GraphDB
- SPARQL queries that demonstrate cross-domain semantic connections

## Prerequisites

- Python 3.11+
- [Docker](https://docs.docker.com/engine/install/) or [Podman](https://podman.io/getting-started/installation) (only needed for GraphDB; optional with `--skip-graphdb`)

## Quick Start

### Self-Contained Mode (No Docker/Podman, No SDCStudio)

```bash
git clone https://github.com/SemanticDataCharter/SDC_Agents_Demo.git
cd SDC_Agents_Demo

pip install -r requirements.txt

python demo.py --dataset lab_results --mode self-contained --skip-graphdb
```

This runs the full pipeline using pre-baked schemas and local validation. No network access required.

### Full Pipeline with GraphDB

```bash
docker compose up -d                  # Start GraphDB (~30s to initialize)
python demo.py --dataset lab_results  # Process, validate, load triples
```

Podman users: substitute `podman compose` for `docker compose` throughout.

Open [http://localhost:7200](http://localhost:7200) to explore the knowledge graph.

## Sample Datasets

| Dataset | Domain | Source | Columns | SDC4 Types Used |
|---|---|---|---|---|
| `lab_results` | Healthcare | CSV + sidecar metadata | patient_id, test_name, result_value, units, collection_date, lab_name | XdString, XdQuantity, XdTemporal |
| `sensor_readings` | IoT | CSV | sensor_id, location, temperature, humidity, reading_time, status | XdString, XdQuantity, XdTemporal |
| `purchase_orders` | Supply Chain | CSV | po_number, vendor, item_description, quantity, unit_price, order_date | XdString, XdCount, XdQuantity, XdTemporal |
| `employees` | HR / Relational | SQLite database | first_name, last_name, email, hire_date, salary, dept_id, is_active | XdString, XdTemporal, XdQuantity, XdCount, XdBoolean |

Run any dataset:

```bash
python demo.py --dataset lab_results --skip-graphdb
python demo.py --dataset sensor_readings --skip-graphdb
python demo.py --dataset employees --skip-graphdb
python demo.py --dataset purchase_orders --skip-graphdb
```

## Pipeline Steps

The demo executes eight steps:

1. **Introspect** — Read the data source using `IntrospectToolset` (CSV with optional sidecar metadata, or SQL catalog introspection). Falls back to built-in inference if sdc-agents is not installed.
2. **Compare** — Show per-column field population counts (e.g. "8/13 fields populated") and the enrichment source (sidecar, SQL catalog, or type inference only).
3. **Schema Resolution** — Copy pre-baked SDC4 schemas into the local cache (self-contained) or fetch from SDCStudio catalog API (live mode).
4. **Mapping** — Load column-to-component field mappings, display the mapping table.
5. **Generate** — Create SDC4 XML instances from each data row using the schema and mappings.
6. **Validate** — Validate instances against the XSD schema using sdcvalidator (structural + semantic checks).
7. **Load to GraphDB** — Load RDF triples into GraphDB with OWL 2 RL reasoning enabled.
8. **Summary** — Print artifact paths, validation results, and GraphDB URLs.

## Modes

### Self-Contained (default)

Uses pre-baked schemas in `schemas/` and validates locally with `sdcvalidator`. Works completely offline.

```bash
python demo.py --dataset lab_results --mode self-contained --skip-graphdb
```

### Live

Connects to a running SDCStudio instance for catalog lookups and VaaS validation. Requires `SDC_API_KEY` environment variable.

```bash
export SDC_API_KEY="your-api-key"
python demo.py --dataset lab_results --mode live
```

## Exploring the Knowledge Graph

After running the pipeline with GraphDB:

1. Open [http://localhost:7200](http://localhost:7200)
2. Select the `sdc4_demo` repository
3. Go to **SPARQL** and paste queries from [`sparql/demo_queries.md`](sparql/demo_queries.md)

### Example: Cross-Domain Quantity Components

This query finds all components that represent quantities, spanning healthcare (lab results), IoT (sensor readings), supply chain (purchase orders), and HR (employees):

```sparql
PREFIX rdfs:      <http://www.w3.org/2000/01/rdf-schema#>
PREFIX sdc4:      <https://semanticdatacharter.com/ns/sdc4/>
PREFIX sdc4-meta: <https://semanticdatacharter.com/ontology/sdc4-meta/>

SELECT ?dmLabel ?componentLabel ?comment
WHERE {
  ?dm a sdc4-meta:DataModel ;
      rdfs:label ?dmLabel ;
      sdc4-meta:hasCluster ?cluster .
  ?cluster sdc4-meta:hasComponent ?component .
  ?component sdc4-meta:isConstrainedByRmComponent sdc4:XdQuantityType ;
             rdfs:label ?componentLabel .
  OPTIONAL { ?component rdfs:comment ?comment }
}
ORDER BY ?dmLabel
```

Result: "Result Value" (healthcare), "Temperature"/"Humidity" (IoT), "Unit Price" (supply chain), and "Salary" (HR) share the same semantic type.

## Project Structure

```
SDC_Agents_Demo/
  README.md                   # This file
  demo.py                     # Main orchestration script
  requirements.txt            # Python dependencies
  sdc-agents.demo.yaml        # SDC Agents configuration
  docker-compose.yml          # GraphDB service
  data/                       # Sample datasets
    lab_results.csv
    lab_results.meta.json     # Sidecar metadata for enrichment
    sensor_readings.csv
    purchase_orders.csv
    employees.db              # SQLite database
  schemas/                    # Pre-baked SDC4 schema artifacts
    sdc4.xsd                  # Minimal RM schema subset
    field_mappings/            # Column-to-component mappings
    lab_results/               # XSD, XML, TTL, HTML, JSON-LD, SHACL, GQL
    sensor_readings/
    purchase_orders/
    employees/
  scripts/                    # Helper scripts
    build_employees_db.py     # Reproducibility script for employees.db
    graphdb-repo-config.ttl   # GraphDB OWL 2 RL repository config
    load_triples.sh           # Standalone triple loading script
  sparql/                     # SPARQL demo queries
    demo_queries.md
  output/                     # Generated artifacts (gitignored)
```

## Troubleshooting

**sdcvalidator not installed**:
```bash
pip install sdcvalidator==4.7.1
```

**GraphDB not reachable**:
```bash
docker compose up -d           # or: podman compose up -d
docker compose ps              # Verify healthy
docker compose logs graphdb    # Check logs
```

**Schema validation errors**: The pre-baked schemas are a minimal subset for demo purposes. For full validation, use live mode with a running SDCStudio instance.

**Port conflicts**: If port 7200 is in use, edit `docker-compose.yml` to map to a different host port.

## Learn More

- [Semantic Data Charter](https://semanticdatacharter.com/specs/index.html) — The SDC4 specification
- [SDCStudio](https://sdcstudio.axius-sdc.com/) — Cloud platform for building SDC4 schemas
- [SDC Agents](https://pypi.org/project/sdc-agents/) — The agent toolkit powering this demo
- [sdcvalidator](https://pypi.org/project/sdcvalidator/) — SDC4 XML schema validation library
