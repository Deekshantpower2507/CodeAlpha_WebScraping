# CodeAlpha_WebScraping

Web scraping project completed as part of the **CodeAlpha Data Analytics Internship** (Task 1).

## Overview
This project scrapes book data from [Books to Scrape](https://books.toscrape.com), a sandbox website built for practicing web scraping, and converts it into a clean, analysis-ready dataset.

## Dataset
- **Records:** 1,000 books
- **Categories:** 50

| Column | Description |
|---|---|
| title | Book title |
| price | Price in GBP (float) |
| rating | Star rating (1 to 5) |
| availability | Stock status |
| category | Book category |
| product_url | Link to the book's page |

## Approach
1. Discovered all 50 categories from the site's sidebar.
2. Looped through each category and handled pagination using the "next" button.
3. Parsed each book card with BeautifulSoup.
4. Cleaned the data: converted prices to float, mapped text ratings (One to Five) to numbers, removed duplicates, and checked for missing values.
5. Exported the final dataset to `books.csv`.
6. Added a 1-second delay between requests for polite scraping.

## Tech Stack
Python, Requests, BeautifulSoup, Pandas, Google Colab

## Files
- `CodeAlpha_WebScraping.ipynb`: scraping and cleaning notebook
- `books.csv`: final cleaned dataset

## How to Run
1. Open the notebook in Google Colab.
2. Run all cells (Runtime → Run all).
3. The script scrapes the site and generates `books.csv`.

## Next Step
The dataset is analyzed and visualized in the companion project: `CodeAlpha_DataVisualization`.

## Author
<Your Deekshant Sharma> | B.Tech CSE, MITS Gwalior
[LinkedIn](https://www.linkedin.com/in/deekshant-sharma-2b5b633a4?utm_source=share_via&utm_content=profile&utm_medium=member_android)
