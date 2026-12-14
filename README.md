# ScamGuardAI

ScamGuardAI is a small Streamlit application that uses Google's Gemini API to assess SMS messages for likely scams, spam, and legitimate content.

## Features
- Paste an SMS and request an AI-assisted assessment.
- Classifications: `SCAM`, `SPAM`, `LEGITIMATE`, or `UNCERTAIN`.
- Risk level, explanation, signals, and recommended action.
- JSON response validation and basic error handling.
- API key stored in a local `.env` file (not in source code).

## Requirements
- Python 3.12+
- A Gemini API key
- Internet access while analyzing a message

## Run on macOS / Linux (VS Code terminal)

```bash
cd ScamGuardAI
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
cp .env.example .env
```

Open `.env` and replace the placeholder with your Gemini API key:

```text
GOOGLE_API_KEY=your_real_api_key
GEMINI_MODEL=gemini-2.5-flash
```

Then start the app:

```bash
streamlit run app.py
```

Open `http://localhost:8501` in your browser. Stop the server with `Ctrl+C`.

## Run on Windows

```powershell
py -m venv .venv
.venv\Scripts\activate
python -m pip install -r requirements.txt
copy .env.example .env
streamlit run app.py
```

## Configuration
The default model is `gemini-2.5-flash`. You can change `GEMINI_MODEL` in `.env` or edit the model field in the app sidebar. Use a model ID available to your Gemini API account.

## Security and limitations
- Never commit `.env` or expose your API key.
- Do not paste real OTPs, passwords, banking information, or other sensitive data.
- The model's assessment can be wrong. A message being marked legitimate does not prove it is safe; a suspicious message should be verified using the organization's official app or contact details.
- This demo analyzes text only. It does not verify URLs, inspect sender reputation, connect to an SMS inbox, or automatically block messages.
- Do not use this as the sole protection against fraud.

## Project structure

```text
ScamGuardAI/
├── app.py
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```
