---
type: odoo_invoice
status: approved
customer_name: sumaira
invoice_date: '2026-25-03'
lines:
- product: website
  quantity: 1
  price_unit: 0.0
approved_at: '2026-25-03'
---
# Invoice Review

**Customer**: sumaira
**Date**: 2026-25-03

## Line Items

- CHANGE_ME x 1 @ $0.00

**Estimated Total**: $0.00

---
## How to use:
## 1. Copy this file to vault/Approved/
## 2. Rename it to ODOO_INVOICE_<date>_<name>.md
## 3. Replace all CHANGE_ME with your values
## 4. Run: uv run python -m backend.orchestrator
## 5. Customer is auto-created in Odoo if not exists
## 6. File moves to vault/Done/ when processed
