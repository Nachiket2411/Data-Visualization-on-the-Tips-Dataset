# 🍽️ Data Visualization on the Tips Dataset

An exploratory data analysis and visualization project using Python, Seaborn and Matplotlib on the classic **Tips** dataset. The notebook answers five questions about restaurant customers, bills and tipping behaviour, with a chart and a written conclusion for each.

## 📂 Project Files

| File | Description |
|---|---|
| `DV_on_Tips_Dataset.ipynb` | Main notebook: data inspection, five visualizations and conclusions |

## 📊 About the Dataset

The dataset ships with Seaborn (`sb.load_dataset('tips')`) and records 244 restaurant parties with 7 columns:

| Column | Type | Description |
|---|---|---|
| `total_bill` | numeric | Total bill in dollars |
| `tip` | numeric | Tip in dollars |
| `sex` | categorical | Gender of the bill payer |
| `smoker` | categorical | Whether the party included smokers |
| `day` | categorical | Day of the week (Thur, Fri, Sat, Sun) |
| `time` | categorical | Lunch or Dinner |
| `size` | numeric | Size of the party |

**Data quality:** no missing values. One duplicate row was found (index 202); it is plausible as two separate tables with identical details, so it was kept. Outliers in `total_bill` and `tip` look like genuine large bills and were also kept.

## ❓ Questions and Key Findings

### A. Which day has the highest and lowest customer count? *(Count Plot)*
**Saturday** is busiest with 87 customers, and **Friday** is quietest with 19, about 78% fewer than Saturday.

### B. Do more customers come for Lunch or Dinner? *(Bar Plot, Grouped Bar Plot, Pie Chart)*
**Dinner** receives more customers: 176 versus 68 for Lunch, or 72.1% of all customers. Lunch customers appear almost entirely on Thursday and Friday, so part of Dinner's lead reflects which days were recorded.

### C. Are most bills concentrated in a particular range? *(Histogram with KDE)*
Yes. About 70% of bills fall between **$10 and $25**, peaking around $15 to $20. The distribution is right-skewed, with the mean (about $19.79) above the median (about $17.80) because of a few large bills.

### D. What is the most common tip range? *(Histogram)*
The most common tip range is **$2 to $3** (78 tips, about 32%), and about 60% of tips fall between $2 and $4. The distribution is right-skewed, with a mean of about $3.00, a median of $2.90 and a maximum of $10.

### E. Do higher bills lead to higher tips? *(Scatterplot with Regression Line)*
Yes. The correlation between bill and tip is about **0.68**, a moderately strong positive relationship. The spread widens at higher bills, so the relationship is not perfect, and it shows association rather than proof of causation. The median tip is about 15.5% of the bill.

## 🛠️ Tools and Libraries

- Python 3
- [Pandas](https://pandas.pydata.org/) for data handling
- [Seaborn](https://seaborn.pydata.org/) for statistical plots
- [Matplotlib](https://matplotlib.org/) for plot customisation

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone <your-repo-url>
   cd <your-repo-folder>
   ```
2. Install the dependencies:
   ```bash
   pip install pandas seaborn matplotlib jupyter
   ```
3. Launch the notebook:
   ```bash
   jupyter notebook DV_on_Tips_Dataset.ipynb
   ```

The dataset is downloaded automatically by Seaborn the first time `load_dataset('tips')` runs, so an internet connection is needed on the first run.

## 📈 Visualizations Used

- Count plot
- Bar plot and grouped bar plot
- Pie chart
- Histogram with KDE
- Histogram with mean and median reference lines
- Scatterplot with regression line

## 📝 Notes

- Customer counts refer to **parties (tables)**, not individual people, since each row is one bill.
- Correlation does not imply causation.

## 👤 Author

[GitHub](https://github.com/Nachiket2411)

---
⭐ If you found this project useful, consider giving it a star!
