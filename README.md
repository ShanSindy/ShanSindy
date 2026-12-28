<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/banner-narrow.svg">
  <img src="assets/banner-wide.svg" width="100%" alt="Shan Sindy. Software, data and healthcare technology. Nashville, Tennessee. An illustrated city skyline with an arched bridge and a small network of connected systems.">
</picture>
</p>

I build backend services, data pipelines and healthcare software with Python, TypeScript and PostgreSQL. I like practical problems where the records have to stay right: a message that arrives twice, a file with bad rows, a recommendation that a person should check before acting on it.

I work as a pharmacy technician and am looking for my first professional role in technology. The best way to reach me is [shansindy.tech@gmail.com](mailto:shansindy.tech@gmail.com).

## Projects

All are personal projects. The three applications use synthetic data only and are not production systems.

### [MediBridge](https://github.com/ShanSindy/medibridge-healthcare-platform)
How patient information moves between healthcare systems. It accepts HL7 v2 registration messages, manages patients, providers and appointments with role-based access, and serves records through a FHIR R4 read and search API.<br>
<sub>Python · FastAPI · PostgreSQL · React · TypeScript</sub>

### [DataFlowFoundry](https://github.com/ShanSindy/dataflowfoundry)
A batch data platform for a fictional retailer. It quarantines bad rows, builds a tested dimensional warehouse, reconciles totals against the source files and reports through dashboards.<br>
<sub>Python · PostgreSQL · dbt · Apache Airflow · Apache Superset</sub>

### [PharmaCortex](https://github.com/ShanSindy/pharmacortex)
Decision support for pharmacy inventory. It forecasts demand, estimates stockout and expiry risk, and proposes replenishment that a person accepts or rejects. An experimental local-model assistant is optional and off by default. It is not a medical device.<br>
<sub>Python · FastAPI · PostgreSQL · React · scikit-learn · Ollama</sub>

### [Developer portfolio](https://github.com/ShanSindy/shan-sindy-portfolio)
Project case studies, experience and education, with unit, browser and accessibility tests.<br>
<sub>React · TypeScript · Vite · Tailwind CSS · Playwright</sub>

## What I work with

| Area | Tools |
|---|---|
| Languages | Python, SQL, TypeScript, JavaScript |
| Applications | FastAPI, React, Vite, Tailwind CSS |
| Data | PostgreSQL, SQLAlchemy, Alembic, dbt, Airflow, Superset |
| Analysis | pandas, scikit-learn, statsmodels |
| Healthcare | HL7 v2, FHIR R4 |
| Quality and delivery | pytest, Vitest, Playwright, Ruff, mypy, Docker Compose, GitHub Actions |

## How I work

I work in focused pull requests with automated tests and CI. My editor is VS Code, and I use Git and the GitHub CLI. Claude Code does much of the implementation and ChatGPT helps with planning and review, inside written limits on what they may do.

- [Developer toolkit](TOOLKIT.md): what I use, what I have only tried or looked at, and who maintains it
- [Agent-assisted development](DEVELOPMENT.md): agents, skills, checks and their limits

My public pull requests so far are in my own repositories.

## Background

- **Pharmacy Technician, Vanderbilt University Medical Center** (January 2026 to present). I use Epic Willow in daily pharmacy operations. Received the Monroe Carell Jr. Children’s Hospital at Vanderbilt Pharmacy Credo Award, October 2026.
- **Team Lead, Metropolis Technologies** (November 2023 to August 2025). Transaction auditing and reconciliation, technical troubleshooting and team leadership.
- **B.S. Computer Science, Middle Tennessee State University** (May 2026).

<sub>My projects are independent and are not affiliated with or endorsed by any employer or software vendor named here.</sub>
