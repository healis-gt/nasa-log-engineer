
# NASA Log Analysis

## Overview
This project analyzes NASA HTTP web server logs to extract insights about traffic patterns, user behavior, and system performance.  
The architecture combines **NiFi, Kafka, Spark Structured Streaming, Cassandra, and Dash** to build a near real-time log analysis pipeline.

## Architecture & Data Flow
- **NiFi**: Ingest and route log data
- **Kafka**: Message streaming
- **Spark Structured Streaming**: Real-time data processing
- **Cassandra**: Storage
- **Dash/Plotly**: Visualization

## Tech Stack
- Docker & Docker Compose  
- Python (Pandas, Matplotlib, Seaborn)  
- Apache NiFi  
- Apache Kafka  
- Apache Spark  
- Cassandra  
- Plotly, Dash  
- Jupyter Notebook  

## Repository Structure
```
NASA_LOG_ANALYSIS/
├── data/ # Raw or sample log data
├── Docker compose/ # Docker configuration
├── Nifi/ # NiFi templates (e.g., Nasa_template.xml)
├── actual_log.txt # Sample log file
├── log_listener.ipynb # Notebook for log streaming
├── log_preprocessing.ipynb # Notebook for data cleaning & preprocessing
├── log_visualizer.ipynb # Visualization & dashboard
├── model.ipynb # Predictive modeling (ARIMA, XGBoost, etc.)
├── presentation.ipynb # Final report / presentation
├── requirements.txt # Python dependencies
└── README.md
```

## Workflow / Steps
1. **Data ingestion** using NiFi → Kafka  
2. **Preprocessing** with Jupyter Notebook (`log_preprocessing.ipynb`)  
3. **Streaming analysis** with Spark  
4. **Storage** in Cassandra  
5. **Visualization** using Dash/Plotly (`log_visualizer.ipynb`)  
6. **Modeling** (ARIMA, XGBoost) for trend prediction  

## Results & Insights
- Identified daily/weekly usage patterns and peak access times  
- Analyzed distribution of HTTP status codes (200, 404, 501, etc.)  
- Found top requested resources (HTML, GIF, JPEG)  
- Built interactive dashboards for monitoring  

## Run notebooks in order:
- log_preprocessing.ipynb

- log_listener.ipynb

- log_visualizer.ipynb

- model.ipynb (optional, for forecasting)

