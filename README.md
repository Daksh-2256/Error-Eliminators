CTAS — React-only (Single-file)
--------------------------------

What you get:
- index.html : a single-file React + MapLibre app that simulates sensor ingestion,
  runs anomaly detection in the browser, stores data in localStorage and shows alerts on a map.

How to run:
1. Save `index.html` to your computer (it is included in this ZIP).
2. Open `index.html` in your browser (double-click). For the best experience, serve it via a local server:
   - Using Node's `serve`: `npx serve .` then open the served URL.
   - Or use Python's http.server: `python -m http.server 8000` then open http://localhost:8000/index.html

Features:
- Manual sensor ingestion form.
- Start mock stream to simulate live sensor data.
- Browser notifications for alerts (allow notifications when prompted).
- No backend required; data persisted in browser localStorage.

Files:
- index.html
- README.md

Notes:
- Map uses MapLibre + public demo tiles; no API keys required.
- Data is local to your browser (clear storage or use the Clear buttons to reset).
- If you want this converted into a multi-file React project (Vite + components), tell me and I'll provide the template.

Enjoy! — I packaged this for you.
