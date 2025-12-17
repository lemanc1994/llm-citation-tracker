# 🔍 LLM Citation Tracker

**Competitive intelligence for AI search visibility** - Track how your competitors appear in LLM citations.

![Python](https://img.shields.io/badge/python-3.9+-blue.svg)
![Flask](https://img.shields.io/badge/flask-3.0-green.svg)

## What It Does

1. **Query Analysis** - Run any search query through Claude and see which competitor brands/domains get cited
2. **Visibility Check** - Test how often a specific competitor appears across multiple relevant queries
3. **Page Analysis** - Analyze competitor pages to understand what makes them "citation-worthy"

## Quick Start

### 1. Clone & Install

```bash
git clone https://github.com/yourusername/llm-citation-tracker.git
cd llm-citation-tracker
pip install -r requirements.txt
```

### 2. Set Your API Key

```bash
export ANTHROPIC_API_KEY=your-key-here
```

### 3. Run Locally

```bash
python app.py
```

Then open http://localhost:5000

---

## Deployment Options

### Option A: Render (Recommended - Free Tier)

1. Push to GitHub
2. Go to [render.com](https://render.com) → New Web Service
3. Connect your repo
4. Settings:
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `gunicorn app:app`
5. Add environment variable: `ANTHROPIC_API_KEY`
6. Deploy!

### Option B: Railway

```bash
# Install Railway CLI
npm install -g @railway/cli

# Login and deploy
railway login
railway init
railway add
railway variables set ANTHROPIC_API_KEY=your-key
railway up
```

### Option C: Fly.io

```bash
# Install flyctl, then:
fly launch
fly secrets set ANTHROPIC_API_KEY=your-key
fly deploy
```

---

## How to Use

### 🔎 Query Analysis
Enter a search query like *"best project management tools for remote teams"* and see which domains Claude cites. Optionally add competitor domains to highlight when they appear.

### 📈 Competitor Visibility  
Enter a competitor domain and a list of queries. The tool will run each query and calculate what percentage of the time that competitor gets cited.

### 📄 Page Analysis
Paste a competitor's URL to analyze what makes it citation-worthy:
- Authority signals
- Content structure
- Data richness
- Expertise markers
- Recommendations to improve

---

## Project Structure

```
llm-citation-tracker/
├── app.py              # Flask backend + API routes
├── templates/
│   └── index.html      # Frontend UI
├── requirements.txt
├── citations.db        # SQLite (auto-created)
└── README.md
```

---

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/query` | POST | Run query, extract citations |
| `/api/competitor-check` | POST | Check visibility across queries |
| `/api/analyze-page` | POST | Analyze page citation factors |
| `/api/competitors` | GET/POST/DELETE | Manage competitor list |
| `/api/stats` | GET | Get overall statistics |
| `/api/history` | GET | Get query history |

---

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `ANTHROPIC_API_KEY` | Yes | Your Anthropic API key |

---

## Tips for Best Results

- **Queries**: Use natural language queries that your target audience would search
- **Multiple queries**: Test 5-10 variations to get a realistic visibility rate
- **Page analysis**: Compare your pages vs competitor pages to spot gaps
- **Track over time**: The database stores all results for trend analysis

---

## License

MIT