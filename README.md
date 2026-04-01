# 🎬 Top 50 Movies Web Scraping Project (Python ETL)

## 📌 Project Overview

This project extracts the Top 50 highest-ranked movies from a web page using web scraping techniques.  
The data is then cleaned, structured, and stored in both CSV format and a SQLite database.

---

## ⚙️ Tools & Technologies

- Python
- Pandas
- BeautifulSoup (Web Scraping)
- Requests
- SQLite3

---

## 🔄 ETL Process

### 1. Extract

- Data is scraped from a web archive:
  - https://web.archive.org/
- HTML content is parsed using **BeautifulSoup**
- Target table is identified and extracted

---

### 2. Transform

- Extracted relevant columns:
  - Average Rank
  - Film Name
  - Year
- Converted raw HTML data into structured DataFrame
- Limited dataset to **Top 50 movies**

---

### 3. Load

#### 📁 CSV Output

- Data is saved as:
  - `Top_50_films.csv`

#### 🗄️ Database Output

- Data is stored in SQLite database:
  - Database: `Movies.db`
  - Table: `Top_50`

---

## 📊 Sample Output

| Average Rank | Film                     | Year |
| ------------ | ------------------------ | ---- |
| 1            | The Godfather            | 1972 |
| 2            | The Shawshank Redemption | 1994 |
| ...          | ...                      | ...  |

---

## 📁 Project Structure

movies-webscraping/
│  
├── data/  
│ └── Top_50_films.csv  
│  
├── database/  
│ └── Movies.db  
│  
├── script/  
│ └── webscraping_movies.py  
│  
├── README.md

---

## 💡 Skills Demonstrated

- Web Scraping using BeautifulSoup
- HTML Parsing
- Data Extraction from Tables
- Data Transformation using Pandas
- Data Storage:
  - CSV File
  - SQLite Database
- ETL Pipeline Development

---

## 🚀 Future Improvements

- Automate scraping with scheduling (cron / Airflow)
- Store data in PostgreSQL
- Add data validation & logging
- Build dashboard visualization

---

## 👨‍💻 Author

[Fahmi Febrian]
