
# 🗄️ NL2SQL: Natural Language to SQL Query Assistant

## 📺 Project Overview

I developed this **Text-to-SQL** (Natural Language to SQL) system to bridge the gap between non-technical users and structured databases. Instead of writing complex queries, users can simply "talk" to their data in plain English. The AI interprets the intent, generates the SQL syntax, executes it, and narrates the results back to the user.

## 🧠 Core Architecture

The system utilizes a custom **SQL Chain** workflow:

1. **Dynamic Schema Mapping:** I implemented a logic that reads the database schema (tables, columns, types) and injects it into the LLM prompt as context.
2. **Logic Translation:** The LLM translates the natural language input into a syntactically correct SQL query.
3. **Secure Execution:** Queries are executed via SQLAlchemy, ensuring compatibility across different database engines.
4. **Insight Synthesis:** The raw data rows are converted back into conversational insights for a user-friendly experience.

## 🛠️ Tech Stack

* **Orchestration:** [LangChain](https://www.google.com/search?q=https://www.langchain.com/ "null") (SQL Database Chain).
* **LLM Integration:** Google Gemini-Pro and Llama 3 (via Groq) for high-speed reasoning.
* **Database Layer:** [SQLAlchemy](https://www.google.com/search?q=https://www.sqlalchemy.org/ "null") for agnostic database connectivity.
* **Frontend:** [Streamlit](https://www.google.com/search?q=https://streamlit.io/ "null") for the interactive web dashboard.
* **Environment Management:** Pipenv for deterministic dependency tracking.

## 🚀 Key Features

* **Zero-Setup Schema Detection:** The system automatically understands your table relationships without manual configuration.
* **Conversational Reporting:** Provides descriptive answers (e.g.,  *"Our highest revenue month was October"* ) instead of just showing a table.
* **Cross-Database Compatibility:** Built to support SQLite, MySQL, and PostgreSQL seamlessly.
* **Query Transparency:** Users can view the generated SQL code to verify the AI's logic.

## 📥 Getting Started

### 1. Environment Setup

Ensure you have Python 3.10+ installed. This project uses `pipenv` for dependency management:

```
pip install pipenv
pipenv install
pipenv shell
```

### 2. Configure API Keys

Create a `.env` file in the root directory and add your preferred provider:

```
GOOGLE_API_KEY=your_gemini_key_here
# OR
GROQ_API_KEY=your_groq_key_here
```

### 3. Launch the Application

Start the Streamlit server to access the dashboard:

```
streamlit run app.py
```

## 📖 Usage Example

* **Natural Language Input:** "Who are the top 3 performers in the sales team this quarter?"
* **Generated SQL:** `SELECT name, SUM(sales_amount) FROM employees GROUP BY name ORDER BY SUM(sales_amount) DESC LIMIT 3;`
* **AI Output:** "The top 3 performers are Sarah ($12k), John ($10.5k), and Mike ($9k).
