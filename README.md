# Customer Shopping Behavior Analysis

This project analyzes customer shopping behavior using Python and visualizes the findings using Power BI. It involves data cleaning, transformation, and database integration using Jupyter Notebook.

## 📂 Project Structure

- `customer_shopping.ipynb`: The main Jupyter Notebook containing the data analysis, cleaning, and database loading scripts.
- `customer_shopping_behavior.csv`: The dataset used for analysis.
- `Customer_Behaviour.pbix`: The Power BI dashboard containing interactive visualizations of the customer data.
- `consumer-behavior.png`: An image related to the consumer behavior dashboard or analysis.
- `requirements.txt`: List of Python dependencies required to run the notebook.

## 🛠️ Tools & Technologies

- **Python**: Data Cleaning and Transformation (`pandas`).
- **Database**: `SQLAlchemy` for ORM, `PyMySQL` & `psycopg2` for connecting to MySQL and PostgreSQL databases.
- **Data Visualization**: **Power BI** for creating the interactive dashboard.

## 📊 Workflow

1. **Data Ingestion**: The raw CSV dataset is loaded into a pandas DataFrame.
2. **Data Cleaning & Preprocessing**:
   - Handled missing values (e.g., in `Review Rating` by filling with the median).
   - Standardized column names for consistency (converted to `snake_case`).
3. **Feature Engineering**:
   - Categorized customers into `age_group`s (Young Adult, Adult, Middle-aged, Senior) using quantiles.
   - Converted the categorical `frequency_of_purchases` into a numeric feature: `purchase_frequency_days`.
   - Dropped redundant columns like `promo_code_used` after checking correlation with `discount_applied`.
4. **Database Integration**:
   - The cleaned dataset is exported and loaded directly into a SQL database (MySQL/PostgreSQL) using `sqlalchemy` and the pandas `to_sql` function.
5. **Dashboarding**:
   - The processed data is connected to a Power BI report (`Customer_Behaviour.pbix`) for interactive insight generation.

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone <your-repo-url>
   cd <your-repository-directory>
   ```

2. Create a virtual environment and install the dependencies:
   ```bash
   python -m venv .venv
   
   # For Windows:
   .venv\Scripts\activate
   # For macOS/Linux:
   source .venv/bin/activate
   
   pip install -r requirements.txt
   ```

3. Open the Jupyter Notebook to view and run the analysis:
   ```bash
   jupyter notebook customer_shopping.ipynb
   ```
   *(Note: To run the database export cells at the end of the notebook, you will need to update the username, password, host, and database name connection strings to point to your local MySQL or PostgreSQL instance).*

4. View the Power BI Dashboard:
   - Double-click `Customer_Behaviour.pbix` to open it in Power BI Desktop and review the visualizations.
