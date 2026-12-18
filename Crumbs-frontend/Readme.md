# Crumbs Frontend

Static web frontend for Crumbs, a privacy-first chat app built web-first as a calmer alternative to Discord for small communities.

Current status: private beta, version 0.1.0. The landing page and waitlist UI are built. The frontend currently stores local preview state only; server sync is not connected yet.

Crumbs-frontend/
├── README.md
└── Html-files/
    ├── index.html     (landing page, product overview, privacy rules, social links)
    ├── robots.txt     (crawler rules + AI search vs. training policy)
    ├── llms.txt       (structured product index for LLM retrieval)
    └── _headers       (security headers for Cloudflare Pages / Netlify)

## Repository layout

This repository is part of the two-repo Crumbs setup:

```text
Crumbs/
├── Crumbs-frontend/   (this repository)
└── Crumbs-backend/    (API, waitlist endpoint, auth, database)
