# AI-based-Logistics-Monitoring-System

# LogisTrak — AI-Based Secure & Transparent Logistics Monitoring System

**LogisTrak** is an end-to-end logistics and shipment monitoring platform that combines cryptographic tamper-evident logging, predictive machine learning, unsupervised anomaly detection, and graph-based route optimization. Built on real-world **Delhivery** logistics telemetry data, it transforms reactive shipment tracking into a proactive, transparent supply chain monitoring system.

---

## Demo

---

## Key Features

* **Tamper-Evident Audit Chain (SHA-256):** Every checkpoint QR scan hashes current event metadata alongside the previous event hash (`H_current = SHA256(Event_data + H_previous)`), making historical tampering or record deletion immediately detectable without heavy blockchain overhead.
* **Predictive ETA Engine (XGBoost):** Replaces static delivery estimates with a gradient-boosted regression model trained on OSRM road geometry, tortuosity, route type (FTL vs. Carting), and cyclical rush-hour features.
* **Proactive Anomaly Detection (Isolation Forest):** Evaluates incoming checkpoint events against historical deviations (`theory_dev`, `history_dev`, `tortuosity`) to flag route diversions, excessive hub dwell times, and duplicate scans in real time.
* **Graph-Based Route Optimization (Dijkstra):** Computes the shortest weighted path across Indian warehouse hubs and renders the optimal "Golden Path" alongside live shipment movement.
* **Role-Based Transparency Dashboard:** Separate Customer and Admin portals supporting order placement, QR checkpoint scanning, live alerts, trust score updates, and SQLite database persistence (`logistrak.db`).

---

## System Architecture

```text
[Admin QR Scan / Customer Order]
               │
               ▼
   [Flask Backend & SQLite DB] ──► [SHA-256 Hash-Chain Verification]
               │
     ┌─────────┼─────────────────┐
     ▼         ▼                 ▼
[Dijkstra]  [XGBoost]    [Isolation Forest]
 (Routing)  (ETA Model)  (Anomaly Scoring)
     │         │                 │
     └─────────┼─────────────────┘
               ▼
[Transparency Dashboard & Alert Engine]
