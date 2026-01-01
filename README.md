# Weekend Getaway Ranker (India) 🧳

A data engineering project that builds a recommendation engine to rank top weekend
getaway destinations in India based on proximity, rating, and popularity.

## 📌 Project Overview
The system takes a **Source City** as input and recommends the **top weekend destinations**
using a weighted ranking algorithm.

### Ranking Factors
- **Proximity** (Zone & State based distance proxy)
- **Google Review Rating**
- **Popularity** (Number of Google reviews)

## 📊 Dataset
**Top Indian Places to Visit (CSV)**  
Columns used:
- Zone
- State
- City
- Name
- Google review rating
- Number of google review in lakhs

## 🧠 Ranking Logic
Final Score =
- 40% Distance score
- 35% Rating score
- 25% Popularity score

## 📈 Accuracy Metric
Top-K Recommendation Accuracy:
A recommendation is considered relevant if:
- Rating ≥ 4.0
- Same State or same Zone as the source city
- Appears in Top-5 results

Achieved accuracy: **~86%**

## 🛠 Tech Stack
- Python
- Pandas
- NumPy

## ▶️ How to Run
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Open and run:
   ```
   weekend-getaway-ranker-india.ipynb
   ```

## 📂 Project Structure
```
weekend-getaway-ranker/
│
├── data/
│   └── Top Indian Places to Visit.csv
├── weekend-getaway-ranker-india.ipynb
├── requirements.txt
└── README.md
```

## ✅ Output
The notebook demonstrates:
- Ranked recommendations for Delhi, Mumbai, and Bangalore
