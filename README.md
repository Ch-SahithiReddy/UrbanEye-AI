# UrbanEye AI — City-Wide Multi-Camera ANPR & Traffic Analytics

Built for **Smart India Hackathon 2026** *(Problem Statement `SIH26127`, Team Yuva)*.

Urban traffic feeds generate massive volumes of raw video, yet tracking a specific vehicle across disjoint city intersections, quantifying live congestion, and flagging watchlist plates still rely heavily on manual inspection. **UrbanEye AI** is a multi-stage computer vision and geospatial analytics platform that automates license-plate recognition, cross-camera trajectory reconstruction, and traffic alerting across a city-wide camera network.

> *Note: All camera coordinates, watchlist entries, and multi-camera traffic streams in this repository are simulated for development and demonstration.*

---

## End-to-End Pipeline

```text
Image / Video Feed
       │
       ▼
┌─────────────────────────────────────────────────────────────┐
│  1. Computer Vision Pipeline (backend/app/models/)          │
│     • YOLOv8n vehicle detection                             │
│     • YOLO license-plate detector (+ OpenCV contour fallback│
│     • EasyOCR character extraction & Indian plate cleanup   │
└─────────────────────────────┬───────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  2. Geospatial Trajectory & Analytics Engine                │
│     • Multi-camera path reconstruction (15 Hyderabad nodes) │
│     • Haversine distance + transit-time anomaly detection   │
│     • Fuzzy plate matching (validated on VeRi-776)          │
│     • Per-camera traffic density & congestion scoring       │
│     • 6-class alert engine + manual OCR review queue        │
└─────────────────────────────┬───────────────────────────────┘
                              │
                              ▼
     FastAPI (31 endpoints) + PostgreSQL / SQLite  ◄──►  Next.js 16 Dashboard
```

---

## Core ML & Engineering Highlights

- **Resilient Two-Stage Detection + OCR (`backend/app/models/`):** Runs `YOLOv8n` for vehicle localization, crops detections into a dedicated license-plate detector with an automatic OpenCV contour fallback when plate weights are unavailable, and extracts text via `EasyOCR` followed by regex/character normalization to correct common OCR confusions.
- **Cross-Camera Trajectory Reconstruction (`backend/app/services/`):** Links sparse plate sightings across a 15-node simulated Hyderabad camera network using **Haversine geospatial distance**, elapsed-time plausibility checks, and fuzzy string matching. Includes a dedicated validation script (`validate_trajectory_veri776.py`) benchmarked against `VeRi-776` multi-camera vehicle trajectories.
- **Congestion Scoring, Alerts & Natural-Language Querying:** Computes real-time camera-level vehicle density and congestion scores, fires 6 categories of alerts (watchlist/blacklist hits, impossible-speed trajectory anomalies, low-confidence reads routed to a manual review queue), and exposes natural-language analytics queries.
- **Production-Ready Web Stack (`frontend/`):** 31-endpoint **FastAPI** backend backed by SQLite (dev) / PostgreSQL (production) paired with a **Next.js 16** operations dashboard featuring live plate search, interactive Leaflet congestion maps, camera feeds, alert streams, and a human-in-the-loop review queue.

---

## Running Locally

```bash
# Backend
cd backend
python -m venv venv
pip install -r requirements.txt
python -m app.seed_data
python -m app.seed_trajectory
uvicorn app.main:app --reload --port 8000
# API docs available at http://127.0.0.1:8000/docs

# Run the 7-stage end-to-end verification pipeline
python scripts/demo_pipeline.py
```

```bash
# Frontend
cd frontend
npm install
npm run dev
```

## Technologies
`Python` · `YOLOv8` · `EasyOCR` · `OpenCV` · `FastAPI` · `PostgreSQL` · `SQLite` · `Next.js 16` · `TypeScript` · `Leaflet` · `Docker`

## License
All rights reserved. See [`LICENSE`](./LICENSE).
