# Surviving The Titanic: A Statistical Analysis

A comprehensive data analysis project exploring the factors that influenced survival rates during the 1912 Titanic disaster using statistical methods and data visualization.

## Overview

This project investigates survival patterns from the Titanic dataset to understand how demographic and socioeconomic factors affected passenger outcomes during one of history's most tragic maritime disasters.

### Key Questions

1. **Gender Impact**: Did gender significantly affect survival probability?
2. **Age Factor**: How did age (adult vs. child) influence survival rates?
3. **Class Disparity**: Did passenger class play a role in determining survival?

## Key Findings

- **Gender**: Female passengers had a 74% survival rate compared to 19% for males (p < 0.001)
- **Age**: Children had a 54% survival rate versus 36% for adults (p < 0.01)
- **Passenger Class**: Clear survival gradient - 1st class (63%), 2nd class (47%), 3rd class (24%) (p < 0.001)
- **Combined Effect**: 1st class females had the highest survival rate (~97%), while 3rd class males had the lowest (~14%)

## Technologies Used

- **Python 3.x**
- **pandas**: Data manipulation and analysis
- **NumPy**: Numerical computing
- **Matplotlib**: Data visualization
- **Seaborn**: Statistical data visualization
- **SciPy**: Statistical tests (chi-square)
- **Jupyter Notebook**: Interactive analysis environment

## Project Structure

```
Titanic-Data-Analysis/
├── Data/
│   └── Titanic-Dataset.csv      # Raw dataset
├── titanic-analysis.ipynb       # Main analysis notebook
├── Titanic-Data Analysis.html   # Exported HTML report
└── README.md                    # Project documentation
```

## Methodology

1. **Data Cleaning**: Handled missing values (177 missing ages imputed using median)
2. **Exploratory Data Analysis**: Visualized distributions and relationships
3. **Statistical Testing**: Applied chi-square tests to validate significance
4. **Multi-factor Analysis**: Examined interactions between gender, age, and class

## Statistical Validation

All findings are statistically significant (p < 0.05) using chi-square tests:
- Gender vs Survival: χ² = 260.72, p = 1.20e-58
- Age vs Survival: χ² = 9.40, p = 2.17e-03
- Class vs Survival: χ² = 102.89, p = 4.55e-23

## Getting Started

### Prerequisites

```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
```

### Running the Analysis

1. Clone the repository:
```bash
git clone https://github.com/yourusername/Titanic-Data-Analysis.git
cd Titanic-Data-Analysis
```

2. Launch Jupyter Notebook:
```bash
jupyter notebook titanic-analysis.ipynb
```

3. Run all cells to reproduce the analysis

## Implications

This analysis provides insights for:
- Modern maritime safety protocols
- Emergency evacuation procedures
- Understanding historical social dynamics
- Ethical considerations in crisis situations

## Limitations

- Dataset lacks information on cabin locations and lifeboat assignments
- Binary age categorization (Adult/Child) may oversimplify patterns
- Missing data for some passengers may introduce bias
- No information on crew roles or individual circumstances

## Future Work

- Predictive modeling using machine learning algorithms
- Interactive dashboard for data exploration
- Comparative analysis with other maritime disasters
- Deeper investigation of family groups and survival

## Author

**Aditya Byereddy**

## License

This project is open source and available under the MIT License.

## Acknowledgments

- Dataset sourced from Kaggle's Titanic dataset
- Analysis inspired by historical accounts of the Titanic disaster
