# Autonomous Beneficiary Scheme Distribution System

Built in the first ~24 hours of **Vibeathon**, a 36-hour hackathon run by Polaris School of Technology and Replit.

## What it is

A prototype aimed at reducing manual bias and corruption in welfare/scheme distribution:

- A Random Forest classifier (scikit-learn) decides eligibility and recommends a scheme, based on income, land holdings, family size, and similar factors.
- A fraud-detection layer compares new applications against past ones using sentence-embedding similarity (`all-MiniLM-L6-v2`), plus a few deterministic rules — e.g. flagging a declared below-poverty-line income alongside vehicle ownership or a large bank balance.
- Every approved grant is recorded on a small custom SHA-256 proof-of-work blockchain, so a decision can't be silently edited after the fact.

## Status

This one actually got tested. There's a real trained model (`welfare_model.pkl` + its scaler), a working SQLite database, and a test suite covering the database layer, the ML model, the blockchain, and end-to-end integration — real signal that this ran, not just that it was described.

## Why it was scrapped

Judges said the idea had potential but no selling point. A government-dependent, anti-corruption tool doesn't have an obvious path to being funded, and the hackathon's own scoring rules penalized ideas that couldn't realistically be monetized, technical merit aside. With 12 hours left, we pivoted to a different project: [InvestorConnect](https://github.com/HarshM-Workspace/InvestorConnect).

## Stack

Python, Flask, scikit-learn, Sentence-Transformers, SQLite.

## Setup

```bash
git clone https://github.com/HarshM-Workspace/autonomous_beneficiary_scheme_distribution_system.git
cd autonomous_beneficiary_scheme_distribution_system
python -m venv venv && source venv/bin/activate  # Windows: venv\Scripts\activate
pip install flask flask-cors scikit-learn numpy pandas joblib sentence-transformers
python setup_models.py   # optional — retrain the model
python app.py
```

Runs at `http://localhost:5000`.

## Tests

```bash
python -m unittest models/test_blockchain.py
python -m unittest test_models.py
python -m unittest test_database.py
python test_integration.py
```
