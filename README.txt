SONORA — Binaural Orchestrator / GitHub Pages

1. Create a PUBLIC repository called SONORA at https://github.com/ConsciousnessExplorer (or your own account).
2. Upload index.html to the root of main and commit. Do not upload the ZIP itself.
3. Settings > Pages > Deploy from a branch > main > / (root) > Save.
4. Open the published URL: https://consciousnessexplorer.github.io/SONORA/

USAGE
Edit the 15 graphs (12 points each), enable/disable tracks, and choose sample rate and bit depth. Render WAV, then Play stereo or Download WAV. Connect headphones to your client computer or phone first. Start with device volume low. Browser volume is initially 15%; some mobile devices use only system volume. The volume setting does not change exported WAV amplitude.
Save project / Open project use the original SONORA JSON format. The browser also saves edits locally when storage is available. Settings are not synced across devices.

The first render loads pinned Pyodide 0.27.7, NumPy and SciPy from jsDelivr; an Internet connection is required unless these are cached. The editor itself works before loading Python. A Web Worker runs the unchanged original synth.py engine. Stop / Cancel interrupts rendering and resets the worker. A later render reloads Python after cancellation. WAVs are generated in browser memory and are not uploaded. 44.1 kHz / 16-bit is a lower-memory choice if your phone struggles or cannot preview higher-resolution WAVs. GitHub Pages serves only static files. No Flask, Pi, ALSA or account is needed for visitors. The public repository exposes source code.

For local testing, open index.html in a modern browser; if browser restrictions interfere, serve the folder via an existing local HTTP server (e.g. python3 -m http.server 8000), then visit http://localhost:8000. GitHub Pages is the intended hosting target.
