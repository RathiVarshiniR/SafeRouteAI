# SafeRouteAI
SafeRoute AI is a proactive safety navigation tool that helps women find the safest path to their destination based on real-time and static risk factors. Unlike traditional panic-button apps that react after an incident, SafeRoute AI prevents exposure to danger by suggesting routes optimized for safety—not just speed.

🎯 Problem Statement

Existing women's safety apps are largely reactive (SOS alerts, live tracking). They help after something happens.
SafeRoute AI is proactive—it helps users avoid unsafe situations before they occur by answering:
"Which route is safest for me to take right now?"

---

🧠 How It Works

1. User inputs start location, destination, and time of travel.
2. The system pulls the road network using OSMnx and OpenStreetMap.
3. Each road segment is scored using:
   · Crime/accident history (from Kovai Junction data: 642 accidents, 60% pedestrian-involved)
   · Street lighting presence (Coimbatore municipal data + satellite imagery)
   · Time-of-day risk multipliers (night routes penalized more)
4. A Dijkstra-based pathfinding algorithm finds the safest route (not the shortest).
5. The app displays side-by-side comparison of shortest vs. safest route.

---

🗺️ Current Scope

Initial deployment: Coimbatore, Tamil Nadu, India

Data sources used:

· Kovai Junction Transformation Programme – 30 critical intersections with accident data
· Coimbatore Municipal Corporation – Street light inventory (ward-level)
· OpenStreetMap – Road network (via OSMnx)
· NASA Black Marble – Nighttime light intensity (in progress)

Limitations (acknowledged & intentional):

· Focused on one district to prove the concept with real-world constraints
· Crime data accessed via RTI request; using accident data as proxy for risk
· Lighting data is ward-level, not geocoded to individual streets

"If the model works here—with complex urban environments and limited open data—the approach is sound anywhere."

---

🛠️ Tech Stack

Layer Tools
Routing Engine NetworkX, OSMnx, Dijkstra algorithm
Backend Python, Flask
Frontend Mapbox GL JS / Leaflet
Data Processing Pandas, GeoPandas, NumPy
Satellite Data NASA Black Marble (VNP46A2)
Deployment (Coming soon)

---

📈 Impact

· Proactive safety – Prevents exposure to high-risk areas
· Privacy-first – No live location sharing; route calculation is local
· Open-source – Transparent, auditable, community-driven
· Scalable framework – Plug in any city's data and the model works

---

🧪 Current Status (as of April 2026)

✅ Road network extracted for Coimbatore
✅ Accident intersection data mapped
✅ Lighting data integrated at ward level
✅ Scoring function working
🔄 Route comparison UI in development
⏳ Crime data request pending with NDSAP

Next milestone: Working prototype by April 20, 2026

---

📂 Repository Structure

```
SafeRoute-AI/
├── data/               # Raw and processed datasets (Coimbatore)
├── notebooks/          # Jupyter notebooks for exploration
├── src/
│   ├── routing/        # Pathfinding with safety weights
│   ├── scoring/        # Risk scoring functions
│   └── api/            # Flask backend
├── frontend/           # Map interface
├── docs/               # Documentation and references
└── README.md
```

---

🙏 Acknowledgments

· Coimbatore City Municipal Corporation – Street light data
· Kovai Junction Transformation Programme – Intersection accident data
· OpenStreetMap contributors – Road network
· NASA Earthdata – Black Marble nighttime lights

---

📬 Contact

Project Lead: [Your Name]
Purpose: Academic/research project demonstrating AI-driven proactive safety navigation

---

🔮 Future Work

· Real-time crowd density via anonymized mobile data
· Live weather integration (rain/fog risk multipliers)
· User feedback loop ("this road felt unsafe")
· Expand to multiple Indian cities
· Mobile app (React Native / Flutter)

---

⭐ Show Your Support

If this project resonates with you, star the repo and share it with someone who cares about making public spaces safer for women.

