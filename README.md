<div align="center">

# Anvesham

**A Hinglish credit-card onboarding assistant where a small intent model reads the customer, an LLM does the talking, and plain Python rules make every credit decision.**

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Tests](https://img.shields.io/badge/tests-24%20passing-brightgreen?logo=pytest)
![FastAPI](https://img.shields.io/badge/FastAPI-optional-009688?logo=fastapi&logoColor=white)
![Intent model](https://img.shields.io/badge/intent%20model-MuRIL--base-orange)
![Runs offline](https://img.shields.io/badge/demo-runs%20offline%2C%20no%20keys-blue)

<img src="docs/assets/demo-ui.png" alt="Hinglish Card Assistant: chat on the left, intent panel, decision engine result and watch-points on the right" width="900">

<sub>Captured from a local run in the default offline mode (mock intent classifier and mock LLM). The persona is #8, an applicant whose typed income is contradicted by bank data.</sub>

</div>

---

## The problem

Many Indian credit-card applicants write the way they talk: romanized, code-mixed Hinglish such as *"salary slip nahi hai to card milega kya?"*. A chat assistant has to understand that. At the same time, a credit decision must be explainable and repeatable, so it cannot come from a generative model whose output changes from run to run.

## What it does

Anvesham splits the job into three layers that do not overlap:

1. **Understand.** Each customer message goes to an intent classifier: a fine-tuned [MuRIL-base](https://huggingface.co/google/muril-base-cased) model served on CPU, or a rule-based stand-in when the weights are not present. It returns the intent, the confidence and the top alternatives.
2. **Converse.** An LLM (Sarvam AI or Groq, or an offline mock) writes the reply in the customer's style. If the intent is off-topic (weather, music, food orders and so on), a fixed Hinglish message steers the customer back to the application before any LLM call is made.
3. **Decide.** A deterministic rules engine sets status, path, credit limit, card product and KYC mode. No LLM output reaches it.

The web UI shows all three side by side on every turn, together with the scenario's "watch-for" points.

## Features

| Feature | Status | Details |
|---|---|---|
| Deterministic decision engine | Working, tested | Bureau bands (≥780 super prime, 740–779 prime, 690–739 near prime, <690 secured), new-to-credit paths, Account Aggregator income check with a 25% overstatement tolerance, FOIR cap of 50%, student and pre-approved tracks. All thresholds live in [`app/engine/config.py`](app/engine/config.py). |
| 12 acceptance personas | Working, tested | Each persona has an expected status and path; the tests assert all 12. Specs are in [`windows_handoff/SCENARIOS.md`](windows_handoff/SCENARIOS.md). |
| Off-topic steering | Working | 21 non-banking intents trigger a fixed Hinglish redirect ([`app/llm/base.py`](app/llm/base.py)). |
| Web UI | Working | Single page: chat, persona picker, auto-play, intent panel, decision panel, watch-points. |
| Two server modes | Working | Standard-library HTTP server with no pip installs, or FastAPI + Uvicorn. Both expose the same endpoints. |
| Mock intent classifier | Working | Regex patterns over Hinglish, Hindi and English keywords. Used by default. |
| MuRIL intent service | Code present, not run here | [`model_service/serve.py`](model_service/serve.py) loads weights from `model_service/muril_intent/`. The weights are not in the repository; you train them with the notebook. |
| Sarvam / Groq LLM | Code present, not run here | Needs your own API key. |
| Voice input and output | Partly | The browser's Web Speech API (`hi-IN`) handles speech by default. Server-side STT/TTS uses Sarvam (`saaras:v3`, `bulbul:v3`) or Groq Whisper and needs a key. |
| Banking intent dataset (phase 2) | Broken | `training/make_banking_dataset.py` fails with `KeyError: "['y'] not in index"` (see Limitations). |

## How it works

```mermaid
flowchart LR
    U["Customer message<br/>(Hinglish, Hindi, English)"] --> API["/api/chat<br/>app/main.py or app/server.py"]
    API --> INT{"INTENT_MODE"}
    INT -->|mock| MOCK["Regex classifier<br/>app/intent/service.py"]
    INT -->|service| SVC["MuRIL-base on CPU<br/>model_service/serve.py :8000"]
    SVC -. unreachable .-> MOCK
    MOCK & SVC --> STEER{"Off-topic intent?"}
    STEER -->|yes| FIX["Fixed Hinglish redirect"]
    STEER -->|no| LLM["LLM_PROVIDER<br/>mock / Sarvam / Groq"]
    P["Selected persona profile<br/>+ mock CIBIL and AA data"] --> ENG["DecisionEngine<br/>app/engine/rules.py"]
    API --> ENG
    FIX & LLM & ENG --> UI["Response: reply, intent, decision,<br/>watch-points"]
```

The decision engine reads the **selected persona's profile** and the mock bureau and Account Aggregator data. It does not read anything the customer types into the chat. The chat and the decision are shown together, but they are not yet connected (see Limitations).

### Why a small classifier in front of the LLM

- **Grounding.** The LLM receives a structured `detected_intent` label, so it does not have to infer intent from the raw text.
- **Guardrail without an LLM call.** Off-topic messages are caught by the classifier and answered with a fixed message.
- **Indic vocabulary.** MuRIL was pre-trained on Indian languages and their transliterations; its vocabulary has 197,285 tokens (from the public model config).
- **Runs locally.** The classifier needs no API key. A fine-tuned MuRIL-base with 56 output classes has about 238M parameters (computed from the public config), small enough for CPU inference.

These are design reasons. Latency, accuracy and cost savings of the trained model have not been measured in this repository.

## Tech stack

| Area | Technology |
|---|---|
| Language | Python 3.10+ (standard library only for the default server) |
| Web | FastAPI, Uvicorn, Pydantic v2 (optional), `http.server` (default fallback) |
| Intent model | `google/muril-base-cased`, PyTorch 2.5 (CPU), Transformers 4.46 |
| Training | Jupyter notebook for a Kaggle or Colab T4 GPU, cosine warm-up schedule, label smoothing, romanization and chat-style augmentation |
| LLM providers | Sarvam AI (`sarvam-105b-conversations`), Groq (`llama-3.3-70b-versatile`), offline mock |
| Voice | Browser Web Speech API; Sarvam `saaras:v3` / `bulbul:v3`; Groq `whisper-large-v3` |
| Frontend | One static HTML page with vanilla JavaScript |
| Tests | pytest, plus a standalone runner that needs no pytest |
| Packaging | Dockerfile for the model service |

## Getting started

### Prerequisites

- Python 3.10 or newer. The commands below were run with Python 3.12 (FastAPI mode and tests) and 3.13 (standard-library server).
- No API keys are needed for the default offline mode.

### 1. Run with no installs (standard-library server)

```powershell
# Windows PowerShell
git clone https://github.com/Jihaan-Jain/Anvesham.git
cd Anvesham
python app/server.py
```

```bash
# macOS / Linux
git clone https://github.com/Jihaan-Jain/Anvesham.git
cd Anvesham
python3 app/server.py
```

Open http://localhost:8100. To use another port, set `PORT` first (`$env:PORT = "8200"` in PowerShell, `PORT=8200 python3 app/server.py` in bash).

### 2. Run with FastAPI

```powershell
# Windows PowerShell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m uvicorn app.main:app --host 127.0.0.1 --port 8100
```

```bash
# macOS / Linux
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m uvicorn app.main:app --host 127.0.0.1 --port 8100
```

On Windows, `.\run_all.ps1` does the same in one step: it creates `.env` from `.env.example` if needed, starts the model service when `INTENT_MODE=service` and the weights exist, opens the browser, and picks FastAPI or the standard-library server depending on what is installed.

### 3. Try the API

```bash
curl -s -X POST http://localhost:8100/api/chat -H "Content-Type: application/json" \
  -d '{"message":"aaj mumbai me barish hogi kya","persona_id":"ntc_overstated","turn_index":1}'
```

In mock mode this returns `"intent": "weather_query"`, `"steered_back": true`, and a decision of `secured_offer` / `secured` with a ₹25,000 limit.

| Endpoint | Purpose |
|---|---|
| `GET /` | Web UI |
| `GET /api/health` | Active providers and modes |
| `GET /api/personas` | The 12 personas with expected outcomes and watch-points |
| `POST /api/chat` | Intent, reply, decision and watch-points for one turn |
| `POST /api/voice/stt` | Server-side speech-to-text |

### 4. Optional: the real MuRIL intent model

1. Train it with [`windows_handoff/training/anveshan_muril_deploy.ipynb`](windows_handoff/training/anveshan_muril_deploy.ipynb) on a Kaggle or Colab T4 GPU (the notebook says about 40 minutes). It writes `muril_intent.zip`.
2. Unzip it into `model_service/muril_intent/`.
3. Start the service and point the app at it:

```powershell
cd model_service
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
$env:MODEL_DIR = ".\muril_intent"; .venv\Scripts\python -m uvicorn serve:app --port 8000
# then, in the app's .env:  INTENT_MODE=service
```

The service has its own demo page at http://localhost:8000. If it is unreachable, the app falls back to the mock classifier and adds a `fallback_warning` to the response.

## Configuration

Copy `.env.example` to `.env` (`Copy-Item .env.example .env` in PowerShell, `cp .env.example .env` in bash). Both servers load `.env` at startup.

| Variable | Default | Used by | Purpose |
|---|---|---|---|
| `LLM_PROVIDER` | `mock` | app | `mock`, `sarvam` or `groq` |
| `SARVAM_API_KEY` | empty | app | Needed for the Sarvam LLM and voice |
| `SARVAM_MODEL` | `sarvam-105b-conversations` | app | Sarvam chat model |
| `GROQ_API_KEY` | empty | app | Needed for the Groq LLM and voice |
| `GROQ_MODEL` | `llama-3.3-70b-versatile` | app | Groq chat model |
| `INTENT_MODE` | `mock` | app | `mock` or `service` |
| `INTENT_SERVICE_URL` | `http://localhost:8000` | app | Address of the MuRIL service |
| `VOICE_PROVIDER` | `mock` | app | `mock` (browser speech), `sarvam` or `groq` |
| `PORT` | `8100` | `app/server.py` | Port for the standard-library server |
| `MODEL_DIR` / `INTENT_MODEL_DIR` | `./muril_intent` | model service | Folder with the fine-tuned weights |
| `MAX_LEN` | `64` | model service | Token truncation length |
| `TORCH_THREADS` | CPU count | model service | PyTorch CPU threads |

## Project structure

```
Anvesham/
├── app/
│   ├── engine/          # Decision engine: config.py (thresholds), rules.py, models.py, mock_data.py
│   ├── intent/          # Intent client: MuRIL service call with regex-mock fallback
│   ├── llm/             # LLM providers: base (steering), mock, sarvam, groq, factory
│   ├── voice/           # STT/TTS providers: mock, sarvam, groq, factory
│   ├── static/          # index.html (the whole UI)
│   ├── personas.py      # The 12 acceptance personas
│   ├── main.py          # FastAPI server
│   └── server.py        # Standard-library server, same endpoints
├── model_service/       # MuRIL CPU inference service, client, labels.json (56 intents), Dockerfile
├── training/            # Phase 2: banking dataset generator, banking notebook, augmentation utils
├── windows_handoff/     # Original build brief, SCENARIOS.md, intent-model training notebook and data
├── tests/               # pytest acceptance tests + standalone runner
├── docs/assets/         # README screenshot
├── ARCHITECTURE.md      # Longer architecture write-up
├── run_all.ps1          # Windows one-step launcher
├── requirements.txt     # App dependencies (FastAPI mode and tests)
└── .env.example         # Configuration template
```

## Test results

The tests cover the decision engine: each of the 12 personas must produce its expected status and path, and 12 more tests check limits, verification methods and KYC modes.

```bash
python -m pytest -q tests/
```

```
24 passed in 0.20s
```

Without pytest:

```bash
python tests/run_tests.py
```

```
Summary: 12 passed, 0 failed out of 12 personas.
```

Both were run on Windows 11 with Python 3.12 (pytest) and 3.13 (standalone runner). The intent model, the LLM providers and the voice providers have no automated tests.

## Limitations

- **The chat does not drive the decision.** The engine evaluates the selected persona's stored profile. Income or details typed in the chat are not parsed or passed to it. The demo shows how each persona *should* be decided, not a live decision on what the customer says.
- **Mock mode reports synthetic latencies.** The mock classifier adds a fixed 17.5 ms and the mock LLM adds 15–18 ms to their reported `latency_ms`, so the timings in the UI in default mode are not measurements. In one request, the mock intent reported 18.3 ms while the whole turn took 1.1 ms.
- **The trained model is not in the repo**, and no evaluation results (F1, accuracy, CPU latency) are committed. The training notebook trains on all rows without a held-out split.
- **The intent labels are general-assistant intents** (alarms, weather, music), not banking intents. Inside a banking flow they are mainly useful for spotting off-topic messages. Phase 2 is meant to fix this.
- **Phase 2 is broken.** `python training/make_banking_dataset.py` stops with `KeyError: "['y'] not in index"`: it builds a `target` column, but `augment()` in `training/common.py` expects `y`. `train_banking.ipynb` in turn reads a `target` column that `augment()` does not output.
- **The mock classifier is keyword-based.** For example, *"mujhe credit card chahiye"* is classified as `general_chitchat`.
- **Bureau and Account Aggregator data are mocks** keyed by persona id. There is no real CIBIL or AA integration, no authentication and no persistence.
- **`model_service/` and `windows_handoff/model_service/` are near-duplicates** (only the `INTENT_MODEL_DIR` override differs).

## Roadmap

- [ ] Extract income, EMIs and consent from the conversation and feed them to the decision engine
- [ ] Fix the `target`/`y` column mismatch so the phase 2 banking dataset and notebook run
- [ ] Add a held-out evaluation for the MuRIL model and commit F1 and CPU latency numbers
- [ ] Report real timings in mock mode instead of fixed offsets
- [ ] Add tests for the intent client, steering logic and API endpoints
- [ ] Remove the duplicate `model_service/` copy

## Author

**Jihaan Jain**: [GitHub @Jihaan-Jain](https://github.com/Jihaan-Jain)
