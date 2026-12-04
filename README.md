# Project 02: Data Visualization with Matplotlib & Seaborn

**InternCircle — Data Science & AI Internship | Project 02**

## Overview
This repository presents clear, colour-blind-friendly data visualizations built on Seaborn's restaurant `tips` dataset (`sns.load_dataset("tips")`, 244 meals) using Matplotlib and Seaborn.

## Analytical Questions
1. How are restaurant total bills (`total_bill`) distributed?
2. How do tips compare across days of the week (`day`)?
3. Does a bigger total bill correspond to a higher tip across Lunch and Dinner?
4. Which numeric variables (`total_bill`, `tip`, `size`) move together most strongly?

## Key Takeaways
- **Bill Distribution:** **70.5%** of restaurant bills fall between **\$10 and \$25** (median **\$17.80**, mean **\$19.79**).
- **Tips by Day:** **Sunday** leads with a **\$3.15** median tip and **\$3.26** average tip, compared with **\$2.77** average on Thursday and **\$2.73** on Friday.
- **Bill vs. Tip:** Higher bills consistently correspond to higher tips across both Lunch and Dinner; Dinner averages **\$20.80** bill / **\$3.10** tip versus Lunch at **\$17.17** bill / **\$2.73** tip.
- **Correlations:** `total_bill` and `tip` have the strongest positive correlation (**r = 0.68**), ahead of `total_bill` & `size` (**r = 0.60**) and `tip` & `size` (**r = 0.49**).

## Project Structure
```text
tips-dataviz-interncircle/
├── tips_visualization.ipynb   # Main visualization notebook + 2x2 dashboard export
├── tips_dashboard.png         # Generated after running notebook (150 dpi)
├── requirements.txt           # Python dependencies
├── .gitignore                 # Ignored local/temp files
└── README.md                  # Project summary and takeaways
```

## How to Run
### Option 1: Google Colab (Recommended)
1. Open [Google Colab](https://colab.research.google.com/).
2. Click **File → Upload notebook** and select `tips_visualization.ipynb`.
3. Click **Runtime → Restart session and run all**.
4. Download `tips_dashboard.png` from the Colab Files sidebar if you want to upload the rendered dashboard image alongside your notebook.

### Option 2: Local Jupyter
```bash
pip install -r requirements.txt
jupyter notebook tips_visualization.ipynb
```
