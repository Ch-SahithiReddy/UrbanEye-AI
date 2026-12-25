# UrbanEye AI — Multi-Camera ANPR & Traffic Analytics

Built for **Smart India Hackathon 2026** (Problem Statement `SIH26127`, Team Yuva).

## Problem & Approach
UrbanEye AI tracks vehicles across a multi-camera city network and flags traffic congestion and blacklisted plates from image/video feeds.

- **Detection & OCR (`backend/`):** FastAPI service combining YOLOv8 vehicle detection, license-plate detection, and EasyOCR with plate normalization.
- **Multi-Camera Trajectory Engine:** Reconstructs vehicle paths across simulated Hyderabad camera nodes using Haversine distance checks, fuzzy plate matching, and anomaly alerts (validated against `VeRi-776` trajectories).
- **Dashboard (`urban-eye-ai/`):** Next.js 16 frontend with live vehicle search, camera feeds, Leaflet congestion map, alert feed, and manual review queue.

## Stack
Python · FastAPI · YOLOv8 · EasyOCR · PostgreSQL / SQLite · Next.js 16 · Docker · Vercel

## License
All rights reserved. See [`LICENSE`](./LICENSE).
