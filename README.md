# Harshita Bajpai

Software and AI engineer in Switzerland. 12 years in IT across India, the Netherlands and Switzerland: PL/SQL at TCS, C# for research platforms at the University of Twente, research software at TU/e, a Flutter sensor app at SensorX, and today LLM applications that are checked in code, not trusted blindly. MSc Digital Business Administration at BFH; master thesis co-supervised at ETH Zurich on whether glucose-prediction models work equally well for all patient groups.

**Stack:** Python · C# · TypeScript · Dart / Flutter · SQL / PL/SQL · R · pytest · Docker · Google Cloud Run · GitHub Actions · Streamlit · SQLite

---

## Selected projects

### Grüezi Deutsch: level-checked German practice dialogues (MSc, 2026)
German learners in Switzerland need practice texts at their level and in Swiss Standard German. A language model plans and writes the dialogue; Python then checks it against CEFR word lists, sentence limits, a Helvetism list and LanguageTool (de-CH), and sends only the failing lines back for repair (max 3 loops). Learners get gap-fill, reorder and comprehension exercises, and target words come back with SM-2 spaced repetition.
- Plan → write → check → repair pipeline; every model call logged (model, tokens, seconds, cost)
- Model comparison on the same checks (gpt-4o-mini, DeepSeek, Llama 3.1 8B); switching off hidden reasoning cut generation from about 64 s to about 9 s per dialogue
- 218 pytest tests for the checks, the repair loop and the SM-2 scheduler
- Streamlit · Python · spaCy · LanguageTool · OpenRouter · SQLite · pytest
- Team project of four students; I developed the app. → [gruezi-deutsch-app](https://github.com/BajpaiH22/gruezi-deutsch-app) · [slide deck](https://github.com/BajpaiH22/gruezi-deutsch-deck)

### AI-assisted risk analysis for insurance advisors (MSc, 2026)
Python application that turns company information and documents into a source-backed risk analysis for the Swiss insurance market, in German. Document ingestion with chunking and two-level retrieval (keyword shortlist, then embedding filter); answers cite their sources and refuse when the sources do not cover the question.
- pytest suite in mock-LLM mode on every pull request; prompt-contract tests for citation, refusal and anti-hallucination
- Docker (Tesseract OCR, non-root) on Google Cloud Run; keys in Secret Manager; rollback via revisions
- Python · Jinja · OpenAI API · Docker · Google Cloud Run · pytest
- Privacy layer (mine): personal data is pseudonymised before any text reaches a model; 585 pytest tests; CI with black, ruff and mypy on every pull request
- Code private (MSc project with an industry partner); demo on request. → [Architecture showcase](https://github.com/BajpaiH22/riskai-architecture)

### Pretrained model evaluation for my master thesis (2026)
Replicated the preprocessing and zero-shot inference of GPFormer, a pretrained glucose-forecasting transformer, with the authors' released weights on 161,751 inputs from 221 participants: 5-minute resampling, gap filling without future leakage, inference on 1,000 subsets stratified by age and sex; 30-minute RMSE 23.0 mg/dL, inside the published range. Earlier: Python checks of about 62.6 million CGM readings across 9 datasets for demographic coverage.

### More
| Project | What | Stack |
|---|---|---|
| [diabetes-ml-analysis](https://github.com/BajpaiH22/diabetes-ml-analysis) | 3,000 patient records; found and corrected a structural bias (~51 % gestational cases); K-means | Python |
| [flutter-ble-app](https://github.com/BajpaiH22/flutter-ble-app) | Bluetooth Low Energy sensor app with GPS, CSV logging, alarms and map view; iOS and Android | Flutter, Dart |
| [travel-planner-mcp](https://github.com/BajpaiH22/travel-planner-mcp) | MCP server with tools for weather, places, itineraries and distances, used from Claude Desktop | Python, FastMCP, Docker |
| [MigrationAIToolGemeinde](https://github.com/BajpaiH22/MigrationAIToolGemeinde) | RAG assistant that can be attached to a municipality website; deployed with GitHub Actions | TypeScript |

**Earlier work (not on GitHub):** C# (WPF) desktop app for the Empatica E4 wristband with its SDK and BLE; Unity C# VR research platforms with the Cyberith Virtualizer (5 research projects); survey code in HTML and JavaScript for more than 50 research projects at TU/e.

---

[Kaggle](https://www.kaggle.com/code/harshitabaj) · Central Switzerland
