
# ⛽ Fuel Station Monitoring System - Database Layer

This is the central data persistence layer for  **Sprint 2** . It provides a structured SQL environment to store real-time fuel metrics, station metadata, and system alerts.

## 🏗️ Architecture

The layer follows the **DAO (Data Access Object)** pattern. All SQL interactions are localized in `storage.py` so that the Backend and Frontend don't have to handle raw database sessions.

* **`database.py`** : Connection setup (SQLite) and session management.
* **`models.py`** : Table definitions for `stations`, `fuel_data`, and `alerts`.
* **`services/storage.py`** : The API for all CRUD (Create, Read, Update, Delete) operations.

---

## 🛠️ Developer Reference (How to use my code)

### For Student 2 (Backend)

When data arrives at the `/ingest` endpoint, use these write methods:

| **Method**              | **Purpose**                                                 |
| ----------------------------- | ----------------------------------------------------------------- |
| `store_fuel_data(db, data)` | Saves a 5-minute snapshot for a specific fuel type.               |
| `create_alert(db, ...)`     | Log an anomaly (Low Stock/Price) into the persistent alert table. |

### For Student 3 (Frontend)

Use these read methods to power your Streamlit charts and KPI cards:

| **Method**                                | **Purpose**                                                      |
| ----------------------------------------------- | ---------------------------------------------------------------------- |
| `get_latest_fuel_data(db, station_id)`        | Get the most recent record for the "Real-time" dashboard cards.        |
| `get_fuel_history(db, station_id, fuel_type)` | Returns a list of records for time-series charts (Stock/Sales trends). |
| `get_all_alerts(db)`                          | Pulls the history of all system flags for the Alerts log.              |

---

## 📊 The Data Schema

### `fuel_data` Table

This is the primary time-series table. Key fields include:

* `timestamp`: ISO 8601 (from Mock Generator).
* `price_tnd` / `official_price_tnd`: Used for price anomaly detection.
* `stock_liters` / `capacity_liters`: Used for the  **15% low-stock trigger** .
* `sales_last_5min_liters`: Used for throughput analysis.

---

## 🚀 Setup & Initialization

1. **Activate Env** : `source venv/bin/activate`
2. **Install Dependencies** : `pip install -r requirements.txt`
3. **Create Database** : Run `python3 init_db.py`. This will generate `sql_app.db`.
4. **Verify** : Use the **SQLite Viewer** extension in VS Code to inspect the tables.

**Git / Packaging notes**

- **requirements.txt**: Added to pin project dependencies. Install with `pip install -r requirements.txt` before running.
- **.gitignore**: `sql_app.db` and `venv/` are ignored by default so the DB file and virtual env are not committed. Verify before pushing.

> **Note to Team:** Do not modify `models.py` without informing the group, as changes here will require a database migration or a full reset of `sql_app.db`.

---
