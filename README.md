# Data Engineering Notes

This repository contains my study notes and hands-on experiments in **Data Engineering**.  
The goal is to organize concepts, tools, and projects in a way that reflects how real-world data pipelines are designed and operated.

Rather than focusing on a single tool, this repo is structured around **data pipeline layers** such as ingestion, processing, orchestration, and storage.

---

## 📌 Repository Structure

```text
00-overview/          # Big picture of data engineering
01-ingestion/         # Data ingestion layer (Kafka, APIs, files)
02-processing/        # Data processing engines (Spark, Flink)
03-orchestration/     # Workflow orchestration (Airflow, Kestra, Prefect)
04-storage/           # Data lake / warehouse concepts
05-streaming/         # Streaming fundamentals and stateful processing
06-configuration/     # Environment, Docker, CI/CD, config patterns
07-projects/          # End-to-end data engineering projects
08-observability/     # Logging, metrics, alerting
09-troubleshooting/   # Common issues and fixes
99-resources/         # References and learning materials
````

---

## 🧱 Core Layers

### Ingestion

* Message queues and event ingestion
* File- and API-based ingestion patterns

### Processing

* Batch and stream processing engines
* Comparing Spark and Flink from a pipeline perspective

### Orchestration

* Scheduling vs event-driven workflows
* Tool comparisons and design trade-offs

### Storage

* Data lake and warehouse design
* File formats and partitioning strategies

### Streaming

* Event-time processing
* Late data and state management

---

## 🧪 Projects

This repository also includes **end-to-end projects** that combine multiple layers of the pipeline.

Examples:

* IoT streaming pipeline
* Ecommerce batch analytics pipeline
* Real-time analytics pipeline

Each project focuses on architecture, trade-offs, and operational considerations.

---

## 🎯 Purpose

* Build a clear mental model of data engineering systems
* Compare tools at the **conceptual level**, not just usage
* Keep long-term, structured study notes 
* Serve as a reference for future projects and interviews

---

## ⚠️ Notes

* This is a **living repository** and will be updated continuously
* Code snippets and configurations are for learning purposes
* Secrets and credentials are **never** stored here

---

## 📚 References

Useful articles, documentation, and learning resources are collected under `99-resources/`.

```

