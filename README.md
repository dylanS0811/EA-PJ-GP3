# Spring AI Demo — RAG + Multimodal + Observability

A compact Spring Boot 3.3 app that demonstrates:

- **Chat, Summarize, Translate**
- **Image generation**
- **RAG (grounded Q&A)**
- **Audio**: Speech-to-Text (transcribe) & Text-to-Speech (TTS)
- **Observability**: Micrometer → Prometheus → Grafana

The UI is a single modern page served from `src/main/resources/static/index.html`.

---

## Contents

- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Configure your OpenAI key](#configure-your-openai-key)
- [Run the app](#run-the-app)
- [Observability (Prometheus + Grafana)](#observability-prometheus--grafana)
- [Using the UI](#using-the-ui)
- [HTTP API](#http-api)
- [Common PromQL you can paste](#common-promql-you-can-paste)
- [Project structure](#project-structure)
- [Troubleshooting](#troubleshooting)
- [License](#license)

---

## Architecture

```
Browser (index.html)
│
▼
Spring Boot (REST)
├─ Chat / Summarize / Translate (Spring AI Chat)
├─ Image generation (Spring AI ImageModel)
├─ RAG ingest/ask (simple in-memory vector store)
├─ Audio:
│     ├─ /audio/transcribe  (STT)
│     └─ /audio/tts         (TTS)
└─ Micrometer metrics → /actuator/prometheus
▲
│
Prometheus (Docker)
▲
│
Grafana (Docker)
```

---

## Prerequisites

- **Java 17+** and **Maven 3.9+**
- **Docker Desktop** (for Prometheus/Grafana)
- An **OpenAI API key** — _you keep and use your own key_

---

## Configure your OpenAI key

Set `OPENAI_API_KEY` in your environment (recommended):

**macOS / Linux**

```bash
export OPENAI_API_KEY=sk-XXXXX
```

**Windows (PowerShell)**

```powershell
setx OPENAI_API_KEY "sk-XXXXX"
```

> The app reads `spring.ai.openai.api-key` from the environment.
> You can also edit `src/main/resources/application.yml` to hardcode a key (not recommended).

---

## Run the app

### Option A: Dev mode

```bash
mvn spring-boot:run
```

Open the UI: <http://localhost:8080>

### Option B: Build a jar

```bash
mvn -DskipTests package
java -jar target/spring-ai-demo-0.0.1-SNAPSHOT.jar
```

---

## Observability (Prometheus + Grafana)

We ship an `ops/` folder with ready-to-run containers.

1. **Start the stack**

```bash
cd ops
docker compose up -d
```

- Prometheus: <http://localhost:9090>
- Grafana: <http://localhost:3000>

2. **Prometheus scrape target**

`ops/prometheus.yml` is already configured to scrape the Spring app at:

```yaml
scrape_configs:
  - job_name: spring-ai-demo
    metrics_path: /actuator/prometheus
    static_configs:
      - targets: ['host.docker.internal:8080']
```

> On Linux (non-Docker-Desktop), replace `host.docker.internal` with your **host IP** or add:
> `--add-host=host.docker.internal:host-gateway` to your Prometheus container run options.

3. **Grafana data source**

- In Grafana → **Connections → Data sources → Add data source → Prometheus**
- URL: `http://localhost:9090`
- **Save & test**

4. **Create your first dashboard**

- Dashboards → **New → New dashboard** → **Add visualization** → Prometheus
- Paste one of the PromQL queries from the section below.

---

## Using the UI

Open <http://localhost:8080> and try:

1. **Chat** — ask anything.
   Answers render in a nice “assistant” block and can be **copied**.
2. **Summarize / Translate** — paste content, click the button.
   Result blocks have **Copy** and **Clear** actions.
3. **Image generation** — try: `a tuxedo cat astronaut, cinematic, 8k`.
4. **RAG** — paste some context, click **Ingest**, then ask grounded questions.
5. **Audio**
   - **Record or upload** audio → **Transcribe** → (optionally) **Send transcript to Chat**.
   - **Text → Speech (TTS)**: type text, choose voice (e.g., `alloy`), click **Generate speech**.

> The UI has defensive “loading” states; if a button ever looks stuck, refresh the page and check the browser console/network tab for the failed request.

---

## HTTP API

> All endpoints are under `/api`.

### 1) Chat

```
POST /api/chat
Content-Type: application/json
{
  "input": "Hello!"
}
```

### 2) Summarize

```
POST /api/summarize
Content-Type: application/json
{
  "text": "Long text…",
  "maxWords": 120
}
```

### 3) Translate

```
POST /api/translate
Content-Type: application/json
{
  "text": "你好",
  "to": "en"
}
```

### 4) Image generation

```
POST /api/image
Content-Type: application/json
{
  "prompt": "a tuxedo cat astronaut, cinematic"
}
```

Returns either a **URL** or a **base64** image string.

### 5) Speech-to-Text (STT)

```
POST /api/audio/transcribe
Content-Type: multipart/form-data
file=@your_audio.webm
```

Optional `language` form field if you want to hint the language.

### 6) Text-to-Speech (TTS)

```
POST /api/audio/tts
Content-Type: application/json
{
  "text": "Hello world",
  "voice": "alloy"
}
```

Returns `{ "audioB64": "...", "mime": "audio/mpeg" }`.

---

## Common PromQL you can paste

> Use **Time series** panels for the first two; **Stat** panels also work for single numbers.

**AI requests / sec (by feature)**

```promql
sum by (type) (rate(ai_requests_total[1m]))
```

**AI errors / sec (by feature)**

```promql
sum by (type) (rate(ai_errors_total[1m]))
```

**AI latency p95 (by feature)**

```promql
histogram_quantile(
  0.95,
  sum by (le, type) (rate(ai_latency_seconds_bucket[5m]))
)
```

**HTTP requests / sec**

```promql
sum(rate(http_server_requests_seconds_count[1m]))
```

**HTTP latency p95 (by URI)**

```promql
histogram_quantile(
  0.95,
  sum by (le, uri) (rate(http_server_requests_seconds_bucket[5m]))
)
```

---

## Project structure

```
spring-ai-demo
├── src/main/java/com/example/sainaidemo
│   ├── AiController.java           # Chat, Summarize, Translate, Image, STT, TTS
│   ├── RagController.java          # RAG ingest/ask
│   └── RagConfig.java              # In-memory vector store, beans
├── src/main/resources/static
│   └── index.html                  # Single-page UI
├── src/main/resources
│   └── application.yml             # Spring AI + app config
└── ops
    ├── docker-compose.yml          # Prometheus + Grafana
    └── prometheus.yml              # Scrape config (targets host.docker.internal:8080)
```

---

## Troubleshooting

- **401/403 from OpenAI**: your `OPENAI_API_KEY` is missing or invalid.
- **Mic not working**: allow microphone permission in the browser and refresh.
- **TTS or Image fails**: your account/org may not have that model enabled; check your OpenAI model access.
- **Grafana can’t connect to Prometheus**: ensure `localhost:9090` is reachable and Prometheus is running.
- **Prometheus can’t scrape the app**:
  - Confirm the Spring Boot app is on port **8080** and `/actuator/prometheus` is enabled.
  - On Linux, update `ops/prometheus.yml` to use your host IP instead of `host.docker.internal`.

---
