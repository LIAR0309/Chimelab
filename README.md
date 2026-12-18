# Chimelab — Official Organization Website

[English](README.md) | [日本語](README.ja.md)

This is a website created to clearly convey the purpose of the IRIAM V-Liver agency "Chimelab," its affiliated Livers, its support offerings, and how to apply — including on mobile devices.

[Live Site](https://chimelabhomepage.netlify.app/) · [Official X](https://x.com/chimelab_)

## Overview

This is a real organization website built around Chimelab's “laboratory of individuality” concept. The implementation translates brand requirements into a multi-page information architecture, responsive navigation, creator profiles, support information, and an application flow.

It is not merely an HTML/CSS exercise; it is a production work in which information design, mobile navigation flows, and content presentation were tuned to balance the organization's worldview with visitors' goals.

## Purpose

- Communicate the agency's concept to first-time visitors
- Create short paths to affiliated Livers' individuality and activity links
- Organize the support offerings to reduce anxiety before applying
- Enable smooth navigation from a smartphone to the application form without getting lost

## UI / UX design

- Unify the brand with colors, backgrounds, and typography evoking a laboratory
- Separate a shared header so every page uses the same navigation
- Switch to a hamburger menu at mobile widths while preserving key navigation paths
- Interactive content that switches information when a profile/card is clicked
- Explicitly guide visitors from the `Apply` page to Google Forms
- Adjust spacing, font sizes, and image aspect ratios for both PC and smartphone

## Pages

| Page | Purpose |
| --- | --- |
| `public/index.html` | Entry point for the brand and main content |
| `public/content.html` | Displays affiliated content with card interactions |
| `public/support.html` | Explanation of activity support |
| `public/research.html` | Project / activity information |
| `public/apply.html` | Application requirements and path to the external form |
| `public/liver-*.html` | Individual Liver profiles |

## Architecture

```mermaid
flowchart TD
    A[Visitor] --> B[Responsive static pages]
    B --> C[Shared header fragment]
    B --> D[Profile and support content]
    B --> E[Mobile navigation]
    D --> F[External creator platforms]
    B --> G[Google Forms application]
```

## Tech stack

- Semantic HTML
- CSS with responsive breakpoints and custom visual assets
- Vanilla JavaScript for shared navigation and interactive content
- Google Fonts and local font assets
- Netlify deployment

## Getting started

No build step is required for this repository snapshot.

```bash
git clone https://github.com/LIAR0309/Chimelab.git
cd Chimelab
python -m http.server 8000
```

Open `http://localhost:8000/public/index.html`.

## Design / engineering decisions

- **Static-first delivery:** Content pages stay deployable without a database or server runtime.
- **Shared navigation fragment:** Each page fetches `header.html` so navigation can be maintained in one place.
- **Direct application handoff:** Applications remain in Google Forms instead of introducing a custom backend that would collect sensitive data.
- **Mobile-first navigation:** The header collapses to a touch-friendly menu at narrow widths.

## Repository status

This independent repository is the intended canonical portfolio location, but it contains an earlier site snapshot. A newer, structurally different snapshot also exists in `LIAR0309/artifact/web/Chimelab`. The histories have not been destructively merged. Reconciliation is a documented next step so the deployed version, canonical source, and archive remain traceable.

## Limitations

- Automated browser tests and CI are not yet included.
- The shared-header `fetch()` requires HTTP serving; opening HTML directly with `file://` will not work reliably.
- Seven image references in this historical snapshot currently have no tracked file. They were not copied from another location because ownership and intended production versions require confirmation.
- Some content and external profile links are time-sensitive and require periodic review.
- The repository contains organization branding, character images, and a custom font; redistribution rights are separate from source-code authorship.

## Future improvements

- Reconcile this snapshot with the newer archive copy and deployed site
- Add Lighthouse/accessibility checks and mobile browser regression tests
- Optimize large PNG assets and add explicit width/height metadata
- Add screenshots for desktop and mobile layouts
- Document content ownership and font/image licensing

## License

No blanket open-source license is granted for the brand, character artwork, photographs, or font assets in this repository. Contact the rights holder before reuse. A code-only license can be added after the asset boundary is documented.
