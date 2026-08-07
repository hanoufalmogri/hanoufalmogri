<div align="center">

<img src="banner.svg" alt="Hanouf Almogri" width="100%" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=21&duration=3000&pause=1000&color=B31E44&center=true&vCenter=true&width=700&lines=Building+reliable+data+systems+and+analytical+products;Every+figure+should+tie+back+to+another+figure;Fond+of+numbers+that+reconcile" alt="typing" />

<br/>

![Riyadh](https://img.shields.io/badge/Riyadh-B31E44?style=for-the-badge&logo=googlemaps&logoColor=white)
![Data Systems & Analytics](https://img.shields.io/badge/Data_Systems_&_Analytics-661B30?style=for-the-badge&logo=databricks&logoColor=white)
![Dal — Data Science & AI](https://img.shields.io/badge/Dal_%C2%B7_Data_Science_%26_AI-211A1D?style=for-the-badge&logo=github&logoColor=B31E44)
</div>

---

### About

I've liked numbers for an embarrassingly long time, financial ones especially. Every figure should tie back to another figure, and when it does not, there is usually a reason worth finding.
I build reliable data products across the data lifecycle: relational models, ingestion workflows, transformation layers, quality controls, and statistical analysis. My background in statistics shapes how I validate data and interpret results; my engineering work focuses on making those results trustworthy, reproducible, and useful.

---

### Three things I've built

> **🚑 Modeled ambulance response times for the Saudi Red Crescent** → [`SRCA-GP`](https://github.com/hanoufalmogri/SRCA-GP)
> Graduation project, King Saud University — first place for best graduation project in the Department of Statistics & Operations Research, and the Dean's Award for best scientific poster. 123,594 real emergency cases from Riyadh, under IRB approval. Welch's ANOVA with Games-Howell post-hoc and omega-squared effect sizes, confirmed against a multi-factor regression, then Ward's clustering to collapse 33 incident types into 4 operational groups. Incident type dominated — effect size 0.66, roughly triple dispatch level. Shipped as a Shiny app so a dispatcher can get a predicted response time for an actual scenario rather than a coefficient table. Code is public; the data cannot be.

<br/>

> **🧩 Turned a real operational process into a schema** → [`program-registration-schema`](https://github.com/hanoufalmogri/program-registration-schema)
> I run program operations at [Dal](https://github.com/daldata-ai), which first meant watching a workbook quietly lie to two teams: dates stored as serial numbers in some rows and text in others, so cohort filters had been silently dropping people, plus two formulas computing the same metric and *disagreeing*. So I modeled it properly — registration forms, applicants, tracks, applications, selection, placements. PostgreSQL · Drizzle ORM · real migrations, with integrity enforced in the database rather than in application code: foreign keys, indexes, and a composite unique on `(applicant_id, track_id)` so one applicant can't occupy the same track twice.

<br/>

> **🗄️ A financial data platform over 2.79M transactions** → [`OB-Financial-Analytics-Pipeline`](https://github.com/hanoufalmogri/OB-Financial-Analytics-Pipeline)
> Python ingestion → PostgreSQL raw layer → dbt staging → dimensional marts → analytics, with tests enforcing business invariants. Reviewed 13.3M source rows before deciding how to model the transaction fact table. Flagged probable duplicates for audit rather than deleting them, kept zero-amount rows because their meaning is ambiguous, and used a LEFT JOIN on incomplete fraud labels instead of silently dropping unlabeled transactions.

---

<div align="center">

### 🛠️ Stack

<img src="https://skillicons.dev/icons?i=postgres,python,ts,r,git&theme=dark" />

**Shipped with**
![SQL](https://img.shields.io/badge/SQL-B31E44?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-B31E44?style=flat-square)
![dbt](https://img.shields.io/badge/dbt-B31E44?style=flat-square)
![Dimensional Modeling](https://img.shields.io/badge/Dimensional_Modeling-B31E44?style=flat-square)
![Python](https://img.shields.io/badge/Python-B31E44?style=flat-square)
![Drizzle ORM](https://img.shields.io/badge/Drizzle_ORM-B31E44?style=flat-square)
![TypeScript](https://img.shields.io/badge/TypeScript-B31E44?style=flat-square)
![R / Shiny](https://img.shields.io/badge/R_%2F_Shiny-B31E44?style=flat-square)

**Learning next**
![Incremental Ingestion](https://img.shields.io/badge/Incremental_Ingestion-661B30?style=flat-square)
![Orchestration](https://img.shields.io/badge/Orchestration-661B30?style=flat-square)
![Idempotency & Backfills](https://img.shields.io/badge/Idempotency_%26_Backfills-661B30?style=flat-square)
![Data Contracts](https://img.shields.io/badge/Data_Contracts-661B30?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-661B30?style=flat-square)

<sub>Everything in the first row appears in a repo above. The second row is what my next project is for.</sub>

<br/>

### Reach me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/hanouf-almogri/)
[![Email](https://img.shields.io/badge/Email-B31E44?style=for-the-badge&logo=gmail&logoColor=white)](mailto:hanoufalmogri@gmail.com)

</div>
