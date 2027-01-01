Programme Data Ingestion and Validation Pipeline
Abstract 
Large-scale programmes collect data from different schools, departments and locations to monitor their 
progress and performance. This project is inspired by the Programme Data Ingestion and Validation 
Pipeline challenge associated with Room to Read India, which highlights the challenges of managing data 
in different formats. Data such as attendance records, assessment results and library usage may contain 
inconsistent column names, different date formats, missing values, duplicates and incorrect references, 
making manual data cleaning time-consuming. Traditional rule-based systems may also fail to identify 
unfamiliar column names and unusual data patterns. To overcome these challenges, this project proposes 
an AI/ML-based Programme Data Ingestion and Validation Pipeline that automates data uploading, 
understanding, validation and processing. It uses rule-based validation, semantic-based column mapping, 
anomaly detection, and similarity duplicate detection to identify data quality issues. The system 
standardizes incoming data, prevents duplicate processing, maintains data-change records and generates 
programme indicators. A web-based dashboard allows users to upload files, review validation results and 
monitor programme performance. The main objective is to reduce manual efforts, improve data accuracy 
and make programme reporting faster and more reliable. 
Keywords: Programme Data Management, Data Ingestion, Data Validation, Artificial Intelligence (AI), 
Machine Learning (ML), Semantic Column Mapping, Anomaly Detection, Duplicate Detection. 
## Development Workflow

Team members work on separate branches and submit Pull Requests for review before merging changes into the main branch.

## Running with Docker

### Prerequisites
- Docker Desktop installed and running.

### Start the application

Run this command from the project root:


docker compose up --build


### Access the application
- Frontend: http://localhost:5173
- Backend: http://localhost:8080
- PostgreSQL: localhost:5432

### Stop the application


docker compose down

