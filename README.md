# 🎮 Market Share Shift Analysis Across Decades

> Analyze how the video game market evolved across decades by calculating genre and platform market share shifts using pivot tables.

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.3-150458?logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Level](https://img.shields.io/badge/Level-Intermediate-orange)

## 📊 Dataset
| Property | Detail |
|----------|--------|
| **Source** | VGChartz Data |
| **Size** | ~16K rows (Filtered to <= 2016) |
| **Metrics** | Global_Sales, Year, Genre, Publisher, Platform |

## 📁 Structure
```
├── 📓 Video_Game_Analysis.ipynb
├── 📝 note.md · 📄 README.md
├── 📂 database/                             # CSV dataset
├── 🖼️ chart1_genre_shift.png                # Stacked Bar of Genre Share
├── 🖼️ chart2_platform_shift.png             # Stacked Bar of Platform Share
└── 🖼️ chart3_publisher_shift.png            # Grouped Bar of Top Publishers
```

## 🔍 Key Results
| Metric | Value |
|--------|-------|
| 📈 Top Growing Genre | Action & Shooter (Since 1980s) |
| 📉 Top Declining Genre | Platform & Puzzle |
| 👑 King of all Decades | Nintendo (Top 3 in every era) |

## ✅ Deliverables
- [x] Decade mapping and aggregation
- [x] Pivot table generation for market share (%)
- [x] Competitor tracking over 40 years
- [x] 4 data-driven industry evolution insights
- [x] 3 complex categorical visualizations
