# Prerequisites
* Python 3.12+

* AWS CLI v2

* Docker Desktop

# Local Execution Flow
1. Sync Keys: Run ./sync_lab.ps1 to pull the latest Lab credentials.

2. Install Deps: pip install -r requirements.txt

3. Run Pipeline: python src/main.py (The master controller).

# Containerization
The Dockerfile uses a python:3.12-slim image to keep the footprint under 200MB, making it ideal for GitHub Actions runners.