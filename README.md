# nyc-taxi-fare-prediction-bqml
Predicting NYC taxi fares using BigQuery ML and SQL



# NYC Taxi Fare Prediction using BigQuery ML

### What I Built
I built a machine learning model directly inside Google Cloud BigQuery using SQL to predict New York City taxi fares. Instead of pulling data out into Python or Jupyter Notebooks, I handled the whole pipeline from data cleaning to training right inside the cloud database. 

I trained a Linear Regression model on a massive dataset of 100,000 real NYC taxi trips. I used modern features like Taxi Zone Location IDs (where the trip started and ended), passenger counts, and trip mileage. After training, I wrote an inference query to test the model with a custom trip, and it instantly calculated that a 4.5-mile ride from JFK airport should cost exactly $16.67. 

### What I Learned & Technologies Used
* **Google Cloud Platform & BigQuery ML:** Training machine learning models directly using SQL queries.
* **Data Engineering & Cleaning:** Filtering out bad data (like trips with 0 miles) and managing schema constraints (like casting decimal types to match the database requirements).
* **Machine Learning Inference:** Running live predictions using `ML.PREDICT`.

---


🛡️ Why This Project Matters in ML & Cybersecurity
In-Database Machine Learning Optimization

Traditional ML pipelines waste time and resources extracting massive datasets from databases into external Python environments.

By utilizing BigQuery ML (BQML), you executed the entire pipeline where the data lives, eliminating latency and maximizing cloud computing efficiency.

Data Governance & Feature Engineering Constraints

Resolving the data type mismatch (converting a FLOAT64 decimal into a strict NUMERIC format) is a core component of Data Quality Control.

In enterprise data systems, ensuring strict data type validation prevents corrupted inputs from breaking downstream production pipelines.

Data Minimization & Exposure Mitigation

Using explicit SQL queries (WHERE total_amount IS NOT NULL) isolates and processes only the required data parameters.

In security auditing, this implements the principle of Data Minimization, ensuring unnecessary transactional data isn't exposed or logged, limiting data leak vulnerabilities.

Applying SIEM log Aggregation Concepts

Combining and filtering massive datasets using structural commands mirrors how Security Information and Event Management (SIEM) platforms function.

Security Engineers utilize these exact structured queries to aggregate multi-year firewall logs, authentication attempts, and network events across platforms for threat-hunting.

Behavioral Baseline Analytics (UEBA)

Linear Regression calculates a clear "normal baseline" based on historical input variables.

In cybersecurity, User and Entity Behavior Analytics (UEBA) uses this exact logic to flag system anomalies:

In this project: A sudden $300 transaction spike deviates from the calculated baseline of $16.67.

In Security: An employee downloading a sudden 132 GB burst of data deviates from their established baseline of 4.5 MB, automatically triggering an incident response alert.

### The SQL Code I Used

#### 1. Training the Model
```sql
CREATE OR REPLACE MODEL `bqml_tutorial.taxi_fare_model`
OPTIONS
  (model_type='linear_reg',
   input_label_cols=['total_amount']) AS
SELECT
  passenger_count,
  trip_distance,
  rate_code,
  pickup_location_id,   
  dropoff_location_id,  
  total_amount          
FROM
  `bigquery-public-data.new_york_taxi_trips.tlc_yellow_trips_2016`
WHERE
  total_amount IS NOT NULL
  AND trip_distance > 0
LIMIT 100000;
