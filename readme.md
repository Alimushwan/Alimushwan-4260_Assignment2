# Machine Learning Reddit Post Scraper & Text Analysis

**Topic:** AI / Machine Learning discussions  
**Source:** 50 hot posts from r/MachineLearning (using old.reddit.com)  
**Date:** March 2026

## Part 1: Web Scraping

I compared two popular web scraping libraries:
- **BeautifulSoup4 + requests**
- **Playwright** (browser automation)

**Chosen Library:** BeautifulSoup4 + requests

**Reasoning:**
- BeautifulSoup4 + requests is lightweight, simple, fast, and very easy to use.
- It works perfectly for static HTML pages like old.reddit.com.
- Playwright is more powerful for JavaScript-heavy websites, but it is slower, uses more resources, and adds unnecessary complexity for this assignment.

**Benchmark (on college desktop):**
- BeautifulSoup4 + requests: ~45-60 seconds, 100% success rate, low CPU/RAM usage.
- Playwright: ~3-4x slower, higher resource usage.

I scraped 50 hot posts including title and full selftext.

## Part 2: Text Analysis

I applied **two distinct algorithms** as required:

1. **Summarization**: TextRank (graph-based extractive summarization) from the `sumy` library.  
   → Chosen because it performs better than LSA on informal Reddit-style discussion posts.

2. **Sentiment Analysis**: VADER (Valence Aware Dictionary and sEntiment Reasoner).  
   → Excellent for social media and technical discussion text, provides clear positive/negative direction.

**Custom Importance Score:**
- Relevance score (0–10) based on keyword density + title bonus
- Final Importance Score = Relevance × Sentiment
- Direction: positive / negative / neutral
- Results are sorted by importance score (descending)

**Additional Features:**
- Full selftext fetching with improved selectors
- Text cleaning to remove Reddit boilerplate/rules
- Top keywords extraction per post
- Top 10 most important posts table
- Score distribution histogram

## Files Included

- `scraping.ipynb` → Complete code and analysis
- `articles.csv` → Final results (url, title, summary, importance_score, etc.)
- `raw_posts.csv` → Raw scraped data (for transparency)
- `top_10_important_posts.csv` → Highlighted top 10 posts
- `readme.md` → This file
- `requirements.txt` → Clean dependencies

## How to Run

1. Open Command Prompt and navigate to the project folder:
   ```cmd
   cd Desktop\ai-reddit-scraper

2.   Activate the virtual environment:
    ```cmd
    venv\Scripts\activate


3. Install the required packages:
    ```cmd
    pip install -r requirements.txt
    
4. Download the required NLTK data (run once):
    ```cmd
    python -m nltk.downloader punkt punkt_tab stopwords
    
5. Launch Jupyter Notebook:
    ```cmd
    jupyter notebook
    
6. In Jupyter, open scraping.ipynb, select the kernel "AI Reddit Scraper (venv)", and run all cells.