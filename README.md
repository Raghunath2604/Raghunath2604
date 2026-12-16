<div align="center">
  <img src="./assets/banner.svg" width="100%" alt="Raghunathareddy GR — AI/ML & MLOps Engineer" />
  <br /><br />
  <a href="https://raghunath-portfolio-beta.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-raghunath--portfolio-0B1120?style=for-the-badge&logo=vercel&logoColor=38BDF8" alt="Portfolio" /></a>
  <a href="https://www.mlopsde.me"><img src="https://img.shields.io/badge/Building-mlopsde.me-0B1120?style=for-the-badge&logo=go&logoColor=22D3EE" alt="mlopsde.me" /></a>
  <a href="https://www.linkedin.com/in/raghunathareddy-gr-30a964341/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0B1120?style=for-the-badge&logo=linkedin&logoColor=38BDF8" alt="LinkedIn" /></a>
  <a href="mailto:raghunathareddygr94@gmail.com"><img src="https://img.shields.io/badge/Email-raghunathareddygr94-0B1120?style=for-the-badge&logo=gmail&logoColor=34D399" alt="Email" /></a>
</div>

---

### 01 / Engineering Focus

I build production ML systems end to end—covering data lineage, feature stores, low-latency inference services, Kubernetes autoscaling, observability, and edge model deployment.

