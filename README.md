<!--
  ╔══════════════════════════════════════════════════════════╗
  ║  BANNER IMAGE PLACEHOLDER                               ║
  ║  Replace the line below with your own banner:           ║
  ║  ![LexMind Banner](assets/banner.png)                   ║
  ╚══════════════════════════════════════════════════════════╝
-->

<p align="center">
  <h1 align="center">⚖️ LexMind</h1>
  <p align="center"><strong>AI-Powered Legal Intelligence Platform</strong></p>
  <p align="center">Analyze any legal document in minutes. Clause risk scoring, obligation mapping, jurisdiction-aware law recommendations, anomaly detection, and a general legal chat assistant — all in a single HTML file.</p>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/LLaMA%203.3--70B-6a5acd?style=for-the-badge" alt="LLaMA 3.3-70B">
  <img src="https://img.shields.io/badge/Groq%20API-ff6b35?style=for-the-badge" alt="Groq API">
  <img src="https://img.shields.io/badge/Dependencies-Zero-3a8a5a?style=for-the-badge" alt="Zero Dependencies">
  <img src="https://img.shields.io/github/license/himanibhyan/lexmind-ai?style=for-the-badge&color=b8952a" alt="MIT License">
</p>

<p align="center">
  <a href="https://himanibhyan.github.io/lexmind-ai/"><strong>🚀 Live Demo</strong></a>
</p>

---

## 📸 Screenshots

### Overview
At-a-glance dashboard showing document type, risk score, key metrics, and plain-language summary.

![Overview](assets/screenshots/overview.png)

### Clause Analysis
Every clause extracted and scored as High, Medium, or Low risk with color-coded indicators and detailed explanations.

![Clause Analysis](assets/screenshots/clause-analysis.png)

### Obligation Mapping
All obligations structured into a visual map — who owes what to whom, categorized by type with deadlines.

![Obligations](assets/screenshots/obligations.png)

### Applicable Laws
Jurisdiction-aware recommendations for relevant acts, statutes, and specific legal sections.

![Applicable Laws](assets/screenshots/applicable-laws.png)

### Document Q&A
Ask precise questions about your document and get clause-cited answers grounded in the analyzed text.

![Document Q&A](assets/screenshots/document-qa.png)

### Anomalies & Alerts
Conflicting clauses, missing provisions, and unusual terms flagged automatically with deadline tracking.

![Anomalies & Alerts](assets/screenshots/anomalies-alerts.png)

---

## 📸 Features

### 📄 Document Analysis Engine
Upload any legal document — contract, agreement, judgment, NDA, employment letter — via file upload, drag & drop, or paste text directly. Auto-detects document type, identifies all parties, and generates a plain-language summary.

### ⚠️ Clause Risk Scoring
Every clause is automatically extracted and scored **High / Medium / Low** risk with color-coded indicators and plain-English explanations. No legal background needed to understand the output.

### 📌 Obligation Mapping
Structures all obligations into a visual map — **who** owes **what** to **whom** and **by when**. Categorized by type: payment, deadline, condition, or party-specific duty.

### ⚖️ Jurisdiction-Aware Law Recommendations
Based on document type and selected jurisdiction, recommends applicable **acts, statutes, and specific sections**. Supports 8 jurisdictions:
`India` `USA` `UK` `EU` `UAE` `Singapore` `Australia` `Canada`

### 🔍 Anomaly & Contradiction Detection
Automatically flags **conflicting clauses** within the same document and explains the conflict in plain language — e.g. a 30-day notice clause conflicting with an immediate termination clause.

### ⏰ Deadline Extraction
Parses all dates and time-bound obligations into a **visual deadline tracker** with urgency labels: `Urgent` `Upcoming` `Future`.

### 💬 Document Q&A Chat
Ask precise questions about the uploaded document and get answers **cited to specific clauses** — grounded in your document, not general knowledge.

### 🗣️ General Legal Chat Assistant
A fully standalone chat interface — **no document needed**. Ask any legal question across any jurisdiction. Includes quick-topic buttons for common queries like tenant rights, GDPR, wrongful termination, startup IP, and more.

### 📊 Risk Dashboard
At-a-glance overview showing overall **risk score (0–100)**, total clauses, high-risk clause count, total obligations, and deadline count.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| UI Architecture | Single-page app, CSS Grid, CSS custom properties |
| AI Model | LLaMA 3.3-70B Versatile |
| AI API | Groq REST API |
| Prompting | Two-pass pipeline with structured JSON extraction |
| Output Parsing | 4-stage fallback JSON parser |
| Fonts | Google Fonts (Playfair Display, DM Sans, DM Mono) |
| Storage | Browser localStorage (API key only) |
| Deployment | Zero-dependency single HTML file |

---

## ⚡ Getting Started

### Option 1 — Just open it
```bash
# Download the repo and open in browser
open index.html
```

### Option 2 — VS Code Live Server
```bash
# 1. Clone the repo
git clone https://github.com/himanibhyan/lexmind-ai.git

# 2. Open in VS Code
code lexmind-ai

# 3. Right-click index.html → "Open with Live Server"
```

### Option 3 — Any local server
```bash
# Python
python -m http.server 8000

# Node
npx serve .
```

---

## 🔑 API Key Setup

1. Go to [console.groq.com](https://console.groq.com)
2. Sign up (free) → API Keys → Create Key
3. Copy the key (`gsk_...`)
4. Paste it into the LexMind key field (top-left) and click **Save**
5. The key is stored in your browser's localStorage — you only need to do this once

> ⚠️ Never commit your API key to GitHub. LexMind stores it in the browser only — it never touches any server.

---

## 📁 Project Structure

```
lexmind/
├── index.html        # Entire application (HTML + CSS + JS)
├── README.md         # This file
├── .gitignore        # Ignores DS_Store, env files etc
└── LICENSE           # MIT License
```

---

## 🧠 How the AI Pipeline Works

LexMind uses a **two-pass LLM pipeline** to analyze documents:

```
Document Text
      │
      ▼
┌─────────────────────────────┐
│  Pass 1 — Core Analysis     │
│  • Document type & parties  │
│  • Clause risk scoring      │
│  • Obligation mapping       │
│  • Summary & risk score     │
└─────────────┬───────────────┘
              │
              ▼
┌─────────────────────────────┐
│  Pass 2 — Deep Analysis     │
│  • Applicable laws          │
│  • Anomaly detection        │
│  • Contradiction flagging   │
│  • Deadline extraction      │
└─────────────┬───────────────┘
              │
              ▼
        Merged Result
        Rendered in UI
```

**Why two passes?**
Open-source models like LLaMA have token limits. Splitting the analysis into focused tasks produces more accurate, complete results than one giant prompt.

---

## 🔒 Privacy

- Your documents are sent to Groq's API for analysis — review [Groq's privacy policy](https://groq.com/privacy-policy/) before uploading sensitive documents
- No data is stored on any server by LexMind itself
- API key is stored only in your browser's localStorage
- No analytics, no tracking, no backend

---

## ⚠️ Disclaimer

LexMind provides **general legal information only** — not legal advice. Always consult a qualified lawyer for decisions affecting your specific legal situation.

---

## 📄 License

MIT License — free to use, modify, and distribute.

---

## 👩‍💻 Author

**Himani Bhyan**

AI/ML Student passionate about building AI-powered products at the intersection of machine learning, legal technology, and intelligent systems.

- GitHub: https://github.com/himanibhyan
- LinkedIn: https://www.linkedin.com/in/himani-bhyan-64b910321/
