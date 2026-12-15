<!-- BANNER -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00A3FF,50:1E1E1E,100:FF8C00&height=210&section=header&text=Mohammed%20Bakr%20Alsubhi&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=35&desc=Data%20Engineer%20%7C%20Data%20Analyst&descAlignY=58&descSize=18" width="100%" />
</div>

<!-- TYPING HEADER -->
<div align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3200&pause=900&color=00A3FF&center=true&vCenter=true&width=700&lines=I+don't+just+build+dashboards+%E2%80%94+I+build+the+data+infrastructure+that+powers+them.;SQL+Server+%7C+Python+%7C+dbt+%7C+Airflow+%7C+Docker+%7C+Power+BI;Designing+Reliable+ETL%2FELT+Pipelines+%26+Star+Schemas;Turning+Scattered+Operational+Data+into+a+Single+Source+of+Truth." alt="Typing SVG" />
  </a>
</div>

<!-- SOCIAL & CONTACT BADGES -->
<div align="center">
  <a href="https://www.linkedin.com/in/mohammed-alsubhi2/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="mailto:Malsuubhi@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
  <a href="https://github.com/Mohammed-alsubhii">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" />
  </a>
  <img src="https://img.shields.io/badge/Riyadh,%20Saudi%20Arabia-006C35?style=for-the-badge&logo=googlemaps&logoColor=white" />
</div>

<br/>

<!-- ABOUT ME -->
## 👨‍💻 About Me

> **"I don't just build dashboards — I build the data infrastructure that powers them."**

I'm a **Data Engineer & Data Analyst** with **3+ years of experience** in operational analytics, logistics, and supply chain within the **construction and contracting sector**.

I specialize in designing **centralized SQL Server repositories**, engineering **automated ETL/ELT pipelines**, and modeling scalable **Star Schemas** and **KPI datasets** so insights are reliable, governed, and fast. My background in **networking (TCP/IP, Linux, SNMP)** gives me a unique infrastructure-first mindset for building secure, observable, and resilient data pipelines.

- 🔭 Currently building **End-to-End Medallion Architectures** with **SQL Server, dbt, Apache Airflow, Docker & Power BI**
- 🧠 Expanding into **Predictive Maintenance & ML Anomaly Detection** in production pipelines
- 🎯 Open to **Data Engineering / Data Analyst** roles in **Riyadh, Saudi Arabia**
- 📫 Reach me at: **Malsuubhi@gmail.com**

---

<!-- TECH STACK -->
## 🛠️ Tech Stack & Tools

<div align="center">

### 🗄️ Data Engineering & Orchestration
<img src="https://img.shields.io/badge/Microsoft%20SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" />
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/dbt-FF694B?style=for-the-badge&logo=dbt&logoColor=white" />
<img src="https://img.shields.io/badge/Apache%20Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
<img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
<img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" />
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" />

### 📊 Analytics & Business Intelligence
<img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" />
<img src="https://img.shields.io/badge/DAX-005C84?style=for-the-badge&logo=powerbi&logoColor=white" />
<img src="https://img.shields.io/badge/Power%20Query-742774?style=for-the-badge&logo=microsoft&logoColor=white" />
<img src="https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" />

### ⚙️ Infrastructure & Systems
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" />
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" />
<img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" />
<img src="https://img.shields.io/badge/TCP%2FIP-2C3E50?style=for-the-badge&logo=cisco&logoColor=white" />
<img src="https://img.shields.io/badge/SNMP-4B6584?style=for-the-badge&logo=wireshark&logoColor=white" />

</div>

---

<!-- FEATURED PROJECT -->
## 🚀 Featured Project

### 🚚 Fleet & Operations Intelligence Platform
**End-to-End Data Engineering & Analytics Platform** consolidating scattered fleet and operational data (Excel + REST APIs) into a centralized **SQL Server Data Warehouse** using the **Medallion Architecture (Bronze → Silver → Gold)**.

```mermaid
flowchart LR
    A[Excel Fuel Data] --> C[Python Ingestion<br/>Pandas & SQLAlchemy]
    B[Weather REST API] --> C
    C --> D[(Bronze Layer<br/>Raw SQL Server)]
    D --> E[dbt Silver<br/>Cleaning & Tests]
    E --> F[dbt Gold<br/>Star Schema]
    F --> G[ML Anomaly Detection<br/>Isolation Forest]
    F --> H[Power BI<br/>Executive Dashboard]
    G --> H
    I[Apache Airflow + Docker] -.-> C & E & F & G
