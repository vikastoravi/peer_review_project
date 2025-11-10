# Peer Review Project

## Overview
- API for predictions
- Unit tests for API, model, logging
- Data ingestion scripts
- EDA visualizations
- Dockerized project

## Instructions
1. Install requirements:
   ```
   pip install -r requirements.txt
   ```
2. Run API:
   ```
   python src/api.py
   ```
3. Run tests:
   ```
   pytest
   ```
4. Build Docker image:
   ```
   docker build -t peer_review_project .
   docker run -p 5000:5000 peer_review_project
   ```
