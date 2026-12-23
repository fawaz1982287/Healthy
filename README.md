# Healthy

**An AI agent for hospital clinic appointments, in Arabic | وكيل ذكاء اصطناعي لمواعيد العيادات**

Prepared by: Adam | إعداد: Adam

Training project, Building AI Agent Systems, SDAIA Academy | مشروع تدريبي، دورة بناء أنظمة وكلاء الذكاء الاصطناعي، أكاديمية سدايا

## 🚀 Live Demo

### [Launch Healthy | تشغيل Healthy](https://USERNAME.github.io/healthy-ai-agent/)

Opens in any browser. No installation, account or API key.

**Run it with the Qwen model:** [open the notebook in Google Colab](https://colab.research.google.com/github/USERNAME/healthy-ai-agent/blob/main/healthy_agent.ipynb), choose a T4 GPU, then Run all. The last cell prints a temporary public link.

| Version | Who chooses the tool | Link |
|---|---|---|
| Web demo, `index.html` | Written rules | Permanent |
| Notebook, `healthy_agent.ipynb` | Qwen3-4B, with written rules as backup | Works while Colab is open |

## Overview

A patient writes in everyday Arabic. Healthy checks the message for safety, chooses a tool, validates the result, and books or cancels only after the patient approves.

```mermaid
flowchart LR
  U[Patient message] --> S[Safety check]
  S -->|urgent or medical| X[Stop and give a phone number]
  S -->|safe| M[Choose a tool]
  M --> B[Book or cancel] --> A{Patient approves?}
  A -->|yes| D[Run it]
  M --> C[Complaint] --> V[Extract, validate, repair]
  V -->|still invalid| H[Human queue]
  M --> P[Policy question] --> R[Search, answer, check the reference]
  M --> I[Clinic or appointment status]
```

## How the course work is used

| Day | Notebook cells | Used in the agent for |
|---|---|---|
| 1 | 1 to 10 | Token cost, tools, prompt versions, retry and fallback |
| 2 | 11 to 17 | Turning a complaint into validated data, repair loop, human review |
| 3 | 18 to 25 | Policy search in Arabic and English, reference checks |
| Agent | 26 to 31 | Better Arabic search, tools, agent, evaluation, Gradio app |

## Results

| Measure | Result | Basis |
|---|---|---|
| Arabic search, correct passage first | 50% to 100% | 6 questions, after adding colloquial terms |
| Arabic search on extra questions | 38% to 88% | 8 questions |
| Valid replies after repair | 77.5% to 95% | Illustrative numbers on 80 messages |
| Average request size | 272 tokens | 3 messages, Qwen3 tokenizer |

The colloquial terms and the extra questions were written together, so the search results are optimistic.

## Files

| File | Contents |
|---|---|
| `healthy_agent.ipynb` | Full project with an Arabic explanation for every cell |
| `index.html` | Web demo |

## Limits

- All hospitals, doctors, policies, prices and appointments are sample data. The project is not affiliated with the Ministry of Health.
- Healthy does not diagnose or give medical advice. In an emergency in Saudi Arabia, call 997.
- The safety check uses a fixed word list and can miss cases, so it is not ready for real patients.
- The saved notebook output comes from the written rules, because it was produced without a GPU.
