📌 Project Overview

This project is completed as part of the CodeAlpha Data Analytics Internship.

The project uses Python, Requests, BeautifulSoup, and Pandas to scrape publicly available book information from the Books to Scrape website.

The scraper collects data from multiple pages, cleans the extracted information, and creates a structured CSV dataset.

🌐 Website Used

Books to Scrape:
https://books.toscrape.com/

🎯 Objectives
Scrape book information from a public website.
Extract data from multiple pages.
Create a structured dataset.
Clean the scraped data.
Check missing and duplicate values.
Export the final dataset as CSV.
📊 Data Collected
Column	Description
Title	Book title
Price	Book price
Rating	Rating from 1 to 5
Availability	Availability status
Product_URL	Product page URL
🛠️ Technologies Used
Python
Requests
BeautifulSoup
Pandas
Google Colab
🔄 Workflow
Website
   ↓
HTTP Request
   ↓
Multiple Pages
   ↓
BeautifulSoup
   ↓
Data Extraction
   ↓
Pandas DataFrame
   ↓
Data Cleaning
   ↓
CSV Dataset
📈 Dataset

The scraper collects data from 50 pages, resulting in approximately 1,000 book records.

The final dataset is:

books_dataset.csv
🧹 Data Cleaning

The project performs the following cleaning steps:

Removes unwanted characters from prices.
Converts prices to numerical values.
Converts ratings from words to numbers.
Cleans availability text.
Checks missing values.
Checks duplicate records.
Price Cleaning
df["Price"] = (
    df["Price"]
    .str.replace(r"[^0-9.]", "", regex=True)
    .astype(float)
)
Rating Conversion
rating_map = {
    "One": 1,
    "Two": 2,
    "Three": 3,
    "Four": 4,
    "Five": 5
}

df["Rating"] = df["Rating"].map(rating_map)
🚀 How to Run
Open Google Colab.
Upload CodeAlpha_Web_Scraping.ipynb.
Install the required libraries.
Run the notebook cells in order.
The scraper collects data from multiple pages.
The cleaned dataset is saved as books_dataset.csv.
Install Libraries
!pip install requests beautifulsoup4 pandas
📂 Project Structure
CodeAlpha_WebScraping/
│
├── CodeAlpha_Web_Scraping.ipynb
├── books_dataset.csv
└── README.md
💡 Skills Demonstrated
Web Scraping
Python
HTML Parsing
BeautifulSoup
Requests
Pandas
Data Cleaning
Dataset Creation
