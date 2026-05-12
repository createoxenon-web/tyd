# TYD v15 — Deployment & First-Run Guide

## Deploy to Netlify

1. Extract this zip → you get a `TYD-v15-clean` folder
2. Go to app.netlify.com → Add new site → Deploy manually
3. Drag the **entire `TYD-v15-clean` folder** into the drop zone
4. Wait 10–20 seconds for deploy to finish
5. Click the generated `.netlify.app` URL

## First Visit (IMPORTANT)

The app opens with a **loading spinner** (✨), then shows **"What's your name?"**.

> This is **normal** — Firebase auth resolves after 4 seconds max,
> then the app falls through to offline mode if you haven't signed in with Google.

1. Type your name → tap **Continue**
2. You'll land on the **Home tab** which says **"No active goal"** — this is correct!
   The app has no data yet.

## Import Your GATE 2027 Goal Module

3. Tap **Study** (bottom nav)
4. Tap the **Goals** sub-tab
5. Tap **Import .md** (or "Import Goal Module")
6. Select your `GATE_2027_Module_v2.md` file
7. The app parses it and creates all subjects automatically
8. Tap **Set as Active Goal**

Now the Home tab shows the Command Centre with your schedule, and the Subjects tab
shows all 14 GATE subjects ready to track.

## Subject Progress Dashboard (v15 feature)

Study → Subjects → toggle **[📊 Progress Dashboard]**

Shows every subject at a glance:
- Theory bar (📖 blue)
- Practice bar (✏️ green)  
- Formula Cards count
- Topics Done badge
- Circular ring with overall %

## If App Still Shows Spinner After 10+ Seconds

Hard refresh: **Ctrl+Shift+R** (Windows/Linux) or **Cmd+Shift+R** (Mac)

This clears the service worker cache and forces a fresh load.

## SW Cache Version: tyd-v15-r3
