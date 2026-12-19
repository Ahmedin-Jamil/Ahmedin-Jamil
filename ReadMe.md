<img alt="Jamil Alamin Ahmedin | Junior Software &amp; Business Systems Developer" src="./assets/header.svg" width="100%" />

<p align="left">
  <a href="https://linkedin.com/in/jamil-alamin-ahmedin"><strong>LinkedIn</strong></a> &nbsp;·&nbsp;
  <a href="mailto:jamil.al.amin1100@gmail.com"><strong>Email</strong></a> &nbsp;·&nbsp;
  <a href="https://app.powerbi.com/view?r=eyJrIjoiZTVlNGM5NGItMWEwNS00OTIyLWE5YzAtODE4MjRiZGJiMjJiIiwidCI6ImE1MTVlN2M0LThjZjctNGY5Ny1iMjNiLTk2NDkxNjQ1ZjdmMCIsImMiOjEwfQ%3D%3D&pageName=d4a6a347acce1b28d049"><strong>Live ERP Finance Control Tower (Power BI)</strong></a>
</p>

---

### About

I am an Information Technology graduate (**B.S. in Information Technology, Enterprise Resource Planning Track**, University of the Cordilleras) based in Jeddah, Saudi Arabia.

My background starts with how companies run core operations across sales, reservations, procurement, inventory, and finance. From there, I work across the application and data layer: web and backend development (**Python, JavaScript, React, Node.js/Express**), ERP & business systems (**SAP, Odoo**), relational databases and cloud data pipelines (**SQL, PostgreSQL, Azure Databricks, Kafka, dbt**), Business Intelligence (**Power BI**), and applied AI integration.

I focus on building reliable business applications, clean reporting models, and grounded AI workflows that streamline daily operations and strengthen financial controls.

---

### Core Business Systems & ERP Projects

