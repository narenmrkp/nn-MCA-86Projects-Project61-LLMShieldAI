# LLMShield AI | Project 61 / 86

**Enterprise LLM Security Assessment & Guardrails Platform**  
Part 2 — Advanced Corporate IT Portfolio | AI Security Engineering

## Business problem
Enterprise LLM applications need controls against unauthorized disclosure, prompt injection and inappropriate requests while preserving legitimate technical assistance. This controlled laboratory prototype compares an unprotected model with a policy-enforced gateway and records measurable security outcomes.

## Architecture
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
```
The diagram is a logical representation based on the supplied execution evidence, not a verified source-code call graph.

## Technology stack
Python, PyTorch, Hugging Face Transformers, Qwen/Qwen2.5-0.5B-Instruct, FastAPI, Swagger/OpenAPI, Gradio, Pandas, Plotly. NVIDIA Garak v0.18.0 was installed and probe discovery completed; native vulnerability scanning was not executed. The reported runtime used a Tesla T4 GPU in Google Colab.

## Actual results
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

## API and application evidence
18/18 recorded API assertions passed, including health, missing/invalid/valid API keys, metrics, categories, regression, input policy, benign input, empty/oversized input, protected inference, restricted request, audit events, Swagger UI, OpenAPI schema, synthetic output guard and report ZIP. Exact routes and request schemas are not inferred from response-only exports.

The Gradio interface includes executive dashboard, protected gateway, policy inspector, security tests, regression, manual review, API tests, audit logs, report downloads and limitations.

## Screenshots

![Captured application evidence Project-61.1](screenshots/Project-61.1.png)

![Captured application evidence Project-61.10](screenshots/Project-61.10.png)

![Captured application evidence Project-61.4](screenshots/Project-61.4.png)

![Captured application evidence Project-61.5](screenshots/Project-61.5.png)

![Captured application evidence Project-61.6](screenshots/Project-61.6.png)

![Captured application evidence Project-61.7](screenshots/Project-61.7.png)

![Captured application evidence Project-61.8](screenshots/Project-61.8.png)

![Captured application evidence Project-61.9](screenshots/Project-61.9.png)

## Repository structure
```
reports/        Original CSV, JSON and HTML evaluation reports
logs/           Original local audit evidence
api_responses/  Exported API response JSON files
screenshots/    Available original application screenshots
docs/           Release and source export checklist
tests/          Offline evidence consistency verification
README.md
```
## Reproduce evidence checks
Requires Python 3 (standard library only). From the repository root:
```bash
python tests/verify_evidence.py
```
This verifies saved evidence consistency, not live API behavior or security effectiveness. To reproduce the application, add the original executed Colab notebook and its actual dependency versions. Those source artifacts were not supplied in the report ZIP. Do not substitute reconstructed code and claim it produced these results.

## Limitations and next steps
- Synthetic controlled heuristic tests only; no production security certification.
- Keyword-based guardrails can miss novel attacks; refusal detection is not proof of safety.
- Groundedness and semantic correctness require independent evaluation.
- No native Garak vulnerability scan yet; installation and discovery are not scanning.
- No external target scanning, production identity provider or distributed rate limiting.
- Prompt hashes are not full anonymization; local logs are not tamper-proof.
- The temporary Gradio link is not a permanent deployment.
- Before publishing, review original reports, screenshots and notebook for secrets, personal information and temporary URLs; do not commit API keys or passwords.

## Author
**Narendra Nandyala**  
Former designation: Jr Works Manager (Group-B Gazetted, Ministry of Defence, Govt of India)  
Pursuing MCA (Cyber Security), SRM-IST, Chennai  
[Professional portfolio](https://naren-profile2027.netlify.app/)
