# Customer Behaviour Analysis Project

## Overview
This project analyzes customer purchasing patterns and behaviors to derive actionable business insights. The analysis covers customer demographics, purchasing habits, subscription patterns, and product category preferences. The project demonstrates end-to-end data analytics skills including data cleaning, exploratory data analysis, SQL querying, and interactive dashboard creation.

## Dataset
The dataset contains customer transaction and demographic information with the following key attributes:
- **Customer Information**: Customer ID, Age, Gender
- **Transaction Details**: Purchase Amount, Product Category
- **Subscription Data**: Subscription Status (Yes/No)
- **Service Preferences**: Shipping Type, Review Ratings
- **Product Categories**: Clothing, Accessories, Footwear, Outerwear

**Dataset Size**: 3,900 customers

## Tools & Technologies
- **Python**: Data loading, cleaning, and exploratory data analysis (Pandas, NumPy, Matplotlib, Seaborn)
- **MySQL**: Database management and SQL queries for data extraction and analysis
- **Power BI**: Interactive dashboard creation and data visualization
- **Gamma**: Professional presentation development
- **Jupyter Notebook**: Development environment for Python analysis

## Project Steps

### 1. Data Loading
- Imported raw dataset into Python using Pandas
- Performed initial data inspection and structure analysis

### 2. Exploratory Data Analysis (EDA)
- Analyzed customer demographics distribution
- Examined purchase patterns across categories
- Investigated subscription status impact on revenue
- Explored age group preferences and spending behavior
- Analyzed review ratings and customer satisfaction

### 3. Data Cleaning
- Handled missing values and duplicates
- Standardized data formats and column names
- Removed outliers where necessary
- Validated data integrity across all fields

### 4. SQL Analysis
- Loaded cleaned data into MySQL database
- Executed queries to extract key metrics:
  - Total customers and average purchase amount
  - Revenue breakdown by category and age group
  - Subscription status analysis
  - Customer segmentation queries

### 5. Power BI Dashboard Development
- Created interactive visualizations for key metrics
- Designed filters for dynamic data exploration
- Implemented KPI cards for quick insights
- Built comparative charts for category and age group analysis

### 6. Presentation Creation
- Developed professional presentation using Gamma
- Highlighted key findings and business recommendations
- Created executive summary with actionable insights

## Dashboard Insights

### Key Metrics
- **Total Customers**: 3,900
- **Average Purchase Amount**: $59.76
- **Average Review Rating**: 3.75/5
- **Subscription Rate**: 27% (Yes), 73% (No)

### Key Findings
1. **Top Revenue Category**: Clothing generates the highest revenue (~$100K), followed by Accessories (~$75K)
2. **Age Group Analysis**: Young Adults show the highest purchase volume and revenue
3. **Category Performance**: Outerwear has the lowest sales, indicating potential for improvement
4. **Customer Satisfaction**: Average rating of 3.75 suggests room for service enhancement

## Results & Business Recommendations
- Focus marketing efforts on high-performing categories (Clothing, Accessories)
- Develop targeted campaigns to increase subscription conversion from 27% to 40%
- Investigate low performance in Outerwear category
- Implement customer satisfaction initiatives to improve ratings above 4.0
- Tailor product offerings to Young Adult preferences while exploring Middle-aged segment opportunities

## How to Run

### Prerequisites
```bash
Python 3.8+
MySQL Server
Power BI Desktop
Jupyter Notebook
```

### Installation Steps

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/customer-behaviour-analysis.git
cd customer-behaviour-analysis
```

2. **Install Python dependencies**
```bash
pip install pandas numpy matplotlib seaborn mysql-connector-python jupyter
```

3. **Set up MySQL Database**
```sql
CREATE DATABASE customer_analysis;
USE customer_analysis;
-- Run the schema.sql file provided
```

4. **Run the Analysis**
```bash
# Open Jupyter Notebook
jupyter notebook

# Run notebooks in order:
# 1. data_loading.ipynb
# 2. eda_analysis.ipynb
# 3. data_cleaning.ipynb
# 4. sql_queries.ipynb
```

5. **Open Power BI Dashboard**
- Open `customer_dashboard.pbix` in Power BI Desktop
- Refresh data connections if needed
- Explore interactive visualizations

6. **View Presentation**
- Access the Gamma presentation link or open `presentation.pdf`

## Project Structure
```
customer-behaviour-analysis/
│
├── data/
│   ├── raw/                  # Original dataset
│   └── cleaned/              # Processed data
│
├── notebooks/
│   ├── data_loading.ipynb
│   ├── eda_analysis.ipynb
│   ├── data_cleaning.ipynb
│   └── sql_queries.ipynb
│
├── sql/
│   ├── schema.sql           # Database schema
│   └── queries.sql          # Analysis queries
│
├── dashboard/
│   └── customer_dashboard.pbix
│
├── presentation/
│   └── presentation.pdf
│
└── README.md
```

## Contact
For questions or feedback, please reach out via [LinkedIn](your-linkedin-url) or [Email](your-email@example.com)

## License
This project is open source and available under the MIT License.