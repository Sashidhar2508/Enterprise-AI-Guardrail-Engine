# Enterprise-AI-Guardrail-Engine

Automated Policy-as-Code framework embedding compliance checks (PII masking, demographic bias auditing, model drift logging) into GitHub Actions CI/CD pipelines for EU AI Act and ISO 42001 audit controls.

## Structure
- `data_governance/` – PII scanning & data lineage
- `model_auditing/` – Fairness & disparate impact checks
- `dashboard/` – Streamlit compliance UI
- `.github/workflows/` – AI governance gate
- `product_management/` – EU AI Act mapped backlog

## Quickstart
```bash
pip install -r requirements.txt
python data_governance/data_audit.py
python model_auditing/model_fairness.py
streamlit run dashboard/compliance_ui.py
```

## License
MIT
