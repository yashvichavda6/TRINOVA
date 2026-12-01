# AI-Powered Multilingual Grievance Routing System

Portfolio copy of the team's ImpactThone 2026 project. It accepts complaint text/voice, translates supported regional-language speech to English, classifies text using TF-IDF + Multinomial Naive Bayes, and stores complaints in SQLite.

## Files
- `app.py` — Flask application and routes
- `train_model.py` — trains and saves the classifier
- `complaints_data.csv` — sample training data
- `requirements.txt` — Python dependencies
- `.env.example` — local configuration template

The original repository contains the team's HTML templates: https://github.com/JankiChitroda/ImpactThone-2026/tree/main/templates. The templates are not duplicated in this initial portfolio copy.

## Run
1. Create/activate a Python virtual environment.
2. `pip install -r requirements.txt`
3. Copy `.env.example` to `.env` and set your own values.
4. `python train_model.py`
5. `python app.py`
6. Open `http://127.0.0.1:5000`.

Voice processing also requires FFmpeg on your system PATH. Model pickle files and the SQLite database are generated locally and are not committed.

See [SOURCE_ATTRIBUTION.md](SOURCE_ATTRIBUTION.md) for attribution and security notes.
