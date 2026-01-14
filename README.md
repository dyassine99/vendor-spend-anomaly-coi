
# Vendor Spend Anomaly Detection & Conflict of Interest (COI)

A production-ready, **Python** project for detecting **spend anomalies** in vendor invoices and potential **conflicts of interest** (COI) between vendors and employees. Built for audit, finance, and compliance teams.

> **Note:** This repository ships with code and schemas. Provide your own data (see `data/README.md`) or run `scripts/generate_synthetic_data.py` to create **synthetic demo data**. Synthetic data is for demonstration only.

## ✨ Features
- **Anomaly Detection**: Isolation Forest + Z-score outlier detection on vendor spend
- **COI Detection**: Rule-based and fuzzy matching across emails, phones, addresses, tax IDs, bank accounts, and names
- **Config-Driven**: Thresholds and paths in `config/config.yaml`
- **Reports**: CSV summaries and simple charts under `reports/`

## 📂 Project Structure
```
vendor-spend-anomaly-coi/
├── config/
│   └── config.yaml
├── data/
│   ├── processed/
│   └── raw/
├── models/
├── reports/
│   └── figures/
├── scripts/
│   ├── generate_synthetic_data.py
│   └── run_all.py
├── src/
│   ├── anomaly_detection.py
│   ├── coi_detection.py
│   ├── config.py
│   ├── data_prep.py
│   ├── feature_engineering.py
│   ├── reporting.py
│   └── pipeline.py
├── tests/
│   └── test_basic.py
├── README.md
├── requirements.txt
└── LICENSE
```

## 🧰 Installation
```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## 🚀 Quickstart
1. **Add data** (see schemas in `data/README.md`).
2. Or **generate synthetic demo data**:
   ```bash
   python scripts/generate_synthetic_data.py
   ```
3. **Run the pipeline**:
   ```bash
   python scripts/run_all.py
   ```
4. Check outputs under `reports/`.

## 🗂️ Expected Data Schemas
See [`data/README.md`](data/README.md) for column-level details and sample rows.

## 🧪 Methods Overview
### Anomaly Detection
- **Isolation Forest** (robust to non-Gaussian distributions)
- **Z-score** (simple statistical rule for spikes)

### COI Detection
- Exact overlaps: email, phone, address, tax_id, bank_account
- Fuzzy overlaps: employee–vendor principal names, vendor–employee company overlap
- Shared email domains (e.g., `@acme.com`) flagged when unusual
- Relationship graph (NetworkX) optional for explainability

## 📈 Outputs
- `reports/anomalies.csv`
- `reports/coi_flags.csv`
- `reports/figures/` plots

## 🔒 Privacy & Ethics
Use only with data you are authorized to process. Tune thresholds to minimize false positives. Treat matches as **risk indicators**, not proof of wrongdoing.

## 📝 License
MIT — see `LICENSE`.
