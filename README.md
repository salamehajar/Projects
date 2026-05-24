# Projects — Hajar Salame

This repository collects selected academic and personal projects in **data engineering**, **machine learning**, **NLP**, and **big data**. Each project is self-contained in its own folder, with dedicated documentation, source code, and reproducible workflows.

---

## Repository Structure

| Project | Description | Key Technologies |
|---------|-------------|------------------|
| [`nlp_spam/`](./nlp_spam/) | End-to-end NLP pipeline for SMS and email spam classification, with cross-domain evaluation and modular ML components | Python, scikit-learn, NLTK |
| [`Learning_path_analysis/`](./Learning_path_analysis/) | Analysis of student learning paths using graph-based modeling and predictive methods; research collaboration with Lab-STICC | Python, Streamlit, NetworkX, pandas |
| [`Architecture_Big-Data_meteo/`](./Architecture_Big-Data_meteo/) | Lambda architecture for real-time and batch processing of weather data (ingestion, streaming, storage, visualization) | Kafka, Spark, Cassandra, Grafana, Docker |
| [`air_quality_data_science_pipeline/`](./air_quality_data_science_pipeline/) | Machine learning pipeline to predict PM2.5 air quality from time-series and geospatial features across African cities | Python, MLflow, scikit-learn |
| [`Project_H&M_recommendations/`](./Project_H&M_recommendations/) | Hybrid recommendation system (ALS + LightGBM) for personalized product ranking on large-scale retail transaction data | Python, ALS, LightGBM, Kaggle |
| [`French_elections_supervised_ML/`](./French_elections_supervised_ML/) | Supervised learning workflow on a structured musical dataset: data preparation, feature engineering, and model training | Python, pandas, scikit-learn |

---

## Project Highlights

### NLP Spam Classification — `nlp_spam/`
Modular pipeline covering preprocessing, feature engineering, model training, and evaluation for spam detection across SMS and email domains. Includes domain-specific and cross-domain experiments, unit tests, and reproducible CLI scripts.

### Learning Path Analysis — `Learning_path_analysis/`
Study of student learning behaviors from educational activity logs. Combines graph visualization, predictive analysis, and interactive Streamlit applications to support teaching insights and research publication.

### Big Data Weather Architecture — `Architecture_Big-Data_meteo/`
Implementation of a Lambda architecture for meteorological data: API ingestion via Kafka, real-time processing with Spark Structured Streaming, batch aggregations, Cassandra storage, and Grafana dashboards.

### Air Quality ML Pipeline — `air_quality_data_science_pipeline/`
End-to-end data science pipeline for PM2.5 concentration prediction using pollutant measurements, aerosol indicators, and spatiotemporal features. Includes experiment tracking and model evaluation workflows.

### H&M Recommendation System — `Project_H&M_recommendations/`
Two-stage hybrid recommender combining collaborative filtering (ALS) for candidate retrieval and gradient boosting (LightGBM) for personalized ranking, designed to handle large-scale transactional data under memory constraints.

### Supervised ML — `French_elections_supervised_ML/`
Structured supervised learning project covering exploratory analysis, missing-value handling, feature engineering, and multi-stage model development on a high-dimensional musical dataset.

---

## Getting Started

Each project folder contains its own `README.md` with setup instructions, dependencies, and usage details. Navigate to the relevant directory and follow the project-specific documentation to run the code locally.

---

## Author

**Hajar Salame**  
Data & AI Engineer — IMT Atlantique  
[LinkedIn](https://www.linkedin.com/in/hajar-salame/)
