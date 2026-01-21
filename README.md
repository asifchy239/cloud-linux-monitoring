# Cloud-Based Linux Monitoring System (AWS EC2 + Python)

## Project Overview
This project demonstrates an automated Linux server monitoring system deployed on AWS EC2. It collects CPU, memory, and disk usage data using Python, logs it, and uploads logs to AWS S3.

## Features
- Python script for monitoring system metrics
- Automated execution using cron every 5 minutes
- Logs uploaded to AWS S3 for cloud storage
- Secure AWS setup with IAM and Security Groups

## Requirements
- Python 3.x
- psutil library
- AWS account with S3 bucket

## How to Run
1. Clone this repository
2. Install requirements:
```bash
pip install -r requirements.txt
