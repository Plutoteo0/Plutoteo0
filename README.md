# Plutoteo0

## AI-Driven Developer | Data Engineering

Developer working across **data engineering**, **backend development** and **applied AI/ML**. I build end-to-end data pipelines and local AI systems.

Third-year Computer Science student (WSB Merito, Wrocław, Poland), graduating in 2027. **Seeking an internship or traineeship** in data engineering or AI/backend development.

---

## Data Engineering Project: NYC Mobility & Air Quality Pipeline
End-to-end data platform on **Microsoft Fabric**, built as the final project of the Itransition *Intern Data Engineer* course.
*   **Ingestion:** four public sources: NYC taxi trips (120M+ records), OpenAQ air quality, ECB exchange rates, World Bank GDP.
*   **Transformation:** **PySpark** and Delta tables in a **Bronze → Silver → Gold** medallion architecture; invalid records are flagged rather than deleted, and each load is reconciled (Bronze = Silver + rejected).
*   **Serving:** Gold **star schema** in a Fabric Warehouse and **Power BI** reports.
*   **Integrations:** data quality checks with **Great Expectations** delivered to **Telegram**; weather pipeline into **TimescaleDB** with a **Grafana** dashboard (Docker Compose).

Repository: [nyc-mobility-air-quality-pipeline](https://github.com/Plutoteo0/nyc-mobility-air-quality-pipeline)

---

## AI Project: Django Smart Mentor
Local AI assistant based on a custom RAG (Retrieval-Augmented Generation) system:
*   Scrapes the official Django documentation with `BeautifulSoup4`.
*   Builds a vector knowledge base from the processed data.
*   Runs **Llama 3.2** via Ollama, accelerated by **NVIDIA CUDA** on a local RTX 4060.
*   Next step: FastAPI backend and React Native mobile interface.

---

## Tech Stack

**Data Engineering:**
`Python` `SQL` `PySpark` `Microsoft Fabric` `Delta Lake` `Power BI` `Great Expectations` `TimescaleDB` `Grafana` `Docker Compose`

**AI & ML:**
`PyTorch (CUDA)` `Sentence-Transformers` `RAG Systems` `Ollama` `Web Scraping (BS4)`

**Web Development:**
`HTML5` `CSS3` `JavaScript (ES6+)` `FastAPI (Learning)` `React Native (Learning)`

**Tools:**
`Git` `GitHub` `Docker` `Anaconda` `VS Code` `Linux/Windows/macOS`

---

## Goals
*   Secure an internship or traineeship in data engineering or AI/backend development.
*   Deepen data engineering skills: orchestration, pipeline testing, cloud platforms.
*   Deploy a RAG system with a dedicated API.
*   Build a cross-platform mobile app in React Native.

---

## Contact

*   **Email:** [plutoteo0@gmail.com](mailto:plutoteo0@gmail.com)
*   **Telegram:** [@Lonely_Yak](https://t.me/Lonely_Yak)
*   **GitHub:** [github.com/Plutoteo0](https://github.com/Plutoteo0)
