# **📖 Technical Glossary**
This page defines the core engineering principles and terminology applied throughout the EPL-DATA-PIPELINE.

# **🏗️ Architectural Concepts**
## Medallion Architecture
A data design pattern used to logically organize data in a lakehouse.

Bronze (Raw): The landing zone for raw API responses.

Silver (Processed): Data that has been cleaned, filtered, and augmented.

Gold (Curated): Aggregated data ready for business logic and BI tools.

# Idempotency
The property of a process where running it multiple times has the same effect as running it once. In this pipeline, our upload_to_s3.py is idempotent because it overwrites the daily file rather than creating infinite duplicates, preventing data bloat.

# Schema Evolution
The ability of a data system to adapt when the underlying data structure changes. By using JSON for our raw layer, our pipeline can "evolve"—if the API adds a new stat (like 'Expected Goals'), our fetcher still works, and we only need to update the transformer to include the new field.

# ETL (Extract, Transform, Load)
The traditional data integration process.

Extract: fetcher.py pulls data from the REST API.

Transform: transformer.py cleans and maps the JSON to CSV.

Load: upload_to_s3.py persists the data to the cloud.

# **📡 Networking & Ingestion****
## REST API (Representational State Transfer)
An architectural style for providing interoperability between computer systems. We use the Football-Data.org REST API to ensure structured, reliable data delivery compared to fragile web scraping.

## Rate Limiting
A strategy for limiting network traffic. Our pipeline handles rate limiting by including time.sleep() intervals and efficient request headers to stay within the API's free-tier threshold.

## TLS Handshake & 403 Forbidden
The initial connection security check. Our project documented the pivot from scraping to API after encountering 403 Forbidden errors, which occur when a server's WAF (Web Application Firewall) identifies a script as a bot.

# **☁️ Cloud & DevOps**
## Boto3
The official Amazon Web Services (AWS) SDK for Python. It allows our scripts to communicate directly with AWS services like S3 and SNS using Python objects.

## Environment Variables (.env)
Variables defined outside of the application code. We use .env files to prevent Credential Leakage, ensuring that secret API keys and AWS tokens are never exposed on GitHub.

## CRON Job
A time-based job scheduler. In this project, GitHub Actions uses a CRON expression (0 0 * * *) to trigger the pipeline automatically every night at midnight.

## Containerization (Docker)
The process of packaging an application and its dependencies into a "Container." This ensures the pipeline runs identically on a developer’s laptop, a GitHub runner, or an AWS EC2 instance.
