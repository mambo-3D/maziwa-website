# Maziwa Intelligence

**Information is everywhere. Intelligence is not.**

Maziwa Intelligence is an independent intelligence research initiative based in Kenya. It explores how fragmented public and otherwise lawfully accessible information can be collected, preserved, structured and reviewed to produce traceable business intelligence.

> **Current status:** Maziwa is preparing to test a limited, manually researched weekly procurement-opportunity digest with a small group of Kenyan road contractors. This is not an automated or real-time monitoring service and does not claim complete source coverage. Pilot digests will show source references and distinguish confirmed action-critical details, minor unresolved details and opportunities that are not actionable. Scope, price and delivery timing will be agreed before any payment. The sample report in this repository is fictional and is not a live tender digest.

## Research direction

Our current commercial test is **procurement opportunity intelligence for contractors**: identifying potentially relevant opportunities, checking key details against source documents, preserving provenance and making uncertainty visible. The wider research direction remains Business Event Intelligence.

The intended workflow is:

1. **Collect** — work with sources that may lawfully be accessed and processed.
2. **Preserve** — retain source references and document integrity information.
3. **Structure** — organize relevant event details into consistent records.
4. **Verify** — review extracted information and entity matches before drawing conclusions.
5. **Report** — present findings with source references, status and limitations.

A notice or extracted record is a research signal, not automatically proof of a legal outcome, ownership change, fraud or liability. Official verification and qualified professional review may still be required.

## Website

- Public website: https://mambo-3d.github.io/maziwa-website/
- [About](https://mambo-3d.github.io/maziwa-website/about.html)
- [Methodology](https://mambo-3d.github.io/maziwa-website/methodology.html)
- [Business Event Intelligence](https://mambo-3d.github.io/maziwa-website/business-event-intelligence.html)
- [Fictional sample report](https://mambo-3d.github.io/maziwa-website/research/sample-report.html)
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
├── about.html
├── methodology.html
├── business-event-intelligence.html
├── LICENSE
├── CONTRIBUTING.md
├── RELEASES.md
├── README.md
├── .github/
│   └── ISSUE_TEMPLATE/
│       ├── config.yml
│       ├── research-feedback.yml
│       └── website-report.yml
├── robots.txt
├── sitemap.xml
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

This repository is not an open-source project. The `LICENSE` file sets out the proprietary reuse notice for original Maziwa materials, including website code, original copy, design and brand assets. No permission to copy, modify, distribute or commercially exploit those materials is granted unless Maziwa provides separate written permission.

Third-party materials, public records, source documents and trademarks are not claimed as Maziwa property. They remain subject to their respective rights, terms and applicable law. Public availability does not automatically authorize bulk collection, republication or commercial reuse.

For permission requests, contact **maziwasecurity@gmail.com**.

## Accessibility and responsive behavior

The site uses responsive CSS layouts for smaller screens, semantic page landmarks, descriptive image alternative text, keyboard-visible focus indicators and a skip link to the main content. The stylesheet also respects reduced-motion preferences. These are implementation intentions, not a claim of formal accessibility certification; pages should be checked with keyboard navigation, zoom and assistive technology as the site evolves.

## Search metadata

The public pages include page-specific descriptions, canonical URLs and Open Graph metadata. The repository also includes `sitemap.xml` and `robots.txt`. Search engines decide independently when and whether to index the pages.

## Releases and project status

The repository does not yet have a formal published release. See [RELEASES.md](RELEASES.md) for the release criteria and versioning policy. A version tag should identify a reviewed milestone and must not imply that the research workflow is a live commercial service.

## GitHub issue reporting

The repository provides issue templates for website defects and research or methodology feedback. Please do not submit confidential records, personal data, credentials or material you are not authorized to share. For collaboration or code contributions, read [CONTRIBUTING.md](CONTRIBUTING.md) and contact Maziwa first.

## Contributions and enquiries

This is an early-stage research and pilot initiative, not an open-source software project. Contractor pilot enquiries, source recommendations and methodological feedback may be sent by email. Code contributions are not accepted by default; any collaboration must be agreed in writing before work is submitted or reused. See [CONTRIBUTING.md](CONTRIBUTING.md) for the collaboration policy.

**maziwasecurity@gmail.com**
