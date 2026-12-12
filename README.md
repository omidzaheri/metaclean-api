# MetaClean API

Inspect and strip hidden metadata from photos and videos — EXIF, GPS, IPTC, XMP, C2PA and AI-provenance tags.

**Live page:** https://omidzaheri.github.io/metaclean-api/

## What it does

- `POST /v1/inspect` — upload a file, get a JSON metadata report with AI-related fields flagged
- `POST /v1/clean` — cleaned image returned directly; videos run as async jobs
- `GET /v1/jobs/{job_id}` — video job status
- `GET /v1/jobs/{job_id}/download` — download the cleaned MP4
- HEIC support (returned as clean JPEG)
- Encrypted temp files, wiped after processing

Honest limit: MetaClean removes tags inside the file. Platforms can still apply their own AI detection labels.

## Pricing

| Plan | Price | Requests/month |
|---|---|---|
| Basic | $0 | 50 (inspect, small images) |
| Pro | $9 | 1,000 |
| Ultra | $29 | 5,000 (with video) |
| Mega | $79 | 20,000 |

Payment in USDT (crypto). Email omidzaheriidev@gmail.com with your plan and your API key is issued after payment.

## Connect

- Instagram: https://www.instagram.com/iswiftcode
- LinkedIn: https://www.linkedin.com/in/omidzaheri/
- X: https://x.com/zaheri_omid
- YouTube: https://www.youtube.com/@iswiftcode
- Website: https://omidzaheri.ir/

By Omid Zaheri, Senior iOS Lead · iSwiftCode
