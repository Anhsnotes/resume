# Senior Data Engineer – Research and Development Infrastructure

- Company: Tesla
- Location: Austin, TX
- Type: Full Time – on site
- Start: 03/2025
- End: Present

## Accomplishments

- Designed and launched the company's first Historical CAPEX Executive Reporting dashboard, delivering a comprehensive view of billions in capital expenditure projects with trend analysis over time. Reduced reporting cycle by 97% (from monthly to daily), enabling executives to access timely insights for strategic, high-impact decision making.
- Architected and developed a data warehouse and pipelines managing 9 billion data points from the ground up using Airflow and dbt within 3 months and 1.5 headcounts, saving the team 6 months compared to internal IT timelines and 9 months compared to industry standards.
- Reduced construction scope-of-work classification from 1 hour to 30 seconds per scope (120x faster) by building an AI auto-classification pipeline that ingests purchase order notes, task descriptions, and scope context to power cross-project benchmarking at scale.
- Led Quantities initiatives bridging design and execution, treating quantities as the core data point that triggers action and the lowest commonality between operations. After 6 months interviewing and reviewing workflows across 7 organizations (BIM Engineer x4, Project Control x3, Project Manager x1, Construction Manager x1, Superintendent x1, Architecture Engineer x2, Foreman x1), secured executive buy-in for Package ID as the one shared data point, connecting operations across the 7 organizations with little to no disruption to current systems.
- Introduced the 3D model itself as part of the data structure for 5D data modeling, because construction is a very large product with complex workflows and high dependencies across tasks, so quantities and related schedule, cost, and execution data stay linked to the physical model rather than living only in disconnected spreadsheets or extracts. Reduced quantities extraction from 3 hours to 15 minutes per design package and enabled concurrent runs, so the team produces updated total quantities for the whole project daily.
- Captured quantity changes in real time and moved enterprise-level review cadence from quarterly or monthly to weekly, supporting timely insight and course correction. Previously, issues were mostly known only when work was finished or schedule and cost were already hit; the reviews now give leading visibility.
- Established a data quality framework to track progress, improve trust, and enable timely triaging—saving 4 hours per day for more than 200 project managers.
- Launched Tesla R&D's first chat-with-your-data product by connecting the Metrics Tables framework and rich metadata to a Large Language Model, enabling stakeholders to query live data in natural language with auto-generated charts and dashboard references—accelerating time-to-insight from days to minutes.
- Created a unified Metrics Tables framework that consolidated scattered metrics into a single governed layer with standardized definitions and documented lineage, eliminating duplicated logic and enabling plug-and-play portability across analytics use cases.
- Guided, trained, and mentored 5 data engineers on data governance and the modern data stack, driving a 50% improvement in productivity, quality, and efficiency by year-end.
- Developed a dashboarding system using Streamlit that supports version control, is scalable, technology-agnostic, and decoupled from costly proprietary software.
- Built a Data Scientist AI Agent powered by Anthropic Claude to accelerate exploratory data work across the internal team, enabling ad-hoc querying and on-demand HTML dashboard generation with a collaborative framework for incremental improvement and full version control—reducing ad-hoc analysis turnaround from 2–4 hours to minutes (90%+) and dashboard prototyping from days to under an hour.
- Enabled CI/CD pipeline for data engineers with rich metadata to support AI analyst initiative.
- Enabled dynamic historical reporting with logic update back fill capability.
