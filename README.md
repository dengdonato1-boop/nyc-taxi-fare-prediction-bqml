# nyc-taxi-fare-prediction-bqml
Predicting NYC taxi fares using BigQuery ML and SQL



# NYC Taxi Fare Prediction using BigQuery ML

### What I Built
I built a machine learning model directly inside Google Cloud BigQuery using SQL to predict New York City taxi fares. Instead of pulling data out into Python or Jupyter Notebooks, I handled the whole pipeline—from data cleaning to training—right inside the cloud database. 

I trained a Linear Regression model on a massive dataset of 100,000 real NYC taxi trips. I used modern features like Taxi Zone Location IDs (where the trip started and ended), passenger counts, and trip mileage. After training, I wrote an inference query to test the model with a custom trip, and it instantly calculated that a 4.5-mile ride from JFK airport should cost exactly $16.67. 

### What I Learned & Technologies Used
* **Google Cloud Platform & BigQuery ML:** Training machine learning models directly using SQL queries.
* **Data Engineering & Cleaning:** Filtering out bad data (like trips with 0 miles) and managing schema constraints (like casting decimal types to match the database requirements).
* **Machine Learning Inference:** Running live predictions using `ML.PREDICT`.

---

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
