# US Accidents Large-Scale Data Processing with PySpark

**Course:** Skill Lab III – Final Assessment  
**USN:** `4SF25CI185`  
**Notebook:** `4SF25CI185_us_accidents_pyspark.ipynb`

## Project Overview
This project processes and analyzes the **US Accidents (2016–2023)** dataset using **PySpark** in Docker and exports the cleaned dataset to **Parquet** format.

## Dataset Information
- **File:** `US_Accidents_March23.csv`
- **Size:** ~2.85 GB (46 columns)
- **Git Note:** Raw CSV (`data/`) and Parquet output (`output_parquet/`) are excluded via `.gitignore`.

## Environment
- **Engine:** Apache Spark 4.3.0 (PySpark)
- **Container:** Docker (`quay.io/jupyter/pyspark-notebook`)
- **Tools:** JupyterLab, VS Code, Git/GitHub

## Tasks Completed (Tasks 1–12)
1. **Setup & SparkSession:** Configured Spark (`spark.driver.memory = 4g`) and verified CSV file size (`2.85 GB`).
2. **Initial Read & Exploration:** Read the CSV with `header=True`, checked columns, schema, and sample rows.
3. **Corrupt Record Check:** Re-read using `mode="PERMISSIVE"` and `columnNameOfCorruptRecord="_corrupt_record"` to identify malformed records.
4. **Manual Schema Enforcement:** Applied an explicit 46-column `StructType` schema with accurate data types instead of `inferSchema`.
5. **Data Quality Checks:** Audited null counts across all columns, duplicate `ID`s, invalid ranges (distance, severity, humidity, temperature), and summary statistics.
6. **Transformations:**
   - Dropped unnecessary/high-null columns (`End_Lat`, `End_Lng`, `Description`, `Country`, etc.).
   - Renamed columns to remove special characters (`Distance_mi`, `Temperature_F`, `Humidity_pct`, `Visibility_mi`).
   - Cast `Start_Time` and `End_Time` to timestamps and calculated `Duration_Mins`.
   - Extracted `Year`, `Month`, `Day`, and `Hour`.
   - Standardized strings (`upper`, `lower`, `trim`, `substring` for 5-digit `Zip_5`).
   - Categorized `Severity` into `Severity_Level` (`when`/`otherwise`) and added `Data_Source` (`lit`).
   - Filtered invalid records and ran `alias`, `groupBy` aggregations, `orderBy`, and a `Window` function (`dense_rank`) for top 3 cities per state.
7. **Null Handling:** Dropped rows missing critical keys (`ID`, `State`, timestamps) and filled non-critical text columns with `"Unknown"` and numeric weather columns with dataset averages.
8. **Duplicate Removal:** Deduplicated records on `ID` using `dropDuplicates(["ID"])` and verified before/after counts.
9. **Final Validation:** Verified final row count, column count, schema, sample rows, and post-cleaning summary statistics.
10. **Parquet Export & Verification:** Wrote the cleaned DataFrame to `output_parquet/us_accidents_clean` (`mode("overwrite")`), verified `_SUCCESS` and `part-*.parquet` files, and read it back to confirm schema and row-count parity.

## Parquet Output Verification
![Parquet Output](parquet_output.png)
