# PySpark Music Listening Data Analysis

## Overview
This repository contains a data analysis project using PySpark to analyze music listening patterns from a Last.fm-style dataset. The project demonstrates distributed data processing techniques for analyzing user listening habits, artist popularity, and genre preferences.

## Project Description
This project is based on a guided exercise from the Coursera course [Data Analysis Using PySpark](https://www.coursera.org/projects/data-analysis-using-pyspark). It showcases the power of Apache Spark for big data analytics by processing millions of music listening records to extract meaningful insights.

## Dataset
The analysis uses two CSV files:
- **listenings.csv**: Contains ~13.8 million records of user listening history with fields:
  - user_id
  - track
  - artist
  - album
  
- **genre.csv**: Contains artist genre classifications with fields:
  - artist
  - genre

## Technologies Used
- **Apache Spark 3.x** - Distributed computing framework
- **PySpark** - Python API for Spark
- **Google Colab** - Cloud-based Jupyter notebook environment
- **Python 3.x**
- **Matplotlib** - Data visualization

## Setup Instructions

### Prerequisites
- Java 11 (OpenJDK)
- Python 3.x
- Google Colab (or local Jupyter notebook environment)

### Installation
The notebook includes setup cells to install required dependencies:
```bash
!apt-get update -y
!apt-get install -y openjdk-11-jdk
```

### Running the Notebook
1. Mount your Google Drive containing the dataset
2. Execute cells sequentially to:
   - Install Java and dependencies
   - Initialize Spark session
   - Load and clean data
   - Run analysis queries
   - Generate visualizations

## Analysis Performed

### Data Processing
- **Data Loading**: Reading CSV files into Spark DataFrames
- **Data Cleaning**: Removing null values and unnecessary columns
- **Data Joins**: Inner join between listening history and genre data

### Queries Executed
1. **Basic Queries**:
   - Select specific columns (artist, track)
   - Filter listeners of specific artists (e.g., Rihanna)

2. **Aggregation Queries**:
   - Top 10 users who are fans of specific artists
   - Top 10 most popular tracks overall
   - Top 10 famous tracks by specific artists
   - Top 10 most popular albums
   - Genre distribution analysis

3. **Advanced Analytics**:
   - Identify each user's favorite genre
   - Count artists by genre (pop, rock, metal, hip-hop)
   - Genre popularity visualization

## Key Insights
- The dataset contains 13,758,905 listening records
- Rock is the most popular genre with 9,066 artists
- Top artists include Justin Bieber, Arctic Monkeys, and Rihanna
- Most listened tracks include "Sorry" by Justin Bieber and "Do I Wanna Know?" by Arctic Monkeys

## Visualizations
The project includes bar chart visualizations showing:
- Distribution of artists across major genres (rock, pop, hip-hop, metal)
- Genre popularity comparisons

## Skills Demonstrated
- Distributed data processing with PySpark
- Data cleaning and transformation
- Complex aggregations and grouping operations
- Window functions and struct operations
- Data visualization with Matplotlib
- Working with large-scale datasets (13M+ records)

## Project Structure
```
.
├── PySpark_Exercise.ipynb    # Main Jupyter notebook
├── README.md                  # This file
└── dataset/
    ├── listenings.csv        # User listening history
    └── genre.csv             # Artist genre mappings
```

## Acknowledgments
This project is based on the Coursera guided project: [Data Analysis Using PySpark](https://www.coursera.org/projects/data-analysis-using-pyspark)

## License
This project is for educational purposes.
