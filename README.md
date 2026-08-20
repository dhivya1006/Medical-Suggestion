# Medicine Suggestion System

A multilingual (English, Tamil, Hindi) web app that gives general health
awareness — possible causes, home remedies, common OTC medicine suggestions,
and guidance on when to see a doctor — based on user-selected symptoms.

⚠️ **This is not a diagnostic tool.** It provides general information only
and does not replace professional medical advice. If the app detects
symptoms that could indicate a medical emergency (e.g. chest pain,
difficulty breathing, severe bleeding, signs of stroke, or severe allergic
reaction), it displays an immediate "seek medical attention" alert.

## Features

- **Language selection** — English, தமிழ் (Tamil), हिन्दी (Hindi). The entire
  UI, inputs, and generated suggestions switch to the selected language.
- **Symptom input** — pick from a predefined list of 22 common conditions
  (17 everyday + 5 emergency-flagged) or describe something else manually.
- **Basic profile fields** — age, gender, weight (optional), existing
  conditions (optional).
- **Results page** with:
  - Symptom summary
  - Possible causes
  - Home remedies & self-care
  - Common OTC medicine suggestions (name, form, purpose, general dosage
    guidance, precautions)
  - When to see a doctor
  - Emergency alert banner when applicable
- **Responsive design**, no external JS framework — plain HTML/CSS/JS,
  single file.

## Tech stack

- HTML, CSS, vanilla JavaScript (all in one file, `index.html`)
- Google Fonts: Newsreader, Inter, IBM Plex Mono, Noto Sans Tamil, Noto Sans Devanagari
- No backend/database yet — all data is static/in-memory (see Roadmap)

## Running locally

Just open `index.html` in any modern browser. No build step or server required.

```bash
git clone https://github.com/<your-username>/medicine-suggestion-system.git
cd medicine-suggestion-system
open index.html   # or double-click the file / drag into a browser
```

## Deploying with GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Set source to the `main` branch, root folder.
4. Your app will be live at:
   `https://<your-username>.github.io/medicine-suggestion-system/`

## Roadmap / optional enhancements

- [ ] Flask/Django backend with SQLite/MySQL for storing symptom checks
- [ ] User login and history tracking (with explicit consent)
- [ ] Nearby hospital suggestions via geolocation
- [ ] Chatbot-style symptom guidance
- [ ] Voice input
- [ ] AI-based symptom analysis

## Disclaimer

This system must not be used as a substitute for professional medical
diagnosis or treatment. It does not store or transmit any personal health
data. Always consult a qualified doctor before taking any medication.

## License

MIT (or choose a license that fits your needs).
