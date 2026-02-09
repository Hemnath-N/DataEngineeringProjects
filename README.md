# DataEngineeringProjects
# Project 1 – Batch Data Engineering Pipeline

## Overview
This project implements a batch data pipeline that ingests investment transaction data from a REST API, validates and transforms it, and loads curated data into a relational database with a replica in BigQuery for analytics.

## Architecture
- Source: REST API (JSON)
- Ingestion: Python batch job (15-minute window)
- Storage:
  - Raw, Clean, Final layers in MySQL (Dockerized)
  - Final layer replicated to BigQuery
- Orchestration: Airflow
- Containerization: Docker

## Data Flow
API → Raw Layer → Clean Layer → Final Layer → BigQuery Replica

## Ingestion Strategy
Data is fetched every 15 minutes using a time-window-based incremental pull. Raw data is stored as received along with ingestion metadata.

## Failure Handling
- API failure triggers retry and batch failure
- Partial ingestion is logged with record counts
- Invalid records are written to reject tables

## Rerun & Idempotency
Batches are identified using batch_date. Reprocessing a batch does not create duplicate records in final tables.

## Tech Stack
Python, MySQL (Docker), Airflow, BigQuery, Docker
