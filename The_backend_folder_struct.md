app/
│
├── main.py
│
├── api/
│   ├── routes/
│   │   ├── auction.py
│   │   ├── bid.py
│   │   └── kyc.py
│
├── schemas/                     # Pydantic models (you know this)
│   ├── auction.py
│   ├── bid.py
│   └── user.py
│
├── data_quality/                # ⭐ OUR FRAMEWORK
│   │
│   ├── __init__.py
│   │
│   ├── rules/                   # WHAT rules exist
│   │   ├── __init__.py
│   │   ├── common.py             # generic rules
│   │   ├── auction_rules.py
│   │   ├── bid_rules.py
│   │   └── kyc_rules.py
│   │
│   ├── validators/              # HOW rules are checked
│   │   ├── __init__.py
│   │   ├── completeness.py
│   │   ├── accuracy.py
│   │   ├── validity.py
│   │   ├── consistency.py
│   │   ├── timeliness.py
│   │   └── uniqueness.py
│   │
│   ├── engine/                  # RULE EXECUTION
│   │   ├── __init__.py
│   │   ├── base.py
│   │   └── runner.py
│   │
│   ├── middleware/              # GLOBAL ENFORCEMENT
│   │   ├── __init__.py
│   │   └── quality_guard.py
│   │
│   ├── logging/                 # QUALITY LOGS
│   │   ├── __init__.py
│   │   └── dq_logger.py
│   │
│   └── exceptions.py            # Quality errors
│
├── services/                    # Business logic
│   ├── auction_service.py
│   ├── bid_service.py
│   └── kyc_service.py
│
└── database/
    ├── models.py
    └── session.py
