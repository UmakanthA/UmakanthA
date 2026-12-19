<h1 align="center">Hey, I'm Uma 👋</h1>
<h3 align="center">Solutions Architect & Data Engineer · I build data platforms for energy, healthcare and banking</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/umakanth1997"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://medium.com/@aumakanth97"><img src="https://img.shields.io/badge/Medium-000000?style=for-the-badge&logo=medium&logoColor=white" alt="Medium"/></a>
  <a href="https://github.com/UmakanthA/3d-portfolio/blob/main/public/Umakanth_Ayalasomayajula_Resume.pdf"><img src="https://img.shields.io/badge/Resume-1F4E79?style=for-the-badge&logo=readdotcv&logoColor=white" alt="Resume"/></a>
  <!-- Uncomment once the portfolio is live on Vercel:
  <a href="https://YOUR-PORTFOLIO.vercel.app"><img src="https://img.shields.io/badge/Portfolio-111111?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
  -->
  <img src="https://img.shields.io/badge/Bay%20Area,%20CA-555555?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Bay Area, CA"/>
</p>

---

### 🧭 About me

I've spent **5+ years** building the data plumbing behind industries where getting it wrong matters: power grids, hospitals and banks.

These days I'm a **Solutions Architect at [Squadron Data](https://www.squadrondata.com)**, a Snowflake partner. I design cloud platforms that pull data out of legacy systems (SQL Server, Oracle, AS/400 cores, EHRs), land it in Snowflake, and lock it down so that the right people, and the right AI agents, see only what they should.

- 🚆 Right now: moving a Class I railroad's data products from Coalesce to **dbt**, with AI-assisted builds in Cortex Code
- ⚡ Before that: streaming **~150M smart-meter records a day** for a large electric cooperative
- 🔐 Obsessed with: Snowflake RBAC, masking policies and least-privilege access for LLM agents
- 🏥 Background in: HL7/FHIR, Epic and HIPAA-compliant clinical data
- 🎓 M.P.S. Data Science, **UMBC** · B.E. Mechanical Engineering, VTU
- 🤔 Professional overthinker of *who-can-see-what*
- 💬 Ask me about: CDC pipelines, medallion architecture, Azure Private Link and Snowflake Cortex AI

---

### 🏗️ What I've built

| Project | What it does | Impact | Stack |
|---|---|---|---|
| **Coalesce → dbt Modernization** · Class I freight railroad | Proof of concept setting the path to move close to 1,000 data products from Coalesce to dbt on Snowflake, plus Cortex Code skills that turn handovers into tested dbt builds | Parity accepted by client reviewers; 24 governance rules automated as tests; load code cut from 252 to 70 lines | dbt 2.0, Snowflake, Cortex Code, GitHub Actions |
| **Investment Data Platform** · NASDAQ-listed asset manager | Consolidated a legacy investment system and an AWS analytics environment onto one governed platform; built the production Bronze layer | Four-tier RBAC and three-layer PII masking mapped to GLBA/SEC | Snowflake RBAC, masking & row access policies |
| **Smart Meter Data Platform** · electric cooperative, 300K+ members | Incremental and snapshot pipelines from SQL Server/Oracle into Snowflake, CDC through Change Tracking, Azure Private Link to SPCS | ~150M records/day; latency cut **from hours to minutes** | Snowflake, OpenFlow/NiFi, SPCS, Azure |
| **Core Banking Data Platform** · $8.5B community bank | Ingests Jack Henry SilverLake (AS/400) extracts into a Bronze/Silver/Gold medallion in Snowflake | The bank's first structured analytics platform for core banking data | Snowflake, SQL, dbt |
| **Clinical Data Lake** · healthcare | S3/Athena data lake with ETL from Epic and Cerner, using HL7/FHIR exchange | **+40%** data accessibility, **99.9%** accuracy, **−30%** integration time | AWS, NiFi, Airflow, Kafka, Databricks |
| **Real-Time Fraud Detection** · banking | Streaming detection of fraudulent transactions | Flags fraud in near real time | Kafka, Spark Structured Streaming |
| **AI Compliance Monitor** | LLM agent that watches vendor policies and RSS feeds for compliance changes | Automates regulatory monitoring | n8n, LangChain, LLMs |
| **Smile Detection CNN** | Multi-label facial-expression classifier | **85%** accuracy at ~15 FPS | Python, TensorFlow |

---

### 🛠️ Tech stack

**Platforms**
<p>
  <img src="https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white"/>
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white"/>
  <img src="https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white"/>
  <img src="https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white"/>
  <img src="https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white"/>
</p>

**Pipelines & orchestration**
<p>
  <img src="https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white"/>
  <img src="https://img.shields.io/badge/Apache%20Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white"/>
  <img src="https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white"/>
  <img src="https://img.shields.io/badge/NiFi%20%2F%20OpenFlow-728E9B?style=flat-square&logo=apache&logoColor=white"/>
  <img src="https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white"/>
</p>

**Languages & data**
<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white"/>
  <img src="https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white"/>
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white"/>
  <img src="https://img.shields.io/badge/HL7%20%2F%20FHIR-E44D26?style=flat-square&logo=fhir&logoColor=white"/>
</p>

**DevOps & BI**
<p>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white"/>
  <img src="https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white"/>
  <img src="https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white"/>
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black"/>
</p>

---

### 🏅 Certifications & recognition

- ❄️ **SnowPro Core** · **SnowPro Specialty: Gen AI** · **Snowflake Cortex Code Champion**
- 🏥 **Epic** certified
- 🏆 Infosys TSG Award 2021 (3rd place, Business Process Automation)
- 🧑‍⚖️ Hackathon judge, 2026: **HackMIT** · **HackHarvard** · **HackGT** · **HackUMBC**

---

### ✍️ Writing

- [**Agent-Aware Data Masking in Snowflake: Testing `IS_AGENT_ACTIVATED` and `POLICY_CONTEXT`**](https://medium.com/@aumakanth97/agent-aware-data-masking-in-snowflake-testing-is-agent-activated-and-policy-context-006646be54e0)
  <br/><sub>How to make Snowflake masking policies behave differently when an AI agent, not a human, is running the query.</sub>

<a href="https://medium.com/@aumakanth97"><img src="https://img.shields.io/badge/More%20on%20Medium-000000?style=flat-square&logo=medium&logoColor=white" alt="Medium"/></a>

---

### 📊 GitHub stats

<p>
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=UmakanthA&show_icons=true&hide_border=true&theme=tokyonight"/>
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=UmakanthA&layout=compact&hide_border=true&theme=tokyonight"/>
</p>

<p align="center"><i>Always happy to talk data platforms, governance, or your next hackathon. Say hi on LinkedIn!</i></p>
