Welcome to the Finance-Controller-AI wiki!
# Architecture

The Finance Controller AI system is built with a modular design:

- **Backend**: FastAPI for APIs and reconciliation services  
- **Frontend**: React + TypeScript dashboard  
- **Database**: PostgreSQL for financial records and audit logs  
- **AI Layer**: AI Copilet
- **Services**: Normalization, deterministic matcher, fuzzy matcher, exception management  
- **Deployment**: Docker + Railway for cloud hosting

This architecture ensures scalability, auditability, and human‑in‑the‑loop control.
<img width="304" height="239" alt="Architecture" src="https://github.com/user-attachments/assets/13ddfea5-c659-499d-9fa5-3d5acbdf0414" />
https://1drv.ms/i/c/FAC29DC51C270744/IQBAJvIHv1ssQoypNiAJpm0RASE6j4Conn8R78YA5DgJIg8?e=8ZgzOY

# Getting Started

## Prerequisites
- Python 3.10+
- Node.js + npm
- Docker (optional for containerization)

## Installation
1. Clone the repo
2. Install backend dependencies: `pip install -r requirements.txt`
3. Install frontend dependencies: `npm install`
4. Run backend: `uvicorn app.main:app --reload`
5. Run frontend: `npm start`

## Demo
Visit the Railway deployment link for a live demo.

# Features

- 🔄 Automated reconciliation across settlements, ledgers, and bank transactions  
- ⚠️ Anomaly detection with confidence scoring  
- 📊 Risk assessment dashboards for CFOs  
- 🧑‍💼 Human‑in‑the‑loop review for exceptions  
- 📝 Audit trail logging for compliance  
- 📈 Forecasting for cash flow and tax fees

#Roadmap
https://1drv.ms/i/c/FAC29DC51C270744/IQC-00e70Y-bRIYM0b3bJz1qAUXetm55TbDYjedPDkoqrlU?e=RwDuda




