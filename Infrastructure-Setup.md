# 📦 Amazon S3
* Bucket Name: epl-data-lake-jacob

> Folder Structure:

* raw/: Historical JSON snapshots.

* curated/: Cleaned CSVs for analytics.

# 🔔 Amazon SNS (Alerting)
We implemented a Standard SNS Topic named EPL_Pipeline_Alerts.

* Trigger: Successful upload_to_s3.py execution.

* Protocol: Email (JSON-to-Human summarized format).

# 🔑 Security (The .env Pattern)
To maintain the integrity of the AWS Academy Learner Lab, we use a local sync_lab.ps1 script to refresh session tokens without hardcoding credentials into the OS environment.