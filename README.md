<!--
**Hooray-Todd / Hooray-Todd** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->

<img src="./banner.svg" width="100%" alt="Hooray! Strange ideas, working pipelines.">

## About me

I'm **Alejo Soriano**, a **data engineer in training** based in Peru. I'm learning to build pipelines that take data from messy sources and deliver it clean, modeled, and ready to use.

```yaml
name: Alejo Soriano
role: data engineer in training
location: Peru
focus: [pipelines, data modeling, data quality]
schedule: "@daily"
on_failure: learn_and_retry
on_success: hooray
```

**Why "Hooray-Todd"?** It's a nod to Todd Chavez from *BoJack Horseman*. His plans rarely go in a straight line, but they get somewhere. Pipelines are the same: sources break, schemas change, and the data still has to arrive.

## Tech stack

**Working with**

<p>
  <img src="./icons/sql.svg" width="92" alt="SQL">
  <img src="./icons/python.svg" width="92" alt="Python">
  <img src="./icons/databricks.svg" width="92" alt="Databricks">
  <img src="./icons/spark.svg" width="92" alt="PySpark">
  <img src="./icons/duckdb.svg" width="92" alt="DuckDB">
  <img src="./icons/git.svg" width="92" alt="Git">
  <img src="./icons/github.svg" width="92" alt="GitHub">
  <img src="./icons/linux.svg" width="92" alt="Linux">
</p>

**Up next**

<p>
  <img src="./icons/docker.svg" width="92" alt="Docker">
  <img src="./icons/airflow.svg" width="92" alt="Airflow">
</p>

## Engineering principles

```mermaid
flowchart LR
  A[Sources] --> B[Bronze<br/>raw]
  B --> C[Silver<br/>clean]
  C --> D[Gold<br/>modeled]
  D --> E[People<br/>who use it]
  style B fill:#C77B45,stroke:#8F4F26,color:#171A3D
  style C fill:#C9D1D6,stroke:#8E9AA1,color:#171A3D
  style D fill:#F5C543,stroke:#B98612,color:#171A3D
```

- **Keep raw data raw**, so any step can be rebuilt from the source.
- **Make runs repeatable:** running a pipeline twice should give the same result.
- **Check before gold:** nothing reaches the final layer without validation.

## Projects

| Pipeline | Goal | Status |
|:--|:--|:--|
| **Sales** | From raw files to a warehouse with facts and dimensions | Planned |
| **Formula 1** | From race data to tables ready for analysis | Planned |
| **Agro** | From field records to data a farm can act on | Planned |

## Beyond data

<p align="center">
  <img src="./cards/running.svg" width="400" alt="Running: first 6K in 2026, 10 to 12K in 2027, half marathon in 2028">
  <img src="./cards/chess.svg" width="400" alt="Chess: playing for fun, one move at a time">
</p>

<h2 align="center">Let's connect</h2>

<p align="center">
  <a href="mailto:alejandrosoriano.pe@gmail.com"><img src="./contact/email.svg" height="48" alt="Email me"></a>
  <a href="https://x.com/_AlejoSoriano_"><img src="./contact/x.svg" height="48" alt="Follow me on X"></a>
</p>