| Project | Problem Solved & Overview | Stack |
| :-- | :-- | :-- |
| **[ERP Procure-to-Pay (P2P) & Finance Control System](https://github.com/Ahmedin-Jamil/gulf-erp-p2p-finance-control)**<br/><sub>Odoo 17 ERP + PostgreSQL Medallion DW & Power BI `.pbip` · [Live Dashboard](https://app.powerbi.com/view?r=eyJrIjoiZTVlNGM5NGItMWEwNS00OTIyLWE5YzAtODE4MjRiZGJiMjJiIiwidCI6ImE1MTVlN2M0LThjZjctNGY5Ny1iMjNiLTk2NDkxNjQ1ZjdmMCIsImMiOjEwfQ%3D%3D&pageName=d4a6a347acce1b28d049)</sub> | Two pipelines sharing one PostgreSQL Bronze/Silver/Gold audit engine (`7 / 7` SQL checks): a local Docker **Odoo 17 ERP** lab (`XML-RPC API`, 15% VAT, `>25k SAR` approval gate) and a 5,539-row batch stress-test dataset powering the published Power BI dashboard to catch unapproved POs, short deliveries, price overcharges, and duplicate bills. | `Odoo 17 (XML-RPC)` `PostgreSQL` `Python` `Power BI (.pbip)` `DAX` `Docker` |
| **Baguio Pet Boarding System**<br/><sub>Capstone · Live Business Adoption (Signed Certificate of Acceptance)</sub> | Replaced fragmented social-media messages, Google Forms, and paper agreements with a unified web reservation platform for Daycare, Overnight, and Grooming services (multi-step booking, digital agreements, email alerts, support chatbot, admin dashboard; `6.54 / 7.00` USE usability score). | `React.js` `Node.js` `Express.js` `PostgreSQL` |
| **AI Student Support Platform**<br/><sub>Internship · Office of Student Affairs Services (OSAS)</sub> | Replaced manual inquiry sorting with a structured student support platform on Supabase/PostgreSQL and Hugging Face urgency detection so critical student concerns alert staff immediately instead of sitting in a general inbox. | `PostgreSQL` `Supabase` `Hugging Face` `REST APIs` |
| **Real-Time AI Workflow & Inquiry Service**<br/><sub>Private Repository</sub> | Automated voice and inquiry-handling service preventing missed customer requests during peak or after-hours periods, separating FastAPI domain validation from a low-latency Rust streaming gateway, PostgreSQL RLS, and strict read/scope guardrails. | `Python (FastAPI)` `Rust` `Gemini API` `PostgreSQL` `Next.js` |

---

### Data Engineering & Cloud Pipeline Projects

| Project | Architecture & Pipeline Scope | Stack |
| :-- | :-- | :-- |
| **[Azure E-Commerce Data Lakehouse](https://github.com/Ahmedin-Jamil/Azure-EcommerceProject)**<br/><sub>Cloud Medallion Pipeline</sub> | End-to-end cloud Medallion pipeline (`Bronze -> Silver -> Gold`) ingesting raw Olist e-commerce transactions through Azure Data Factory and ADLS Gen2, transforming data in Azure Databricks, and serving analytics via Synapse and Power BI. | `Azure Data Factory` `ADLS Gen2` `Azure Databricks` `Azure Synapse` `Power BI` |
| **[ERP & CRM Wholesale Data Lakehouse](https://github.com/Ahmedin-Jamil/Databricks_Jamil-1)**<br/><sub>Multi-Source Lakehouse Lab</sub> | Integrates multi-source ERP (customers, products) and CRM (orders, line items) wholesale datasets into cleaned, analytics-ready dimensional models on Azure Databricks. | `Azure Databricks` `PySpark` `Spark SQL` `Medallion Architecture` |
| **[Real-Time Stock Market Data Pipeline](https://github.com/Ahmedin-Jamil/real-time-stocks-mds)**<br/><sub>Streaming & Modern Data Stack</sub> | Automated streaming pipeline ingesting live market quotes through Apache Kafka, orchestrating loads into Snowflake with Apache Airflow, and running `dbt` transformations for Power BI reporting. | `Apache Kafka` `Airflow` `Snowflake` `dbt` `Python` `Power BI` |
| **[Red Sea Retail & Supply Chain BI](https://github.com/Ahmedin-Jamil/Redsea-Retail-Supply-Chain-BI)**<br/><sub>Retail & Logistics Analytics</sub> | Retail and supply-chain reporting model analyzing inventory movement, supplier fulfillment, and regional margin performance. | `SQL` `Power BI` `DAX` `Supply Chain KPIs` |

---

### Technical Stack

| Domain | Tools & Technologies |
| :-- | :-- |
| **Backend & Web Development** | Python (FastAPI), JavaScript (React.js, Next.js, Node.js, Express.js), REST & XML-RPC APIs, Rust, Git, Docker |
| **Enterprise Systems (ERP)** | Enterprise Resource Planning (ERP), SAP ERP (S/4HANA Concepts, Fiori, SAP Analytics Cloud), Odoo 17 Community, P2P / O2C / R2R |
| **Databases & Business Intelligence** | SQL, PostgreSQL, Supabase, Database Design, Kimball Star Schema, Microsoft Power BI (`.pbip` TMDL, DAX, Power Query), Excel |
| **Data Engineering & Cloud Pipelines** | Medallion Architecture, Azure Data Factory, ADLS Gen2, Azure Databricks (PySpark, Spark SQL), Apache Kafka, Airflow, Snowflake, dbt |
| **Applied AI & Quality** | Google Gemini API, Hugging Face APIs, Grounded AI Guardrails, Automated SQL Reconciliation & Testing |

---

### Experience

**AI & Full Stack Developer Intern** · Office of Student Affairs Services (OSAS), University of the Cordilleras<br/>
<sub>Oct 2025 – Dec 2025 · Baguio City, Philippines</sub>

- Built an internal Student Support web platform backed by Supabase (PostgreSQL) to replace scattered manual intake with centralized inquiry and case tracking.
- Integrated Hugging Face APIs to detect urgent student concerns and trigger instant staff alerts, preventing critical cases from sitting unnoticed in a general inbox.
- Analyzed daily intake bottlenecks and delivered workflow improvements that reduced manual sorting effort; awarded a **Certificate of Appreciation**.

**IT Support Volunteer** · Student-Course-Teacher Evaluation, University of the Cordilleras<br/>
<sub>Nov 2025 · Baguio City, Philippines</sub>

- Resolved frontline workstation and application issues across academic faculties during live university-wide evaluations, keeping data collection running smoothly.

---

### Education & Training

**B.S. in Information Technology · Enterprise Resource Planning (ERP) Track**<br/>
University of the Cordilleras · Graduated December 2025<br/>
<sub>Coursework: Enterprise Business Processes (P2P, O2C, R2R), SAP Configuration (Fiori, ABAP), Relational Database Systems (SQL), Web Application Development, Object-Oriented Programming, Systems Integration</sub>

**Training & Achievements**
- **[Associate Data Engineer in SQL](https://www.datacamp.com/completed/statement-of-accomplishment/track/38d09c8bec7ccf8341dde674ccc35ccfed0ba263)** · DataCamp *(Aug 2026)*
- **Building a Modern Data Warehouse Bootcamp** · Udemy *(Apr 2026)*
- **Complete Guide to Power BI for Data Analysts** · LinkedIn *(Nov 2025)*
- **Introducing Joule Studio (`AIJ200`) & SAP Analytics Cloud** · SAP Learning *(2024–2026)*

---

Open to opportunities in **Software & Business Systems Development, ERP (SAP / Odoo), Data & Business Intelligence, and Applied AI**. Connect on [LinkedIn](https://linkedin.com/in/jamil-alamin-ahmedin) or via [email](mailto:jamil.al.amin1100@gmail.com).
