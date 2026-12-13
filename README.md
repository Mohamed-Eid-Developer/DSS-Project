# <div align="center">NEXUS

## Shipping Decision Intelligence

## Compare. Analyze. Choose the Best Shipping Partner.

<img src="Interface.jpg" alt="NEXUS Dashboard" width="100%" /><br/>
<p align="center">
  <img src="https://cdn.simpleicons.org/python/3776AB" height="45" alt="Python" />&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/streamlit/FF4B4B" height="45" alt="Streamlit" />&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/numpy/013243" height="45" alt="NumPy" />&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/pandas/150458" height="45" alt="Pandas" />&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/plotly/3F4F75" height="45" alt="Plotly" />
</p>

## 📌 About The Project

NEXUS is an interactive decision-support dashboard designed to evaluate and rank shipping companies using Multi-Criteria Decision Making (MCDM).

It combines AHP and TOPSIS methodologies to help users identify the most suitable shipping provider based on multiple business criteria.

Web Application : https://dss-project-h43jyci8jf3bbxkpl29mov.streamlit.app/

## ✨ Key Features

- 📊 Interactive dashboard with ranking and performance insights.
- 🏢 Shipping company data management.
- 📁 CSV and Excel data import.
- ⚖️ Custom criteria weighting using sliders and AHP comparisons.
- 🧮 Automated TOPSIS ranking.
- 📈 Sensitivity analysis to evaluate ranking stability.
- 📄 Data and report export capabilities.
- 📚 Methodology section explaining the decision-making process.

## 🎯 Evaluation Criteria

The system evaluates shipping providers based on five criteria:

Criterion| Optimization
Shipping Cost| Lower is better
Delivery Time| Lower is better
Returns & Damage| Lower is better
Geographic Coverage| Higher is better
COD Settlement| Lower is better

## ⚙️ Methodology

AHP (Analytic Hierarchy Process)

Determines the relative importance of evaluation criteria through pairwise comparisons and consistency validation.

TOPSIS (Technique for Order Preference by Similarity to Ideal Solution)

Ranks shipping companies based on their performance across the weighted criteria and their distance from ideal solutions.

## 🛠️ Tech Stack

Technology| Purpose
Python| Core programming language
Streamlit| Interactive web interface
NumPy| Numerical calculations
Pandas| Data processing
Plotly| Data visualization
OpenPyXL| Excel file handling
ReportLab| PDF report generation (optional)

## 🚀 Getting Started

1. Clone the repository
```
git clone https://github.com/<your-username>/<your-repository>.git
cd <your-repository>
```

2. Create a virtual environment
```
python -m venv .venv
```

3. Activate the environment
```
Windows:

.venv\Scripts\activate

macOS / Linux:

source .venv/bin/activate
```

4. Install dependencies
```
pip install -r requirements.txt
```

5. Run the application
```
streamlit run app.py
```

## 📂 Project Structure

NEXUS/
│
├── app.py
├── requirements.txt
├── run.bat
├── README.md
│
├── src/
│   ├── init.py
│   └── algorithms.py
│
└── dashboard.png

## 🔮 Future Improvements

- Database integration for persistent data storage.
- Customizable evaluation criteria.
- Additional decision-making algorithms.
- Advanced reporting and analytics.

---

<div align="center">NEXUS — Turning Data into Smarter Decisions.

</div>
