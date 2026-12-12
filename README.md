# Terminal Multi-Agent Assistant (Ollama)

A local, terminal-based AI assistant powered by **Ollama**, combining an architecture of **5 collaborating agents** with specialized single-model modes and optional web search (`/web`) via DuckDuckGo.

## Key Features

- **Default mode (5-role deliberation):** a multi-stage workflow executed locally:
  1. **Architect** (`qwen3.5:4b`) – creates a concise response plan.
  2. **Creator** (`qwen3.5:4b`) – writes the initial draft based on the plan.
  3. **Skeptic** (`qwen3.5:9b`) – verifies facts, date consistency, and lack of digressions in parallel.
  4. **Practitioner** (`qwen3.5:4b`) – evaluates clarity, style, and conciseness in parallel.
  5. **Editor-in-Chief** (`SpeakLeash/bielik-11b-v3.1-instruct:Q4_K_M`) – compiles the final response with live streaming.
- **Special modes (commands):**
  - `/fast <question>` – quick answer using a single lightweight model (`qwen3.5:4b`).
  - `/sec <task>` – homelab, SOC, and security assistant (attack vectors, log artifacts, detection/mitigation on `qwen3.5:9b`).
  - `/code <task>` – code writing, analysis, and debugging (`qwen3-coder:latest`).
  - `/gpt <question>` – general tasks and reasoning using `gpt-oss:20b`.
  - `/web <question>` – fetches context from DuckDuckGo before answering (can be combined with any mode, e.g., `/gpt /web ...` or `/sec /web ...`).
  - `"exit", "wyjdź", "wyjdz", "quit", "q"` – exits the program and displays a farewell message.
- **Statistics and history logging:** measures the duration of each stage, generated token count, throughput (`tok/s`), and automatically saves results to `wyniki_agentow.txt`.

## Requirements

- **Python** 3.10+
- **Ollama** installed and running locally (`ollama serve`)
- Pulled models in Ollama:

```bash
ollama pull qwen3.5:4b
ollama pull qwen3.5:9b
ollama pull SpeakLeash/bielik-11b-v3.1-instruct:Q4_K_M
ollama pull qwen3-coder:latest
ollama pull gpt-oss:20b
```

## Installation and Usage

### 1. Clone the repository and create a virtual environment:

```bash
git clone https://github.com/SWH993/ollama-multiagent.git
cd ollama-multiagent
python3 -m venv .venv
source .venv/bin/activate
```

### 2. Install dependencies:

```bash
pip install -r requirements.txt
```

### 3. Run the script:

```bash
python3 asystent.py
```

## Usage Examples

```text
Explain briefly the difference between TCP and UDP.
/fast Give 3 commands to check disk usage in Linux.
/sec Analyze suspicious SSH logins in /var/log/auth.log.
/code Write a Python Nginx log parser that counts HTTP 4xx and 5xx status codes.
/gpt Compare the pros and cons of LXC containerization versus Docker in a homelab.
/gpt /web Check the latest Linux kernel release and its main changes.
```

## Configuration

At the top of the script file, you can easily adjust the models and generation parameters (`num_ctx`, `num_predict`, `temperature`) to match your hardware capabilities (VRAM / shared GPU memory):

```python
MODEL_SZYBKI = "qwen3.5:4b"
MODEL_MADRY = "qwen3.5:9b"
MODEL_REDAKTOR = "SpeakLeash/bielik-11b-v3.1-instruct:Q4_K_M"
MODEL_SEC = "qwen3.5:9b"
MODEL_CODE = "qwen3-coder:latest"
MODEL_GPT = "gpt-oss:20b"
```