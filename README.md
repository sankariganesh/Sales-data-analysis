# Sales Data Analysis

## Project Description
A data analysis project developed using Python and Pandas as part of the Python Developer Internship at Elevate Labs.
It analyzes sales data from a CSV file to find basic insights and presents them with charts.

## Features
* Loads sales data from a CSV file
* Explores the data (shape, info, summary statistics)
* Cleans the data (duplicates, NaN values, date parsing)
* Calculates revenue by product, region and month
* Filters rows using conditions
* Creates bar, line and pie charts
* Prints key insights (top product, top region, best month)

## Technologies Used
* Python 3
* Pandas
* Matplotlib
* Jupyter Notebook / Google Colab

## Concepts Used
* DataFrame
* groupby() and sum()
* Filtering rows
* loc[] and iloc[]
* Handling missing values (NaN)
* Data Visualization

## How to Run
1. Clone this repository.
2. Install the required libraries:

```
pip install pandas matplotlib jupyter
```

3. Open the notebook:

```
jupyter notebook sales_analysis.ipynb
```

4. Run all the cells. The charts will be saved in the `charts/` folder.

You can also upload `sales_analysis.ipynb` to Google Colab and run it there.

## Project Structure
```
Sales-Data-Analysis/
├── sales_analysis.ipynb
├── sales_data.csv
├── charts/
│   ├── revenue_by_product.png
│   ├── revenue_by_region.png
│   ├── monthly_revenue.png
│   └── units_by_product.png
└── README.md
```

## Internship
Python Developer Internship – Elevate Labs
