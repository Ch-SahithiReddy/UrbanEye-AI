# UrbanEye AI — City-Wide Multi-Camera ANPR & Traffic Analytics

Built for **Smart India Hackathon 2026** *(Problem Statement `SIH26127`, Team Yuva)*.

Urban traffic feeds generate massive volumes of raw video, yet tracking a specific vehicle across disjoint city intersections, quantifying live congestion, and flagging watchlist plates still rely heavily on manual inspection. **UrbanEye AI** is a multi-stage computer vision and geospatial analytics platform that automates license-plate recognition, cross-camera trajectory reconstruction, and traffic alerting across a city-wide camera network.

> *Note: All camera coordinates, watchlist entries, and multi-camera traffic streams in this repository are simulated for development and demonstration.*

---

## End-to-End Pipeline

```mermaid
flowchart TD
    A["City Traffic Image / Video Feed"] --> B

    subgraph CV["1. Computer Vision Pipeline (backend/app/models)"]
        direction LR
        B["YOLOv8n\nVehicle Detection"] --> C["YOLO Plate Detector\n(OpenCV Contour Fallback)"]
        C --> D["EasyOCR Extraction &\nIndian Plate Normalization"]
    end

    D --> E

    subgraph Engine["2. Trajectory & Traffic Analytics (backend/app/services)"]
        direction LR
        E["Cross-Camera Path Builder\n(15 Hyderabad Nodes + Haversine)"] --> F["Speed / Anomaly Checks\n& Fuzzy Plate Matching"]
        F --> G["Congestion Scoring &\n6-Class Alert Engine"]
    end

    G --> H[("PostgreSQL / SQLite\nEvent Store")]
    H <--> I["FastAPI Service (31 Endpoints)\n& Natural-Language Queries"]
    I <--> J["Next.js 16 Operations Dashboard\n(Leaflet Map, Search & Review Queue)"]
```

---

## Datasets & Validation

- **Pretrained Detection Backbones:** `YOLOv8n` (pretrained on **COCO** vehicle classes) paired with a license-plate detector and `EasyOCR`.
- **Multi-Camera Trajectory Validation (`VeRi-776`):** The path-reconstruction core (`_build_trajectory()`) includes an offline validation script (`backend/validate_trajectory_veri776.py`) tested against **`VeRi-776`** multi-camera ground-truth annotations (20 cameras and inter-camera distance matrices) to verify chronological camera ordering, inter-camera speed plausibility, single-sighting handling, and suspicious/impossible-speed flags.
- **Simulated City Network:** End-to-end application demos use a simulated 15-node Hyderabad camera network (`backend/data/metadata/cameras.json`) and sample traffic media.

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
