# Maziwa Intelligence

**Information is everywhere. Intelligence is not.**

Maziwa Intelligence is an independent intelligence research initiative based in Kenya. It explores how fragmented public and otherwise lawfully accessible information can be collected, preserved, structured and reviewed to produce traceable business intelligence.

> **Current status:** Research and development initiative. Maziwa is not currently offering a commercial monitoring service. Any sample reports in this repository are demonstrations, not live alerts or verified claims about real entities.

## Research direction

Our current research direction is **Business Event Intelligence**: identifying events recorded in source documents, organizing the relevant details, preserving provenance and making the evidence easier to review.

The intended workflow is:

1. **Collect** — work with sources that may lawfully be accessed and processed.
2. **Preserve** — retain source references and document integrity information.
3. **Structure** — organize relevant event details into consistent records.
4. **Verify** — review extracted information and entity matches before drawing conclusions.
5. **Report** — present findings with source references, status and limitations.

A notice or extracted record is a research signal, not automatically proof of a legal outcome, ownership change, fraud or liability. Official verification and qualified professional review may still be required.

## Website

- Public website: https://mambo-3d.github.io/maziwa-website/
- Sample report: https://mambo-3d.github.io/maziwa-website/research/sample-report.html
- Contact: maziwasecurity@gmail.com

## Technology

This is a lightweight static website built with:

- HTML
- CSS
- Git and GitHub
- GitHub Pages for hosting

There is currently no JavaScript framework, package manager or build step.

## Repository structure

```text
maziwa-website/
├── index.html
├── README.md
├── assets/
│   ├── css/
│   │   └── style.css
│   └── images/
│       └── maziwa-logo.webp
└── research/
    └── sample-report.html
```

## Run locally

You can open `index.html` directly in a browser. To preview the site through a local HTTP server, run:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000/.

Stop the server with `Ctrl+C`.

## Deployment

The public site is published with GitHub Pages from the repository's `main` branch.

Typical update workflow:

```bash
git pull --ff-only
# Edit files
git status
git add .
git commit -m "describe: your change"
git push
```

GitHub Pages publishes updates after its deployment process completes.

## Data, privacy and research boundaries

- Do not commit passwords, API keys, private customer information or confidential source material.
- Do not assume that information being publicly viewable grants permission for bulk collection, commercial reuse or redistribution.
- Confirm applicable access, processing and reuse permissions before using a source in a product or customer report.
- Minimize personal information and handle it in accordance with applicable data-protection requirements.
- Clearly distinguish allegations, notices, interim decisions and final outcomes.
- Keep source references, review status and limitations visible in research outputs.
- Use fictional or properly authorized material for demonstrations.

## Intellectual property and reuse

This repository does not currently include an open-source license. Unless a separate written permission or license applies, do not assume that the website, brand assets, research materials or other content may be copied, modified or commercially reused. Contact Maziwa to discuss permissions.

## Contributions and enquiries

This is an early-stage research initiative, not currently an open-source software project. For research enquiries or permission requests, contact:

**maziwasecurity@gmail.com**
