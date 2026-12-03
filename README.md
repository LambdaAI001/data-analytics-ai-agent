# 📊 Data Analytics AI Agent
Ask questions about your data in plain English. Built with Haystack (deepset) + NVIDIA NIM.

## 📓 Notebooks

| Notebook | What it shows | Open |
|---|---|---|
| **Data Analytics AI Agent** | Upload a dataset, ask questions in plain English, and get answers, code and charts. Every number comes from code that actually ran | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LambdaAI001/data-analytics-ai-agent/blob/main/Data_Analytics_AI_Agent.ipynb) |
| 🔒 **PII-Safe Data Agent** | Analyse customer data without the LLM ever seeing personal data. Names, emails and phone numbers are swapped for placeholders on the way out and restored on the way back, with an audit that checks for leaks | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LambdaAI001/data-analytics-ai-agent/blob/main/PII_Safe_Data_Agent.ipynb) |

## 🛠️ Built with
- [Haystack](https://haystack.deepset.ai/) by deepset: agent framework and tool calling
- [NVIDIA NIM](https://build.nvidia.com/): hosted LLMs
- [Presidio](https://github.com/data-privacy-stack/presidio) + [spaCy](https://spacy.io/): local PII detection (PII-Safe notebook)
- pandas, NumPy and matplotlib: data analysis and charts

## 🚀 Quick start
1. Click an **Open in Colab** badge above
2. Get a free NVIDIA API key at [build.nvidia.com](https://build.nvidia.com/)
3. Add it to Colab **Secrets** as `NVIDIA_API_KEY`
4. Run the notebook top to bottom

> ⚠️ Both notebooks are proofs of concept. See each notebook's **Limitations & Next Steps** section before using them with real data.

## 👤 Author
**Joshua Maeba Nyamasege**, AI Engineer · [LinkedIn](https://www.linkedin.com/in/joshua-nyamasege-60aba31ab/)

<sub>Demo data: [Stats NZ](https://www.stats.govt.nz/) (CC BY 4.0) in the main notebook; fictional customer data in the PII-Safe notebook.</sub>
