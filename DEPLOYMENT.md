# 🚨 VANGUARD — Deployment Guide

## Your 3 Models

| Model | Best For | Speed |
|-------|----------|-------|
| `gemma4:12b` | Best reasoning quality, richest debate responses | Slowest |
| `gemma4` | Good balance of quality and speed | Medium |
| `llama3.2:3b-instruct-q4_K_M` | Fastest responses, good for live demo | Fastest |

**Recommendation:** Use `gemma4` for rehearsing, `llama3.2:3b` for live demo (speed matters on stage).

---

## Step-by-Step Deployment

### STEP 1: Start Ollama (your LLM engine)

```bash
# CRITICAL: Enable CORS so the browser can reach Ollama
OLLAMA_ORIGINS=* ollama serve
```

In a **second terminal**, verify your models are ready:
```bash
ollama list
# Should show: gemma4:12b, gemma4, llama3.2:3b-instruct-q4_K_M
```

Pre-warm a model (loads it into memory, first response will be instant):
```bash
ollama run gemma4 "hello"
# Then Ctrl+D to exit
```

---

### STEP 2: Open the Vanguard UI

**Simplest (no server needed):**
```bash
# Just open the file in your browser
open index.html          # macOS
xdg-open index.html      # Linux
start index.html         # Windows
```

**Or serve it properly (recommended):**
```bash
npx serve .
# → http://localhost:3000
```

---

### STEP 3: Switch to LLM Mode

1. In the **left sidebar**, find the **LLM ENGINE** section
2. Select your model from the dropdown (gemma4:12b / gemma4 / llama3.2:3b)
3. Click the **RULE-BASED** toggle → it switches to **LLM: GEMMA4** (green)
4. The status below should show "3 models available" (green dot)
5. Now all 4 agents will use Ollama for their reasoning

**If Ollama shows "offline":**
- Make sure you ran `OLLAMA_ORIGINS=* ollama serve` (the CORS flag matters!)
- Check the endpoint field says `http://localhost:11434`

---

### STEP 4: Deploy on OpenSwarm

```bash
# 1. Clone OpenSwarm
git clone https://github.com/unohee/OpenSwarm.git
cd OpenSwarm

# 2. Install dependencies
npm install

# 3. Create your .env file
cat > .env << 'EOF'
# No API keys needed for rule-based mode
# Add these if you want OpenSwarm's own LLM features:
# ANTHROPIC_API_KEY=your-key
# OPENAI_API_KEY=your-key
EOF

# 4. Copy the Vanguard config
cp /path/to/vanguard/config.yaml ./config.yaml

# 5. Start OpenSwarm
npm run dev
# Dashboard opens at http://localhost:3847
```

Now open `index.html` — the header will show **SWARM: LIVE** (green dot), and:
- The "OPENSWARM DASHBOARD" button opens the built-in dashboard
- Crisis events are reported to OpenSwarm's chat API
- The Swarm monitors your agent pipeline

---

### STEP 5: Docker Deployment (Production)

```bash
cd /path/to/vanguard

# Start the UI server
docker-compose up -d
# → Vanguard UI at http://localhost:8080

# Ollama still runs on the host (not in Docker)
OLLAMA_ORIGINS=* ollama serve
```

---

## How the Two Modes Work

### RULE-BASED mode (default)
- Zero latency, deterministic, offline
- Agents use pre-written reasoning chains from your base code
- Perfect for reliable demos — same output every time
- The debate loop, tool calls, and rulings are all scripted

### LLM mode (toggle ON)
- Each agent calls Ollama with its role-specific system prompt
- Agent gets the rule-based data as context (scans, regulations, etc.)
- Model generates natural-language responses
- Falls back to rule-based if Ollama errors
- Debate rounds are fully LLM-generated

### Hybrid Strategy (recommended for demo)
1. Start in **RULE-BASED** mode for the first preset scenario (fast, reliable)
2. Switch to **LLM mode** for the live wildcard from judges (shows real AI)
3. This way you get reliability + spectacle

---

## Architecture Summary

```
┌─────────────────────────────────────────────┐
│           index.html (Vanguard UI)           │
│                                              │
│  ┌──────────┐  ┌────────────┐  ┌─────────┐  │
│  │ Agent    │  │ War Room   │  │ Metrics │  │
│  │ Roster   │  │ Transcript │  │ + Intel │  │
│  │ + LLM    │  │            │  │         │  │
│  │ Config   │  │            │  │         │  │
│  └──────────┘  └────────────┘  └─────────┘  │
│         │              │              │      │
│    ┌────┴──────────────┴──────────────┘      │
│    │  Agent Engine (JS)                      │
│    │  Rule-based ←→ Ollama LLM (toggle)      │
│    └────┬─────────────┬──────────────┘       │
└─────────┼─────────────┼─────────────────────┘
          │             │
          ▼             ▼
  ┌──────────────┐  ┌──────────────────┐
  │ Ollama       │  │ OpenSwarm        │
  │ :11434       │  │ :3847            │
  │              │  │                  │
  │ gemma4:12b   │  │ Dashboard        │
  │ gemma4       │  │ SSE events       │
  │ llama3.2:3b  │  │ REST API         │
  └──────────────┘  └──────────────────┘
```

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Ollama shows "offline" | Run `OLLAMA_ORIGINS=* ollama serve` — the CORS flag is required |
| Model is very slow | Switch to `llama3.2:3b` in the dropdown — it's 4x faster |
| Judge garbles JSON | Not an issue — JSON parsing is only in rule-based mode |
| OpenSwarm won't start | Check `.env` exists and `config.yaml` is valid YAML |
| "SWARM: OFF" in header | OpenSwarm isn't running at localhost:3847 — start it first |
| LLM responses are generic | The system prompts include role context — try `gemma4:12b` for richer output |
