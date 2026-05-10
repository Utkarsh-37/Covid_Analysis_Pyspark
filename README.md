# COVID-19 Data Analysis using PySpark

This repository contains a big data analytics project that uses **PySpark** to process, clean, and analyze various COVID-19 datasets. The project demonstrates how to handle large datasets, perform data transformations, clean missing or inconsistent values, and extract meaningful insights such as mortality rates, daily trends, and regional summaries.

## 🚀 Technologies Used
* **Python 3.x**
* **PySpark**: For distributed data processing and analysis.
* **Pandas**: For tabular data manipulation and transitioning to visualizations.
* **Matplotlib**: For generating data visualizations.
* **Jupyter Notebook**: As the interactive development environment.

## 📁 Project Structure
The repository is structured as follows to ensure the code correctly locates the data files:

```text
covid_analysis_pyspark/
│
├── pyspark/
│   ├── code/
│   │   ├── covid_analysis.ipynb       # Main Jupyter Notebook with PySpark code
│   │   └── output/                    # Generated analysis reports (CSVs)
│   │
│   └── data/                          # Raw COVID-19 CSV datasets
│       ├── country_wise_latest.csv
│       ├── covid_19_clean_complete.csv
│       ├── day_wise.csv
│       ├── full_grouped.csv
│       ├── usa_county_wise.csv
│       └── worldometer_data.csv

## 🛠️ Prerequisites & Installation

To run this project locally, you only need Python installed on your system. 

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/utkarsh-37/covid_analysis_pyspark.git](https://github.com/utkarsh-37/covid_analysis_pyspark.git)
   cd covid_analysis_pyspark
   ```

2. **Install the required Python packages:**
   Open your terminal or command prompt and run:
   ```bash
   pip install jupyter pyarrow pyspark pandas matplotlib
   ```

## 💻 How to Run

1. **Navigate to the `code` directory inside the project folder:**
   ```bash
   cd pyspark/code
   ```

2. **Start the Jupyter Notebook server:**
   ```bash
   jupyter notebook
   ```

3. Open `covid_analysis.ipynb` in your browser.
4. Run the notebook cells sequentially. *(Note: The notebook uses relative paths like `../data/filename.csv` to load data, so it must be run from within the `code` folder).*

## 📊 Analysis Tasks Performed

The notebook is broken down into modular tasks:

### Module 1: Data Loading & Schema Handling
* Initializing the `SparkSession`.
* Loading multiple CSV files into PySpark DataFrames.
* Inferring schemas and validating row counts.

### Module 2: Data Cleaning Tasks
* **Handling Missing Values:** Identifying and filling `null` values in columns like `Province/State`.
* **Standardizing Data:** Correcting inconsistent country names (e.g., standardizing "US" and "USA", "Korea, South" and "S. Korea").
* **Removing Duplicates:** Finding and dropping duplicate daily records for specific regions.

### Module 3: Aggregation & Insights
* **Top 10 Countries by Confirmed Cases:** Aggregating total cases and visualizing with Matplotlib.
* **Top 10 Countries by Death Rate:** Calculating mortality percentages and plotting the highest risk areas.
* **WHO Region-wise Summary:** Grouping data by World Health Organization regions to compare total confirmed, recovered, and deceased cases.

### Module 4: Exporting Data
At the end of the pipeline, the refined and aggregated Spark DataFrames are converted to Pandas and exported to the `output/` directory as ready-to-use CSV files:
* `top_countries.csv`
* `region_summary.csv`
* `daily_trends.csv`
* `mortality_report.csv`
* `recovery_report.csv`

## 🤝 Contributing
Feel free to fork this repository, submit pull requests, or open issues if you find any bugs or have suggestions for new analysis metrics!
