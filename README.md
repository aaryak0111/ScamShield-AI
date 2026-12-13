# 🛡️ ScamShield AI

**Think before you click.** An explainable, browser-based security screening tool for suspicious URLs and scam-like messages.

ScamShield AI is a portfolio-ready full-stack project that demonstrates API design, input validation, heuristic threat scoring, persistence, responsive UI design, and basic security awareness.

> **Important:** The current engine uses transparent heuristics and keyword patterns. It is an educational screening aid, not a production-grade malware scanner, reputation service, or guarantee that a link/message is safe. A low score does not mean a link is trustworthy.

## Features

- URL screening for common red flags: HTTP, raw IP hosts, unusually long domains, multiple hyphens, deep subdomains, suspicious terms, and `@` URL tricks.
- Message screening for common scam patterns: urgency, requests for OTP/PIN/password, unexpected rewards, account threats, payment requests, and links.
- Explainable risk score from 0–100 with low / medium / high classifications.
- Recommended next steps based on the result.
- SQLite scan history and clear-history action.
- Responsive dark dashboard.
- FastAPI backend with interactive API documentation.

## Stack

- Frontend: HTML5, CSS3, vanilla JavaScript
- Backend: Python + FastAPI
- Storage: SQLite
- Validation: Pydantic
- Server: Uvicorn

## Run locally

Requires Python 3.10 or newer.

```bash
# 1. Clone the repository
git clone https://github.com/YOUR-USERNAME/ScamShield-AI.git
cd ScamShield-AI

# 2. Create and activate a virtual environment
python -m venv .venv

# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Start the server
uvicorn app.main:app --reload
```

Open **http://127.0.0.1:8000**. API docs are at **http://127.0.0.1:8000/docs**.

## API

### `POST /api/scan`

Request:

```json
{
  "kind": "message",
  "content": "URGENT! Your account is blocked. Share your OTP to verify."
}
```

`kind` must be `url` or `message`. The response includes a score, classification, detected signals, and a recommendation.

### `GET /api/history?limit=20`

Returns recent scans. Limit is capped at 100.

### `DELETE /api/history`

Clears saved scan history.

### `GET /api/health`

Returns service status.

## Project structure

```text
ScamShield-AI/
├── app/
│   ├── main.py
│   └── static/
│       ├── index.html
│       ├── style.css
│       └── script.js
├── tests/
├── extension/
├── requirements.txt
├── .gitignore
└── README.md
```

## Responsible use & privacy

- Do not paste real passwords, OTPs, private messages, or confidential information into demo deployments.
- The local version stores scan inputs and results in a local SQLite database for history.
- If deploying publicly, add authentication, rate limiting, retention controls, HTTPS, and a clear privacy policy before accepting user data.
- Never automatically open or visit submitted URLs. This project only parses the submitted text.

## Roadmap

- Add trusted threat-intelligence provider integrations (with API keys stored server-side).
- Add a properly evaluated ML classifier with a documented dataset and precision/recall metrics.
- Add a browser extension with explicit user consent and safe warning pages.
- Add multilingual message analysis and abuse-resistant rate limiting.
- Add automated tests and CI.

## License

MIT — see [LICENSE](LICENSE).
