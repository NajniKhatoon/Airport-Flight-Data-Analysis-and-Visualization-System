# ✈️ Airport Flight Data Analyser

> A Python program that loads and analyses airport flight data from CSV files to calculate key statistics and visualise flight patterns using histograms.

---

## 👤 Student Information

| Field | Details |
|-------|---------|
| **Name** | Najni Khatoon |
| **Student ID** | `w2152992` |
| **Module** | Programming / Data Analysis |
| **Institution** | University of Westminster |

---

## 📋 Description

This program loads and analyses airport flight data from CSV files to calculate key statistics such as departures, delays, weather conditions, and airline activity. It also visualises hourly flight departures for a selected airline using a histogram, helping users understand flight patterns and trends.

---

## 📁 Project Structure

```
airport-flight-analyser/
├── cw_template.py      # Main Python script
├── flights.csv         # Flight data input file (CSV)
└── README.md           # Project documentation
```

---

## ⚙️ Features

- 📂 **CSV Data Loading** — Reads and parses airport flight data from a CSV file
- 📊 **Departure Statistics** — Calculates total number of departures per airline
- ⏱️ **Delay Analysis** — Computes average, minimum, and maximum flight delays
- 🌦️ **Weather Conditions** — Analyses how weather impacts flight activity
- 🛫 **Airline Activity** — Identifies the most and least active airlines
- 📈 **Histogram Visualisation** — Plots hourly flight departures for a selected airline using Matplotlib

---

## 🧠 What I Learned

- How to **read and parse CSV files** in Python using the `csv` module or `pandas`
- How to use **data structures** like lists and dictionaries to store and organise flight records
- How to perform **statistical calculations** (averages, totals, min/max) on real-world datasets
- How to use **Matplotlib** to create histograms and visualise time-based data
- How to **filter and group data** by airline, time, or condition to extract meaningful insights
- The importance of **data cleaning** — handling missing values and inconsistent entries in CSV files
- How to structure a Python program into **logical functions** for readability and reusability

---

## 🏗️ What I Built

| Component | Description |
|-----------|-------------|
| **CSV Loader** | A function that reads the flight data CSV and stores records in a usable data structure |
| **Departure Counter** | Calculates and displays total departures broken down by airline |
| **Delay Analyser** | Computes average delay times and flags heavily delayed flights |
| **Weather Reporter** | Summarises flight activity under different weather conditions |
| **Airline Activity Tracker** | Ranks airlines by number of flights operated |
| **Hourly Histogram** | A Matplotlib histogram showing flight departure frequency by hour for any chosen airline |

---

## 💪 Challenges Overcome

**Parsing CSV data correctly** — Real-world CSV files often have inconsistent formatting, missing fields, or unexpected characters. Learning to handle these edge cases with proper error checking was an important early challenge.

**Filtering data efficiently** — Grouping flights by airline and then by hour required nested logic. Breaking the problem into smaller functions made it much more manageable.

**Building the histogram** — Understanding how Matplotlib's `hist()` function works with time-based data (hours 0–23) took experimentation, particularly setting the correct bin sizes and axis labels to make the chart readable.

**Handling missing or null values** — Some records had empty delay or weather fields. Adding conditional checks prevented the program from crashing and produced more accurate statistics.

**Structuring the program cleanly** — Moving from one long script to organised, reusable functions improved both readability and debugging significantly.

---

## 🛠️ Technologies Used

- Python 3
- `csv` module / `pandas` — data loading and processing
- `matplotlib` — histogram visualisation

---

## 🚀 How to Run

1. Make sure Python 3 is installed
2. Install dependencies if needed:

```bash
pip install matplotlib pandas
```

3. Place your flight data CSV file in the same directory
4. Run the script:

```bash
python cw_template.py
```

---

## 📬 Contact

**Email:** [knajni28@gmail.com](mailto:knajni28@gmail.com)

---
