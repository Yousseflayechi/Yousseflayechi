<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:2C5364,100:00B4D8&height=220&section=header&text=Youssef%20Layechi&fontSize=54&fontColor=ffffff&fontAlignY=36&desc=Data%20Analyst%20Junior&descSize=20&descAlignY=58&animation=fadeIn" alt="Youssef Layechi, Data Analyst Junior" />

<img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&weight=600&size=20&duration=3200&pause=900&color=0891B2&center=true&vCenter=true&width=640&height=45&lines=SELECT+insights+FROM+raw_data;Python+%2B+SQL+%2B+Power+BI;Premier+poste+de+data+analyst+en+France" alt="SELECT insights FROM raw_data" />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Youssef_Layechi-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/yousseflayechi16/)
[![Email](https://img.shields.io/badge/Email-M'%C3%A9crire-0891B2?style=for-the-badge&logo=gmail&logoColor=white)](mailto:Yousseflayechi16@gmail.com)

</div>

## 👋 Bonjour, moi c'est Youssef

Titulaire d'un Master 2 en Data Engineer (ENESIA Paris), **je cherche mon premier poste de data analyst en France**, dans toutes les régions.

Je récupère, nettoie et analyse les données avec Python et SQL, puis je les présente clairement avec Power BI.

🇲🇦 Marocain · 🗣️ Français et anglais courants, arabe · ♟️ Joueur d'échecs

## 🚀 Mes projets

### 🗳️ [Tableau de bord électoral en temps réel](https://github.com/Yousseflayechi/project)

Des votes simulés arrivent en continu. Chacun est vérifié, compté, puis affiché par parti, département et minute. Les votes non conformes sont mis de côté avec le motif du rejet.

```mermaid
flowchart LR
    A[🗳️ Votes simulés] --> B[Kafka]
    B --> C{Validation Python}
    C -->|conforme| D[ksqlDB]
    C -->|rejeté| E[Motif du rejet]
    D --> F[(Cassandra)]
    F --> G[📊 Streamlit]
```

### 🛒 [Pipeline ETL de ventes](https://github.com/Yousseflayechi/tp)

Du fichier CSV aux indicateurs : nettoyage avec Pandas, calcul du chiffre d'affaires par mois et par catégorie, chargement dans PostgreSQL. Les tests Pytest sont lancés par GitHub Actions.

### 🗂️ [Application de gestion](https://github.com/Yousseflayechi/User-Information-Management-System)

Application de bureau Tkinter et PostgreSQL avec 12 modules (employés, clients, projets, factures...), pour consulter, ajouter, modifier et supprimer les données.

## 🧰 Mes outils

**Analyse**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-2C5364?style=flat-square)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-B45309?style=flat-square&logo=scikitlearn&logoColor=white)
![SAS](https://img.shields.io/badge/SAS-1D6FB8?style=flat-square)

**Visualisation**<br>
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square)
![DAX](https://img.shields.io/badge/DAX-F2C811?style=flat-square)
![Tableau](https://img.shields.io/badge/Tableau-1F5C99?style=flat-square)
![Streamlit](https://img.shields.io/badge/Streamlit-C93636?style=flat-square&logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white)

**Bases de données et pipelines**<br>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-31648C?style=flat-square&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-2F7D32?style=flat-square&logo=mongodb&logoColor=white)
![Cassandra](https://img.shields.io/badge/Cassandra-1287B1?style=flat-square&logo=apachecassandra&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)

**Autour du code**<br>
![Git](https://img.shields.io/badge/Git-C2391B?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-1F6FEB?style=flat-square&logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-1D63ED?style=flat-square&logo=docker&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A7C8C?style=flat-square&logo=pytest&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)
![Azure](https://img.shields.io/badge/Azure-0067B8?style=flat-square)
![Claude](https://img.shields.io/badge/Claude_%2B_MCP-B4532F?style=flat-square&logo=claude&logoColor=white)

<details>
<summary><b>🇬🇧 English version</b></summary>
<br>

Hi, I'm Youssef. I hold a Master's degree in data engineering (ENESIA Paris) and I'm looking for my first data analyst job, anywhere in France.

I collect, clean and analyse data with Python and SQL, then present it clearly in Power BI. I speak fluent French and English, plus Arabic.

- **[Real-time election dashboard](https://github.com/Yousseflayechi/project)**: simulated votes checked with Python and Kafka, counted with ksqlDB, stored in Cassandra and shown in Streamlit.
- **[Sales ETL pipeline](https://github.com/Yousseflayechi/tp)**: Pandas cleaning, revenue by month and category, PostgreSQL, and Pytest run by GitHub Actions.
- **[Management app](https://github.com/Yousseflayechi/User-Information-Management-System)**: a Tkinter and PostgreSQL desktop app with 12 modules.

</details>

<div align="center">

### 📬 Un poste, un projet ou une question ? [Écrivez-moi](mailto:Yousseflayechi16@gmail.com)

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:00B4D8,50:2C5364,100:0F2027&height=110&section=footer" alt="" />

</div>
