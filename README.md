# ServiceNow Application Prompt Builder

A Vercel-ready static web app to generate enterprise ServiceNow application prompts and automatically render a **mindmap image** for the generated prompt.

## Features
- Prompt builder for Inside ServiceNow / Hybrid / External architecture modes
- Enterprise context fields (title, industry, deployment type, users, requirements)
- One-click prompt generation
- Mermaid-based mindmap rendering
- Download mindmap as SVG image
- Mobile responsive UI with sticky top navigation and modern card layout

## Run locally
```bash
python3 -m http.server 4173
# open http://localhost:4173
```

## Deploy to Vercel
```bash
npm i -g vercel
vercel login
vercel --prod
```

Because this is a static app (`index.html` + `vercel.json`), deployment is immediate.
