# SupportPulse AI

SupportPulse AI is a Big Data analytics platform designed to analyse customer support activity in SaaS environments.

The project collects support ticket data, processes and transforms it, stores it in a relational database and generates operational metrics and visualisations.

The objective is to build a complete data pipeline while applying concepts related to infrastructure, databases, distributed processing, security, monitoring, visualisation and cloud computing.

## Project objectives

* Build an ETL pipeline using Python and Pandas.
* Store structured data in MySQL.
* Analyse customer support activity using SQL.
* Generate operational KPIs and visualisations.
* Containerise the infrastructure with Docker.
* Introduce distributed processing with Apache Spark.
* Deploy services using Microsoft Azure.
* Add monitoring and security mechanisms.
* Explore AI-based ticket classification.

## Initial architecture

```text
CSV / Data Sources
        |
        v
Python ETL
        |
        v
MySQL
        |
        v
SQL Analysis
        |
        v
Jupyter / Visualisations
```

## Future architecture

```text
Data Sources
     |
     v
ETL / Data Ingestion
     |
     v
Database
     |
     v
Apache Spark
     |
     v
Analytics / Machine Learning
     |
     +------> REST API
     |
     +------> Dashboard
     |
     v
Microsoft Azure
```

## Technologies

* Python
* Pandas
* MySQL
* SQL
* Jupyter Notebook
* Docker
* Docker Compose
* Apache Spark
* Microsoft Azure
* Git / GitHub

## Project status

Version 0.1 — Project structure and data model definition.
