# Data Science Midterm Assignment - Data Preprocessing & EDA

This repository contains a comprehensive data cleaning and Exploratory Data Analysis (EDA) project applied to an e-commerce dataset. It demonstrates fundamental data preprocessing skills, preparing raw data for deeper business analytics.

## 📁 Repository Structure

* `e_ticaret_veri_seti.csv`: The raw e-commerce dataset used for the analysis.
* `Veri_Bilimi_Ara_Ödevi_Mustafa_Can_seyhan.ipynb`: The Jupyter Notebook containing all the Python code, visualizations, and explanatory comments.

## ⚙️ Project Workflow & Key Steps

1. **Data Exploration:** Understanding the dataset structure using `.info()`, `.describe()`, and shape attributes.
2. **Missing Value Imputation:**
   * Handling numerical missing values using the **median** approach.
   * Handling categorical missing values using the **mode** approach.
3. **Feature Engineering:** Converting date strings to `datetime` objects and extracting new features (Year, Month, Day, Day of Week).
4. **Data Standardization & Cleaning:**
   * Removing duplicate records.
   * Standardizing text columns (e.g., resolving case and character inconsistencies in city and category columns via mapping).
   * Filtering out logically incorrect records (e.g., negative prices, delivery days < 0, or customer ratings > 5).
5. **Outlier Detection:** Identifying anomalies in numerical columns utilizing the **Interquartile Range (IQR)** method.
6. **Exploratory Data Analysis (EDA):** Visualizing data distributions and categorical frequencies using Histograms, Boxplots, and Countplots.

## 🛠️ Technologies & Libraries Used

* **Python 3**
* **Pandas** (Data manipulation and analysis)
* **NumPy** (Numerical computing)
* **Matplotlib & Seaborn** (Data visualization)

## 🚀 How to View & Run
* **View Online:** Since GitHub natively renders Jupyter Notebooks, you can simply click on the `.ipynb` file above to view the code, graphical outputs, and analytical comments directly in your browser.
* **Run in Google Colab:** You can also open the `.ipynb` file directly in Google Colab, include the dataset (`e_ticaret_veri_seti.csv`) into the Colab environment, and execute or modify the code interactively.
