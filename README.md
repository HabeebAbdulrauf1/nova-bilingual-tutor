# Nova Bilingual AI Tutor — GitHub Pages Package

This repository is the mobile-first scripted chatbot for the randomized English-only vs. strategic English–Nigerian Pidgin AI tutoring experiment.

## Data architecture

**Primary analysis data:** Exit Qualtrics. Nova passes all critical experimental variables to the Exit survey in one `Q_EED` Base64URL-encoded payload.

**Redundant backup:** Google Sheet. Nova sends start, training-complete, and final snapshots to a Google Apps Script web app using a hidden form POST. The study does not depend on receiving a cross-origin acknowledgment from Apps Script.

**Local recovery:** Nova saves the participant state to browser `localStorage` after every action. Reopening the same Nova URL on the same device resumes the unfinished state.

## Files

- `index.html` — participant application
- `styles.css` — mobile-first styling
- `js/config.js` — the only file you normally edit before launch
- `js/content.js` — frozen study stimuli and answer keys
- `js/app.js` — routing, scoring, persistence, Q_EED creation, backup logging
- `test-launcher.html` — simulates the Entry Qualtrics redirect
- `test-exit.html` — decodes and displays the exact payload that would enter Exit Qualtrics
- `apps-script/Code.gs` — redundant Google Sheet backup endpoint

