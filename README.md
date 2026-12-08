# 🛡️ CONNEXTS AI | Network Guard

## 🔎 About

**CONNEXTS AI | Network Guard** is an embedded AI-based HTTP traffic anomaly detection and mitigation system integrated into a campus web portal prototype. The system classifies incoming HTTP requests in real-time into **Normal** or **Anomalous** using an **XGBoost** classifier trained on 32 engineered HTTP request features, paired with a FastAPI inference service, Flask middleware with a confidence-based policy engine (`allow`, `flag`, `block`), SQLite traffic logging, a real-time admin monitoring dashboard, and automated Telegram incident alerting.

Project languages:

- id
- en

## 📦 Dependencies

| Name                                                                   | Scope         |
| ---------------------------------------------------------------------- | ------------- |
| [fastapi](https://pypi.org/project/fastapi/)                           | Inference API |
| [uvicorn](https://pypi.org/project/uvicorn/)                           | Inference API |
| [pydantic](https://pypi.org/project/pydantic/)                         | Inference API |
| [xgboost](https://pypi.org/project/xgboost/)                           | ML Model      |
| [scikit-learn](https://pypi.org/project/scikit-learn/)                 | ML Pipeline   |
| [joblib](https://pypi.org/project/joblib/)                             | Model Loader  |
| [numpy](https://pypi.org/project/numpy/)                               | Feature Math  |
| [flask](https://pypi.org/project/flask/)                               | Web & Portal  |
| [werkzeug](https://pypi.org/project/werkzeug/)                         | Auth & WSGI   |
| [requests](https://pypi.org/project/requests/)                         | HTTP Client   |
| [python-dotenv](https://pypi.org/project/python-dotenv/)               | Env Config    |

## 🖥️ Requirements

- Operating System (OS): Windows 10/11, macOS, Linux
- `python>=3.10`
- SQLite 3 (built-in with Python)
- Integrated Development Environment (IDE): VSCode
- Web Browser: Google Chrome, Microsoft Edge, Firefox, Safari

## ✨ Features

- **Real-Time HTTP Traffic Classification**: Intercepts incoming requests via Flask middleware and classifies them with low latency through a FastAPI + XGBoost inference service.
- **32-Feature HTTP Extraction Engine**: Extracts structural, Shannon entropy, character-ratio, and attack-signature features consistently across both training and live inference pipelines.
- **Policy Engine & Decoy Mitigation**: Evaluates prediction labels and confidence scores to `allow`, `flag`, or `block` requests, serving a decoy page on blocked attacks so attackers receive no clear detection signal.
- **Interactive Admin Monitoring Dashboard**: Live traffic analytics, attack type & severity breakdown, authentication vs. security detection separation, and automatic real-time polling.
- **SQLite Traffic & Incident Logging**: Persistent logging of every HTTP request with timestamp, source IP, endpoint, classification label, confidence score, policy action, and attack class.
- **Automated Telegram Alerting**: Dispatches real-time incident alerts containing severity and attack details, equipped with rate-limiting aggregation to prevent notification spam during attack bursts.

## 📁 Project Structure

```text
ai_guard_kompres/
├── config/
│   └── middleware_config.py       # Middleware & inference endpoint configuration
├── data/
│   └── ai_guard.db                # SQLite database for traffic logs & portal data
├── models/
│   ├── xgboost_model.pkl          # Trained XGBoost classifier
│   └── xgboost_metadata.json      # Feature schema, hyperparameters & metrics
├── notebooks/
│   └── 01-xgboost-training.ipynb  # Model training & Optuna tuning notebook
├── scripts/                       # Seeding, inspection, and E2E benchmark scripts
├── specs/                         # System & component specifications (00–10)
├── src/
│   ├── api/                       # FastAPI inference service (/predict, /health)
│   ├── database/                  # SQLite schema, connection, and TrafficLogger
│   ├── feature_extraction/        # Shared HTTP parser, patterns & 32-feature extractor
│   ├── middleware/                # AIGuardMiddleware & PolicyEngine
│   ├── notifier/                  # TelegramBot notifier & NotificationAggregator
│   └── website/                   # Flask campus portal prototype & Admin Dashboard
├── requirements-inference.txt     # Inference API dependencies
└── requirements-website.txt       # Flask website & dashboard dependencies
```

## 🧠 Model Architecture

- **Classifier**: XGBoost (`binary:logistic`, tuned with Optuna over 50 trials & 5-fold CV)
- **Input Features**: 32 engineered HTTP request features (URL/path/query/body lengths, Shannon entropy, character ratios, attack keyword counts, header & encoding indicators)
- **Key Hyperparameters**: `n_estimators=165`, `max_depth=14`, `learning_rate=0.0687`, `subsample=0.8699`, `colsample_bytree=0.8101`, `scale_pos_weight=1.0881`
- **Decision Threshold**: `0.23` (configured via `suggested_threshold` in `xgboost_metadata.json`)
- **Classes**:
  - `0`: Normal (Legitimate HTTP traffic)
  - `1`: Anomalous (SQL Injection, XSS, Path Traversal, CRLF Injection, Command Injection, File Inclusion, etc.)

## 📊 Performance Metrics

### Overall

- Test Accuracy: **97.91%**
- ROC-AUC Score: **99.77%**
- Total Support: 19,413 HTTP requests (Train: 77,652 | Test: 19,413)

### Normal Class

- Precision: 97.62%
- Recall: 99.61%
- F1-Score: 98.61%

### Anomalous Class

- Precision: 98.81%
- Recall: 93.04%
- F1-Score: 95.84%

## 👨‍💻 Author(s) / Contributor(s)

- **Wicaksono Hanif Supriyanto**
- **Michael Aristyo R.**
- **Liddieni Hanifa**
- **Sydel Vania**

## 📚 References & Attribution

- Giménez, C. T., Villegas, A. P., & Marañón, G. Á. (2010). *HTTP Dataset CSIC 2010*. Information Security Institute, CSIC (Spanish Research National Council).
