# Web Scraping of Books Using Python

## Project Overview

This project focuses on collecting publicly available book information from the **Books to Scrape** website using Python and BeautifulSoup.

The scraper navigates through multiple pages, extracts relevant book details, performs basic data cleaning, and saves the final data as a structured CSV dataset.

## Website

**Books to Scrape**
[https://books.toscrape.com/](https://books.toscrape.com/)

## Objectives

* Scrape book information from multiple web pages.
* Extract relevant product details.
* Store the collected data in a Pandas DataFrame.
* Clean and preprocess the scraped data.
* Check for missing and duplicate values.
* Export the final dataset as a CSV file.

## Data Collected

| Column         | Description             |
| -------------- | ----------------------- |
| `Title`        | Name of the book        |
| `Price`        | Price of the book       |
| `Rating`       | Book rating from 1 to 5 |
| `Availability` | Availability status     |
| `Product_URL`  | Product page URL        |

## Technologies Used

* Python
* Requests
* BeautifulSoup
* Pandas
* Google Colab

## Project Workflow

```text
Website
   ↓
HTTP Request
   ↓
Multiple Pages
   ↓
HTML Parsing
   ↓
Data Extraction
   ↓
Pandas DataFrame
   ↓
Data Cleaning
   ↓
Data Validation
   ↓
CSV Dataset
```

## Dataset

The scraper collects data from **50 pages**, producing approximately **1,000 book records**.

The final dataset contains the following fields:

```text
Title
Price
Rating
Availability
Product_URL
```

Output file:

```text
books_dataset.csv
```

## Data Cleaning

The following preprocessing steps are performed:

* Remove unwanted characters from price values.
* Convert prices into numerical format.
* Convert ratings from text to numerical values.
* Clean availability information.
* Check for missing values.
* Check for duplicate records.

### Price Cleaning

```python
df["Price"] = (
    df["Price"]
    .str.replace(r"[^0-9.]", "", regex=True)
    .astype(float)
)
```

### Rating Conversion

```python
rating_map = {
    "One": 1,
    "Two": 2,
    "Three": 3,
    "Four": 4,
    "Five": 5
}

df["Rating"] = df["Rating"].map(rating_map)
```

## How to Run

### 1. Open Google Colab

Upload the notebook:

```text
CodeAlpha_Web_Scraping.ipynb
```

### 2. Install Required Libraries

```python
!pip install requests beautifulsoup4 pandas
```

### 3. Run the Notebook

Run the cells sequentially. The notebook will:

1. Connect to the website.
2. Scrape multiple pages.
3. Extract book information.
4. Create a DataFrame.
5. Clean the collected data.
6. Validate the dataset.
7. Export the final CSV file.

## Project Structure

```text
CodeAlpha_WebScraping/
│
├── CodeAlpha_Web_Scraping.ipynb
├── books_dataset.csv
└── README.md
```

## Key Skills

* Web Scraping
* Python Programming
* HTML Parsing
* BeautifulSoup
* Requests
* Pandas
* Data Cleaning
* Data Collection
* Dataset Creation
