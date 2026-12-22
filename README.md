# Warley Xavier

**AI Engineer & Data Scientist** · Belo Horizonte, Brazil · [LinkedIn](https://www.linkedin.com/in/warley-xavier-a8b8811b7/)

Building production multi-agent systems, RAG pipelines, and applied ML — from statistical validation to measurable business impact. I design reliable, testable AI systems grounded in software engineering (Clean Architecture, FastAPI, Docker) and quantitative evaluation. Background in Control & Automation Engineering (UFMG), bridging applied research and production delivery.

## Production Impact

*Proprietary systems (private code).*

- **Auto insurance sales chatbot** *(Router, 5+ agents)* — Built in Python with the OpenAI SDK (no orchestration framework) and custom keyword-based RAG. Reached ~5.2% conversion in v1 vs. ~4.5% commercial team benchmark.
- **Customer loyalty chatbot** *(Supervisor)* — Built with LangGraph and LangChain on WhatsApp; accounted for ~70% of customer gift redemptions in the latest analysis.

## Featured Projects

- **[insurance-claims-multiagent-rag](https://github.com/wrlxavier/insurance-claims-multiagent-rag)** *(active dev)* — Multi-agent claims assistant over 1,700+ pages of real Brazilian auto policies (SUSEP). LangGraph conditional graph, hybrid RAG with reranking, and human-in-the-loop.
  - **Evidence:** Statistically validated PDF extraction, pre-retrieval golden set, public milestones & PRs.
- **[wifi-csi-presence-detection](https://github.com/wrlxavier/wifi-csi-presence-detection)** *(UFMG thesis, 2026)* — Device-free occupancy detection via Wi-Fi CSI (2× ESP32-S3, 162 subcarriers, HT40). 1,200 balanced windows and 648 statistical features from a single residential room.
  - **Evidence:** Binary LDA (Cohen's *d* = 12.64), 3-class separability · [Zenodo dataset](https://zenodo.org/records/23960575) · submitted to SBrT 2026.
- **[fastapi-clean-architecture-api](https://github.com/wrlxavier/fastapi-clean-architecture-api)** — Pure software-design backend showcasing the same principles applied to AI systems: Clean Architecture, PostgreSQL, Docker Compose, and Nginx.
  - **Evidence:** Automated tests, type checking, and containerized setup.

## Core Stack

- **AI & Agents:** LangGraph (state persistence, human-in-the-loop), LangChain, OpenAI SDK, Router & Supervisor.
- **RAG & Retrieval:** Hybrid search, pgvector, reranking, custom keyword-based RAG.
- **Data Science & ML:** Python, SQL, statistical validation & EDA, classical ML / LDA, Deep Learning, Grafana, Streamlit.
- **Backend & Infra:** FastAPI, Clean Architecture, PostgreSQL, Redis (async/cache), Docker, Docker Compose, Nginx.