| Domain | Architecture & Tooling |
| :--- | :--- |
| **Edge MLOps & OTA** | Static `<8 MB` Go edge agent, Ed25519-signed `bsdiff4` delta OTA, `<300ms` rollback, Python SDK & control plane ([`mlopsde.me`](https://www.mlopsde.me)) |
| **Cloud-Native Inference** | FastAPI + PyTorch microservices, non-root Docker, Kubernetes HPA/PDB/NetworkPolicy, Prometheus, Grafana & Locust load testing |
| **Data & Feature Platforms** | Point-in-time feature engineering with PySpark & Feast, DVC + S3 lineage, Evidently AI drift checks & MLflow model registries |
| **Reinforcement Learning & AI** | From-scratch PPO / SAC / TD3 benchmarks in PyTorch & MuJoCo, domain randomization, and schema-validated LLM tooling |

---

### 02 / Flagship Systems

<table>
<tr>
<td width="50%" valign="top">
<h4>01 · <a href="https://github.com/Raghunath2604/Raghunath2604-mlops-dev">mlopsde.me — Edge MLOps Platform</a></h4>
<p><a href="https://www.mlopsde.me">Live Platform ↗</a> · <a href="https://pypi.org/project/mlops-dev/">PyPI <code>mlops-dev</code> ↗</a></p>
<p>Compile-once, deploy-anywhere edge AI control plane &amp; static <code>&lt;8 MB</code> Go daemon with Ed25519 + <code>bsdiff4</code> delta OTA, on-device drift detection, and <code>&lt;300ms</code> offline rollback.</p>
<sub>Go · Python · FastAPI · PostgreSQL · ONNX / TensorRT · Docker</sub>
</td>
<td width="50%" valign="top">
<h4>02 · <a href="https://github.com/Raghunath2604/BLUESTOCK">Bluestock — Quantitative Fund Analytics</a></h4>
<p><a href="https://bluestock-analytics.vercel.app/">Live App ↗</a></p>
<p>Mutual fund predictive analytics and portfolio optimization platform featuring walk-forward validation, SLSQP / Risk Parity optimization, and Monte Carlo stress simulations.</p>
<sub>Python · FastAPI · TypeScript · React · Three.js · Streamlit</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h4>03 · <a href="https://github.com/Raghunath2604/cv-inference-k8s">CV Inference Service on Kubernetes</a></h4>
<p><a href="https://github.com/Raghunath2604/cv-inference-k8s">Repository ↗</a></p>
<p>Production computer-vision serving stack with PyTorch ShapeCNN, FastAPI <code>/predict</code> &amp; <code>/metrics</code>, Kubernetes HPA/PDB/NetworkPolicy, Prometheus/Grafana, and Locust + Java load tests.</p>
<sub>PyTorch · FastAPI · Kubernetes · Docker · Prometheus · Grafana</sub>
</td>
<td width="50%" valign="top">
<h4>04 · <a href="https://github.com/Raghunath2604/review_pilot">ReviewPilot — LLM Code Review Platform</a></h4>
<p><a href="https://reviewpilot-gamma-indol.vercel.app/">Live App ↗</a></p>
<p>Automated code review system with schema-validated LLM findings, IDOR-protected feedback workflows, and precision tracking across accepted vs. false-positive suggestions.</p>
<sub>TypeScript · React · Node.js · PostgreSQL · Docker · CI/CD</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h4>05 · <a href="https://github.com/Raghunath2604/ppo-vs-sac">PPO vs SAC vs TD3 — Control Study</a></h4>
<p><a href="https://ppo-vs-sac.vercel.app">Interactive Study ↗</a></p>
<p>From-scratch continuous-control RL implementations and multi-seed comparison harness quantifying sample efficiency, stability, and compute cost across MuJoCo tasks.</p>
<sub>PyTorch · Gymnasium · MuJoCo · Python · Docker</sub>
</td>
<td width="50%" valign="top">
<h4>06 · <a href="https://github.com/Raghunath2604/txn-feature-pipeline">Transaction Anomaly Feature Pipeline</a></h4>
<p><a href="https://github.com/Raghunath2604/txn-feature-pipeline">Repository ↗</a></p>
<p>Data-centric transactional feature pipeline combining PySpark processing, Feast offline/online stores to eliminate training-serving skew, Redis serving, and DVC + AWS S3 versioning.</p>
<sub>PySpark · Feast · DVC · Redis · AWS S3 · SQL</sub>
</td>
</tr>
</table>

---

### 03 / Research & Applied Systems

<table>
<tr>
<td width="55%" valign="top">
<h4><a href="https://github.com/Raghunath2604/Sim-to-Real_Robustness">Sim-to-Real Robustness via Domain Randomization</a></h4>
<p><a href="https://sim-to-real-robustness-plum.vercel.app/">Project Site ↗</a> · <a href="https://raghunath2604.github.io/Sim-to-Real_Robustness/">Docs ↗</a></p>
<p>Controlled empirical study evaluating PPO policy degradation under physical dynamics shifts and domain-randomized training in MuJoCo.</p>
<br />
<h4><a href="https://github.com/Raghunath2604/Proximal-Policy-Optimization-PPO-">PPO From Scratch — Ablations &amp; Diagnostics</a></h4>
<p>Modular PPO implementation isolating observation normalization, advantage scaling, and value-loss clipping effects across continuous-control seeds.</p>
</td>
<td width="45%" align="center" valign="middle">
<img src="https://raw.githubusercontent.com/Raghunath2604/Proximal-Policy-Optimization-PPO-/main/assets/halfcheetah_demo.gif" width="100%" alt="PPO HalfCheetah continuous-control policy rollout" />
<sub>HalfCheetah continuous-control policy rollout</sub>
</td>
</tr>
</table>

<details>
<summary><strong>Additional Systems &amp; Applied Engineering Index</strong></summary>

| Project | Summary | Stack |
| :--- | :--- | :--- |
| [Ticket Classification MLOps](https://github.com/Raghunath2604/ticket-classification-mlops) | DistilBERT classification API with MLflow Registry, Evidently drift detection & EC2 CI/CD | Python · Transformers · MLflow · Evidently |
| [Fog-IDS Smart City](https://github.com/Raghunath2604/RIO_PROJECT-SMART_CITY-) ([Live ↗](https://rio-project-smart-city.vercel.app/)) | Resource-aware multi-class intrusion detection for fog/IoT nodes | Python · FastAPI · Docker · Vercel |
| [N100 Financial Intelligence](https://github.com/Raghunath2604/N100-Financial-Intelligence-Platform) | Quantitative ratio engine, peer screening, clustering & NLP reporting for Nifty 100 equities | Python · SQL · NLP · FastAPI |
| [MLOps Commander](https://github.com/Raghunath2604/MLops-Commander) | End-to-end churn lifecycle with Airflow orchestration, MLflow, SHAP & shadow deployment | Airflow · MLflow · FastAPI · SHAP |
| [AS³ Space Mission AI](https://github.com/Raghunath2604/isro1) | Autonomous synthetic space mission telemetry anomaly detection & multi-agent orchestration | Python · RAG · Kubernetes · Docker |
| [DPI Engine v4.0](https://github.com/Raghunath2604/PSI) | Zero-dependency C++17 deep packet inspection & flow-blocking engine | C++17 · CMake · PCAP |
| [HirePilot AI](https://github.com/Raghunath2604/hirepilot) ([Live ↗](https://hirepilot-two.vercel.app)) | Resume-grounded recruiter brief & live AI voice interview prep platform | Next.js · TypeScript · Supabase |
| [Geospatial Measurement API](https://github.com/Raghunath2604/geospatial-measurement-api) ([Live ↗](https://geospatial-measurement-api-xi.vercel.app/)) | Survey file ingestion, CRS projection & polygon geometry service | FastAPI · Shapely · pyproj · Docker |
| [GTA6 Viral Clipper](https://github.com/Raghunath2604/GTA6_CLIPPER) | Multimodal highlight detection, Whisper captioning & 9:16 vertical clip pipeline | Python · Whisper · FFmpeg · Docker |
| [Fraud Detection ECS](https://github.com/Raghunath2604/fraud-detection-docker-ecs) | Containerized FastAPI fraud-scoring microservice deployed to AWS ECS | Python · FastAPI · Docker · AWS ECS |
| [Weather MLOps](https://github.com/Raghunath2604/RAG_mlops) | Live Open-Meteo inference, SQLite prediction logs, Evidently drift & retraining loop | FastAPI · MLflow · Evidently · Grafana |
| [Churn + Retention Agent](https://github.com/Raghunath2604/churn-mlops-project) | Churn classification service paired with tool-using retention agent & CI | Python · MLflow · DVC · Docker |
| [Prism — Stellar Soroban](https://github.com/Raghunath2604/prism-rll-) | Rust smart-contract exploration for tokenized real-world liabilities | Rust · Soroban · Stellar |

</details>

---

### 04 / Core Stack

<div align="center">
  <img src="https://skillicons.dev/icons?i=python,go,ts,js,cpp,rust,pytorch,sklearn&theme=dark" alt="Languages and ML" />
  <br />
  <img src="https://skillicons.dev/icons?i=fastapi,docker,kubernetes,aws,linux,postgres,redis,react,nextjs&theme=dark" alt="Infrastructure and Web" />
  <br /><br />
  <sub>MLflow · Feast · DVC · Airflow · Prometheus · Grafana · Evidently · Hugging Face · Gymnasium · MuJoCo · ONNX Runtime · GitHub Actions</sub>
</div>

---

### 05 / GitHub Activity

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Raghunath2604&show_icons=true&hide_border=true&bg_color=0B1120&title_color=38BDF8&icon_color=22D3EE&text_color=E2E8F0" alt="GitHub Stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Raghunath2604&layout=compact&hide_border=true&langs_count=8&bg_color=0B1120&title_color=38BDF8&text_color=E2E8F0" alt="Top Languages" />
</div>

<div align="center">
  <br />
  <sub>Bengaluru, India · B.Tech AI/ML @ REVA University · Open to AI/ML, MLOps &amp; Systems Engineering Roles</sub>
</div>
