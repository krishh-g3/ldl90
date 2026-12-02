LDL 90 Tracker — hosting & install
==================================
Files: index.html (the whole app), sw.js (offline cache), manifest.webmanifest, icon-192.png, icon-512.png

1. Upload all 5 files to the same folder on your host (e.g. a GitHub Pages repo). HTTPS is needed for offline/install.
2. Open the URL in Chrome on your phone -> menu -> "Add to Home screen" / "Install app".
3. After the first load it works fully offline. Data stays in this phone's browser only.
4. Back up weekly: Settings -> Download backup (.json). Restore the same way on a new phone.
5. Reminders: Settings -> "download reminders (.ics)" -> open it to add daily alerts to your calendar.
6. Updating the app: replace index.html and change VERSION in sw.js (e.g. ldl90-v2). Your data is not affected.

index.html also works on its own if opened directly (no offline install in that case).
For lifestyle monitoring only — not medical advice.
