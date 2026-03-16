# Exploratory Data Analysis (EDA) on Car Dataset 🚗

## Project Overview

This project performs **Exploratory Data Analysis (EDA)** on a car dataset to understand the structure, distribution, and relationships between different features such as price, horsepower, fuel efficiency, and engine specifications.

The goal of this analysis is to **clean the data, identify patterns, detect outliers, and prepare the dataset for further analysis or machine learning models**.

---

## Dataset Features

The dataset contains the following important features:

* **Brand** – Manufacturer of the car
* **Model** – Model name of the car
* **Year** – Manufacturing year
* **Horsepower** – Power of the engine
* **Engine Cylinders** – Number of cylinders in the engine
* **Highway MPG** – Fuel efficiency on highways
* **City MPG** – Fuel efficiency in city driving
* **Price (MSRP)** – Manufacturer suggested retail price

---

## Steps Performed in EDA

### 1. Data Understanding

* Checked dataset shape and structure
* Examined data types of all columns
* Identified numeric and categorical features

### 2. Data Cleaning

* Dropped irrelevant columns
* Renamed columns for better readability
* Checked and removed duplicate rows
* Handled missing values

### 3. Outlier Detection and Removal

* Used **boxplots** to visualize outliers
* Applied **IQR (Interquartile Range) method**
* Removed extreme values beyond the threshold

### 4. Data Visualization

* Histograms for distribution of numeric features
* Subplots to visualize multiple variables together
* Boxplots to detect outliers

### 5. Correlation Analysis

* Calculated correlation matrix
* Analyzed relationships between numerical variables
* Observed relationships between:

  * Horsepower and Price
  * City MPG and Highway MPG
  * Engine Cylinders and Fuel Efficiency

---

## Tools and Libraries Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## Key Insights

* Cars with **higher horsepower generally have higher prices**.
* **City MPG and Highway MPG are strongly positively correlated**.
* Vehicles with **more engine cylinders tend to have lower fuel efficiency**.

---

## Project Structure

```
EDA-Car-Dataset/
│
├── eda practice.ipynb
├── cleaned_car_data.csv
├── README.md
```

---

## Conclusion

This project demonstrates the **complete workflow of Exploratory Data Analysis**, including data cleaning, visualization, outlier detection, and correlation analysis. The cleaned dataset can now be used for **machine learning or predictive modeling tasks**.

---

## Author

Shafaque Iqbal


