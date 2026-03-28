# Expense Tracker AI
> Automatically understand where your money goes using SMS + AI

## Problem
Indians lose track of spending because transactions are scattered across
UPI apps, cards, wallets, and subscriptions — with no single plain-language
view of monthly expenses.

## Solution
An AI-powered mobile app that:
- Parses Indian bank SMS messages automatically
- Categorizes transactions using a fine-tuned NLP model
- Generates plain-language summaries ("You spent 38% more on Swiggy this month")
- Sends smart alerts for unusual spends and forgotten subscriptions

## Tech Stack
| Layer | Technology |
|---|---|
| SMS Parsing | Python, Regex, spaCy |
| ML Classifier | scikit-learn, HuggingFace Transformers |
| LLM Summary | Ollama + Mistral 7B (local) |
| Backend API | FastAPI, SQLite |
| Mobile App | Flutter |
| Device | MacBook M3 (MPS GPU acceleration) |

## Setup
```bash
git clone https://github.com/Amncodes/expense-tracker-ai
cd expense-tracker-ai
python3.11 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
```

## Project Status
Day 1 / 55 — Environment setup complete ✓