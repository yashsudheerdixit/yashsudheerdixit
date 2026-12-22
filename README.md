# Hi, I'm Yash Sudheer Dixit 👋

Portfolio: [yashsudheerdixit.github.io](https://yashsudheerdixit.github.io) · LinkedIn: [yashsudheerdixit](https://www.linkedin.com/in/yashsudheerdixit/)

### Software, Applied AI & Systems/Networking Engineer — C++20 Data Planes, L3/L4 Linux Networking, K3s Observability, Full-Stack & Production LLM/Data Systems

[![LinkedIn](https://img.shields.io/badge/LinkedIn-yashsudheerdixit-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yashsudheerdixit)
[![Email](https://img.shields.io/badge/Email-yashsudhirdixit16%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:yashsudhirdixit16@gmail.com)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0007--2783--0337-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0007-2783-0337)
[![NightReel](https://img.shields.io/badge/Live_Demo-NightReel-6366F1?style=flat-square&logo=render&logoColor=white)](https://nightreel.onrender.com)
[![Sentinel QE](https://img.shields.io/badge/Live_Dashboard-Sentinel_QE-0EA5E9?style=flat-square&logo=githubpages&logoColor=white)](https://yashsudheerdixit.github.io/sentinel-qe-framework/)

---

### 👨‍💻 About Me

- 🎓 **B.Tech in CSE (Artificial Intelligence)** graduate — *G.H. Raisoni College of Engineering, Nagpur (June 2026)*
- 💼 **Ex-Full Stack Developer Intern** at **SS Infotech Pvt. Ltd.** *(Dec 2025 – May 2026)* — engineered production RESTful APIs and full-stack web modules (`React`, `Node.js`, `Express.js`, `MongoDB`) with pre-release regression checks and technical documentation
- 🛠️ **Independent Engineering Labs:** Build and benchmark systems/networking projects across C++20 LPM routing, FRRouting OSPF/eBGP Containerlab topologies, K3s `NetworkPolicy`/Prometheus observability, Linux `netns`/`tc netem` fault diagnostics, plus Applied AI (`FastAPI`, RAG eval), QA automation (`Playwright`, `k6`), and PySpark/SQL pipelines
- 📄 **Published AI Researcher (ICCCNet 2026) & McKinsey Forward Program Alumni** — co-authored *"Brain Box"* ([ORCID](https://orcid.org/0009-0007-2783-0337)); Team Captain at Capgemini AgentifAI Buildathon
- 📫 **Open to Software, Systems/Networking, SRE, QA Automation & AI/Data Engineer roles** — reach out at **[yashsudhirdixit16@gmail.com](mailto:yashsudhirdixit16@gmail.com)**

---

### 🌐 Systems, Networking & Linux Infrastructure

| Project | Highlights & Measured Benchmarks | Tech Stack | Repo |
| :--- | :--- | :--- | :--- |
| **[cpp-packet-lpm-engine](https://github.com/yashsudheerdixit/cpp-packet-lpm-engine)** | Zero-dependency C++20 L2–L4 `.pcap` parser (IPv4 options, checksum validation, strict-aliasing safe) + binary Radix Trie LPM (**50,000** routes / **1,000,000** lookups in **`152.16 ns/lookup`**, **`6.57 MLPS`**); `ASan`/`UBSan` clean + GDB debugging walkthrough | `C++20` `CMake` `ASan/UBSan` `GDB` `CTest` | [Code](https://github.com/yashsudheerdixit/cpp-packet-lpm-engine) |
| **[l3-routing-telemetry-lab](https://github.com/yashsudheerdixit/l3-routing-telemetry-lab)** | 3-router FRRouting OSPF Area 0 (`1s`/`4s` hellos) + eBGP (`AS 65001–65003`) Containerlab triangle (`6/6` BGP Established, `6/6` OSPF Full); stdlib Python telemetry collector + **`244.38 ms`** link-flap failover recovery + `python -m pdb` workflow | `FRRouting` `BGP` `OSPF` `Containerlab` `Python` `Pytest` | [Code](https://github.com/yashsudheerdixit/l3-routing-telemetry-lab) |
| **[linux-tcp-fault-diagnostics](https://github.com/yashsudheerdixit/linux-tcp-fault-diagnostics)** | Isolated `ip netns` (`ns-client` ↔ `ns-server`) + `tc netem` fault injection measuring **`56,070.70 Mbps`** baseline → **`9,226.45 Mbps`** (`30,805` retransmits @ 2% loss) → **`8.91 Mbps`** (`53.26 ms` BDP-limited @ 50ms delay) → asymmetric MTU PMTU blackhole triage | `Linux netns` `tc netem` `iperf3` `Python` `Pytest` | [Code](https://github.com/yashsudheerdixit/linux-tcp-fault-diagnostics) |
| **[k3s-linux-telemetry-lab](https://github.com/yashsudheerdixit/k3s-linux-telemetry-lab)** | 2-node K3s cluster (`v1.35.5+k3s1`) with default-deny L3/L4 `NetworkPolicy` isolation, Prometheus + Grafana provisioning, graceful PID 1 `SIGTERM` teardown, and **`3,500.53 ms`** pod-deletion MTTR recovery (`Healthy=True`, `4.75 ms` p95) | `K3s` `NetworkPolicy` `Prometheus` `Grafana` `Bash` `Python` | [Code](https://github.com/yashsudheerdixit/k3s-linux-telemetry-lab) |
| **[netconf-config-drift-agent](https://github.com/yashsudheerdixit/netconf-config-drift-agent)** | Intent-based golden-config auditor (`golden_state.yaml`) against live `frrouting/frr` `vtysh` JSON; detected 3 injected drifts (`690.69 ms`) and executed 8 idempotent rollback commands (**`892.23 ms`**) to restore `COMPLIANT (0 drift)` | `FRRouting` `Python` `YAML` `Pytest` `Docker` | [Code](https://github.com/yashsudheerdixit/netconf-config-drift-agent) |

---

### 🚀 Applied AI, Full-Stack & Quality Engineering

| Project | Description | Tech Stack | Links |
| :--- | :--- | :--- | :--- |
| **[Sentinel QE](https://github.com/yashsudheerdixit/sentinel-qe-framework)** | Production-grade Quality Engineering & SDET platform (`24/24` Playwright Chromium+Firefox, `10/10` Pytest, `189.44 RPS` / `109.16 ms` p95 k6 load, AI RCA triage, CI) | `Playwright` `TypeScript` `k6` `Pytest` `Docker` | [Code](https://github.com/yashsudheerdixit/sentinel-qe-framework) · [Dashboard](https://yashsudheerdixit.github.io/sentinel-qe-framework/) |
| **[NightReel](https://github.com/yashsudheerdixit/nightreel)** | AI release studio & promo-kit generator for creators with multi-provider Gemini/Groq cascade, XSS-safe export & CI | `Next.js 15` `TypeScript` `Tailwind CSS` | [Code](https://github.com/yashsudheerdixit/nightreel) · [Live Demo](https://nightreel.onrender.com) |
| **[SignalScout](https://github.com/yashsudheerdixit/ai-prospect-discovery)** | Asynchronous FastAPI multi-platform prospect discovery API & UI (`9` modular connectors, LLM extraction/dedup, `12/12` Pytest, Docker) | `Python` `FastAPI` `AsyncIO` `Docker` | [Code](https://github.com/yashsudheerdixit/ai-prospect-discovery) · [Live App](https://ai-prospect-discovery-e7xj.onrender.com) |
| **[HybridRAG Bench](https://github.com/yashsudheerdixit/rag-eval-bench)** | Hybrid retrieval (BM25 + vector ChromaDB + RRF) + citation-grounded eval harness & metrics dashboard | `Python` `FastAPI` `BM25` `ChromaDB` | [Code](https://github.com/yashsudheerdixit/rag-eval-bench) |

---

### 📊 Data Engineering & ML

| Project | Description | Tech Stack | Links |
| :--- | :--- | :--- | :--- |
| **[Medallion Lakehouse ETL](https://github.com/yashsudheerdixit/medallion-lakehouse-etl)** | Bronze → Silver → Gold PySpark & Spark SQL pipeline (**14,015** records, **2,466** SCD2 customers, **10,039** `fact_orders`, 8/8 `pytest`, CI) | `PySpark` `Spark SQL` `Parquet` `Pytest` | [Code](https://github.com/yashsudheerdixit/medallion-lakehouse-etl) · [Dashboard](https://yashsudheerdixit.github.io/medallion-lakehouse-etl/) |
| **[SQL Warehouse & DQ Monitor](https://github.com/yashsudheerdixit/sql-warehouse-dq-monitor)** | DuckDB/PostgreSQL warehouse across **5 daily batches** (**4,540** raw -> **4,445** `fact_sales`, **743** SCD2 versions) + YAML DQ gate & CI | `SQL` `DuckDB` `PostgreSQL` `Docker` | [Code](https://github.com/yashsudheerdixit/sql-warehouse-dq-monitor) · [Dashboard](https://yashsudheerdixit.github.io/sql-warehouse-dq-monitor/) |
| **[ChurnGuard ML](https://github.com/yashsudheerdixit/ml-churn-serving-api)** | End-to-end churn prediction API with MLflow tracking, FastAPI serving, and statistical drift monitoring | `Python` `FastAPI` `MLflow` `Docker` | [Code](https://github.com/yashsudheerdixit/ml-churn-serving-api) |

---

### 🛠️ Tech Stack

**Systems, Networking & Linux**  
![C++20](https://img.shields.io/badge/C%2B%2B20-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Kubernetes](https://img.shields.io/badge/Kubernetes_(K3s)-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![GNU Debugger](https://img.shields.io/badge/GDB%20%2F%20PDB-3776AB?style=flat-square)

**Backend, Full-Stack & Quality Engineering**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)

**Data, ML & Cloud**  
![Apache Spark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)

---

### 🏆 Research & Credentials

- 📄 **ICCCNet 2026 (Elsevier SSRN):** Co-authored & presented *"Brain Box": An AI-Based Exam Management System* ([ORCID](https://orcid.org/0009-0007-2783-0337))
- 🏆 **Capgemini AgentifAI Buildathon:** Team Captain | **McKinsey Forward Program** Alumni
- 🎓 **IBM SkillsBuild Web Development Fundamentals** · **NPTEL Business Ethics** *(Silver Badge, 79/100)*
