# **Data Engineering Lab 1**

## Project Overview
This repository contains a complete end-to-end pipeline for building an analytics database using MySQL and Docker. We:
1. Prepared the raw ad events dataset with a Python script (data_prep.py).
2. Configured and ran a MySQL server in Docker via docker-compose.yml and environment variables in .env.
3. Initialized the database schema and loaded data into staging, dimension, and fact tables using SQL scripts (01_schema.sql) and a Bash loader (02_load_data.sh):
* 01_schema.sql:
    * Defines the database and all tables:
        * dim_advertiser, dim_campaign, dim_user, dim_ad_slot, dim_targeting, fact_event
* 02_load_data.sh:
    * Disables strict zero‑date checks
    * Loads CSV files into staging tables
    * Populates dimension tables with INSERT IGNORE
    * Inserts into fact_event with correct was_clicked logic (CASE on ClickTimestamp)
4. Verified the loaded data with SQL queries, screenshots of which are stored in the Screenshots folder.

## Prerequisites
* Docker & Docker Compose (v2+)
* Python 3.8+
* pandas library for data_prep.py

## Setup & Usage
1. Launch MySQL with Docker: docker-compose up -d
2. Initialize the database (automatically run on first container start):
    * 01_schema.sql creates the tables
    * 02_load_data.sh loads data into staging, dimensions, and fact tables
3. Verify loaded data via queries in MySQL or DBeaver. See Screenshots/ for examples.
4. Stop & clean up: docker-compose down -v

## Screenshots
Browse the Screenshots folder to see:
* Connection to MySQL in DBeaver
* Row counts in each table
* Sample queries demonstrating correct data loads
