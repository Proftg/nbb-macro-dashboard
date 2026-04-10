# Dashboard Macro NBB

Dashboard de visualisation des données macroéconomiques belges via l'API SDMX REST de la Banque Nationale de Belgique (NBB).

## Structure du projet : 

```
.
├── data/                      # Données brutes et traitées
├── notebooks/                 # Notebooks d'analyse
│   ├── 01_api_exploration.ipynb
│   └── 02_eda_analysis.ipynb
├── requirements.txt           # Dépendances Python
└── README.md
```

## Installation

```bash
pip install -r requirements.txt
```

## Source des données

- **API NBB SDMX REST**: https://stat.nbb.be/
- Données macroéconomiques belges officielles (PIB, inflation, emploi, etc.)

## Licence

Données: © NBB - Open Data (licence ouverte)
