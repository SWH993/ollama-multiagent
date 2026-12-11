# Terminalowy Asystent Multi-Agent (Ollama)

Lokalny, terminalowy asystent AI oparty na **Ollamie**, łączący architekturę **5 współpracujących agentów** z wyspecjalizowanymi trybami jednosilnikowymi oraz opcjonalnym wyszukiwaniem w sieci (`/web`) przez DuckDuckGo.

## Główne możliwości

- **Tryb domyślny (narada 5 ról):** wieloetapowy przepływ pracy realizowany lokalnie:
  1. **Architekt** (`qwen3.5:4b`) – układa zwięzły plan odpowiedzi.
  2. **Twórca** (`qwen3.5:4b`) – pisze pierwszy szkic na podstawie planu.
  3. **Sceptyk** (`qwen3.5:9b`) – równolegle weryfikuje fakty, spójność z datą i brak dygresji.
  4. **Praktyk** (`qwen3.5:4b`) – równolegle ocenia jasność, styl i zwięzłość polszczyzny.
  5. **Redaktor Naczelny** (`SpeakLeash/bielik-11b-v3.1-instruct:Q4_K_M`) – składa finalną odpowiedź ze streamingiem na żywo.
- **Tryby specjalne (komendy):**
  - `/fast <pytanie>` – szybka odpowiedź jednym lekkim modelem (`qwen3.5:4b`).
  - `/sec <zadanie>` – asystent homelab, SOC i bezpieczeństwa (wektory, artefakty w logach, detekcja/mitygacja na `qwen3.5:9b`).
  - `/code <zadanie>` – pisanie, analiza i debugowanie kodu (`qwen3-coder:latest`).
  - `/gpt <pytanie>` – ogólne zadania i rozumowanie z użyciem `gpt-oss:20b`.
  - `/web <pytanie>` – pobiera kontekst z DuckDuckGo przed udzieleniem odpowiedzi (można łączyć z dowolnym trybem, np. `/gpt /web ...` lub `/sec /web ...`).
  - `"exit", "wyjdź", "wyjdz", "quit", "q"` – pozwala na wyjście z programu i wyświetla wiadomość pożegnalną.
- **Statystyki i zapis historii:** pomiar czasu każdego etapu, liczby wygenerowanych tokenów, przepustowości (`tok/s`) oraz automatyczny zapis wyników do `wyniki_agentow.txt`.

## Wymagania

- **Python** 3.10+
- **Ollama** zainstalowana i uruchomiona lokalnie (`ollama serve`)
- Pobrane modele w Ollamie:

```bash
ollama pull qwen3.5:4b
ollama pull qwen3.5:9b
ollama pull SpeakLeash/bielik-11b-v3.1-instruct:Q4_K_M
ollama pull qwen3-coder:latest
ollama pull gpt-oss:20b
```

## Instalacja i uruchomienie

### 1. Sklonuj repozytorium i utwórz środowisko wirtualne:

```bash
git clone https://github.com/SWH993/ollama-multiagent.git
cd ollama-multiagent
python3 -m venv .venv
source .venv/bin/activate
```

### 2. Zainstaluj zależności:
```bash
pip install -r requirements.txt
```

### 3. Uruchom skrypt:
```bash
python3 asystent.py
```

## Przykład użycia:
```
Wyjaśnij krótko, czym różni się TCP od UDP.
/fast Podaj 3 komendy do sprawdzenia użycia dysku w Linuksie.
/sec Przeanalizuj podejrzane logowania SSH w /var/log/auth.log.
/code Napisz w Pythonie parser logów Nginx zliczający kody HTTP 4xx i 5xx.
/gpt Porównaj zalety i wady konteneryzacji LXC względem Dockera w homelabie.
/gpt /web Sprawdź najnowsze wydanie jądra Linux i główne zmiany.
```

## Konfiguracja

Na początku pliku skryptu możesz łatwo dopasować używane modele oraz parametry generowania (num_ctx, num_predict, temperature) do możliwości swojego sprzętu (VRAM / pamięć współdzielona GPU):

```python
MODEL_SZYBKI = "qwen3.5:4b"
MODEL_MADRY = "qwen3.5:9b"
MODEL_REDAKTOR = "SpeakLeash/bielik-11b-v3.1-instruct:Q4_K_M"
MODEL_SEC = "qwen3.5:9b"
MODEL_CODE = "qwen3-coder:latest"
MODEL_GPT = "gpt-oss:20b"
```

