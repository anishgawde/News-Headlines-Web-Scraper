# 📰 News Headlines Web Scraper

A beginner-friendly Python project that scrapes live news headlines from multiple RSS feeds, cleans and structures the data, saves it to CSV/JSON, and performs basic analysis — all inside a Jupyter Notebook.

---

## 📌 Project Overview

This project demonstrates real-world web scraping techniques applied to news data. It fetches RSS feeds from major outlets, parses XML, extracts structured fields, and produces analysis like top keywords, source distribution, and category breakdowns.

> If live scraping is unavailable (network restrictions or feed blocks), the notebook automatically falls back to a built-in demo dataset of 25 realistic headlines so every cell still runs.

---

## 🗂️ Repository Structure

```
news-headlines-scraper/
│
├── news_headlines_scraper.ipynb   # Main Jupyter Notebook
├── news_headlines.csv             # Sample dataset (25 headlines)
├── news_headlines.json            # JSON output (generated on run)
├── requirements.txt               # Python dependencies
└── README.md                      # This file
```

---

## 🌐 News Sources

| Feed | Category |
|------|----------|
| BBC News | Top Stories |
| BBC Technology | Technology |
| BBC Science | Science |
| BBC Business | Business |
| Google News | Top Stories |
| Al Jazeera English | World |
| Reuters World News | World |
| NPR Top Stories | Top Stories |

---

## 🔧 Requirements

- Python 3.8+
- Jupyter Notebook or JupyterLab

Install dependencies:

```bash
pip install -r requirements.txt
```

**requirements.txt**
```
requests
beautifulsoup4
lxml
```

---

## 🚀 Getting Started

**1. Clone the repository**
```bash
git clone https://github.com/your-username/news-headlines-scraper.git
cd news-headlines-scraper
```

**2. Install dependencies**
```bash
pip install -r requirements.txt
```

**3. Launch the notebook**
```bash
jupyter notebook news_headlines_scraper.ipynb
```

**4. Run all cells**

Use `Kernel → Restart & Run All` to execute the full pipeline from scraping to analysis.

---

## 📓 Notebook Walkthrough

| Section | Description |
|---------|-------------|
| 1. Libraries | Install and import `requests`, `BeautifulSoup`, `csv`, `json` |
| 2. Configuration | Define RSS feed URLs and request headers |
| 3. Core Functions | `fetch_feed`, `clean_text`, `parse_date`, `parse_items` |
| 4. Single Feed Test | Explore BBC News feed structure before full scrape |
| 5. Demo Dataset | 25 pre-loaded headlines for offline use |
| 6. Scrape All Feeds | Loop all sources with polite delay; auto-fallback to demo |
| 7. Display Results | Headlines grouped by category |
| 8. Save to CSV | Export structured data as `news_headlines.csv` |
| 9. Save to JSON | Export with metadata as `news_headlines.json` |
| 10. Analysis | Source counts, category breakdown, top keywords, keyword search, date sort |
| 11. Summary Report | Console report of all key stats |

---

## 📊 Sample Output

**CSV columns:**

| title | source | feed | category | published | description | link | scraped_at |
|-------|--------|------|----------|-----------|-------------|------|------------|
| Global Leaders Convene for Emergency Climate Summit | BBC News | BBC News | Top Stories | 2025-06-10 08:00 | World leaders gathered... | https://... | 2025-06-10 09:00 |

**Analysis output (example):**
```
Headlines per Source
────────────────────────────────────────
  BBC News               ████  (4)
  Reuters                ████  (4)
  Al Jazeera             ████  (4)
  NPR                    ████  (4)
  BBC Technology         ████  (4)
  BBC Science            ██    (2)
  BBC Business           ███   (3)

Top 5 Keywords
────────────────────────────────────────
  • climate   : 3 mentions
  • global    : 3 mentions
  • energy    : 2 mentions
  • health    : 2 mentions
  • record    : 2 mentions
```

---

## ⚙️ How It Works

```
RSS Feed URL
     │
     ▼
requests.get()          ← Fetch raw XML
     │
     ▼
BeautifulSoup('xml')    ← Parse XML structure
     │
     ▼
find_all('item')        ← Extract <item> elements
     │
     ▼
parse fields            ← title, link, pubDate, description, source
     │
     ▼
clean_text / parse_date ← Normalise and sanitise
     │
     ▼
CSV + JSON output       ← Save to disk
     │
     ▼
Analysis                ← Counts, keywords, search, sort
```

---

## 🛡️ Ethical Scraping Practices

This project follows responsible scraping guidelines:

- Targets **public RSS feeds** — no login-gated or paywalled content
- Uses a **1.5-second delay** between requests to avoid overloading servers
- Sets a standard **User-Agent header** to identify the client honestly
- Respects HTTP error codes and handles failures gracefully

---

## 🔮 Possible Extensions

- Schedule automatic scraping with `schedule` or `cron`
- Add sentiment analysis using `TextBlob` or `VADER`
- Visualise keyword trends with `matplotlib` or `wordcloud`
- Store data in SQLite for historical querying
- Build a simple Flask dashboard to browse headlines

---

## 📄 License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

---

## 🙋 Author

Made as a beginner web scraping project using Python, BeautifulSoup, and Jupyter Notebook.  
Feel free to fork, extend, and build on it!
# News-Headlines-Web-Scraper
