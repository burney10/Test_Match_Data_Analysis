# 🏏 Test Match Data Analysis

## Overview
**Test Match Data Analysis** is a comprehensive Tableau visualization project that explores the career statistics and performance metrics of international cricket's greatest test match batsmen. This project analyzes data from 107 elite cricket players, spanning multiple decades and countries, to uncover patterns, trends, and insights about batting excellence in test cricket.

---

## 📊 Project Dashboard

![Test Matches Report Dashboard](Dashboard.png)

**Explore the interactive dashboard:** [View on Tableau Public](https://public.tableau.com/app/profile/ankan.senapati/viz/TestMatchesReport/Dashboard1)

---

## 🎯 Key Business Questions Answered

This analysis answers critical questions about test cricket performance:

### 1. **Who Are the Greatest Test Match Batsmen?**
   - Identification of all-time greats based on career statistics
   - Comparative analysis of legendary players (Tendulkar, Ponting, Kallis, Dravid, etc.)
   - Performance rankings by multiple metrics

### 2. **What Defines Batting Excellence?**
   - Relationship between batting average and career longevity
   - Strike rate vs. consistency analysis
   - The balance between aggressive play and stability

### 3. **Which Players Are Most Consistent?**
   - Analysis of scoring consistency through centuries and fifties
   - Zero-scoring incidences (measuring liability)
   - Innings ratio and career span correlations

### 4. **How Do Countries Compare?**
   - Country-wise talent analysis and batsmen production
   - Regional performance trends
   - International competitiveness metrics

### 5. **What Are Career Achievement Milestones?**
   - Centuries and fifty-run scores distribution
   - Highest individual scores and career records
   - All-time greats: 5000+ runs, 40+ centuries, 50+ fifties

### 6. **How Have Playing Styles Evolved?**
   - Strike rate trends across different eras (1920s to 2020s)
   - Aggressive vs. conservative batting approaches
   - Impact of career span on performance metrics

### 7. **What Drives Career Longevity?**
   - Career duration analysis (decades of play)
   - Consistency factors in long careers
   - Performance sustainability over time

---

## 📈 Dataset Overview

**File:** `test_matches_records.csv`

### Data Dimensions:
- **Records:** 107 international test match batsmen
- **Time Period:** 1908 - 2024
- **Countries Represented:** 8 (India, Australia, South Africa, England, West Indies, Pakistan, Sri Lanka, New Zealand, Bangladesh)

### Key Columns:
| Column | Description |
|--------|-------------|
| **Names** | Player name |
| **Country** | Country code (IND, AUS, SA, ENG, WI, PAK, SL, NZ, BAN) |
| **Span** | Career duration (Start Year - End Year) |
| **Matches** | Total test matches played |
| **Innings** | Total innings batted |
| **Not Outs** | Times dismissed without scoring |
| **Total Runs** | Cumulative runs scored |
| **Highest Score** | Highest individual score in a single innings |
| **Average** | Career batting average |
| **Fours** | Total boundaries (4-run shots) |
| **Balls Faced** | Total balls encountered |
| **Strike Rate** | Runs scored per 100 balls faced |
| **Hundreds** | Total centuries (100+ runs) |
| **Fifty** | Total fifties (50-99 runs) |
| **Zeroes** | Times dismissed with no runs |
| **Sixes** | Total sixes (6-run shots) |

---

## 🔍 Key Insights

### Top Performers
- **Highest Career Average:** Don Bradman (99.94) - The greatest batsman ever
- **Most Test Matches:** SR Tendulkar (200 matches)
- **Most Career Runs:** SR Tendulkar (15,921 runs)
- **Most Centuries:** SR Tendulkar (51 centuries)
- **Highest Individual Score:** BC Lara (400 runs in one innings)

### Performance Metrics
- **Elite Circle:** Players with 5000+ runs, 40+ centuries, and 50+ fifties
- **Longevity Leaders:** Players active for 20+ years showing sustained excellence
- **Aggressive Strikers:** Players with 60+ strike rate (e.g., V Sehwag - 82.23)
- **Consistency Markers:** Lowest zeroes ratio among high-volume batsmen

### Regional Insights
- **India:** 17 batsmen in top 107 (highest representation)
- **Australia:** Strong tradition with 16 players
- **Sri Lanka:** 8 quality batsmen representing small nation
- **West Indies:** Historic excellence with 7 players

---

## 🛠️ Technologies Used

| Technology | Purpose |
|-----------|---------|
| **Tableau** | Interactive data visualization & dashboard creation |
| **CSV** | Data source format |
| **Tableau Public** | Cloud hosting & sharing |

---

## 📁 Project Structure

```
Test_Match_Data_Analysis/
│
├── README.md                           # Project documentation
├── test_matches_records.csv            # Raw data file
│── Test Matches Report.twbx            # Raw tableau file 
└── Dashboard.png                       # Dashboard preview image
```

---

## 🚀 Getting Started

### View the Dashboard
1. **Online (Recommended):** Visit [Tableau Public Link](https://public.tableau.com/app/profile/ankan.senapati/viz/TestMatchesReport/Dashboard1)
2. **Interact with filters** for player names, countries, and statistics
3. **Hover over visualizations** for detailed tooltips and metrics

### Use the Data
1. Download `test_matches_records.csv`
2. Import into your preferred analytics tool (Excel, Python, Power BI, etc.)
3. Create custom analyses based on business requirements

---

## 📋 Dashboard Components

The interactive Tableau dashboard includes:

✅ **Player Performance Comparison** - Side-by-side metrics for top batsmen  
✅ **Career Statistics Overview** - Comprehensive metrics and rankings  
✅ **Strike Rate vs. Average Analysis** - Relationship between aggression and consistency  
✅ **Century & Fifty Trends** - Historical achievement patterns  
✅ **Country Performance Analysis** - Regional competitiveness metrics  
✅ **Career Span Distribution** - Longevity and era analysis  
✅ **Interactive Filters** - Drill down by country, span, and performance metrics  

---

## 💡 Use Cases

### For Cricket Analysts
- Compare player performance across eras
- Identify batting trends and evolution
- Benchmark new players against all-time greats

### For Sports Journalists
- Find compelling player statistics for articles
- Create comparative reports on cricket legends
- Highlight record achievements and milestones

### For Cricket Boards & Management
- Identify talent patterns by country
- Analyze career longevity factors
- Make data-driven player development decisions

### For Fans & Enthusiasts
- Explore career statistics of favorite players
- Compare legends across different eras
- Discover amazing records and achievements

---

## 📊 Notable Records in Dataset

| Record | Player | Value |
|--------|--------|-------|
| **Highest Batting Average** | DG Bradman (AUS) | 99.94 |
| **Most Test Matches** | SR Tendulkar (IND) | 200 |
| **Most Career Runs** | SR Tendulkar (IND) | 15,921 |
| **Most Centuries** | SR Tendulkar (IND) | 51 |
| **Highest Score** | BC Lara (WI) | 400 |
| **Highest Strike Rate** | V Sehwag (IND) | 82.23 |
| **Most Sixes** | CH Gayle (WI) | 98 |
| **Most Matches (Active)** | JE Root (ENG) | 137 |

---

## 🔗 Resources

- **Data Source:** Cricket Test Match Records
- **Visualization Tool:** [Tableau Public](https://public.tableau.com/)
- **Dashboard Link:** [Test Matches Report](https://public.tableau.com/app/profile/ankan.senapati/viz/TestMatchesReport/Dashboard1)
- **Cricket Reference:** ICC Official Records

---

## 📝 Notes & Assumptions

- Data includes test match records up to June 2024
- Career averages calculated as Total Runs / (Innings - Not Outs)
- Strike rate calculated as (Runs × 100) / Balls Faced
- Zeroes indicate dismissals with no runs scored
- All statistics are from official test match records only (ODI and T20 excluded)

---

## 👨‍💼 About This Project

This project demonstrates advanced data visualization and analytics capabilities in Tableau, showcasing how sports data can reveal patterns, insights, and stories about human excellence and achievement across different eras and nations.

**Perfect for:** Portfolio building, data analytics showcase, sports analytics learning, and cricket enthusiasts.

---

## 📧 Contact & Feedback

For questions, suggestions, or improvements:
- Visit the [Tableau Public Profile](https://public.tableau.com/app/profile/ankan.senapati)
- Check out other analytics projects and visualizations

---

<div align="center">

### 🏆 "In cricket, as in life, numbers tell stories." 🏆

*Made with ❤️ for cricket lovers and data enthusiasts*

</div>

---

**Last Updated:** June 2026 
**Data Coverage:** 1908 - 2024  
**Total Players Analyzed:** 107
