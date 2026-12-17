# Data Engineering Zoomcamp

[![DataTalks.Club](https://img.shields.io/badge/DataTalks.Club-DE%20Zoomcamp-6d4aff)](https://datatalks.club/)
[![Statut](https://img.shields.io/badge/statut-en%20cours-yellow)](./)
[![Python](https://img.shields.io/badge/python-3.14-blue)](https://www.python.org/)

Suivi du **Data Engineering Zoomcamp** (DataTalks.Club) – construction d'un pipeline
data de bout en bout, du stockage à l'orchestration, en batch et streaming.

Objectif : consolider une stack Data Engineer moderne (Python, cloud, orchestration)
en préparation d'une **alternance Data Engineer – rentrée 2027** (titre RNCP Niveau 7,
Liora | Mines Paris - PSL Executive Education).

## Avancement

| Module | Technos | Statut |
|---|---|---|
| 01 – Docker & Terraform | Docker, Docker Compose, Terraform, GCP | 🚧 |
| 02 – Data Warehouse | BigQuery, SQL | ⬜ |
| 03 – Analytics Engineering | dbt, BigQuery | ⬜ |
| 04 – Batch Processing | Spark, DataProc | ⬜ |
| 05 – Streaming | Kafka, Pyspark | ⬜ |
| 06 – Data Lake | Data Lakehouse, partitioning | ⬜ |
| Capstone – Projet final | Pipeline complet de bout en bout | ⬜ |

Légende : ✅ terminé · 🚧 en cours · ⬜ à venir

## Structure du repo

```text
01-docker-terraform/
├── pipeline/     # Conteneurisation d'un pipeline d'ingestion NYC TLC
│   ├── ingest_data.py   # Ingestion CSV → PostgreSQL (SQLAlchemy, chargement par chunks)
│   ├── pipeline.py      # Script paramétré (mois) → sortie Parquet
│   ├── Dockerfile       # Image Python 3.14-slim + uv (deps verrouillées, uv sync --locked)
│   └── notebook.ipynb   # Exploration
└── test/
```

## Ce que montre le module 01

- **Ingestion de données publiques** (NYC TLC yellow taxi) via `pandas` + `SQLAlchemy`,
  chargement incrémental par **chunks de 100 000 lignes** vers PostgreSQL
- **Paramétrisation du pipeline** (mois en argument de ligne de commande) et sortie **Parquet**
- **Conteneurisation avec `uv`** : image slim, dépendances verrouillées (`uv.lock`),
  synchronisation à la build (`uv sync --locked`)

## Stack visée

Python · SQL (PostgreSQL, BigQuery) · Docker · Terraform · GCP · dbt · Spark · Kafka

## Auteur

**Matar COLY** - Data Engineer en alternance
- GitHub : [@MatsucoData](https://github.com/MatsucoData)
- LinkedIn : [linkedin.com/in/matarcoly](https://www.linkedin.com/in/matarcoly)

---
*Repo personnel d'apprentissage, basé sur le programme open-source du
[Data Engineering Zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp).*
