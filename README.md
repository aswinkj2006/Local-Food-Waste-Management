<p align="center">
  <img src="assets/readme/hero.svg" alt="Local Food Waste Management — Surplus Food &amp; Claim Analytics" width="100%" />
</p>

<p align="center">
  <strong>Streamlit + SQLite platform connecting surplus food providers with receivers, backed by SQL analytics, EDA, and claim-success prediction.</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" /></a>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python 3.10+" />
  <img src="https://img.shields.io/badge/SQLite-food.db-003B57?logo=sqlite&logoColor=white" alt="SQLite" />
  <a href="https://local-food-waste-management.streamlit.app/"><img src="https://img.shields.io/badge/Live-Streamlit%20Cloud-FF4B4B" alt="Live Demo" /></a>
  <img src="https://img.shields.io/github/last-commit/aswinkj2006/Local-Food-Waste-Management" alt="Last Commit" />
</p>

---

## Overview

**Local Food Waste Management (LFWM)** bridges surplus food providers and NGOs/receivers through a **SQLite** database (`food.db`), **SQL** analytics (`queries.sql`), interactive **Streamlit + Altair** dashboards (`app.py`), and a `scikit-learn` Logistic Regression pipeline that predicts claim completion likelihood.

> **Live Demo:** [local-food-waste-management.streamlit.app](https://local-food-waste-management.streamlit.app/)

## Features

- **Food Listings & Claims (`app.py`, `food.db`)**: Browse, filter, and manage surplus food listings by city, food type, provider type, and meal type.
- **SQL Analytics (`queries.sql`)**: Tracks providers/receivers by location, soon-to-expire items, top donated foods, and claim distribution.
- **EDA & Visualizations (`Local_Food_Waste_Management.ipynb`)**: Univariate, bivariate, and multivariate analysis with Altair/Plotly charts.
- **Claim Success Predictor**: `OneHotEncoder` + `LogisticRegression` pipeline estimating claim completion probability.

## Tech Stack

| Layer | Technology |
|---|---|
| Web UI & Charts | Streamlit, Altair, Plotly |
| Database & SQL | SQLite (`food.db`), `sqlite3`, SQLAlchemy |
| Data & ML | `pandas`, `numpy`, `scikit-learn` |

## Getting Started

```bash
git clone https://github.com/aswinkj2006/Local-Food-Waste-Management.git
cd Local-Food-Waste-Management
pip install -r requirements.txt

# Optional: rebuild food.db from CSVs
python3 setup_db.py

# Launch Streamlit app
streamlit run app.py
```

## Project Structure

```text
├── assets/readme/                       # README hero SVG
├── app.py                               # Streamlit UI, SQL queries & ML pipeline
├── setup_db.py                          # Initializes food.db from CSV files
├── queries.sql                          # Analytical SQL queries
├── food.db                              # Pre-populated SQLite database
├── Local_Food_Waste_Management.ipynb    # EDA & modeling notebook
├── providers_data.csv, receivers_data.csv, food_listings_data.csv, claims_data.csv
└── requirements.txt                     # Python dependencies
```

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Aswin K J** — [@aswinkj2006](https://github.com/aswinkj2006)
