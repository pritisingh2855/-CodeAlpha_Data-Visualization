# 🌍 CO₂ Emissions & Renewable Energy Visualization Project

This project analyzes **global CO₂ emissions, renewable energy adoption, and GDP trends (1990–2024)** using Python and Matplotlib.  
It includes a **dataset, Jupyter Notebook, static charts, and an HTML report** with data storytelling.

---

## 📦 Requirements

You need **Python 3.9+** installed.  
Recommended: use a **virtual environment** (`venv`).

### Create & activate venv (Windows PowerShell)

```powershell
python -m venv venv
venv\Scripts\activate
```

### Installing Dependencies

pip install pandas matplotlib jupyter ipykernel

### Project structure

```
DATA_VISUALIZATION/
│── DATA/
│ ├── co2_renewables_gdp_1990_2024.csv
│── figures/
│ │ ├── line_global_co2.png
│ │ ├── bar_top10_2024.png
│ │ ├── line_renewables_share.png
│ │ ├── scatter_gdp_vs_co2_2024.png
│ │ └── line_india_china.png
│ └── notebooks/
│ └── co2_portfolio_project.ipynb # Jupyter Notebook (reproducible analysis)
│── requirements.txt
│── README.md
```

🚀 Usage

1. Activate venv

   venv\Scripts\activate

2. Register kernel

   python -m ipykernel install --user --name=venv

3) Run the Notebook

Open your .ipynb file in VS Code.

At the top right, choose kernel = venv (the one you just registered).

Run the cells. 🎉
