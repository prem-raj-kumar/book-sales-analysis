# Book Sales Data Analysis

This project involves a comprehensive exploratory data analysis (EDA) and preprocessing of a book sales dataset. The primary focus is on cleaning messy data and preparing features to analyze sales performance across different genres, authors, and time periods.

---

## Dataset Overview

The dataset contains various metrics related to book sales, ratings, and publishing details. Key columns include:

* **Identifiers:** `index`, `book_name`, `author`, `publisher`.
* **Attributes:** `language_code`, `genre`, `publishing_year`.
* **Ratings:** `author_rating`, `book_average_rating`, `book_ratings_count`.
* **Sales Metrics:** `gross_sales`, `publisher_revenue`, `sale_price`, `sales_rank`, `units_sold`.

---

## Data Cleaning Process

To ensure data quality and reliability for analysis, the following steps were taken:

1.  **Handling Missing Values:**
    * Removed records where `book_name` was null to maintain dataset integrity.
    * Imputed missing `language_code` values with the placeholder **'unknown'**.
2.  **Duplicate Check:**
    * Verified the dataset for duplicate entries (0 duplicates found).
3.  **Anomaly Removal:**
    * Identified and removed rows with invalid `publishing_year` values (negative years) to ensure chronological accuracy.
4.  **Final Dataset:** * The cleaned data consists of **1,041 records** and **15 columns**.

---

## Feature Engineering

To gain deeper insights, the following transformations were applied:

* **Era Classification:** Grouped books into specific "Eras" based on their `publishing_year`. This allows for a comparative analysis between classic literature and modern releases.

---

## Technologies Used

* **Language:** Python
* **Libraries:** * `pandas`: Data manipulation and cleaning.
    * `numpy`: Numerical operations.
* **Environment:** Jupyter Notebook (Anaconda)

---

## How to Use

1.  **Installation:** Ensure you have Python installed with the necessary libraries:
    ```bash
    pip install pandas numpy
    ```
2.  **Execution:** Open the `booksales_practice.ipynb` notebook in a Jupyter environment.
3.  **Workflow:** Run the cells sequentially to reproduce the cleaning and feature engineering steps.

---

**Project Status:** Preprocessing Complete / Analysis In-Progress# book-sales-analysis
