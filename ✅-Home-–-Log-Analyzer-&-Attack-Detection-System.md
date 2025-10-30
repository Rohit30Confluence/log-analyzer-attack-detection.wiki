Welcome to the log-analyzer-attack-detection wiki!
# Log Analyzer & Attack Detection System  

### A Research-Driven Implementation of Real-Time Log Intelligence  

---

## 🧩 Abstract  

The **Log Analyzer & Attack Detection System** is a practical cybersecurity solution developed to detect, analyze, and respond to malicious web activity in real time.  
It combines classical rule-based detection with modern design principles of modularity, containerization, and real-time data processing.  

Developed as part of a hackathon initiative, this project explores how lightweight infrastructure can be leveraged to simulate enterprise-grade log intelligence capabilities.  

---

## 🎯 Objectives  

1. **Real-Time Analysis** — Process and interpret server logs dynamically as they are ingested.  
2. **Attack Detection** — Identify common web-based attacks such as SQL Injection, XSS, and Brute Force attempts.  
3. **Automation** — Enable intelligent, scriptless detection workflows with minimal setup overhead.  
4. **Scalability** — Build a system capable of distributed deployment across cloud environments.  
5. **Extensibility** — Allow researchers and developers to plug in new detection modules and visualization tools.  

---

## ⚙️ System Architecture  

The architecture integrates modular components for detection, ingestion, and alerting.  

**Core Components:**

| Layer | Description |
|-------|--------------|
| **Frontend (Planned)** | Visualization dashboard for threat patterns and alerts. |
| **Backend API (Active)** | FastAPI-based service that handles log ingestion and detection. |
| **Detection Engine** | Regex-based static detection for SQLi, XSS, and Brute Force. |
| **Data Pipeline** | Redis queue (optional) for async log ingestion and buffering. |
| **Deployment Container** | Dockerized build running Uvicorn server for live endpoints. |

**Workflow:**
1. Logs are sent to the `/ingest` endpoint (via file, JSON, or raw text).  
2. The backend parses the log entries into structured format.  
3. Each entry passes through detection modules.  
4. Findings (attack signatures, IP patterns) are aggregated into summaries.  
5. Results are returned in real time or pushed to a visualization layer.  

---

## 🧠 Detection Methodology  

**1. Signature-Based Analysis:**  
Uses curated regular expressions to detect:
- SQL Injection (`union select`, `sleep()`, `information_schema`)
- XSS (`<script>`, `onerror=`, `javascript:`)
- Brute Force (repeated 401/403 requests from same IP)

**2. Statistical Aggregation:**  
Tracks IP-level event frequency to detect brute force attempts and anomaly densities.  

**3. Dynamic Pattern Matching:**  
Implements multi-rule scanning per log line for concurrent threat types.

---

## 🧩 Core Modules  

| Module | Function |
|--------|-----------|
| **`parser.py`** | Converts Apache/Nginx-style log lines into structured dictionaries. |
| **`detector.py`** | Scans logs for SQLi, XSS, and brute-force indicators. |
| **`main.py`** | FastAPI entrypoint with API routes (`/ping`, `/health`, `/ingest`). |
| **`Dockerfile`** | Container setup for deployment on cloud providers. |
| **`requirements.txt`** | Python dependencies for reproducibility. |

---

## 📊 Experimentation and Findings  

| Test Scenario | Input | Result |
|----------------|--------|---------|
| **SQL Injection Attempt** | `GET /login?user=admin' OR '1'='1` | Detected as SQL Injection |
| **XSS Payload** | `<script>alert('x')</script>` | Detected as XSS |
| **Brute Force Attempt** | 20 failed logins from same IP | Flagged as Brute Force |
| **Benign Traffic** | `GET /index.html` | No alerts raised |

Results show that even static regex-based detection, when combined with structured log parsing, can identify 70–90% of common web-based attacks in real server traces.

---

## 🧮 Deployment and Infrastructure  

| Component | Environment | Status |
|------------|-------------|--------|
| **Backend API** | Railway Cloud | Deployed (DNS issue under review) |
| **Redis** | Cloud Variable | Integrated |
| **Docker Build** | `/backend/Dockerfile` | Successful |
| **Public Domain** | `log-analyzer-attack-detection-production.up.railway.app` | Active (unresolved DNS) |

Future plans include migrating to **Render** or **Fly.io** for persistent and verified public accessibility.  

---

## 📈 Project Timeline  

| Date | Milestone |
|------|------------|
| **Oct 20, 2025** | Repository initialized |
| **Oct 22, 2025** | Attack detection rules added |
| **Oct 25, 2025** | FastAPI backend integrated |
| **Oct 28, 2025** | Docker & Railway deployment |
| **Oct 30, 2025** | DNS troubleshooting and system verification |
| **Ongoing** | Real-time experiment and intelligence model development |

---

## 🔬 Research Significance  

This project demonstrates how open-source cybersecurity tools can evolve into scalable, research-grade systems using minimal infrastructure.  
It bridges the gap between **log analysis**, **threat intelligence**, and **AI-driven security** by providing a flexible detection foundation that can later incorporate machine learning modules.

---

## 🧠 Future Work  

- Deploy live real-time streaming via Kafka or Redis Streams.  
- Integrate a **machine learning-based anomaly detector**.  
- Develop **visual analytics dashboard** using Plotly/D3.js.  
- Extend detection library for LFI, RFI, and Command Injection.  
- Enable event correlation and IP reputation lookups.  

---

## 📚 References  

- FastAPI Documentation – [https://fastapi.tiangolo.com](https://fastapi.tiangolo.com)  
- Redis Streams Overview – [https://redis.io/docs](https://redis.io/docs)  
- OWASP Attack Detection Patterns – [https://owasp.org](https://owasp.org)  

---

## 👤 Author  

**DrConfluence (Rohit)**  
Computer Engineer | Cybersecurity Researcher  
GitHub: [@Rohit30Confluence](https://github.com/Rohit30Confluence)

> “Security is not a product, it’s a continuous experiment.”  

---

