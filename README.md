# 🚀 Multi-Agent Data Science System using Agno

## 📌 About the Project
This project is a multi-agent Data Science system built using Python and Agno. It demonstrates how multiple AI agents can collaborate to support different stages of a Data Science and Machine Learning workflow such as data loading, data understanding, visualization, and ML-related coding.

The project was developed as part of the course “AI Agents using Agno”. Sincere thanks to Nitish Sir for providing this learning opportunity.

---

## ⚙️ Requirements
- Python 3.13
- uv (Python package manager)

Install uv:
    pip install uv

---

## 📦 Dependencies Installation

Initialize the environment:
    uv init --python 3.13

Install required dependencies:
    uv add agno openai python-dotenv fastapi
    uv add fastapi["standard"] uvicorn
    uv add numpy pandas matplotlib seaborn scikit-learn pip
    uv add duckdb
    uv add sqlalchemy
    uv add ddgs

---

## 🔑 Environment Setup
Create a `.env` file in the project root and add:
    OPENAI_API_KEY=your_openai_api_key

---

## ▶️ Run the Project
    uv run app.py

---

## 📌 Author
Bhura  
Final-Year B.Tech (CSE) Student
