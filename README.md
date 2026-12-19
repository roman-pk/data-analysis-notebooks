# Data Analysis Notebooks

Exploratory data analysis in Jupyter with pandas, Matplotlib, Seaborn and Plotly. Both are guided projects from the data-science section of the *100 Days of Code: The Complete Python Pro Bootcamp* course (Days 78 and 79). Each folder has the notebook and its data.

| Notebook | Question | Techniques |
|---|---|---|
| [Dr. Semmelweis and handwashing](semmelweis-handwashing/handwashing-analysis.ipynb) | Did mandatory handwashing at the Vienna General Hospital in 1847 lower the death rate from childbed fever? | Time series, rolling averages, twin-axis charts, box plots, histograms, KDE, two-sample t-test |
| [Nobel Prize laureates](nobel-prize-analysis/nobel-prize-analysis.ipynb) | Who wins Nobel Prizes, in which fields, from where, and at what age? | Cleaning and type conversion, grouping, Plotly bar/donut/sunburst charts, choropleth map, Seaborn regression plots |

## Highlights

- **Handwashing:** the monthly death rate fell from 10.5% before handwashing to 2.15% after, about 4.9 times lower. A t-test on the monthly rates gives p ≈ 3 × 10⁻⁷, so the drop is very unlikely to be chance.
- **Nobel Prize:** breaks down 120 years of prizes by gender, category, country, organisation, birth city and age at the time of the award.

## Run them

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

The notebooks were written in Google Colab. They now load their CSVs from their own folder, and the Google Drive cell is commented out. Plotly charts are interactive, so they don't show on GitHub's preview. Open a notebook in Jupyter, Colab or [nbviewer](https://nbviewer.org/github/roman-pk/data-analysis-notebooks/tree/main/) to see them.
