# Hi, I'm Satvik Patel

CS student building tools to keep people safe online, and learning research.

## About me

- BS (Hons) Computer Science at Ahmedabad University (admitted 2025), based in Ahmedabad.
- I am interested in AI/ML security, trustworthy AI, and scam and phishing detection. I am also learning cloud (AWS).
- Now: research on phishing detection with small language models, and a perovskite solar cell dashboard.
- Reach me: [LinkedIn](https://www.linkedin.com/in/satvik-hitesh-patel-65b9b428a/) | University email: satvik.p@ahduni.edu.in | Personal: satvikb0301@gmail.com

## Recent Open Source Merges (CNCF & OWASP)

- **[Project-HAMi/HAMi#4150](https://github.com/Project-HAMi/HAMi/pull/4150)** — `fix(scheduler): export a shared MIG slice once in /metrics` (merged, closes `#4142`)
- **[kubescape/kubescape#7744](https://github.com/kubescape/kubescape/pull/7744)** — `fix(cel): saturate pending variable cost to prevent int64 overflow` (merged)
- **[OWASP/legacy2mcp#505](https://github.com/OWASP/legacy2mcp/pull/505)** — Reject joined EDIFACT interchanges with conflicting `UNA` segment terminators (merged via `#516`, released in [`v0.14.0`](https://github.com/OWASP/legacy2mcp/releases/tag/v0.14.0))

### Open OpenCost PRs & Filed Issues

- **[opencost/opencost#4663](https://github.com/opencost/opencost/pull/4663)** — `fix(costmodel): handle non-finite custom pricing values in getNodePricing` (DCO + Snyk green)
- **[opencost/opencost#4662](https://github.com/opencost/opencost/pull/4662)** — `fix(opencost): replace +/-Inf in allocation SanitizeNaN helpers` (fixes `#4564`; DCO + Snyk green)
- **[opencost/opencost#4631](https://github.com/opencost/opencost/pull/4631)** — `fix(alibaba): honor isBillingItem, guard nil response, and bound pagination` (fixes `#4623`; DCO + Snyk green)
- **[opencost/opencost#4532](https://github.com/opencost/opencost/pull/4532)** — Sanitize `±Inf` in `GPUAllocation.SanitizeNaN` (community-approved)
- Issues filed: **[jaegertracing/jaeger#10760](https://github.com/jaegertracing/jaeger/issues/10760)** (UTF-8 sanitizer skips span link attributes), **[opencost/opencost#4664](https://github.com/opencost/opencost/issues/4664)** (Azure `getRegions` nil derefs)

### Featured Open-Source Prototypes

- **[opencost-gpu-state-poc](https://github.com/satvikp-coder/opencost-gpu-state-poc)** — Zero-dependency Go 4-state GPU busy/idle classifier, Prometheus/CSV replay CLI, OpenCost integration bridge, and ablation lab (`v0.8`, commit `01e9abc`, CI green run `52892249289`) built for OpenCost `#4260` / CNCF LFX 2027 Term 1.
- **[hami-opencost-reconcile](https://github.com/satvikp-coder/hami-opencost-reconcile)** — Zero-dependency Go PoC reconciling HAMi `/metrics` (`#4150`) with OpenCost fractional GPU allocation (`#3073` / `opencost#3828`, commit `9a79fb3`).
- **[jaeger-mcp-eval](https://github.com/satvikp-coder/jaeger-mcp-eval)** — Offline 10-scenario Jaeger MCP benchmark comparing JSON Schema compaction and bounded critical-path outputs (`#2027` / `#9330`, commit `408324d`).

## What I work with

**Core**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Git](https://img.shields.io/badge/Git%20%2F%20GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)

**Also work with**

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-337AB7?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![AWS](https://img.shields.io/badge/AWS%20(learning)-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)

## Research

1. [phishing-slm-research](https://github.com/satvikp-coder/phishing-slm-research): do small language models detect phishing email well? Supervisor: Prof. Amit Das. In progress. Test set still locked.
2. [perovskite-pce-dashboard](https://github.com/satvikp-coder/perovskite-pce-dashboard): ML screening dashboard for perovskite solar cell efficiency. Supervisor: Mayuribala Mangrulkar. Blocked-split R² is 0.457, random split 0.623. [Live demo](https://perovskite-pce-dashboard.onrender.com).
3. Admission-to-placement data mining study (summer 2026). No public repo. Analyses admission data to see how student selection can be made better, and links it to placement outcomes.

## Featured projects

1. [sentinelx](https://github.com/satvikp-coder/sentinelx): verification-first guards for AI agents and authorized lab sites (Meta AI Hackathon). `Python`
2. [sentinel](https://github.com/satvikp-coder/sentinel): security layer and dashboard for autonomous browser agents (HACK IITK 2026 Finalist). `Python`
3. [phishing-slm-research](https://github.com/satvikp-coder/phishing-slm-research): phishing email detection with small language models vs. classical baselines. `Python`
4. [perovskite-pce-dashboard](https://github.com/satvikp-coder/perovskite-pce-dashboard): predicts perovskite solar cell efficiency and a stability proxy. `Python`
5. [scamlens](https://github.com/satvikp-coder/scamlens): explainable, privacy-first scam checker for messages and links; live on Google Play. `TypeScript`
6. [PhotoProof](https://github.com/satvikp-coder/PhotoProof): framework for image forgery detection. Foundation stage: the pipeline works, detectors are not built yet. `Python`

More: [AuroraOS](https://github.com/satvikp-coder/AuroraOS) (early-stage ARM64 OS kernel, `C`) | [smart-trolley-os](https://github.com/satvikp-coder/smart-trolley-os) (Android travel-assistance launcher with offline maps, built on the open-source Dashline base, `Kotlin`) | [CyberX](https://github.com/satvikp-coder/CyberX) (phishing website detector, IBM Z Datathon 2025, `Python`)

## Apps on Google Play

- [ScamLens](https://play.google.com/store/apps/details?id=in.satvikpatel.scamlens): checks messages and links for scams. Works in English, Hindi and Gujarati. [Source code](https://github.com/satvikp-coder/scamlens).
- [Cyber Safe India](https://play.google.com/store/apps/details?id=com.satvik.CyberSafeIndia): Android app with daily security tips, scam alerts, emergency numbers and quizzes to teach cyber safety.

## Hackathons

- HACK IITK 2026: Finalist (Sentinel)
- Meta AI Hackathon (Sentinel X)
- Ingenious Hackathon 7.0 (Identity Hub)
- IBM Z Datathon 2025 (CyberX)
- Odoo Hackathon 2026

## GitHub stats

<p align="center">
  <img width="49%" alt="GitHub stats" src="assets/stats-card.svg" />
  <img width="49%" alt="Top languages" src="assets/langs-card.svg" />
</p>
<p align="center">
  <img width="49%" alt="Most active repos" src="assets/repos-card.svg" />
  <img width="49%" alt="Streak" src="https://streak-stats.demolab.com?user=satvikp-coder&theme=default&hide_border=false&border_radius=6" />
</p>

<sub>Cards are built every hour from the GitHub API by a workflow in this repo. They count public repos I own (not forks). Line counts include data and lock files. Top languages leave out Jupyter Notebook.</sub>

---

<p align="center"><a href="https://www.linkedin.com/in/satvik-hitesh-patel-65b9b428a/">LinkedIn</a></p>
