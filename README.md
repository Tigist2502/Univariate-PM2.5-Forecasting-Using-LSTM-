## 🧪 Methodology

### Research Design
This study addresses the gap in air quality forecasting in understudied urban areas using low-cost sensor data from Nairobi, Kenya. The objective is to develop a predictive model for PM2.5 concentration to support public health and environmental decision-making.

### Dataset
The dataset was obtained from the OpenAfrica platform and consists of one year of air quality measurements collected from low-cost sensors in Nairobi. Multiple sensor types were available (PMS5003, DHT22, SDS011), but PM2.5 readings from the PMS5003 sensor were selected due to data completeness and reliability.

### Data Preprocessing
The following preprocessing steps were applied:
- Merging multiple CSV files into a single dataset
- Filtering PM2.5 values only
- Converting timestamps to datetime format and setting as index
- Handling missing values using forward fill
- Detecting and removing outliers using the IQR method
- Resampling data into hourly averages to reduce noise
- Normalizing data using Min-Max scaling
- Chronological train-test split (80/20)

### Models Implemented
Three forecasting models were compared:
- Linear Regression (LR)
- Autoregressive (AR) model
- Long Short-Term Memory (LSTM) neural network

### Tools and Libraries
Python was used for implementation with the following libraries:
- Pandas, NumPy (data processing)
- Matplotlib, Seaborn, Plotly (visualization)
- Scikit-learn (preprocessing and evaluation)
- Statsmodels (AR model)
- TensorFlow / Keras (LSTM model)

### Evaluation Metrics
Model performance was evaluated using:
- Mean Squared Error (MSE)
- Mean Absolute Error (MAE)
- Coefficient of Determination (R²)

### Key Finding
The LSTM model achieved the best performance compared to AR and Linear Regression, demonstrating its ability to capture temporal dependencies in PM2.5 data.
