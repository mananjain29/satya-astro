# SatyaAstro — Transparent Kundli & Backtest Lab

Local astrology & backtest project separating deterministic ephemeris math (`pyswisseph`) from reflective journaling.

## Quick Start (Windows PowerShell)
```powershell
py -3.11 -m venv .venv311
.\.venv311\Scripts\Activate.ps1
pip install -r requirements.txt
python kundli_backtest.py
uvicorn api_server:app --host 127.0.0.1 --port 8000 --reload
