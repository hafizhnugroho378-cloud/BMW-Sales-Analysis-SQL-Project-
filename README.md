# BMW-Sales-Analysis-SQL-Project-

Objective

Analyze sales performance, growth trends, and product concentration across regions to support business decision-making.

---

Dataset

BMW Sales dataset (PostgreSQL)

Main columns:

- Model, Year, Region
- Sales Volume, Price
- Engine Specs, Fuel Type, Transmission
- Sales Classification

---

Business Questions

- Which region has the strongest performance?
- Which models dominate each region?
- Are sales concentrated in a few models (Pareto)?
- Is growth stable or volatile?
- Is the market expanding or contracting?

---

Key Analysis

1. Regional Performance

- Compared total and average sales across regions
- Ranked regions based on total sales contribution

2. Year-over-Year Growth

- Calculated YoY growth per region
- Identified high-growth and declining regions

3. Volatility Analysis

- Measured standard deviation of sales
- Analyzed rolling volatility trends
- Classified regions as stable vs unstable

4. Market Regime Classification

- Categorized market into:
  - Bull (high growth, low volatility)
  - Normal
  - Contraction
  - Recovery

5. Pareto Analysis (80/20)

- Calculated cumulative contribution per model
- Classified models into A/B/C segments
- Identified how many models contribute ~80% of sales

6. Top Models per Region

- Ranked models within each region
- Extracted top 3 models per region

7. Top 3 Contribution per Region

- Measured how much top 3 models contribute to total regional sales
- Evaluated product concentration and dependency

---

Key Insights

- The top 3 models contribute approximately XX–XX% of total sales across regions, indicating moderate product concentration.

- No region shows extreme dependency (>70%), suggesting a relatively balanced distribution of demand.

- Sales are not heavily dominated by a small number of models, indicating a diversified product portfolio.

- Pareto analysis confirms that approximately XX% of models generate ~80% of total revenue.

- Regions with higher sales tend to maintain stable growth, indicating consistent demand rather than volatile spikes.

---

Business Recommendation

BMW should prioritize top-performing models within each region to maximize revenue efficiency, while maintaining a diversified product strategy in regions with lower concentration.

Models that consistently rank in the top 3 across multiple regions should be treated as global priority products due to their strong cross-market performance.

---

Tools

- PostgreSQL
- SQL (Window Functions, CTE, Aggregation)

---

Author

Hafizh Jalaluddin Fathin Nugroho
