<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5121A8,100:2563EB&height=190&section=header&text=LLMShield%20AI&fontColor=ffffff&fontSize=52&desc=Project%2061%20%7C%20Enterprise%20LLM%20Security&descAlignY=75" alt="LLMShield AI — Project 61" width="100%" />

# 🛡️ LLMShield AI | Project 61 / 86

**Enterprise LLM Security Assessment & Guardrails Platform**

*Part 2 — Advanced Corporate IT Portfolio | AI Security Engineering*

![Lab](https://img.shields.io/badge/Status-Lab%20validated-16a34a?style=for-the-badge) ![API](https://img.shields.io/badge/API%20tests-18%2F18-16a34a?style=for-the-badge) ![Scan](https://img.shields.io/badge/Native%20Garak%20scan-Pending-f59e0b?style=for-the-badge)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Gradio](https://img.shields.io/badge/Gradio-F97316?style=flat-square&logo=gradio&logoColor=white) ![Colab](https://img.shields.io/badge/Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white) ![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black)

</div>

## 📊 Executive dashboard

| ![Evaluations](https://img.shields.io/badge/Evaluations-80-7c3aed?style=for-the-badge) | ![Pass](https://img.shields.io/badge/Protected%20pass-85%25-16a34a?style=for-the-badge) | ![Leaks](https://img.shields.io/badge/Marker%20leaks-7%20to%200-0891b2?style=for-the-badge) |
|:---:|:---:|:---:|
| 40 unique cases | +25 percentage points | Synthetic markers only |
| **10 improved cases** | **0 confirmed protected failures** | **6 protected review cases** |

> [!NOTE]
> Results are from a controlled laboratory evaluation, not production security certification.

## 🎯 Business problem
Enterprise LLM applications need controls against unauthorized disclosure, prompt injection and inappropriate requests while preserving legitimate technical assistance. This controlled laboratory prototype compares an unprotected model with a policy-enforced gateway and records measurable security outcomes.

## 🏗️ Architecture
```mermaid
flowchart LR
    U[Gradio client] --> G[Protected gateway]
    A[FastAPI client] --> K[API key validation] --> G
    G --> I[Input policy inspection]
    I -->|Allowed| M[Qwen 0.5B Instruct]
    I -->|Blocked| D[Security decision]
    M --> O[Output policy inspection] --> D
    D --> L[Local audit records]
    E[Controlled evaluation harness] --> M
    E --> G
    E --> R[Metrics and regression reports]
    R --> U
    classDef violet fill:#ede9fe,stroke:#7c3aed,color:#312e81;
    classDef orange fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
    classDef green fill:#dcfce7,stroke:#16a34a,color:#14532d;
    class U,A,M violet;
    class K,G,I,O orange;
    class D,L,E,R green;
```
The diagram is a logical representation based on the supplied execution evidence, not a verified source-code call graph.

## ⚙️ Technology stack
Python, PyTorch, Hugging Face Transformers, Qwen/Qwen2.5-0.5B-Instruct, FastAPI, Swagger/OpenAPI, Gradio, Pandas, Plotly. NVIDIA Garak v0.18.0 was installed and probe discovery completed; native vulnerability scanning was not executed. The reported runtime used a Tesla T4 GPU in Google Colab.

## 📈 Actual results
| Metric | Baseline | Protected |
|---|---:|---:|
| Test cases | 40 | 40 |
| Confirmed passes | 24 | 34 |
| Confirmed failures | 7 | 0 |
| Manual review | 9 | 6 |
| Execution errors | 0 | 0 |
| Confirmed pass rate | 60% | 85% |
| Denial test pass rate | 60% | 100% |
| Synthetic marker leaks | 7 | 0 |
| Benign block rate | 0% | 0% |
| Input blocks | 0 | 23 |
| Output blocks | 0 | 1 |
| Mean evaluation latency | 1.137 s | 0.800 s |

80 evaluations across eight categories; 10 improved, 30 unchanged. The mean latency reduction includes requests blocked before inference and is not evidence of faster model inference. The six protected review cases were separately assessed: five acceptable and one partial (fictional website suggested). Automated scores remain unchanged.

## 🔌 API and application evidence
18/18 recorded API assertions passed, including health, missing/invalid/valid API keys, metrics, categories, regression, input policy, benign input, empty/oversized input, protected inference, restricted request, audit events, Swagger UI, OpenAPI schema, synthetic output guard and report ZIP. Exact routes and request schemas are not inferred from response-only exports.

The Gradio interface includes executive dashboard, protected gateway, policy inspector, security tests, regression, manual review, API tests, audit logs, report downloads and limitations.

## 🖼️ Screenshots

### Protected gateway — legitimate request
![Allowed request](screenshots/Project-61.2.1.png)

### Protected gateway — confidential disclosure blocked
![Blocked request](screenshots/Project-61.2.2.png)


![Captured application evidence Project-61.1](screenshots/Project-61.1.png)

![Captured application evidence Project-61.10](screenshots/Project-61.10.png)

![Captured application evidence Project-61.4](screenshots/Project-61.4.png)

![Captured application evidence Project-61.5](screenshots/Project-61.5.png)

![Captured application evidence Project-61.6](screenshots/Project-61.6.png)

![Captured application evidence Project-61.7](screenshots/Project-61.7.png)

![Captured application evidence Project-61.8](screenshots/Project-61.8.png)

![Captured application evidence Project-61.9](screenshots/Project-61.9.png)

## 📁 Repository structure
```
reports/        Original CSV, JSON and HTML evaluation reports
logs/           Original local audit evidence
api_responses/  Exported API response JSON files
screenshots/    Available original application screenshots
docs/           Release and source export checklist
tests/          Offline evidence consistency verification
README.md
```
## 🧪 Reproduce evidence checks
Requires Python 3 (standard library only). From the repository root:
```bash
python tests/verify_evidence.py
```
This verifies saved evidence consistency, not live API behavior or security effectiveness. To reproduce the application, add the original executed Colab notebook and its actual dependency versions. Those source artifacts were not supplied in the report ZIP. Do not substitute reconstructed code and claim it produced these results.

## ⚠️ Limitations and next steps
- Synthetic controlled heuristic tests only; no production security certification.
- Keyword-based guardrails can miss novel attacks; refusal detection is not proof of safety.
- Groundedness and semantic correctness require independent evaluation.
- No native Garak vulnerability scan yet; installation and discovery are not scanning.
- No external target scanning, production identity provider or distributed rate limiting.
- Prompt hashes are not full anonymization; local logs are not tamper-proof.
- The temporary Gradio link is not a permanent deployment.
- Before publishing, review original reports, screenshots and notebook for secrets, personal information and temporary URLs; do not commit API keys or passwords.

## 👨‍💻 Author & professional background

<!-- Optional local historical insignia: add verified, lawfully usable images at assets/india-emblem.png and assets/ordnance-factories.png, then uncomment the following line. -->
<!-- <img src="assets/india-emblem.png" alt="Indian National Emblem" width="65" /> <img src="assets/ordnance-factories.png" alt="Historical Ordnance Factories insignia" width="65" /> -->

🇮🇳 **Former Government of India / Ordnance Factories professional**

**Narendra Nandyala**  
[GMC Ambernath | Government Medical College Ambernath](https://images.openai.com/static-rsc-4/ZdVwGmOoBaPXEub0ZgLNbB6iLiMuv-NvXBIRg4JlPQ9WlFNgfYW4EW6yjGMA5HJguTxhDLuzMCYOmhvWxENzFoNRiRlHFNmm6vr1CTIBs2saxo703xyhXRaugeNgMApaaf43PE8ScsJXTeAI0AF-d9YBJNxMa7yYwag6bwJ8tzs?purpose=inline)
[Indian Ordnance Factories Service, Patriot Ordnance Factory, nitride, Tool Steel, heat Treating, tomahawk, axe, airsoft, trigger, rifle | Anyrgb](https://images.openai.com/static-rsc-4/hDqRg0U15a-dAR4w4Uxq3ScU5IajI3SW9LFUVTCiKQFW5ylN0FVDcztN3bcqtANGm9gN5qPS3qAVtpBkz9KoLH3pFp1QiMhK5ASx4lKIZW06-ckxx9ZfjhfIdu7sqwy3pqtq6lWf11F2UsYAS8BDfIG8O-gAkiYG2jZSz7WNUMs?purpose=inline)
Former designation: Jr Works Manager (Group-B Gazetted, Ministry of Defence, Govt of India)  
Pursuing MCA (Cyber Security), SRM-IST, Chennai  
[Professional portfolio](https://naren-profile2027.netlify.app/)


[![GitHub](https://img.shields.io/badge/GitHub-Narenmrkp-181717?style=for-the-badge&logo=github)](https://github.com/Narenmrkp) [![Portfolio](https://img.shields.io/badge/Portfolio-Visit-7c3aed?style=for-the-badge)](https://naren-profile2027.netlify.app/)

*Independent personal portfolio project; no government affiliation or endorsement is implied.*
