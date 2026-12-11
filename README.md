# Objection Coach

**Open it: https://mikefinest.github.io/objection-coach/**

Insurance reps practise objection handling on a live video call with an AI prospect, then get a
scorecard; a manager dashboard tracks progress. Link straight to the dashboard with
https://mikefinest.github.io/objection-coach/?to=/dashboard

This repository is only the link page. The app runs on its owner's Mac (it holds the Tavus key,
which can't go on a public page) and is reached through a free Cloudflare tunnel.
`keep_online.py` in the app's folder keeps the tunnel up and writes its current address into
`backend.json`; `index.html` reads it and opens the app.
