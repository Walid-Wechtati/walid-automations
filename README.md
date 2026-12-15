# Walid Automations

**Automation · Plan** is a free, no-login, no-backend tool that helps small and medium companies find the tasks worth automating in their business. The user answers six short questions and gets a clear plan: what to automate first, the estimated gain, a price range, and next steps.

- Live site: https://walid-automations.vercel.app
- Author: Walid Wechtati — https://www.linkedin.com/in/wechtati-walid-5916a3180

## Features

- Six-question audit (tools used, repetitive tasks, monthly volume, errors, frequency, goal).
- A four-part plan: priority actions, estimated time saved, indicative budget, and next steps.
- Copy and print / PDF export of the plan.
- French and English, with a language switch. No Arabic.
- Contact card with a unified price range (250 € to 400 €).
- Mobile-friendly layout, no horizontal scroll.
- French legal pages: mentions légales, politique de confidentialité, CGV (Tunisian law).

## Stack

- Plain HTML, CSS and JavaScript. No framework, no build step.
- No server, no database, no authentication.
- Static hosting on Vercel (`outputDirectory: public`).
- Also deployable on Freebuff Sites (`worker.js` + `manifest.json`).

## Project structure

```
.
├── public/                 # Static files served by Vercel
│   ├── index.html          # Redirects to automation-plan.html
│   ├── automation-plan.html
│   ├── mentions-legales.html
│   ├── confidentialite.html
│   └── cgv.html
├── vercel.json             # Vercel config (cleanUrls, outputDirectory)
├── worker.js               # Freebuff Sites entrypoint
└── manifest.json           # Freebuff Sites manifest
```

## Run locally

Open `public/automation-plan.html` in a browser, or serve the folder:

```bash
python3 -m http.server 3000 --directory public
```

## Deploy

Vercel (production):

```bash
vercel --prod
```

Pushes to `main` deploy automatically once the GitHub repository is connected to the Vercel project.

## License

All rights reserved. © Walid Wechtati.

Auto-deploy is enabled via the GitHub integration.
